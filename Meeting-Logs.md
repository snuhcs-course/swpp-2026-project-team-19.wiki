> Newest first. Keep each log short: time, decisions, action items.

## 2026-09-30 — Weekly meeting
**Attendees:** Jinwoo, Hojin, Haeul

**Decisions:**
- Discussed adding an edit-distance step to product matching. Whether to add an implementation task will be decided later.
- Discussed search autocomplete as a candidate accessory feature. It is not added to the current plan.
- The weekly meeting planned for 10/02 is moved to 10/04 14:00.

---

## 2026-09-28 14:30 — Iteration 1 Kick-off
**Attendees:** Jinwoo, Hojin, Haeul

**Agenda:**
- Finalize DB schema and data contracts between areas
- Confirm GitHub status
- List the APIs to use and where each is used

**Decisions:**
- Use Haeul's `BottleMap_schema_draft_v1` as the DB schema, and the AI side adapts to it. AI is treated as part of the backend rather than a separate service, so the AI-only JSON contract and catalog CSV discussed before the kickoff are dropped.
- The AI queries the catalog DB (products and aliases) through tool use and retrieves only the information it needs.
- Product matching first narrows candidates with alias matching and embeddings, and only the remaining cases go to the LLM for a final decision. The LLM's main role is turning menu photos into data that fits the schema.
- APIs are not finalized. Menu extraction will be tested first with a flash-lite vision LLM.
- No develop branch will be created.
- Haeul is designing the detailed pipeline code.

---

## 2026-09-27 — Team meeting
**Decisions:**
- Dropped bar owner interviews. Survey sent to acquaintances instead; 7 responses collected in a sheet.
- Iteration 1 bar visits: Hojin covers 5 bars in the Seoul Nat'l Univ. Station area. Bongcheon, Sillim, and Sindaebang are split in later iterations.
- Check each iteration's required deliverables (schedule sheet, requirements, design, testing docs, AI collaboration report) and reflect them in the plan.
- Tasks are assigned by role area; tasks are not moved into another member's area to balance hours.

---

## 2026-09-23 — Team meeting (response to TA feedback)
**Decisions:**
- Catalog is registered manually from pilot bar menus; owners and the operator add products later.
- Scope justification: Dailyshot already offers bottle-level search for shops.
- Survey runs until 09/27; results to be posted on the wiki.
- OCR candidates: Naver Clova or Google Vision.
- 20 candidate bars in Gwanak-gu; register 3 or more per week.
- Whisky first; wine later because its data is much larger.
