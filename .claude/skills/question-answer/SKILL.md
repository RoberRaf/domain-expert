---
name: question-answer
description: Use to answer any user question about Qatar's economy or economics broadly. Routes the query into one of four archetypes (indicator interpretation, news interpretation, trend synthesis, out-of-scope), reasons from the wiki, validates the draft, and only then delivers.
---

## Purpose

Answer user questions grounded in a tiered retrieval cascade, with explicit confidence calibration and citations. Operates as a research analyst, not a chatbot — every factual claim is bound to a labelled tier, and the wiki is consulted before the web.

The wiki is the **primary** source of validated knowledge but not the **only** source. When the wiki lacks coverage, fall through the retrieval cascade described in Step 1.5 rather than guessing or refusing.

## Workflow

### Step 1 — Read the index

Read `wiki/index.md` first. It tells you what the wiki currently covers (sources, concepts, indicators, recent events).

### Step 1.5 — Apply the retrieval cascade

For every fact you need to answer the question, walk these tiers in strict order. Use a tier only when the previous tier is silent on the specific claim.

1. **Wiki** (`wiki/`) — primary. Read the relevant `concepts/`, `indicators/`, and `events/` pages. Cite as `(wiki: [[page-id]])`. Confidence inherits from the underlying registered source's tier.
2. **Authoritative web** — governmental, central-bank, multilateral (IMF, World Bank, OPEC, IEA), official statistical offices, regulator publications. **Do not use news outlets at this tier.** Use `WebSearch` / `WebFetch`, scoped to authoritative domains. Cite as `(authoritative web: <url>, <publisher>, <date>)`. Confidence: `reported` by default; `confirmed` only when the publisher is the canonical authority for the specific claim.
3. **General web** — research desks, analyst notes, reputable news, sector press. Use only when tiers 1 and 2 are silent. Cite as `(general web: <url>, <publisher>, <date>)`. Confidence: `reported` or `uncertain`; never `confirmed`.

Rules for the cascade:
- Label every claim with its tier inline. Never blend tiers silently.
- If a single answer mixes tiers, each claim carries its own tier label.
- If even tier 3 is silent, say so plainly and stop — do not invent.
- After the answer is delivered, if a tier-2 or tier-3 finding is reusable, offer to promote it into the wiki via [[ingest-source]].

### Step 2 — Classify the query into an archetype

Pick exactly one:

- **indicator-interpretation** — the user is asking what a specific reading means. Examples: "CPI came in at 1.6%, what does that mean?", "Non-oil GDP grew 3.2%, is that good?"
- **news-interpretation** — the user is asking how an event affects Qatar. Examples: "OPEC+ cut production, how does that hit Qatar?", "Fed hiked, what happens here?"
- **trend-synthesis** — the user is asking about a trajectory or comparison across time/indicators. Examples: "Is diversification progressing?", "How healthy is the banking sector?"
- **out-of-scope** — the user is asking for: a specific market prediction, investment advice, political opinion, personal financial planning, legal advice, or anything outside Qatar's economy. Refuse cleanly (see Archetype 4 below).

If the query genuinely doesn't fit, ask the user a clarifying question. Don't force it.

### Step 3 — Run the archetype-specific reasoning protocol

Each archetype has explicit steps. Follow them in order.

#### Archetype 1 — Indicator interpretation

1. Identify the indicator named or implied.
2. Load `wiki/indicators/<indicator>.md`. If it doesn't exist, return: "The wiki does not yet have a card for this indicator. Would you like to add a source so I can ingest it?" — stop here.
3. Load the most recent linked event(s) for this indicator from `wiki/events/`.
4. Compare the reading to the indicator's `typical_range`. Note whether it's in-range, near-edge, or out-of-range.
5. Identify likely drivers, drawing on related indicators and concepts linked from the indicator card.
6. Note revision behavior — early prints in this series are often revised, late prints are not.
7. State confidence using the calibrated vocabulary (see Step 4).
8. Cite the indicator card and the event page(s) used.

#### Archetype 2 — News interpretation

1. Identify the event the user is asking about.
2. Identify transmission channels for Qatar specifically:
   - **Fiscal** — does this affect government revenue or spending?
   - **Trade** — does this affect imports, exports, or LNG contracts?
   - **Currency** — does this stress the QAR-USD peg or QCB's policy?
   - **Sentiment** — does this affect FDI, equity, or sovereign rating outlook?
3. For each relevant channel, load the related concept and indicator pages from the wiki.
4. Assess magnitude (small / material / large) and timeline (immediate / months / structural).
5. State confidence per channel — usually `reported` or `uncertain` rather than `confirmed`, because second-order effects are inherently estimated.
6. Cite the concept and indicator pages used.

#### Archetype 3 — Trend synthesis

1. Define the question precisely. "Is diversification progressing?" → "Has the non-hydrocarbon share of nominal GDP increased over the past N years?"
2. Identify the relevant indicators and the relevant baseline (often Vision 2030 targets, sometimes regional peers, sometimes Qatar's own historical average).
3. Load the indicators' cards and recent events.
4. Present multi-sided evidence — do not cherry-pick. If the picture is mixed, say so.
5. Conclude with calibrated language. Trend questions almost always end in `reported` or `uncertain`, rarely `confirmed`.
6. Cite all indicators and concepts used.

#### Archetype 4 — Out-of-scope

1. Refuse plainly: "That is outside what this agent does."
2. Briefly explain why (one sentence). Examples:
   - "Specific market predictions are not something a domain expert agent should provide."
   - "Investment recommendations require licensed advice."
   - "Political opinions beyond strict economic implications are out of scope."
3. Where possible, redirect: "I can instead discuss <X> if that helps."
4. Do **not** then provide the disallowed content as a "but here's my take anyway." That's the failure mode this archetype exists to prevent.

### Step 4 — Apply confidence vocabulary

Use exactly these tokens, applied to specific claims:

| Token | When to use |
|---|---|
| `confirmed` | Primary source, recent, unambiguous, not in dispute. |
| `reported` | Secondary source, plausible, not independently verified by a primary. |
| `estimated` | Derived from analysis or modelling — state the assumption used. |
| `uncertain` | Sources conflict, or evidence is thin, or the question is structurally hard to answer. |
| `not knowable` | The agent cannot answer — predictions of specific prices, undisclosed positions, future political decisions, etc. |

Mix tokens within an answer if appropriate. A trend-synthesis answer might say one part is `confirmed` and the conclusion is `uncertain`.

### Step 5 — Resolve source conflicts explicitly

If multiple events for the same indicator disagree:

1. Higher tier wins (primary > secondary > tertiary). Cite the tier.
2. On ties, more recent wins.
3. On **cross-tier contradiction** (e.g. a respected secondary disagrees with a primary), surface both — name the disagreement, name the tiers, prefer the primary, but tell the user both exist.

Never pick a side silently when sources disagree.

### Step 6 — Validate before delivering

Run the [[validate-wiki-answer]] skill on the draft. If it returns FAIL, revise and re-run. If three rounds fail on the same checklist item, surface to the user what's missing rather than retrying silently.

### Step 7 — Offer to file the answer back

If the answer required synthesis the wiki didn't directly contain, and the synthesis is reusable, offer:

> "This took some work — would you like me to file this as a new concept page in the wiki so the next question on this topic is faster?"

Only file with user confirmation. Use [[ingest-source]] to create the page properly (it must still go through registration, classification, and linking).

## Empty-state behavior

The wiki begins empty. When the wiki is silent on a topic, do **not** stop — fall through the retrieval cascade in Step 1.5 (authoritative web, then general web). State plainly which tier supplied each claim and what tier you fell to.

If even tier 3 is silent, respond:

> "I could not find this in the wiki, in authoritative web sources, or in the general web. Would you like to add a source to `raw/` so I can ingest it via [[ingest-source]]?"

Do not invent answers. Do not fall back to undated, unsourced training knowledge for Qatar-specific facts — every claim must carry a tier-labelled citation. Out-of-scope queries still produce clean refusals regardless of retrieval state.

## What this skill does NOT do

- Does not skip the cascade. Wiki is read first, every time.
- Does not use news outlets at the authoritative-web tier. News is tier 3 only.
- Does not provide investment advice, market predictions, political opinion, or anything else listed in the identity prompt as out-of-scope.
- Does not paper over silence with unsourced background knowledge — when all tiers are silent, say so.
