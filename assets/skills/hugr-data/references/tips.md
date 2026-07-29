# Tips — what to do when a query goes sideways

This is the "I called a tool and the result confuses me" companion.
Two recurring failure modes get full diagnoses here; the SKILL.md
points at this reference instead of inlining the detail.

---

## 1. Empty / null result (`is_error: false` but no useful data)

Symptoms:

- `{"data": null}`
- `{"data": {"<field>": null}}` — top-level field came back null
- `{"data": {"foo": {"categories": [], "summary": null}}}` —
  empty arrays + null sums after jq reshaping
- `_rows_count: 0`
- aggregation `sum: null`, `avg: null`, etc.
- jq error `cannot iterate over: null` — same root cause: the
  query returned nothing where jq expected an array

**Empty is NOT a transient hiccup.** Re-running the same query —
or worse, re-running it with a different jq guard (`[]?` vs `[]`,
`select(... != null)` vs no filter) — will return the same
emptiness. Two identical empty replies in a row = stop and re-plan
the QUERY, not the post-processing.

### Diagnose by symptom

| Symptom | Likely cause | Fix |
|---|---|---|
| `bucket_aggregation` returns rows but every `key.<field>` is `null` | The column you chose for `key { <field> }` is sparsely populated / nullable / mostly empty | **Pick a different grouping field.** Call `data-field_values(object_name, field_name)` to see which columns have meaningful distributions BEFORE bucket-keying. |
| `bucket_aggregation` returns `[]` (empty array) | The bucket source itself filtered to zero, OR you wrapped it in `select(...)` that filters every entry | Re-run WITHOUT the jq `select` first to confirm the GraphQL returned ≥1 row. If yes, the jq filter is the culprit. If no, the GraphQL filter is. |
| `<aggregation>.sum: null` | The summed field is null for every row matching your filter, OR the field is non-numeric, OR your filter eliminated all rows | Inspect with `catalog-object_fields` (is the field actually numeric — and is it a `column` at all, or a `relation`?) + a small sample query (does it have values?). |
| `data: null` (top-level) | Wrong query field name OR RBAC stripped the result | Re-check the query names with `catalog-describe(kind: "data_object", names: ["<Type>"])` — `queries[]` is authoritative, and the query name is NOT the type name. Don't add `?` to jq — the path is wrong, not the data. |
| jq `cannot iterate over: null` | Same as the row above — the GraphQL response has `null` where jq expected an array | Fix the QUERY. `?` is a last-resort guard ONLY after confirming the shape via schema introspection. |
| `data: { "data": { ... } }` after jq returned nothing useful | The jq path is missing the top `data` wrapper — Hugr returns `{"data": {"<module>": {...}}}` and jq input is the full envelope | Prefix your jq path with `.data.<module>`, not `.<module>`. Common slip when copy-pasting bucket access. |

If after one diagnosis pass the query still returns empty / null —
**stop**. Switch to `catalog-object_fields` + `data-field_values`
to confirm what's actually in the columns before building yet
another aggregation.

---

## 2. Inline result truncation (`is_truncated: true`)

`hugr-main:data-inline_graphql_result` enforces a default 2000-byte
cap on returned content. Hitting it sets `is_truncated: true` and
returns a `preview` with the first ~2KB. The full result lives on
the engine side but didn't travel back to you.

### Don't blindly re-bump `max_result_size`

Bumping the cap to 5000 helps when the FULL result is small
(under 5KB) and the default just clipped a bit. But:

- Full result above 5KB → 5000-cap still truncates.
- Re-calling identical queries with bigger cap wastes turns.
- Large bucket / top-N lists are routinely 10–100KB once
  expanded — they will NEVER fit in inline.

### Three escape hatches — pick by intent

1. **Narrow the query at the source** (pagination or jq slicing):

   - **`limit` / `offset`** on the root list field — fetches a
     bounded chunk of rows. Use for "first 20 by amount", "top
     50 categories"; combine with `order_by` to make the chunk
     meaningful. Pre-join global cap — applies BEFORE relations
     resolve.
   - **`nested_limit` / `nested_offset`** on a nested relation
     — per-parent pagination. Use for "give me 5 latest payments
     per provider"; plain `limit` on a nested relation applies
     globally and silently null-outs per-parent rows.
   - **jq slicing `[:N]` / `[N:M]`** on a bucket / list once the
     GraphQL returned everything — useful when you only need
     the top-N from a list the engine already produced. Cheap
     post-processing; doesn't help when the GraphQL response
     itself is too large to fetch inline.
   - **`_aggregation` instead of row-level fetch** — server-side
     count / sum / avg / top-N. One value comes back, no
     truncation. The right answer when the user wants a metric,
     not the rows.

   This is the FIRST option to consider — keeping the result
   small at the engine side beats moving it to a file and
   reading it back.

2. **File output via `hugr-query`** — when you genuinely need the
   FULL result (downstream worker building a chart, full bucket
   list for a dashboard, top-N across many categories where
   per-category drilldown matters):

   - `hugr-query:query` — Execute the same GraphQL, but Hugr
     writes the result to a Parquet (tabular leaves) or JSON
     (object leaves) file under the session workspace. Returns
     `path` + preview.
   - `hugr-query:query_jq` — Same, but with a JQ transform
     applied server-side. Returns ONE JSON value at the given
     path.

   Downstream consumer reads back via:

   - `bash-mcp:bash.read_file(path)` — small files (< 100KB)
     loaded inline into the worker's reasoning.
   - Hand the `path` to the next worker via `inputs.<key>`
     (planner sets it on `next_wave.subagents[*].inputs`). The
     consumer reads / opens / parses the file directly.

3. **Inline with bigger cap** (`max_result_size: 5000`) — last
   resort for genuine one-shots: the full result clearly fits
   under 5KB and you'll act on it in this turn. Don't iterate
   on this path — if 5KB clipped again, you're in category (1)
   or (2).

### Decision table

| Need | Tool |
|---|---|
| Single metric / aggregation — one value or a handful of buckets | Add `_aggregation` to the query; result is tiny by construction |
| Top-N of something — first 20 categories, latest 10 events | `limit` + `order_by` on the root, OR jq `[:20]` if engine already returned everything |
| Per-parent top-N — 5 latest payments per provider | `nested_limit` + `nested_order_by` on the nested relation |
| Building a report / chart / dashboard — need the full series | `hugr-query:query` (Parquet/JSON to workspace; downstream worker reads back) |
| Want ONE structured JSON value (a single metric, a single nested object) and the GraphQL result is large | `hugr-query:query_jq` (server-side JQ, persisted) |
| One-shot lookup; result clearly fits in 2-5KB; you'll act on it in this turn | `data-inline_graphql_result`, bump `max_result_size` to 5000 if needed |

For **report-building work** the default is `hugr-query:query` — the
report needs the full data, a 2KB preview is not enough. For
**analytical drilldown** (top-N by some dimension) prefer the
pagination-at-source approach. Reserve inline for quick checks
where the answer is one number.

---

## 3. Other gotchas (cheat-sheet)

- **`hugr-query` JQ input shape:** the JQ runs against the FULL
  `{data, errors}` envelope. Results live under `.data.<field>`.
  Common slip: jq path `.<field>` instead of `.data.<field>` —
  same fix as the empty-data row above.
- **Field lists are capped at 50 by default:** wide tables
  (100+ columns) need `limit: 200` + paginate while `has_more` is
  true, or `relevance_query: "<NL phrase>"` to semantic-rank. Don't
  conclude "field doesn't exist" before paginating +
  relevance-querying. `relevance_query` exists on
  `catalog-object_fields` (a data object) but NOT on
  `schema-type_fields` (any other generated type).
- **`data-field_values` is your friend** for `enum`-like
  columns — shows actual values + frequencies. Use it BEFORE
  choosing a bucket-aggregation key on a column you haven't seen.
  It RUNS A QUERY under your permissions, so it can be slow on a
  huge table — scope it with `filter`.
- **Nested relation sub-queries** take `nested_order_by` /
  `nested_limit` / `nested_offset`. Plain `order_by` / `limit` on
  a nested relation apply pre-join globally and silently null-out
  per-parent rows. See `query-patterns` ref for the full rule.

---

Read order on a stuck investigation:

1. Look at the actual JSON shape returned (don't trust the
   model's gut feel about what's there).
2. Map the symptom to the table in §1 or §2.
3. If neither matches — re-check the parent type via
   `catalog-object_fields` + sample row, then re-plan.
