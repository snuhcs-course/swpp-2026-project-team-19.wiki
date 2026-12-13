**In short**
- Six risks were set at the start. The two biggest were about the AI: reading menus, and matching the many spellings of one whisky.
- At the end of the course, reading met its targets in earlier evaluations and matching has no wrong confirmation on our labeled set, but it still leaves about a fifth of the lines for the owner.
- One risk we did not list at first turned out to matter most: owners may not upload menus. Final status is at the bottom.

Likelihood and Impact are rated High / Medium / Low. Level is derived from both: A = act quickly, B = monitor and mitigate, C = accept and watch.

| | Impact: Low | Impact: Medium | Impact: High |
|---|---|---|---|
| **Likelihood: High** | B | A | A |
| **Likelihood: Medium** | C | B | A |
| **Likelihood: Low** | C | C | B |

This table is reviewed at every iteration review.

| S/N | Risk Statement | Consequence | Likelihood (H/M/L) | Impact (H/M/L) | Level (Derived) | Mitigation Strategy &/or Contingency Plan |
|---|---|---|---|---|---|---|
| 1 | Menu extraction stays below the 95% accuracy target on real menus (handwriting, chalkboards, decorative layouts) | Owners and users stop trusting the core feature | High | High | A | **Mitigation:** Measure early on a blind evaluation set in Iteration 1. Keep the model behind one interface so it can be swapped.<br>**Contingency:** If the baseline is below 80%, add an owner review step before saving and try OCR + LLM parsing. |
| 2 | The same whisky is written differently across menus and matching fails ("Glenfiddich 12yo" vs "글렌피딕 12") | Bars that serve the drink don't show up in search | Medium | High | A | **Mitigation:** Normalization and an alias table in the catalog. Add an edit-distance step if time allows.<br>**Contingency:** Expose unmatched items through raw-text search and add them to the catalog by hand. |
| 3 | The DB schema or API changes after the frontend and AI start building on it | Rework during integration | Medium | High | A | **Mitigation:** AI and frontend build on schema v1, using mock data until real endpoints exist. Schema changes go through a PR.<br>**Contingency:** Freeze the schema for the rest of the iteration and move changes to the next one. |
| 4 | Menu prices go out of date | Users lose trust in results | Medium | Medium | B | **Mitigation:** Show the last-updated date and provide an owner edit flow.<br>**Contingency:** Accept for MVP. |
| 5 | The pilot survey is small (n=7) and real demand may be weaker | Direction needs to change | Medium | Medium | B | **Mitigation:** Validate in the Iteration 2 user test.<br>**Contingency:** Revisit scope after the test. |
| 6 | LLM API free-tier limits or policies change | Demo or service disruption | Low | Medium | C | **Mitigation:** Cache extraction results.<br>**Contingency:** Accept and monitor. |

## Status at the End of the Course (2026-12-11)

| S/N | Status | What happened |
|---|---|---|
| 1 | Mitigated | We built the contingency: CLOVA OCR plus an LLM (now Gemini 3.8 Flash), and an owner review step before publishing. Names F1 0.931 and prices 0.966 on unseen photos ([[Testing Documentation]] 4.2, 4.5). |
| 2 | Partly open | The rules, an LLM that looks up the catalog, and a similarity step together give the right whisky with at most one tap for 94.9% of lines, and after PR #276 none of the rules' confirmations on the labeled set is wrong. They confirm only 77.7% alone, short of 90% ([[Testing Documentation]] 4.5, 4.7). Missing bottles still have to be added to the catalog. |
| 3 | Closed | Schema and API changes went through PRs with the API spec updated, for example the menu categories of PR #260 with their migration. |
| 4 | Accepted | Owners can edit and republish their menu, and sold-out items are shown as sold out. Prices stay current only if owners keep them current. |
| 5 | Partly open | The acceptance test (42 of 42, satisfaction 4.95), the alpha (SUS 84.4) and the beta gave good feedback, but from few people. |
| 6 | Mitigated | Menu reading runs through OpenRouter with a fallback route, a circuit breaker, daily photo limits and a switch that turns the AI off while manual menu entry keeps working ([[Design Documentation]] 2.6). |
| 7 (added) | Open | Owners may not upload menus while there are few customers, and customers will not come without menus. The team registered the first Gwanak-gu bars itself, and an owner needs only one photo. The one owner tester published a beer menu on 12/6, the day before the beta, and no menu during the beta ([[Release Readiness Report]]). |
