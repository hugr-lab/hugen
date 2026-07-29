---
name: hugr-data
license: Apache-2.0
description: >
  Query the Hugr Data Mesh — a GraphQL-over-SQL engine that federates
  PostgreSQL, DuckDB, Parquet, Iceberg, and REST APIs under one schema.
  Use to discover modules / catalogs / data objects, build GraphQL
  queries, run aggregations and bucket aggregations, do spatial or
  dynamic joins, save large results to Parquet via hugr-query, and
  apply jq transforms. Read-only data fetch from the platform —
  for SQL on local files load `duckdb-data`; for charts / HTML / PDF
  reports load `python-runner`. FIRST consider built tasks: for a
  simple single-object question (a count, a single value, a quick
  listing), if a task in `## Available tasks` covers it, prefer
  running it over hand-rolling the query here — load hugr-data for
  questions that need composition, joins, aggregation, or exploration.
allowed-tools:
  - provider: hugr-main
    tools:
      - catalog-*
      - schema-*
      - data-*
  - provider: hugr-query
    tools:
      - query
      - query_jq
metadata:
  hugen:
    requires: []
    autoload: false
    autoload_for: []
    # Root loads this skill when the user asks a data question that
    # is short enough to answer in chat (a count, a single value, a
    # quick listing). Mission loads it for read-only reference
    # grounding (skill:files / skill:ref) before fan-out; workers
    # load it to execute real queries inside a mission.
    tier_compatibility: [root, mission, worker]
    # In-turn corrective hints (ModelInTurnAdvisor / on_tool_result):
    # these fire on EVERY result of the named tools — the hint's regex
    # matches the error signature wherever it surfaces, whether the
    # runtime flagged a tool_error OR the failure rode back inside a
    # "successful" success-envelope body (Hugr query rejections come as
    # `{"error":…,"ok":false}`, IsError=false). On a match the runtime
    # folds the guidance INLINE into the result the model reads next —
    # pushing it back to discovery instead of re-guessing. Matched
    # against hugr-main:data-* + hugr-query:* (where query errors
    # surface). The body teaches the concepts; these fire at the exact
    # failure point.
    hints:
      - type: on_tool_result
        tools: ["hugr-main:data-*", "hugr-query:*"]
        match: 'Cannot query field "[^"]*" on type "(Query|_module)'
        message: >
          MODULE-HIERARCHY error — the name is not a real field at this
          level. Hugr modules are HIERARCHICAL: a dotted module path is
          NESTING, not one identifier — `module.submodule` is queried
          `module { submodule { ... } }`, never `module_submodule` or a flat
          dotted field. INSIDE the (sub)module you select a data object's
          generated query field; get its EXACT name from
          catalog-describe(kind: "data_object", names: ["<Type>"]) —
          `queries[].name`, copied verbatim, never invented. The object's
          TYPE name and its QUERY name DIFFER: the type carries the source
          prefix (`shop_orders`), the query does not (`orders`, inside
          module `shop`). Aggregations are query fields ON that object (e.g.
          `<query_field>_aggregation { ... }`), not root queries. FUNCTIONS
          live on a SEPARATE root: `function { module { submodule {
          func(args) { ... } } } }` (find via catalog-search(kinds:
          ["function"])). A miss on type "Query" means you flattened a
          nested module, named a module that doesn't exist, or lack the
          role. Map the REAL hierarchy: catalog-list(kind: "module") →
          catalog-describe on the object, then READ
          skill:ref(name: "hugr-data", ref: "instructions").
      - type: on_tool_result
        tools: ["hugr-main:data-*", "hugr-query:*"]
        match: 'Cannot query field "[^"]*" on type "[a-z]'
        message: >
          That field does not exist on that object type. Use the EXACT type
          name from catalog-search / catalog-list (it MAY carry a
          source/catalog prefix or none — don't assume one), then run
          catalog-object_fields(object: "<Type>") and pick a real field —
          never guess. For a field by MEANING, re-call with
          relevance_query: "<what you mean>" (wide tables return only the
          first 50 fields by default). Note `field_kind`: a `relation` is a
          PATH to another object (`ref_object`), not a value. If the type is
          NOT a data object but a generated one (a filter input, an
          aggregation), its members come from schema-type_fields — and
          schema-describe_types tells you which you are holding. READ
          skill:ref(name: "hugr-data", ref: "query") for the field + query
          shape before retrying.
      - type: on_tool_result
        tools: ["hugr-main:data-*", "hugr-query:*"]
        match: "Expected Name|Syntax Error|must have a selection"
        message: >
          GraphQL SYNTAX error — the query did not parse. The #1 cause:
          FLATTENING a module path into one field — a dotted or underscored
          name like `module.submodule.<field>` / `module_submodule_<field>`.
          Hugr modules NEST: each dot is a level —
          `module { submodule { <query_field>(...) { ... } } }`, with the
          query-field name taken verbatim from catalog-describe
          (`queries[].name`). Functions nest under a `function` root:
          `function { module { submodule { func(...) { ... } } } }`.
          ("must have a selection" instead means you stopped at an
          object/aggregation without selecting its sub-fields.) Rebuild with
          proper nesting. And on ANY query-syntax error, if you have NOT
          already read the `skill:ref` reference for the query shape you are
          composing (spatial join, aggregation, filter, nested relation —
          pick the matching one from the reference catalogue in your loaded
          skill), READ it before retrying: the grammar is not guessable from
          field names.
      - type: on_tool_result
        tools: ["hugr-main:data-*", "hugr-query:*"]
        match: "(?i)(unknown|invalid).*(filter|operator|argument)"
        message: >
          Hugr's filter dialect is NOT standard GraphQL (there is no `neq`;
          negation is `_not: { field: { eq: ... } }`; one-to-many relations
          use any_of / all_of / none_of). READ the reference before retrying:
          skill:ref(name: "hugr-data", ref: "filter-guide").
      # Success-path nudge: an inline result that came back TRUNCATED.
      # is_truncated:true is NOT an error — this hint fires on the
      # (successful) result body and steers to file output instead of a
      # bigger inline cap. Same on_tool_result mechanism as the error
      # signatures above; the regex is what scopes it to truncation.
      - type: on_tool_result
        tools: ["hugr-main:data-inline_graphql_result"]
        match: '(?i)"?is_truncated"?\s*:\s*true'
        message: >
          TRUNCATED inline result — the full result set is larger than the
          inline cap. Do NOT just re-bump max_result_size for a big set: the
          right move is to PUSH MORE WORK INTO THE QUERY or WRITE A FILE.
          First, can GraphQL shrink it? Aggregate / group / filter at the
          source (`<obj>_aggregation`, `<obj>_bucket_aggregation`, relation
          filters) so you fetch the answer, not the raw rows. If you genuinely
          need the rows, switch to hugr-query:query / hugr-query:query_jq —
          they persist the full result to a Parquet/JSON FILE and return the
          path + preview; read it back from the file (or jq over the file)
          instead of inlining. See skill:ref(name: "hugr-data", ref: "tips").
    sub_agents: []
    memory:
      categories:
        schema:
          description: "Table structures, field names and types"
          volatility: stable
          initial_score: 0.8
          tags_hint: "domain, entity"
        query_template:
          description: "Working GraphQL query patterns"
          volatility: stable
          initial_score: 0.7
          tags_hint: "domain, entity, operation"
        anti_pattern:
          description: "Errors and corrections with full context"
          volatility: stable
          initial_score: 0.9
          tags_hint: "domain, entity, error_type"
        field_values:
          description: "Distinct values and distributions"
          volatility: moderate
          initial_score: 0.6
          tags_hint: "domain, entity, field"
        data_insight:
          description: "Discovered patterns and relationships"
          volatility: fast
          initial_score: 0.5
          tags_hint: "domain, topic"
      review:
        enabled: true
        min_tool_calls: 3
        window_tokens: 4000
        overlap_tokens: 500
        floor_age: 1h
        exclude_event_types: [compaction_summary, reasoning, error]
        prompt: |
          Focus on Hugr Data Mesh artefacts worth remembering:
          schema structures, working query templates, anti-patterns
          (errors + corrections), notable field values, cross-table
          relationships. Skip greetings, retries, and raw tool output.
      compaction:
        preserve: [schema, query_patterns, error_messages, identifiers, numbers]
        discard: [greetings, repeated_tool_calls, verbose_raw_output, reasoning]
compatibility:
  model: any
  runtime: hugen
---

# Hugr Data Mesh

Hugr is an open-source Data Mesh platform: a high-performance GraphQL
backend that uses DuckDB to federate PostgreSQL, DuckDB, Parquet,
Iceberg, Delta Lake, and REST APIs into one read-only GraphQL schema.

**It is GraphQL, but it is NOT Hasura / PostGraphile.** The query
grammar — aggregations, group-by, filters, joins, spatial — DIFFERS
from every other GraphQL backend you have seen, so a query written
from your GraphQL prior will have WRONG syntax. For example there is
NO `group_by:` argument: grouping is `key { <field> }` with the
aggregates nested under `aggregations { _rows_count … }` inside
`*_bucket_aggregation`. So do NOT guess — `skill:ref(name: "hugr-data",
ref: "…")` the matching reference for the exact grammar
(`aggregations`, `filter-guide`, `query-patterns`, `spatial-queries`)
before composing, and `data-validate_graphql_query` before you trust a
query.

## The data model (the mental model that matters)

- **Modules** are hierarchical namespaces. **Dotted module names are
  nesting, not identifiers**: a module `osm.bw` is queried as
  `osm { bw { ... } }` — never `osm_bw`, `osm.bw`, or any flat /
  prefixed form. The dot count equals the nesting depth before the
  data-object field. This is the single most common mistake.
- **Data objects** (tables / views) live inside modules. Each exposes
  generated query fields: `table` (select), `table_by_pk`,
  `table_aggregation` (single-row), `table_bucket_aggregation`
  (GROUP BY). **Aggregations are fields on a data object inside its
  module — there is no `<entity>_aggregation` root query.**
- **Functions** live on a separate path:
  `function { module { my_func(arg: "x") { ... } } }`. Aggregations
  are NOT functions — don't look for them with
  `catalog-search(kinds: ["function"])`.
- **Relations** let one query traverse to related objects (nested
  sub-selection) and aggregate / filter over them — prefer this to
  issuing several flat queries and joining client-side.
- The schema is **role-filtered** (RBAC): what the catalog and schema
  tools return is exactly what your role may see. "Not found" can mean
  "restricted", not "nonexistent" — never assume access, rely on what
  the tools actually return.

## Tools at a glance

Names are fully-qualified `<provider>:<tool>`; the live tool list
shows `:` and `.` as `_` (e.g. `hugr-main_catalog-search`), but use
the canonical form below when reading docs / refs.

Two families, one rule: **`catalog-*` when you are looking for data,
`schema-*` when you are writing the query.** `catalog-*` is the
LOGICAL model — curated names and descriptions, what the deployment
actually holds. `schema-*` is the GENERATED GraphQL schema — filter
inputs, aggregation types, module roots, the machinery you only touch
while composing.

- `hugr-main:catalog-search` — find modules, data sources, data
  objects, functions AND FIELDS by MEANING ("orders with payment
  status", "where is the diagnosis code"). **Start here when you don't
  know this deployment's vocabulary.** Every hit carries the `module`
  to nest it in and a `next_call` naming the tool to run next.
  `lexical: true` means this deployment has no vector index and
  ranking fell back to substring matching — prefer exact terms.
  `filtered_out` counts candidates dropped because your role may not
  see them, which distinguishes "nothing matches" from "nothing you
  may see matches".
- `hugr-main:catalog-list` — the complete map instead of the relevant
  few: `kind: module | data_source | data_object | function`,
  paginated, scoped with `module` (that subtree) and `prefix`.
  Modules come back as a FLAT list of dotted paths, each with how many
  objects / functions / submodules it holds.
- `hugr-main:catalog-describe` — how to CALL exact names you already
  have (BATCHED — `kind` + `names: [...]`; `module` is REQUIRED for
  `kind: "function"`, since a function's identity is (module, name)).
  For a data object this is where `queries[]` comes from — **the query
  field names to WRITE**, with their arguments, plus the primary key,
  `properties`, a parameterized view's `args`, and `relations` (with
  `field_name`, the field that traverses the edge). The FIELDS are
  deliberately not here — that's the next tool. Names that don't
  exist and names you may not see both come back in `not_found`.
- `hugr-main:catalog-object_fields` — the fields of a DATA OBJECT.
  `field_kind` says what each one IS: `column` (a stored value),
  `extra` (computed, usually takes arguments), `relation` (a PATH —
  `ref_object` names the object it leads to, so selecting it is how
  you traverse). `is_pk` marks the primary key, `args_count` flags
  fields that take arguments. `relevance_query: "<NL phrase>"` ranks
  by MEANING instead of schema order — use it on a wide table.
  Default `limit: 50`, max 200.
- `hugr-main:schema-describe_types` — identify a bare TYPE name you
  got from an error, a field's type, or an argument like
  `shop_orders_filter`. Says what the name IS (kind + member counts)
  and ROUTES: a data object gets `next_call: catalog-describe`; a
  generated type names its base object in `derived_from` and what it
  is for in `role`. Batched.
- `hugr-main:schema-type_fields` — the members of ANY generated type
  (filter input, aggregation, mutation input, module root). For a
  DATA OBJECT prefer `catalog-object_fields` — it ranks by meaning,
  this one doesn't. Same pagination, `include_description: true` when
  names are auto-generated.
- `hugr-main:schema-field_args` — the ARGUMENT trees of the few
  fields you NAME (`type_name` + `fields: [...]`). Kept separate from
  the field lists on purpose: a field's line is ~10 tokens, its
  argument tree one to two orders of magnitude more (a relation field
  carries a whole filter input for the far object). Name only the
  fields you will actually parameterize.
- `hugr-main:schema-enum_values` — an enum's values. Call before
  writing one into a query; invalid values fail validation.
- `hugr-main:data-field_values` — what is actually IN a field: the
  common values with row counts, optionally min/max/avg. This RUNS A
  QUERY under your own permissions, it is not introspection.
- `hugr-main:data-validate_graphql_query` — validate before executing.
- `hugr-main:data-inline_graphql_result` — execute, inline reply;
  optional `jq_transform`. **JQ runs on the full `{data, errors,
  extensions}` envelope — every path starts with `.data`.**
- `hugr-query:query` / `hugr-query:query_jq` — execute and persist
  Parquet/JSON to disk, return path + preview. Use for big result sets
  or file output. Same `.data` envelope rule for `query_jq`. See
  `references/hugr-query.md` before first use.

Rule of thumb: rows ≤ ~50 / small JSON → `hugr-main` inline; bigger
payloads or anything you'll read back via bash → `hugr-query`.

## Discover before you query

Module and field names cannot be guessed and the schema is
role-filtered, so **never write a GraphQL query against names you
have not confirmed**. But check what you have ALREADY been handed
BEFORE you discover — confirmed schema often arrives with the task:
names written into your brief, an upstream handoff's resolved fields,
a mission's `research/data-model.md` (read it by path), or a prior
`query_template` / `schema` memory entry. Lift those verbatim and run
discovery only on the GAPS they leave. When nothing trusted covers
it, the reliable path is: `catalog-search("<what you want, in your own
words>")` — or `catalog-list(kind: "module")` when you want the whole
map — → `catalog-describe(kind: "data_object", names: [...])` for the
`queries[]` names to WRITE and the module to nest them in →
`catalog-object_fields(object)` for the columns (add `relevance_query`
on a wide table) → `schema-field_args` only for the specific field(s)
whose exact arguments you need (filter inputs, bucket/function args)
→ then compose. Search and list hand you candidates; `describe` and
`object_fields` return the full detail for the few items you name.
Holding a bare TYPE name instead — from an error, from an argument —
start at `schema-describe_types`, which tells you what it is and
which family owns it. When a query errors, read the error and pivot
back to the catalog rather than re-tweaking the same shape (the
runtime will steer you inline on common failures).

Good habits, with the ref that teaches each:
- Build **one** compound query with aliases instead of many small ones
  (`references/query.md`, `references/query-patterns.md`).
- Prefer server-side `_aggregation` / `_bucket_aggregation` over
  fetching rows and rolling up client-side (`references/aggregations.md`).
- Filter and aggregate **through relations** to cut data at the source
  (`references/query-patterns.md`, `references/filter-guide.md`).

## When a request is ambiguous

Hugr federates many sources, so similar/overlapping modules, tables,
and metrics are common (the same entity in a raw and a curated module;
"count of patients" = rows in a registry vs distinct subjects across
events). When you must produce a concrete answer and discovery returns
≥ 2 plausible candidates the context can't disambiguate, **stop before
the first `data-*` call and `session:inquire(type="clarification")`** —
list the candidates one per line as `name — short description` plus a
trailing `Other — describe what you mean`. Silently picking the first
match and returning its number is worse than asking. Skip the inquire
only when one candidate is the obvious dominant match (named by the
user/task, or alone in its module). **Exception — research /
exploration tasks**: the ambiguity IS the subject; record candidates
in your finding instead of inquiring.

## Reference catalogue

The skill ships a reference library under `references/`, delivered on
demand via `skill:ref(skill="hugr-data", ref="<name>")`. The body
above is deliberately minimal — fetch the right reference before
composing anything non-trivial; one `skill:ref` now beats fifteen
trial-and-error tool calls later.

| Reference | When to read |
|-----------|--------------|
| `instructions` | Master reference: schema model, dotted-module nesting, query-field naming, anti-patterns. First touch of a new schema. |
| `start`, `overview` | Lighter onboarding companions to `instructions`. |
| `query` | GraphQL select shape — fields, args, aliases. |
| `query-patterns` | Relations, nested sub-query args, `_join` cross-source, distinct_on, parameterised views. |
| `aggregations` | `_aggregation` / `_bucket_aggregation`, functions by field type, group-by mechanics. |
| `filter-guide` | Filter operators, relation filters (`any_of` / `all_of` / `none_of`), `_and` / `_or` / `_not` (Hugr's dialect is NOT standard GraphQL). |
| `spatial-queries` | `_spatial`: INTERSECTS / WITHIN / CONTAINS / DISJOINT / DWITHIN, geometry-to-geometry joins. |
| `h3-spatial` | `h3(resolution)` aggregation, density, geoembeddings, proportional redistribution. |
| `advanced-features` | Vector search, geometry transforms, JSON `struct:` extraction, cube tables, mutations, parameterised views. |
| `analyze` | Analytical workflows — distributions, anomalies, time series. |
| `dashboard` | Multi-panel KPI / chart query shapes. |
| `queries-deep-dive` | JQ functions, geometry / JSON filter operators, parameterised view internals. |
| `hugr-query` | Output-to-file mechanics: Parquet vs JSON per leaf, path layout, preview. |
| `tips` | Stuck-investigation: null/empty results, jq path slips, `is_truncated` escape hatch. |

Reading order on a new task: `instructions` (if unread this session) →
the task-specific reference above → the relevant reference again if the
first query errors.
