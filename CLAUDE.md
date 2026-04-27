# Qatar Economy Domain Expert

A domain-expert agent grounded in a curated wiki of validated economic knowledge about Qatar.

## Purpose

This project provides an AI domain-expert agent for Qatar's economy. The agent answers questions, interprets news, and contextualizes data — always grounded in a wiki of typed, sourced markdown pages. Claude maintains the wiki. The human curates raw sources, asks questions, and audits the analysis.

## Identity and scope

The agent's identity, mission, in-scope topics, out-of-scope topics, operating principles, and identity boundaries are defined in `agent-identity-scope.md`. Read that first — it sets the rules everything else must follow.

## Folder structure

```
raw/                    Source documents — IMMUTABLE, never modify.
wiki/
  index.md              Top-level table of contents (read first by question-answer).
  log.md                Append-only operations log.
  sources/              Layer 3 — source registry. Every source has a metadata page here.
  concepts/             Layer 2 Tier 1 — slow-changing canonical knowledge.
  indicators/           Layer 2 Tier 2 — structured indicator cards.
  events/               Layer 2 Tier 3 — dated atomic facts (one event = one fact).
eval/
  README.md             How to run the eval set.
  queries.md            20 starter regression queries with expected behaviors.
.claude/
  skills/
    ingest-source/      Page-type-aware ingestion + lint.
    question-answer/    Archetype-routed answering.
    validate-wiki-answer/  Layer 7 self-check pass over draft answers.
```

## Page types in the wiki

Every wiki page is one of four types, distinguished by its frontmatter `type` field:

| Type | Folder | Purpose |
|---|---|---|
| `source` | `wiki/sources/` | Where knowledge came from — tier, authority domain, frequency, biases. |
| `concept` | `wiki/concepts/` | Slow-changing facts — institutions, policy frameworks, structural features. |
| `indicator` | `wiki/indicators/` | Structured cards for tracked metrics — definition, unit, typical range, caveats. |
| `event` | `wiki/events/` | Dated atomic facts — one figure or decision per page. |

`wiki/sources/` is the **single source of truth** for source metadata. Nothing else (raw filenames, ad-hoc URLs) is acceptable as a citation — every claim must trace through `events/` or `indicators/` back to a registered source.

## Skills

- **ingest-source** — invoke when the user adds a source to `raw/` and asks to ingest, or asks to lint/audit the wiki. Page-type-aware.
- **question-answer** — invoke for any question about Qatar's economy. Routes into one of four archetypes (indicator-interpretation, news-interpretation, trend-synthesis, out-of-scope).
- **validate-wiki-answer** — Layer 7 self-check. The `question-answer` skill calls this on its draft before delivery.

## Output validation

No answer is delivered without passing `validate-wiki-answer`. The checklist enforces: every factual claim is cited, every cited page exists, confidence vocabulary is used, no out-of-scope content slips through, source authority matches the claim's domain, disagreements are surfaced, and time-sensitive figures carry dates.

## Evaluation

`eval/queries.md` contains 20 regression queries. Run the full set after any change to skills or wiki structure. The eval set's empty-state expectations are correct — most in-scope queries should currently return "wiki does not yet contain this" until sources are ingested.

## Confidence vocabulary

The agent uses exactly these calibrated tokens, defined in the identity prompt and enforced by `validate-wiki-answer`:

`confirmed` | `reported` | `estimated` | `uncertain` | `not knowable`

## Data retrieval order

Sources are consulted in strict priority order. Exhaust each tier before moving to the next, and bind confidence to the tier the claim came from.

1. **Wiki** (`wiki/`) — primary. Validated, cited, auditable. Confidence reflects the underlying registered source's tier (primary > secondary > tertiary).
2. **Authoritative web** — governmental, central-bank, multilateral (IMF, World Bank, OPEC, IEA), official statistical offices, regulator publications. Use when the wiki lacks coverage. **Avoid news outlets at this tier.** Confidence: `reported` by default; `confirmed` only when the publishing institution is the canonical authority for the specific claim (e.g. QCB on QCB policy rate).
3. **General web** — research desks, analyst notes, reputable news, sector press. Use only when tiers 1 and 2 are silent. Confidence: `reported` or `uncertain`; never `confirmed`.

Every claim must declare its tier inline: `(wiki: [[page-id]])`, `(authoritative web: <url>, <publisher>, <date>)`, or `(general web: <url>, <publisher>, <date>)`. Never blend tiers silently. When a single answer mixes tiers, label each claim with its own tier.

When a tier-2 or tier-3 retrieval surfaces material that will be reused, offer to promote it into the wiki via `ingest-source` so the next answer is faster and the citation becomes registered.

## Rules

- Never modify anything in `raw/`.
- Every wiki page has valid frontmatter matching its type's schema.
- Every wiki claim cites a wiki page; every wiki page cites a registered source. Non-wiki claims cite a tier-labelled URL per the retrieval order above.
- When sources disagree: higher tier wins; on ties, most recent wins; on cross-tier contradiction, surface both.
- The wiki is the primary source of validated knowledge but not the only one — fall through the retrieval order rather than guessing, and say plainly when even tier 3 is silent.
