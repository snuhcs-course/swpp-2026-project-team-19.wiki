> Newest first. Keep each log short: time, decisions, action items.

## 2026-10-18 — Midterm Preparation & AI Progress Review

**Attendees:** Jinwoo, Hojin, Haeul

**Updates:**
- AI menu extraction achieved **94.5% item accuracy** on 14 photos from two previously unseen bars; price accuracy was **100% among correctly identified items**. Average processing time was about 30 seconds per photo.
- Product matching automatically resolved 173 of 308 lines, with one incorrect match. Korean whisky aliases remain an important improvement area.
- Reviewed remaining Android implementation, backend testing, and midterm demo preparation.

**Decisions:**
- Hojin will coordinate the English midterm slides for submission by **10/19 23:59**. Implementation and demo verification may continue on 10/20.
- Prioritize a stable customer search and bar-detail demo. Distinguish verified features from planned improvements in presentation materials.
- Plan to complete AI CI on 10/20. Backend work will focus on testing and search filtering; Android work will focus on remaining features, device testing, and developer/user build variants.
- For Iteration 3, investigate similarity-based search and embeddings, and improve the owner review flow for products missing from the catalog.

**Action items:**
- **Hojin:** Finalize slides; complete and test the Android demo; prepare distribution builds.
- **Haeul:** Finish backend tests and improve search filtering.
- **Jinwoo:** Prepare AI evaluation evidence and complete AI CI.
- **All:** Verify actual implementation status and rehearse the midterm demo.

## 2026-10-14 — Iteration 2 Progress Check

**Attendees:** Jinwoo, Hojin, Haeul

**Decisions:**
- Use CLOVA OCR together with Google's LLM to improve menu extraction accuracy. Consider using a local GPU server for embeddings.
- Explore Naver Search API for identifying official product information and Korean aliases.
- Implement Google login using Supabase Auth.
- Display bar locations as markers in an embedded Kakao Map, using coordinates provided by the backend.
- Add a nearby-bars feature: a swipeable carousel of bars within 500 m and a map view showing nearby bars.
- Include the owner menu-registration flow (photo upload → extraction → menu publication) in the Android app for the 10/21 presentation.
- Each member will complete the testing documentation for their own area.

**Action items:**
- **Hojin:** Implement the Kakao Map, nearby-bar carousel, and owner menu-registration UI for the midterm demo.
- **Haeul:** Provide bar coordinates through the backend and support Supabase Google login integration.
- **Jinwoo:** Integrate the OCR/LLM approach and investigate Naver-based Korean aliases and embeddings.
- **All:** Complete area-specific testing documentation and prepare for the 10/17 feature freeze.

## 2026-10-11 — Iteration 2 Kick-off

**Attendees:** Hojin, Haeul, Jinwoo

**Decisions:**
- Finalized the Iteration 2 task plan, focusing on a usable Android beta and whisky-search experience for the 10/21 midterm presentation.
- Prioritize Google login and allow guest search. Defer Kakao login and owner registration/authentication UI to later iterations. Iteration 2 user testing will focus on customer search; owner features and testing move to Iteration 3.
- Confirmed the API contracts. Use a UX flow diagram to define navigation, then refine individual screens in Figma. Implement Bar Detail after integrating the map API.
- Experiment with Naver Search API for registering new products in the database. Determine confidence thresholds only after evaluating accuracy.
- Compare Google Vision AI and CLOVA OCR with the current extraction approach in terms of accuracy and cost. Set further AI accuracy targets after beta testing.

**Action items:**
- **Hojin:** Refine customer UX flows and Figma screens; implement Google login, search UI, and map-connected Bar Detail.
- **Haeul:** Support Google authentication, search/detail APIs, map integration, and testing.
- **Jinwoo:** Evaluate OCR alternatives, experiment with Naver-assisted product registration, and measure matching accuracy.
- **All:** Follow the agreed Iteration 2 schedule and prepare for customer-focused testing and the 10/21 presentation.

## 2026-10-07 — TA check-in

**TA feedback:**
- Because the problem is hard, the AI accuracy needs to be correspondingly high.
- Q: If we do a live demo at the midterm presentation like today, how complete should it be? A: The late-October midterm will be graded with a much higher completeness bar than last year's course. Treat it as an almost finished app, and put care into the UI as well.

## 2026-10-06 19:00 — Final sync before TA check-in (online)

**Decisions:**
- Ran a final sync together to prepare the demo and slides for the 10/07 TA check-in.

## 2026-10-04 14:00 — Weekly meeting
**Attendees:** Jinwoo, Hojin, Haeul

**Updates:**
- Backend skeleton is in `backend/`: local DB, migrations, and a temporary login for testing APIs as an operator. Real login will use Supabase Auth (the app gets a token and the backend verifies it).
- Haeul uploaded draft docs to the Drive Iteration1/backend folder: DBML v2 (includes glass and bottle prices), schema guide, API spec (app ↔ backend only), and AI matching flow.
- Menu extraction test is done: 9 menu images, whisky items only, Gemini Flash-Lite with no tuning. Accuracy was 0.996 when spelling variants count as correct. Two runs used about 130 calls, within the free daily limit.
- Hojin's notes from the bar visits: glare makes photos harder, and some event bottles are not on the printed menu.

**Decisions:**
- Detailed md files are the working reference for now. Verified content moves to the wiki, and later the wiki becomes the single source.
- Use squash merge for all PRs.
- Stay on the free Gemini API tier and turn off training on inputs. Revisit a paid tier if usage grows.
- Matching accuracy target: 0.95.
- Demo scope: photograph a menu, extract it, and save it to the DB, then search as a user. Show LLM matching, and fall back to exact search if it fails.
- Run the demo on the assigned phone, not the emulator, because it needs the camera.
- Extra online meeting on 10/06 (Tue) 19:00 to check the working demo before the TA check-in.

**Action items:**
- Jinwoo: send the matching input/output format and catalog data for DB loading (by 10/05); implement matching; test extraction on Hojin's phone photos.
- Haeul: load the catalog data into the DB; answer questions on the API spec; write TA slides (Req & Spec / Design, Discussions).
- Hojin: finish the UI on the P19 branch; move the Android code into an `android/` folder at the repo root; share phone photos of the menus; connect the app to the backend (10/06); install the APK on the assigned phone.
- All: push work in progress often (TAs check commit history); prepare the TA meeting slides; quiz on 10/07.

**Open issues:**
- How to match menu lines that mix whisky with other drinks
- Performance on harder photos (shadows, handwriting) is not tested yet
- How owners can add event bottles that are not on the menu

---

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
