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
