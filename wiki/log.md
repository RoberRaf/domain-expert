# Wiki Log

Append-only operations log. Every ingestion, lint pass, or significant edit is logged here. Maintained by the [[ingest-source]] skill.

Format: `YYYY-MM-DD | <action> | <pages touched> | <source or note>`

Actions:
- `register-source` — added a new entry to `wiki/sources/`
- `add-concept` — created a new concept page
- `add-indicator` — created a new indicator card
- `add-event` — captured a dated atomic fact
- `update` — modified an existing page
- `lint` — ran an audit pass
- `note` — manual annotation

---

2026-04-28 | register-source | imf-qatar-article-iv-2022 | IMF Country Report 22/175 (Qatar 2022 Article IV)
2026-04-28 | register-source | imf-qatar-article-iv-2023-pr | IMF PR 24/39 (Qatar 2023 Article IV press release)
2026-04-28 | register-source | eia-qatar-gas-2023 | U.S. EIA Today-in-Energy on Qatar gas
2026-04-28 | add-concept | qatar-lng-sector | eia-qatar-gas-2023 + imf-qatar-article-iv-2022
2026-04-28 | add-concept | qatar-inflation-buffers | imf-qatar-article-iv-2023-pr + imf-qatar-article-iv-2022
2026-04-28 | add-indicator | qatar-cpi-inflation | imf-qatar-article-iv-2023-pr (interim publisher)
2026-04-28 | add-indicator | qatar-fiscal-balance | imf-qatar-article-iv-2023-pr (interim publisher)
2026-04-28 | add-indicator | qatar-current-account-balance | imf-qatar-article-iv-2023-pr (interim publisher)
2026-04-28 | add-indicator | qatar-lng-export-volume | eia-qatar-gas-2023 (interim publisher)
2026-04-28 | add-event | event-2022-12-31-qatar-cpi-2022 | imf-qatar-article-iv-2023-pr
2026-04-28 | add-event | event-2021-12-31-qatar-cpi-2021 | imf-qatar-article-iv-2023-pr
2026-04-28 | add-event | event-2022-12-31-qatar-fiscal-surplus-2022 | imf-qatar-article-iv-2023-pr
2026-04-28 | add-event | event-2022-12-31-qatar-current-account-2022 | imf-qatar-article-iv-2023-pr
2026-04-28 | add-event | event-2022-12-31-qatar-lng-export-mix-2022 | eia-qatar-gas-2023
2026-04-28 | add-event | event-2020-12-31-qatar-grain-imports-russia-ukraine | imf-qatar-article-iv-2022
