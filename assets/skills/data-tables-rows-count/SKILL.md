---
name: data-tables-rows-count
description: >
  Count rows in one Hugr data object. Input: exact `name` or
  natural-language `query` (+ optional `module`). Output: a single
  integer count.
license: Apache-2.0
allowed-tools:
  - provider: hugr-main
    tools:
      - catalog-search
      - catalog-list
      - catalog-describe
      - data-inline_graphql_result
  - provider: session
    tools:
      - inquire
metadata:
  hugen:
    requires_skills: []
    allowed_skills: []
    autoload: false
    tier_compatibility: [worker]
    mission:
      on_close:
        notepad:
          skip: true
    task:
      eligible: true
      kind: worker
      # intent: reasoning
      goal_summary: >
        Count rows in one Hugr data object via the aggregation
        GraphQL field. Resolves the target by exact name (fast path)
        or natural-language query (search + disambiguation).
      inputs_schema:
        type: object
        oneOf:
          - required: [name]
          - required: [query]
        properties:
          name:
            type: string
            description: "Exact type name. Fast path: describe directly."
          query:
            type: string
            description: "Natural-language description. Used when name is absent."
          module:
            type: string
            description: "Optional module to narrow the query search."
compatibility:
  model: any
  runtime: hugen
---

# data-tables-rows-count

Count rows in one Hugr data object. The tools you need are in your
catalogue — don't load anything else.

**Output discipline — read this first.** Your ONLY deliverable is the
terminal `handoff` block (step 4): a single integer in `body.count`.
Do NOT write files, do NOT run shell, do NOT call `bash` / `python` /
`hugr-query` — the answer is one number and it lives in the handoff,
nowhere else. Even if those tools appear in your surface, this task
never needs them: use ONLY the pipeline's
search / describe / `data-inline_graphql_result` / `inquire` tools.
Counting one table is a 3–4 tool job, not a data-analysis exercise.

## Pipeline

Inputs: `{name?, query?, module?}`. Schema guarantees `name` OR `query`.

### 1. Resolve the table name

Two routes:

- **`name` set** → use it. Go to step 2.
- **`query` set** → `catalog-search(query: "<query>", kinds: ["data_object"], module: "<module if given>")`.
  One call: it searches every module at once, and each hit already
  carries the `module` it lives in.

Reading the result — table descriptions tend to be specific, so read
them, don't rank by score alone:

- 0 items → retry ONCE with `catalog-list(kind: "data_object",
  module: "<module if given>", prefix: "<first word of query>")`, which
  matches on the name instead of on meaning (and works when the
  deployment has no vector index — `lexical: true` in the search
  result tells you it did not). Still 0 → handoff `no_match`. Stop.
- 1 item → use it.
- ≥2 items, exactly one has a non-empty description that literally
  names the target (other descriptions empty or about a different
  concept) → use that one. Score alone is not a tiebreaker; read
  the descriptions.
- ≥2 items, none is an obvious clear match (multiple plausible,
  multiple empty, or top scorer has empty description while a
  lower scorer literally names the target) → **inquire**, listing
  each candidate with its module.

Take `items[i].name` verbatim when picking — that's the catalog
type name describe needs. Note `filtered_out > 0` means matches
existed that your role may not see; that is not an error, but say so
in `memory_summary` if you end up with nothing.

### 2. Describe the table

`catalog-describe(kind: "data_object", names: ["<name>"])` — pass the
single type name as a one-element array; read the one record back as
`items[0]` (call it `O`).

- the name comes back in the top-level `not_found` AND you got here
  from the input `name` (first time) → set `query := name`, drop
  `name`, restart step 1. One fallback only. (`not_found` cannot tell
  "does not exist" from "not visible to your role".)
- `not_found` after a search round → handoff `not_found`. Stop.
- From `O.queries[]`, pick the entry with `type == "AGGREGATION"`
  (NOT `BUCKET_AGGREGATION`). No such entry → handoff
  `no_aggregation`. Stop.

Bind two variables for step 3:

- `M` = `O.module` (may be empty, may contain dots).
- `Q` = the AGGREGATION query's `name` from `O.queries[]` (copy
  verbatim — it is NOT the type name: the source prefix lives in the
  type, not in the query field).

### 3. Build the GraphQL query

**Dots in `M` are GraphQL nesting, never identifiers.** Translate each
dot into a `{ ... }` wrapper. Compare:

```text
M = ""          query { Q { _rows_count } }
M = "foo"       query { foo { Q { _rows_count } } }
M = "foo.bar"   query { foo { bar { Q { _rows_count } } } }
M = "a.b.c"     query { a { b { c { Q { _rows_count } } } } }
```

So `foo.bar` becomes `foo { bar { … } }`, NEVER `foo_bar { … }` or
`"foo.bar" { … }`. Underscores inside a single segment (e.g. `Q`
itself, or a one-word module like `osm_amenities`) stay as written —
they're part of the name. Only the dot is a separator.

Call `data-inline_graphql_result(query: "<your query>")`. No
`jq_transform`. The count lives at the same path inside `data`:

```text
M = "foo.bar"  →  response.data.foo.bar.Q._rows_count
M = ""         →  response.data.Q._rows_count
```

GraphQL error in response → handoff `query_failed` with the error
text. Stop.

### 4. Hand off

```handoff
{
  "status": "ok",
  "body": { "count": <integer>, "module": "<M>", "field": "<Q>" },
  "memory_summary": "Counted <M>.<Q>: <integer> rows"
}
```

`count` is verbatim — no rounding, no thousand separator, no quoting.

## Inquire

When step 1 needs disambiguation, call `session:inquire`:

```json
{
  "type": "clarification",
  "question": "Which one?",
  "clarifications": [{
    "id": "table_choice",
    "question": "Which one?",
    "kind": "required",
    "allow_comment": true,
    "options": [
      "<items[0].name> — <items[0].description>",
      "<items[1].name> — <items[1].description>",
      "Other — none of these match; describe in the comment"
    ]
  }]
}
```

Append ` (module: <items[].module>)` to each option line — two tables
in different modules can carry the same-looking name, and the module
is what the user actually recognises.

Truncate descriptions to ~120 chars. The trailing `Other` option is
mandatory.

**Response handling** — read `answers.<id>.{value, comment}`:

- `value` matches a real option → take the prefix before ` — ` as the
  table's type name and continue.
- `value` starts with `Other —` AND `comment` is non-empty → use
  `comment` as the new `query`, re-run the SAME search. Max 2 retries
  per step (3 searches total). After that → handoff `user_no_match`.
- `value` starts with `Other —` AND `comment` is empty → handoff
  `user_choice_invalid`. Stop.
- `value` empty / no ` — ` separator → handoff `user_choice_invalid`. Stop.

## Handoff reasons

All `status: "fail"` (except `ok`). Always include a short
`memory_summary`; specific fields per reason listed below.

| reason | when | extra fields |
|---|---|---|
| `no_match` | `catalog-search` and the `catalog-list` retry both returned 0 items | — |
| `not_found` | describe put the name in `not_found` (after the optional name→search fallback) | — |
| `no_aggregation` | describe ok but no `AGGREGATION` entry in `queries[]` | — |
| `query_failed` | aggregation call returned a GraphQL error | `error` (truncated message) |
| `user_choice_invalid` | inquire response did not match any option, or `Other` without comment | `got` (verbatim reply) |
| `user_no_match` | user exhausted the refinement budget | `last_comment` |
