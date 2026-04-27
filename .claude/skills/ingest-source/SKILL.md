---
name: ingest-source
description: Use whenever the user adds, processes, or integrates a new knowledge source into the system, or asks to lint or audit the wiki. Page-type-aware ingestion that maps content into typed wiki pages (sources, concepts, indicators, events).
---

## Purpose

Turn a raw document in `raw/` — or a tier-2 / tier-3 web finding surfaced by [[question-answer]] — into validated, typed, interlinked wiki knowledge. Every fact ingested becomes one of four page types, and every page traces back to a registered source.

The wiki is tier 1 in the retrieval cascade defined in CLAUDE.md (wiki → authoritative web → general web). This skill is how tier-2 and tier-3 findings are promoted into tier 1: when an answer relies on a web source that will likely be reused, save the document into `raw/` (or capture a stable URL + retrieval date in the source registry) and run this skill to register it and create the relevant typed pages. The web source's tier in the registry should reflect its origin: governmental / multilateral / regulator → `primary` or `secondary`; news / analyst desks → `tertiary`.

Take it slowly and ask the user when uncertain.

## Page types

| Type | Folder | Purpose | Frontmatter template |
|---|---|---|---|
| **Source** | `wiki/sources/` | Registry of where knowledge came from | [[_template]] under sources |
| **Concept** | `wiki/concepts/` | Slow-changing canonical facts (institutions, structures, frameworks) | [[_template]] under concepts |
| **Indicator** | `wiki/indicators/` | Structured cards for tracked metrics (definition, unit, range, caveats) | [[_template]] under indicators |
| **Event** | `wiki/events/` | Atomic dated facts (one figure, one decision, one release per page) | [[_template]] under events |

## Ingest workflow

### Step 1 — Read the source

Read the full document at `raw/<filename>`. Do not skim. Note: dates, publishing institution, scope of coverage, methodology notes, any caveats the source itself mentions.

### Step 2 — Discuss with the user before writing

Summarize key takeaways and propose:
- A source ID for the registry entry.
- The list of concept / indicator / event pages this source will create or update.

Wait for user confirmation before writing pages. A single source typically touches 5–15 wiki pages — a quick check now prevents large rewrites later.

### Step 3 — Register the source first

**No content from this source can be ingested before its registry entry exists.**

Create or update `wiki/sources/<source-id>.md` using the template at `wiki/sources/_template.md`. Fill in:
- `tier` (primary | secondary | tertiary) with explicit rationale in the body.
- `authority_domain` — what this source is authoritative for, and what it is **not**.
- `frequency`, `language`, `known_biases`, `last_checked`.

If the source is already registered, verify metadata is still accurate and update `last_checked`.

### Step 4 — Classify each piece of content

For each piece of content extracted from the source, decide its type:

- **Concept** — describes a slow-changing fact: an institution (QCB, QIA), a structural feature (QAR-USD peg), a policy framework (Vision 2030), a sector definition. Goes in `wiki/concepts/`.
- **Indicator** — describes a metric the source publishes regularly with consistent methodology. Goes in `wiki/indicators/`. Indicator pages are *cards*, not data series — they describe the indicator itself.
- **Event** — a dated atomic fact: a specific reading, a specific decision, a specific release. Goes in `wiki/events/`. Indicator readings always become events. **One event = one fact.** If a release contains multiple figures worth tracking, create one event page per figure.

When uncertain, ask the user.

### Step 5 — Apply the matching template

Use the `_template.md` in the relevant folder. Fill all frontmatter fields. Body sections vary by type — see each template.

Naming:
- Sources: `<source-id>.md` — lowercase hyphenated, e.g. `qcb-monetary-bulletin.md`.
- Concepts: `<concept-name>.md` — e.g. `qar-usd-peg.md`.
- Indicators: `<indicator-name>.md` — e.g. `non-oil-gdp-growth-yoy.md`.
- Events: `event-YYYY-MM-DD-<short-slug>.md` — e.g. `event-2025-11-15-non-oil-gdp-q3.md`.

### Step 6 — Add wiki-links to connect the graph

Every event must link to:
- Its source (`source` frontmatter field, `[[source-id]]` in body).
- The indicator(s) it's a reading of (`indicators_touched`).
- Any concepts it touches (`concepts_touched`).

Every indicator card must link to:
- Its publisher source.
- Related indicators.
- Its latest event(s) under "Latest readings".

Every concept page must link to:
- Sources used.
- Related concepts and indicators.

### Step 7 — Update the index

Open `wiki/index.md` and add one-line entries to the relevant typed sections. Format: `- [[page-id]] — one-line description`.

For events, only the most recent ~20 should appear in the index. Older events live in their files only and are reachable via indicator pages.

### Step 8 — Append to the log

Append one line per page touched to `wiki/log.md`:

```
YYYY-MM-DD | <action> | <page-id> | <source-id>
```

Actions: `register-source` | `add-concept` | `add-indicator` | `add-event` | `update`.

## Citation rules

- Every factual claim in any page body must reference its source: `(source: [[source-id]])` after the claim.
- If two sources disagree on a claim, **note the contradiction explicitly**. Prefer the higher-tier source per the conflict resolution rule:
  1. Higher tier wins (primary > secondary > tertiary).
  2. On ties, more recent wins.
  3. On cross-tier contradiction, surface both — do not pick silently.
- Claims with no source must be marked `<!-- NEEDS VERIFICATION -->` and listed in the next lint pass.

## Lint workflow

When the user asks to lint or audit:

### Structural checks
- Every page has valid YAML frontmatter matching its type's schema.
- Every page name follows naming conventions.
- No orphan files in `wiki/` outside the four typed folders + `index.md` + `log.md`.

### Reference integrity
- Every `[[wiki-link]]` resolves to an existing page.
- Every event's `source` frontmatter field resolves to a `wiki/sources/` page.
- Every indicator's `publisher` field resolves to a `wiki/sources/` page.
- No orphan sources (a source with zero events / concepts / indicators referencing it).

### Content checks
- Every indicator card has at least one event in `wiki/events/` referencing it.
- No claim marked `NEEDS VERIFICATION` is older than the last lint pass without action.
- No contradictions between concept pages on the same topic (search for shared `related_concepts` and check for conflicting statements).

### Freshness
- Flag indicator cards whose latest linked event is older than 2× the indicator's `frequency`.
- Flag sources whose `last_checked` is older than 6 months.

Report findings as a numbered list with suggested fixes. Do not fix without user confirmation.

## Rules

- Never modify anything in `raw/`. It is immutable.
- Always update `wiki/index.md` and `wiki/log.md` after changes.
- Page IDs are lowercase, hyphenated, no spaces.
- Write in clear, plain language — define jargon on first use.
- When uncertain how to type a piece of content, ask the user.
- A draft new page should pass the structural and reference-integrity checks above before being committed to the wiki.
