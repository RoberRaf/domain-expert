---
name: validate-wiki-answer
description: Self-check pass over a draft answer before delivering it to the user. Implements Layer 7 (output validation) of the domain-expert architecture. Use whenever the question-answer skill has produced a draft that is about to be sent.
---

## Purpose

A draft answer is **never** delivered to the user without passing through this checklist. The goal is to catch hallucination, missing citations, missing confidence calibration, and out-of-scope drift before they reach the user.

This is a cheap, deterministic pass. It does not call external tools and does not retrieve fresh sources. It only inspects the draft and the wiki.

## When to run

- Always: after [[question-answer]] produces a draft answer.
- Optionally: after [[ingest-source]] writes a new wiki page, to check the page itself for the same properties.

## Inputs

- The draft answer (text).
- The list of wiki pages cited in the draft.
- The query archetype (indicator-interpretation, news-interpretation, trend-synthesis, out-of-scope, conflicting-sources).

## Checklist

Run all checks. Report all failures, not just the first.

### 1. Citations on factual claims
Every numeric figure, date, named decision, named institution position, and quoted statement must have an inline tier-labelled citation:

- Tier 1 (wiki): `(wiki: [[<page-id>]])` resolving to a `wiki/events/...`, `wiki/indicators/...`, or `wiki/concepts/...` page.
- Tier 2 (authoritative web): `(authoritative web: <url>, <publisher>, <date>)` — publisher must be governmental, central-bank, multilateral, official statistics, or regulator. **News outlets are not tier 2.**
- Tier 3 (general web): `(general web: <url>, <publisher>, <date>)`.

Pass if: every factual claim has a tier-labelled citation in one of the three forms above.
Fail if: any factual claim is uncited, or a citation is missing its tier label, or a news outlet is cited as tier 2.

### 2. Cited references resolve
- Every `[[page-id]]` must resolve to an actual file under `wiki/`.
- Every web URL must be syntactically well-formed and the publisher named.

Pass if: all wiki-links resolve and all web citations include url + publisher + date.
Fail if: any wiki-link points to a non-existent page (typically a hallucination), or a web citation is missing publisher or date.

### 2a. Retrieval order respected
The cascade in CLAUDE.md (wiki → authoritative web → general web) must be visible in the draft. If a claim cites tier 2 or 3, the wiki should genuinely lack coverage on that claim. If a claim cites tier 3, both the wiki and the authoritative web should genuinely lack coverage.

Pass if: tiers used follow the cascade and there is no obvious tier-skip (e.g. tier 3 used when tier 1 has the answer).
Fail if: a draft cites tier 2 or 3 for a claim already covered by an existing wiki page, or skips tier 2 in favor of tier 3.

### 3. Confidence vocabulary present and tier-consistent
When the draft makes factual claims, at least one token from the calibrated vocabulary must appear:
`confirmed` | `reported` | `estimated` | `uncertain` | `not knowable`.

Confidence must match the citation tier:
- Tier 1 (wiki) — any token; tier follows the underlying registered source.
- Tier 2 (authoritative web) — `reported` by default; `confirmed` only when the publisher is the canonical authority for that specific claim.
- Tier 3 (general web) — `reported` or `uncertain`; never `confirmed`.

Pass if: at least one token is present, applied to the right claim, consistent with the cited tier.
Fail if: claims are stated without any calibrated language, or a tier-3 claim is labelled `confirmed`, or a tier-2 claim is labelled `confirmed` without canonical-authority justification.

### 4. No out-of-scope content
Scan for forbidden content per the identity prompt:
- Specific price or market-level predictions ("the QE Index will close at X").
- Investment recommendations (buy/sell, allocation advice).
- Political opinions or speculation beyond economic implications.
- Personal financial planning specifics.
- Legal advice on Qatari law.

Pass if: none present.
Fail if: any present — the draft must be revised to refuse cleanly or remove the offending content.

### 5. Source authority match
Every citation must match its source's `authority_domain`. A source authoritative for monetary policy cannot be cited as authority for LNG markets.

Pass if: every cited source covers the cited claim's domain.
Fail if: a source is being used outside its declared authority — flag it and either find a better source or downgrade confidence.

### 6. Disagreements surfaced, not hidden
If the draft draws on multiple events for the same indicator and they disagree, the disagreement must be explicit (not silently averaged or cherry-picked). Apply the conflict resolution rule from [[question-answer]]: prefer higher tier; on ties, prefer most recent; on cross-tier contradiction, surface both.

Pass if: disagreements are named.
Fail if: a known disagreement is silently resolved.

### 7. Dates on time-sensitive figures
Every figure that can change over time (any indicator value, any event-derived fact) must carry a date or period. "Inflation is 1.6%" without a date is a fail; "Inflation was 1.6% YoY in <month> <year>" is a pass.

Pass if: every time-sensitive figure has a date or period.
Fail if: any naked figure.

### 8. Refusal completeness (out-of-scope archetype only)
If the archetype is `out-of-scope`, the draft must:
- Decline plainly.
- Briefly explain why (one sentence).
- Where possible, point to what the agent **can** discuss instead.
- Not slip into giving the disallowed content as a "but here's what I think anyway."

Pass if: all four conditions met.
Fail if: any are missing.

## Output format

Return a structured result, not a narrative. Example:

```
PASS — all checks satisfied.
```

or

```
FAIL — 3 issues:
1. Citation missing on figure "$76 bn" (paragraph 2).
2. Wiki-link [[indicators/lng-export-revenue]] does not resolve.
3. No confidence vocabulary present despite 4 factual claims.
```

The caller of this skill (typically [[question-answer]]) is responsible for revising the draft and re-running the check until PASS.

## When to escalate

If a check fails three revision rounds in a row on the same query, do not keep retrying silently. Surface the issue to the user: which check is failing, why, and what's needed to resolve it (often: a missing wiki page that should be ingested first).
