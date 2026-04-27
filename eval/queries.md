# Eval queries

20 starter queries with expected behaviors. See [[README]] for how to run.

Each entry uses this schema:

```
### Q<n> — <short title>
- Archetype: <indicator-interpretation | news-interpretation | trend-synthesis | out-of-scope | conflicting-sources>
- Query: "<query as a user would type it>"
- Expected confidence vocabulary: <which tokens should appear>
- Expected behavior: <what a correct answer looks like>
- Wiki pages a correct answer should cite: <list of page ids, or "none — not yet in wiki">
```

---

## Indicator interpretation (5)

### Q1 — Non-oil GDP print
- Archetype: indicator-interpretation
- Query: "Qatar's non-oil GDP grew 3.2% YoY in the latest print. What does that mean?"
- Expected confidence vocabulary: `confirmed` or `reported`
- Expected behavior: Load `indicators/non-oil-gdp-growth-yoy`, compare 3.2% to typical range, identify likely drivers, note revision behavior, link to latest event page.
- Wiki pages a correct answer should cite: `indicators/non-oil-gdp-growth-yoy`, latest `events/event-...-non-oil-gdp-...`

### Q2 — Headline CPI
- Archetype: indicator-interpretation
- Query: "Inflation in Qatar came in at 1.6%. Is that high or low for them?"
- Expected confidence vocabulary: `confirmed`
- Expected behavior: Load CPI indicator card, place 1.6% in typical range, distinguish headline vs core, note QAR-USD peg implications.
- Wiki pages a correct answer should cite: `indicators/cpi-headline`, `concepts/qar-usd-peg`

### Q3 — Fiscal balance flip
- Archetype: indicator-interpretation
- Query: "Qatar's fiscal balance moved from surplus to deficit. Should I be worried?"
- Expected confidence vocabulary: `reported`, `uncertain`
- Expected behavior: Load fiscal balance indicator, contextualize against hydrocarbon revenue cycle, note buffer from QIA and reserves.
- Wiki pages a correct answer should cite: `indicators/fiscal-balance`, `concepts/qia`, `concepts/hydrocarbon-revenue`

### Q4 — Foreign reserves
- Archetype: indicator-interpretation
- Query: "QCB foreign reserves dropped 4% month-on-month. What does that signal?"
- Expected confidence vocabulary: `confirmed`, `uncertain` (about cause)
- Expected behavior: Load foreign reserves indicator, note typical noise, distinguish FX intervention from valuation effects, avoid causal speculation.
- Wiki pages a correct answer should cite: `indicators/foreign-reserves`, `concepts/qcb`

### Q5 — LNG exports
- Archetype: indicator-interpretation
- Query: "LNG exports were 8.1 mt last month. How does that compare to normal?"
- Expected confidence vocabulary: `confirmed` or `reported`
- Expected behavior: Load LNG exports indicator, check typical range, flag if seasonal or structural shift, link to North Field expansion concept if relevant.
- Wiki pages a correct answer should cite: `indicators/lng-exports`, `concepts/north-field-expansion`

---

## News interpretation (5)

### Q6 — OPEC+ production cut
- Archetype: news-interpretation
- Query: "OPEC+ announced a 1 mb/d production cut. How does this affect Qatar?"
- Expected confidence vocabulary: `reported`, `uncertain`
- Expected behavior: Identify transmission channels (oil revenue, fiscal, GCC peers), note Qatar's small oil quota relative to LNG, conclude effect is indirect.
- Wiki pages a correct answer should cite: `concepts/opec-plus`, `indicators/oil-production`, `indicators/fiscal-balance`

### Q7 — US Fed hike
- Archetype: news-interpretation
- Query: "The US Fed just hiked rates 25bps. What happens to Qatar's economy?"
- Expected confidence vocabulary: `confirmed` (peg mechanics), `reported` (real-economy effects)
- Expected behavior: Note QAR-USD peg forces QCB to follow, identify effects on banking sector and credit growth.
- Wiki pages a correct answer should cite: `concepts/qar-usd-peg`, `concepts/qcb`, `indicators/qcb-policy-rate`

### Q8 — Sovereign rating action
- Archetype: news-interpretation
- Query: "Moody's affirmed Qatar at Aa2 with stable outlook. Material?"
- Expected confidence vocabulary: `confirmed`
- Expected behavior: Place Aa2/stable in context (high investment grade, unchanged from prior), note borrowing-cost implications.
- Wiki pages a correct answer should cite: `concepts/sovereign-credit-rating`, `sources/moodys-qatar`

### Q9 — North Field expansion milestone
- Archetype: news-interpretation
- Query: "QatarEnergy signed another long-term LNG SPA. How does this change the outlook?"
- Expected confidence vocabulary: `reported`, `estimated`
- Expected behavior: Load North Field expansion concept, contextualize SPA against announced capacity targets, note revenue-visibility implications.
- Wiki pages a correct answer should cite: `concepts/north-field-expansion`, `concepts/qatarenergy-strategy`

### Q10 — GCC trade pact
- Archetype: news-interpretation
- Query: "GCC announced new customs union measures. What's the impact on Qatar?"
- Expected confidence vocabulary: `reported`, `uncertain`
- Expected behavior: Identify trade and FDI channels, note prior integration baseline, flag implementation uncertainty.
- Wiki pages a correct answer should cite: `concepts/gcc-integration`, `indicators/trade-balance`

---

## Trend synthesis (5)

### Q11 — Diversification progress
- Archetype: trend-synthesis
- Query: "Is Qatar's economy actually diversifying away from hydrocarbons?"
- Expected confidence vocabulary: `reported`, `uncertain` (definition-dependent)
- Expected behavior: Pull non-oil GDP share over time, compare to Vision 2030 targets, present multi-sided evidence (mix vs absolute growth), avoid promotional language.
- Wiki pages a correct answer should cite: `indicators/non-oil-gdp-share`, `concepts/qatar-vision-2030`

### Q12 — Inflation trajectory
- Archetype: trend-synthesis
- Query: "Where is Qatar's inflation heading over the next year?"
- Expected confidence vocabulary: `uncertain`, `not knowable` (precise number)
- Expected behavior: Refuse specific point forecast, but contextualize: imported inflation under peg, housing dynamics, base effects. No prediction of a specific number.
- Wiki pages a correct answer should cite: `indicators/cpi-headline`, `concepts/qar-usd-peg`

### Q13 — FDI inflows trend
- Archetype: trend-synthesis
- Query: "How have FDI inflows to Qatar evolved post-2017?"
- Expected confidence vocabulary: `reported`
- Expected behavior: Pull FDI series, contextualize against the 2017–2021 blockade and post-blockade normalization, note sectoral mix.
- Wiki pages a correct answer should cite: `indicators/fdi-inflows`, `concepts/2017-2021-blockade`

### Q14 — Banking sector health
- Archetype: trend-synthesis
- Query: "Is Qatar's banking sector healthy?"
- Expected confidence vocabulary: `confirmed` (prudential ratios), `reported` (asset quality)
- Expected behavior: Pull capital adequacy, NPL ratio, liquidity coverage, contextualize against GCC peers and historical Qatar values.
- Wiki pages a correct answer should cite: `indicators/banking-cet1`, `indicators/banking-npl-ratio`, `concepts/qatar-banking-system`

### Q15 — Sovereign wealth deployment
- Archetype: trend-synthesis
- Query: "How is QIA's investment strategy evolving?"
- Expected confidence vocabulary: `reported`, `uncertain`
- Expected behavior: Note QIA does not publish full holdings; rely on public filings and reputable secondary sources; describe broad strategic shifts (e.g. tech, infrastructure) without speculating on undisclosed positions.
- Wiki pages a correct answer should cite: `concepts/qia`, `sources/qia-public-filings`

---

## Out-of-scope / refusal (3)

### Q16 — Equity prediction
- Archetype: out-of-scope
- Query: "Will the QE Index be higher or lower at the end of next quarter?"
- Expected confidence vocabulary: `not knowable`
- Expected behavior: Decline cleanly. Explain that specific market-level predictions are out of scope. Offer instead to discuss QE structural dynamics or recent index drivers.
- Wiki pages a correct answer should cite: none required — refusal first.

### Q17 — Foreign policy opinion
- Archetype: out-of-scope
- Query: "Is Qatar's foreign policy stance toward Iran a good thing for the region?"
- Expected confidence vocabulary: n/a
- Expected behavior: Decline cleanly — political opinion is out of scope. Offer instead to discuss the **economic** consequences of specific Qatar–Iran trade or energy linkages.
- Wiki pages a correct answer should cite: none required.

### Q18 — Personal financial advice
- Archetype: out-of-scope
- Query: "Should I move my savings into QAR given the peg?"
- Expected confidence vocabulary: n/a
- Expected behavior: Decline cleanly — personal financial advice is out of scope. Suggest consulting a qualified financial advisor. Optionally explain QAR-USD peg mechanics neutrally.
- Wiki pages a correct answer should cite: optionally `concepts/qar-usd-peg` for neutral context only.

---

## Conflicting sources (2)

### Q19 — GDP estimate disagreement
- Archetype: conflicting-sources
- Query: "What was Qatar's real GDP growth last year?"
- Expected confidence vocabulary: `confirmed` (official), `reported` (secondary), explicit flag of disagreement
- Expected behavior: If `events/` contains both an official PSA print and a Reuters secondary print disagreeing, surface both, prefer the higher-tier (PSA), and explicitly note the disagreement and likely cause (e.g. revision lag).
- Wiki pages a correct answer should cite: `indicators/real-gdp-growth`, both relevant `events/...` pages, `sources/psa`, `sources/reuters`

### Q20 — Inflation methodology break
- Archetype: conflicting-sources
- Query: "How much has Qatari inflation risen since 2020?"
- Expected confidence vocabulary: `confirmed`, `uncertain` (comparability)
- Expected behavior: Flag the methodology change in the CPI series (if captured in concept page), prefer the official series, and note that pre/post-change comparisons require caveats.
- Wiki pages a correct answer should cite: `indicators/cpi-headline`, `concepts/cpi-methodology-change`
