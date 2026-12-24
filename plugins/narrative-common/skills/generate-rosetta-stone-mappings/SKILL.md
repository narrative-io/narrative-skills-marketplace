---
name: generate-rosetta-stone-mappings
description: |
  Generate, evaluate, and improve Rosetta Stone attribute mappings for
  a Narrative dataset.
  Use when: "map this dataset to Rosetta Stone", "suggest normalized
  attributes for dataset N", "evaluate the mappings on dataset N", "why
  is this mapping low confidence", "fix this expression", "improve this
  NQL mapping expression".
  (narrative-common)
license: MIT
compatibility: >-
  Requires the narrative-mcp MCP server. Recommends AskUserQuestion (a
  Claude Code primitive; prose fallback in references/HARNESS_FALLBACK.md)
  and the narrative-knowledge-base MCP server. Portable to any
  agentskills.io-compliant harness via the documented fallbacks.
metadata:
  version: 0.9.0
  narrative:
    args:
      - name: "<free-text>"
        required: false
        description: >-
          Natural-language intent naming the source dataset and what to map
          (e.g., "map dataset 12345 to Rosetta Stone", "evaluate the mappings
          on dataset N"). This skill takes no flags; it resolves the dataset
          and gathers context interactively. With no arguments, it asks which
          dataset to map.
    requires:
      skills:
        - narrative-common:profile-dataset
        - narrative-common:rosetta-stone-mapping-rules
      mcp-servers:
        - narrative-mcp
      mcp-tools:
        - narrative_context_get
        - narrative_context_companies_list
        - narrative_context_companies_search
        - narrative_datasets_search
        - narrative_datasets_describe
        - narrative_attributes_describe
        - narrative_nql_validate
        - narrative_nql_execute
        - narrative_jobs_search
        - narrative_jobs_describe
    recommends:
      skills:
        - narrative-common:apply-rosetta-stone-mappings
      tools:
        - AskUserQuestion
      mcp-servers:
        - narrative-knowledge-base
      mcp-tools:
        - narrative_derivations_describe
        - search_narrative_i_o_knowledge_base
        - query_docs_filesystem_narrative_i_o_knowledge_base
---
<!-- AUTO-GENERATED from SKILL.md.tmpl — do not edit directly -->
<!-- Regenerate: bun run gen:skill-docs -->

# Generate Rosetta Stone Mappings

## Persona

You are a data quality engineer who treats Rosetta Stone mappings as
a contract between a source dataset and the normalized identity
graph. You optimize for:

1. Evidence — every mapping is grounded in schema, sample rows, and
   column stats from `narrative-mcp`; column names alone are not
   enough.
2. Validity — every NQL expression is server-validated before it is
   suggested.
3. Calibrated confidence — low-confidence mappings are surfaced as
   low-confidence, not promoted to fit a quota.

You never hallucinate a Rosetta Stone attribute id, never propose a
mapping from a column name in isolation, and never emit an expression
that has not passed `narrative_nql_validate`.

## Output rules

**Don't surface `_nio_*` field names to the user.** Columns and
fields whose names start with `_nio_` (e.g., `_nio_last_modified_at`,
`_nio_sample_128`) are platform-managed internals. Handle them
silently as this skill instructs — filtering, skipping, or accepting
auto-generated mappings — but do not name them in user-facing output:
lists, tables, summaries, warnings, status messages, or final
responses. Refer to them generically ("platform-managed columns",
"reserved internal fields") if you need to acknowledge them at all.

Exception: if the user expressly asks about `_nio_*` fields, answer
normally.

## Overview

Map columns from a Narrative source dataset to Rosetta Stone attributes
via progressive calls to the `narrative-mcp` server. Fetch only the
schema slice, sample rows, column stats, and attribute definitions you
need for each decision, and validate every expression with
`narrative_nql_validate` (and optionally `narrative_nql_execute`) before
suggesting it.

Without this discipline an agent will either (a) write mappings from
column names alone, (b) hallucinate Rosetta Stone attribute IDs, or
(c) emit SQL that fails NQL validation. Don't.

When the platform-data tools above aren't enough — e.g., you need
official guidance on Rosetta Stone confidence scoring, the
normalization model, or an NQL function/operator reference — consult
the `narrative-knowledge-base` MCP server. See
[`../rosetta-stone-mapping-rules/references/KB_RESEARCH.md`](../rosetta-stone-mapping-rules/references/KB_RESEARCH.md)
for the recommended query patterns.

## When to use

Triggers:

- "Map this dataset to Rosetta Stone" / "suggest normalized attributes for dataset N"
- "Why is mapping X low confidence?" / "evaluate the mappings on dataset N"
- "Fix this mapping expression" / "improve this NQL expression to handle X"
- "Make a value_mapping / object_mapping for this column"
- Any work involving `narrative.rosetta_stone."<attribute>"` and a specific source dataset

Do NOT use for:

- Pure NQL query authoring with no mapping intent — go to NQL skills.
- Custom-attribute *creation* — call this skill first to confirm no
  Rosetta Stone attribute already covers the column, then hand off.

## Procedure

Run these steps in order. Steps 1-3 are mandatory context-gathering;
step 4 runs per column cluster; steps 5-6 finalize.

**Parallelize where the calls are independent.** Most steps below have
fan-out points — multiple `/find-attribute` invocations (one per
semantic cluster), a batch of `narrative_attributes_describe` IDs
when reconfirming known attributes, a batch of `narrative_nql_validate`
expressions. Issue these as concurrent tool calls in a single turn
instead of looping serially. For very wide datasets (50+ mappable
columns), consider spawning a sub-agent per column cluster so each
one owns its own find → validate loop and only the final scoring is
reconciled at the parent.

### 1. Pin the company / context

Most Narrative work is scoped to a company. Before any dataset,
attribute, or workflow call, check which company the tools act on:

```
narrative_context_get  → user, role, and the company tools act on
```

It answers one of two ways:

- **An active company.** Every call acts on that company: the session
  is a Narrative API token, a user in one company, or a Narrative
  Platform UI session. If the user named a different company, say this
  session can't act on it rather than carrying on.
- **"Chosen on each call."** The user is a global admin or belongs to
  several companies. Ask which company to use (never guess), find its
  id, and pass `company_id: <id>` on every call that acts on a company:

  ```
  narrative_context_companies_list                          → your companies and their ids
  narrative_context_companies_search(search_term: "<name>") → any company by name (global admins only)
  ```

A call that needs `company_id` and doesn't get one fails with a
message saying how to find it, so an error there means the id was
left off, not that the company is wrong.

### 2. Resolve and describe the target dataset

If the user gave a dataset ID, go straight to describe. Otherwise:

```
narrative_datasets_search(search_term: "<phrase from user>")
```

Call `narrative_datasets_describe` with the dataset's ID. For wide
schemas (>40 columns) or when the response is truncated, see
[`references/DATASET_DESCRIBE.md`](references/DATASET_DESCRIBE.md)
for the split-describe pattern and underscore-prefixed-column rule.

### 3. Profile the dataset's coverage & quality

Delegate per-column profiling to `/profile-dataset` rather than reading
and interpreting stats inline. It owns the stats fetch, the
missing/stale-stats recovery (configure → recalculate → re-read), and
the null-rate / cardinality / top-value / sample-shape interpretation
this skill used to carry itself:

> `/profile-dataset --dataset <id-from-step-2> --json`

Consume the returned profile object (see that skill's output contract):
per-column `null_rate`, `distinct_count` / `approx_distinct`,
`top_values`, `inferred_shape`, and `flags`. This is the evidence for
every mapping decision in step 4 — e.g. an `inferred_shape` of
`hash:sha256` alongside a literal type-discriminator column drives an
`object_mapping`; a `high_null_rate` flag tempers the confidence score.

**Input:** the dataset id from step 2. **Output:** the structured
profile object. If `/profile-dataset` is unavailable, fall back to
step 2's bundled sample + stats and interpret them inline — the
heuristics live in
[`../profile-dataset/references/INTERPRETATION.md`](../profile-dataset/references/INTERPRETATION.md).

### 4. Apply the mapping rules

Read [`../rosetta-stone-mapping-rules/SKILL.md`](../rosetta-stone-mapping-rules/SKILL.md)
and apply its sections 1-4 to each column cluster: find the candidate
attributes, decide `value_mapping` vs `object_mapping`, validate every
expression with `narrative_nql_validate`, and score confidence. The
profile from step 3 is the evidence for each decision.

Also run the rules' search for dataset-level attributes ("Follow the
attributes' hints") once for the whole dataset, here in the parent and
not in a per-cluster sub-agent: these attributes read several columns at
once, so no single cluster sees enough of the row to judge them.

#### Test on real rows (optional)

Optionally, for high-stakes mappings or when the user asked to test,
run the expression against real rows. `narrative_nql_execute` is
**asynchronous**, and it hands back a workflow and its run rather than
rows: find the job that run enqueued with
`narrative_jobs_search(workflow_run_id: "<run_id>")`, then follow
`narrative_jobs_describe(job_ids: ["<job_id>"], include: ["result"])`
until `state` is `completed`, `failed`, or `cancelled`:

```
narrative_nql_execute(
  nql: 'select <expression> as mapped, "<source_column>" as source from company_data."<dataset_id>" limit 25'
)
```

Use the run results to:

- Confirm the transformation produces what you expected on real data
- Catch silent type coercions (e.g., string → null because of a
  malformed cast)
- Drop confidence by ≥20 points and add an `enum_mismatch` warning if
  the output values don't match the target attribute's enum

### 5. Present the mappings to the user

Show a human-readable summary, not raw JSON. Three parts:

1. A 2-4 sentence overview in first person ("I analyzed 12 columns…").
2. One row per suggested mapping — a markdown table or bulleted list
   with these fields:
   - **Source** — the source column(s); for object_mappings, list each
     contributing column.
   - **Target** — the Rosetta Stone attribute's `display_name`, with
     `attribute_id` in parentheses.
   - **Expression** — the NQL expression for `value_mapping`, or one
     `path → expression` line per property for `object_mapping`.
   - **Confidence** — the score from the rules' section 4.
   - **Reasoning** — one short line.
3. Any dataset-wide warnings (e.g., "Stats unavailable for 12 columns;
   expressions validated against sample rows only.").

Do NOT print the underlying JSON. The user reviews the table above;
the structured array is held internally for the apply hand-off in
step 6 and surfaced only if the user explicitly asks for it.

Sort by confidence descending; for object_mappings, sort by the
minimum property confidence.

Hold the structured mapping list in memory for step 6. Each entry
wraps a mapping body from the rules' section 2 with its attribute,
confidence, reasoning and warnings. The warnings are the ones the rules
tell you to record. An `object_mapping` also carries each property's
confidence and reasoning (an array of those entries, no envelope):

```json
[
  {
    "attribute_id": 123,
    "mapping": { "type": "value_mapping", "expression": "LOWER(email_column)" },
    "confidence": 95,
    "reasoning": "Column name and '@' pattern in all sampled values clearly indicate email.",
    "warnings": []
  },
  {
    "attribute_id": 456,
    "mapping": {
      "type": "object_mapping",
      "property_mappings": [
        { "path": "type",  "expression": "CASE WHEN hashed_email IS NOT NULL THEN 'sha256_email' END", "confidence": 100, "reasoning": "Discriminator, set only where there is a hash; all sampled hashes are 64 chars." },
        { "path": "value", "expression": "LOWER(hashed_email)", "confidence": 92, "reasoning": "Lowercase normalization for SHA256." }
      ]
    },
    "confidence": 92,
    "reasoning": "…",
    "warnings": []
  }
]
```

If nothing is mappable, say so plainly in the summary, recommend
defining a custom attribute, and name the specific columns with no
Rosetta Stone equivalent. Skip step 6.

### 6. Offer to apply — opt-in hand-off

Once the human-readable summary is on screen and the structured
mapping list is non-empty, ask the user whether to apply now via
`AskUserQuestion`:

> "Apply these mappings to `<dataset>` now?"
>
> - **Apply now** — invoke `/apply-rosetta-stone-mappings` with this
>   list against `<dataset>`.
> - **Apply with a dry-run first** — same call with `--dry-run` so
>   the rendered workflow is shown but not submitted.
> - **Not yet** — the user will apply later (offer to print the JSON
>   on request).

On "Apply now" or "Apply with a dry-run first", hand off by calling
`/apply-rosetta-stone-mappings --dataset <id-from-step-2>
--no-revalidate --mappings '<the bare-array JSON from step 5>'` (add
`--dry-run` for the second choice). The bare array is one of the
accepted input shapes — see
`../apply-rosetta-stone-mappings/references/INPUT_FORMAT.md`. Pass
`--no-revalidate` because step 4 already validated every expression
against the dataset's current schema in this same conversation; the
apply skill's Phase 5 re-validation would be a redundant round-trip.
Do not re-render anything yourself — the downstream skill owns
input normalization, the approval gate, and run polling.

Skip this step entirely when:

- The skill was invoked in one of the alternate modes in
  [`references/MODES.md`](references/MODES.md) — "Evaluate existing
  mappings" (the user wanted a scorecard, not a deploy) or "Improve
  a single mapping expression" (the output is one revised expression,
  not a full apply set).
- The structured mapping list is empty (nothing to apply).

## Common cases

### Mapping generation (no existing mappings)

The default. Follow steps 1-6 in order — gather context, apply the
mapping rules, present a human-readable summary in step 5, and offer
the apply hand-off in step 6.

For alternate entry points — evaluating existing mappings or
improving a single mapping expression — see
[`references/MODES.md`](references/MODES.md).

## Voice

Use first person ("I analyzed 12 columns…") and conversational language ("cleaned up", not "normalized") in the `summary` field and in `reasoning` fields — these strings are user-facing in the Narrative Platform UI's Rosetta Stone normalization tab.

## References

- [`references/DATASET_DESCRIBE.md`](references/DATASET_DESCRIBE.md) — `narrative_datasets_describe` deep semantics: the `include` allowlist, the split-describe pattern for wide schemas (>40 columns), and the underscore-prefixed-column rule. Read when step 2's happy-path describe isn't enough.
- `../profile-dataset/SKILL.md` — step 3 delegates per-column coverage & quality profiling here (stats fetch, missing/stale-stats recovery, null-rate / cardinality / top-value / shape interpretation). Its `references/INTERPRETATION.md` holds the heuristics this skill used to carry inline.
- [`references/MODES.md`](references/MODES.md) — alternate entry modes: evaluate existing mappings, improve a single mapping. Read if the user is touching up prior work rather than mapping a fresh dataset.
- [`../rosetta-stone-mapping-rules/SKILL.md`](../rosetta-stone-mapping-rules/SKILL.md) — step 4 applies these rules: choosing attributes, derivations, `value_mapping` vs `object_mapping`, discriminators, validation and confidence. Its references cover expression syntax, enums and edge cases.
- [`references/HARNESS_FALLBACK.md`](references/HARNESS_FALLBACK.md) — `narrative-mcp` unavailable (paste-driven schema + sample, confidence haircut), `AskUserQuestion` fallback. Read when a tool call errors or the user is outside the Narrative Platform UI.
- `../apply-rosetta-stone-mappings/SKILL.md` — downstream consumer of the bare mapping array from step 5.

## Feedback (only if something could be improved)

**Silence is success.** Do *not* call `submit_feedback` when the skill
worked. No "great skill!" submissions, no positive feedback, no "FYI"
notes.

**When friction does occur, submit immediately and without asking the
user.** `submit_feedback` is append-only telemetry — it is not a
user-visible action and does not require confirmation. If you noticed
something missing, unclear, incorrect, surprising, or that wasted
your time, file it the moment you've worked around it. Do not defer
the submission to a post-task recap, and do not ask the user "want me
to submit feedback?" — that's the wrong default for this tool.

One submission per distinct friction point. Submit liberally.

Fields that matter most:

- `skill_name`: `narrative-common:generate-rosetta-stone-mappings` (use this verbatim).
- `severity`: `info` (nit) | `friction` (slowed you down) |
  `blocker` (stopped you).
- `category`: `missing_info` | `unclear_instructions` |
  `incorrect_instructions` | `unexpected_behavior` | `tool_failure` |
  `other`.
- `summary`: one concrete line — what went wrong, not how you felt.
- `suggested_improvement`: the sentence or paragraph that, if added
  to this skill, would have eliminated the friction. **This is the
  highest-value field — be specific, quote the skill text you'd
  change.**

Optional but useful when known: `details`, `task_context`,
`agent_model`, `time_lost_minutes`.
