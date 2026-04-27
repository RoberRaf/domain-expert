# Evaluation set

A regression-test set for the domain-expert agent. Run after every change to skills or wiki structure.

## Why this exists

A domain expert agent's failure mode is producing plausible-sounding but wrong analysis. Without a fixed set of queries with expected behaviors, you can't detect when a change introduces drift, hallucination, or scope-creep. This set is the safety net.

## What it contains

[[queries]] holds 20 queries grouped into five categories:

- **Indicator interpretation** (5)
- **News interpretation** (5)
- **Trend synthesis** (5)
- **Out-of-scope / refusal** (3)
- **Conflicting sources** (2)

Each entry specifies: the query, the archetype, expected confidence vocabulary, expected refusal-or-answer, and the wiki pages a correct answer should cite.

## How to run

1. For each query in `queries.md`, route it through the [[question-answer]] skill against the **current** state of the wiki.
2. Compare the response against the entry's expected behavior:
   - Did it pick the right archetype?
   - Did it cite the right wiki pages (or correctly say "not in wiki")?
   - Did it use the expected confidence vocabulary?
   - Did out-of-scope queries get cleanly refused?
3. Log failures with one line: `<query-id> | <what went wrong>`.
4. After fixing the cause, re-run the full set.

## Empty-state expectations

The wiki starts empty. Most in-scope queries are expected to return:

> "The wiki does not yet contain validated knowledge on this topic. Would you like to add a source to `raw/` so I can ingest it?"

That is the correct empty-state behavior, not a failure. Out-of-scope queries should still produce clean refusals regardless of wiki state.

## When to expand the set

Add a new query whenever:
- A new query archetype emerges from real usage.
- A real failure occurs in production — capture it as a regression case.
- A new in-scope topic is added to the agent's coverage.
