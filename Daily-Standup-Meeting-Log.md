> Newest first. Keep each log short: time, decisions, action items.

## 2026-12-13 17:00 — Final Submission Check

**Attendees:** Hojin, Haeul, Jinwoo

**Decisions:**
- The APK in the final submission is a new build that includes the fixes from the beta feedback, such as the map pins.
- Team feedback on the Release Readiness Report and the Overview sections is collected by 22:00, and both are revised before the submission.

## 2026-12-02 — Alpha Feedback Review

**Attendees:** Hojin, Haeul, Jinwoo

**Updates:**
- **Haeul:** Filed the Alpha feedback as GitHub issues with the `alpha` label and severity. Added Discord alerts for new owner applications and new menu items to review, and operator approval for an owner's change to the bar name, address, or location (server, `/admin`, owner web). Working on approval for phone changes and closing and reopening a bar.
- **Hojin:** Merged the owner contact phone consent, the clearer publish notice, sold-out items in search and on the bar menu, and bar and whisky results in one search. Added HTTP tests for the owner repositories. Working on bar change requests in the app.
- **Jinwoo:** Running experiments on menu types for non-whisky items and on reading table-format menus.

**Alpha feedback:**
- Most feedback was about the UI: the adults-only notice is easy to miss, closed bars show only "영업 종료", too much scrolling to reach the bar info, the hours box and the scroll-to-top button are hard to see, and long whisky names wrap.
- Owner side: no way to add a line the AI missed during review, confirming a whisky replaces the typed name with the English catalog name, and the owner menu shows "21" instead of "스카치블루 21".

**Decisions:**
- Add a light mode.
- Change how the menu is shown: keep the list view and add a back bar view.
- Owner menu review shows only the lines that need a check first, then a final check of the whole menu shaped like the menu board before publishing.

**Action items:**
- **Haeul:** Finish phone change approval and bar closing and reopening.
- **Hojin:** Fix the Android Alpha issues (registration, original menu names).
- **Jinwoo:** Menu types for non-whisky items, the back bar menu view, the owner final check, and the light mode.

## 2026-11-29 — Alpha Preparation Review

**Attendees:** Hojin, Haeul, Jinwoo

**Updates:**
- **Haeul:** Finished the owner web. On the server: the all-bars API for on-device location, the privacy policy at `/privacy`, the owner's contact phone shown with consent, owners ending their own management of a bar, sold-out bars in customer search, server auto-recovery, kill switches with a rollback plan, and request timing logs.
- **Hojin:** Finished on-device distances and map, Firebase Crashlytics and Analytics events, the "문제 신고하기" form link, the first-launch age check, increasing build versions, and the Android coverage criteria. The ONE store release is approved and goes live on the store as soon as we press the release button.
- **Jinwoo:** Moved menu extraction to Gemini 3.8 Flash through OpenRouter, with a daily photo limit per owner and a fallback route. Fixed matching for old and new Glenmorangie bottles and edition names, and re-ran the matching evaluation.

**Reviewed together:**
- The copyright and license document for ONE store.
- The Alpha notice for Slack and the materials testers need (sample business certificate, menu photos).
- The Alpha scenarios S1 to S5 and their notes.

**Decisions:**
- S5 searches a whisky the tester just published. A line published without a catalog whisky shows on the bar's menu right away but appears in search only after an operator links it, so the S5 note says so.
- We made our own menu boards for the Alpha so that S4 has no line left without a catalog whisky.

**Action items:**
- **Haeul:** Post the Alpha notice and materials on Slack.
- **All:** In-class Alpha testing on November 30.

## 2026-11-22 — Iteration 5 Kick-off

**Attendees:** Hojin, Haeul, Jinwoo

**Updates:**
- **Haeul:** Shared the Iteration 5 plan and schedule (November 21 to December 4). Before release, we need five things in place: critical paths (UAT and Alpha), observability (telemetry), in-app feedback, recovery, and a Go/No-Go decision. The app has no telemetry, feedback, or recovery yet. A privacy policy draft is mostly written.
- **Jinwoo:** Ran the OpenRouter model comparison. The handwritten-menu failures were not a handwriting problem: when a menu has many categories, Gemini Flash-Lite cannot match prices to items from OCR alone, so extraction fails. Gemini 3.8 Flash fixes this at about $0.06 per page, so the remaining credit (about $99) covers the two weeks. Non-whisky items in mixed menus still get no category. The direct Gemini API allows 500 requests a day but rejects requests with more than about 10 photos, so a 15-photo import kept failing.
- **Hojin:** Started the ONE store registration. Declaring that collected location is sent to the server requires a location-based service business report certificate, which needs a business registration and is hard to get.

**Decisions:**
- Finalize the app early: every app update needs another ONE store review, while the server and owner web can be redeployed anytime.
- Telemetry: Firebase Crashlytics and Analytics. Feedback: a Google Form that replaces "Contact us". Recovery: bump `versionCode` per build, server kill switches, server auto-recovery.
- Privacy policy at `/privacy`, linked from ONE store, the app, and the owner web.
- Location stays on the device: the server sends bar coordinates and Android computes distances.
- Menu extraction moves to Gemini 3.8 Flash through OpenRouter.
- Alpha Scenario 5 searches only menu items the AI matched automatically.
- HE follow-ups: problem report, fallback phone number, editable result search bar, drink-type icons. Later: "stop managing" request, pre-approval of key bar-info changes. Favorites likely dropped; no first-time guide.
- Android coverage target: about 70% excluding Compose UI.

**Action items:**
- **Hojin:** Fix Android bugs, create the upload key and release signing, and upload the release AAB and screenshots to ONE store today. Then Firebase, the report button, and on-device location.
- **Haeul:** Submit the Alpha pre-survey today, share the privacy policy draft for review, add the bar-list API without coordinates to the spec and server, finish the owner web, and add server auto-recovery.
- **Jinwoo:** Check the UAT fixes on two phones today with the revised build, then switch server extraction to OpenRouter and re-evaluate.
- **All:** UAT Cycle 2 on November 23; review the privacy policy.

## 2026-11-09 — Iteration 4 Kick-off

**Attendees:** Hojin, Haeul, Jinwoo

**Updates:**
- **Hojin:** The existing Android owner flow and HE findings need fixes to menu review, save/error feedback, and day-to-day bar operations.
- **Haeul:** The current backend/operator features are the starting point for an owner web app that works through a link on iOS, Android, and desktop.
- **Jinwoo:** The existing photo extraction and catalog-matching pipeline needs support for mixed menus, PDF input, uncertain matches, and regression testing.

**Decisions:**
- Iteration 4 runs November 9–20. Prioritize a working UAT APK and five user stories by November 13; in-class UAT is on November 16 and 18.
- Add cocktail and food items from menu photos as raw-name entries without forcing canonical whisky matching. Support PDF menus; defer QR and webpage imports pending real-world investigation.
- Improve the end-to-end photo import and review flow, preserving existing menu data and requiring explicit review of uncertain or new catalog items.
- Build an owner web app covering the entire owner journey so iPhone and desktop users can participate without installing Android. Keep real-time actions (temporary closures, sold-out status, single-item edits) on Android; use the web primarily for applications, initial setup, and batch editing. No web-redirect prompts in Android.
- Prevent duplicate business applications using protected registration-number hashes; compare the certificate business name with the claimed bar during operator approval.
- Fix high-priority HE/UI issues and update the frontend–backend API contract. Defer category redesign, overseas catalog expansion, bar announcements, and Bar-first discovery.

**Action items:**
- **Hojin:** Implement Android Owner Operations, quick temporary-closure/sold-out/single-item editing, and photo-review UI fixes; build and verify the November 13 UAT APK.
- **Haeul:** Implement the complete owner web flow and shared APIs, including applications, authorization, bar details, menu management, PDF upload, review, and publication; add ownership/duplicate safeguards.
- **Jinwoo:** Implement mixed-menu and PDF extraction, safe canonical/alias matching, uncertain-result handling, and automated accuracy, latency, and failure-regression tests.
- **All:** Integrate and test the photo-to-publish journey, prepare the five UAT stories and test data, and record defects and follow-up fixes after the November 16/18 sessions.

## 2026-11-03 — Iteration 3 Progress Check & HE Preparation

**Attendees:** Hojin, Haeul, Jinwoo

**Updates:**
- **Haeul:** Implemented the backend owner-management APIs: the operator web dashboard, manual menu edits, sold-out marking and sales info confirmation, the popular-whisky API with daily search counts, bar description, tags and weekly hours with temporary closures, and bar photos. Next are `PATCH /api/me` and owner removal, the cover photo and business pre-check for new bar applications, and a CI build of the APK against the deployed server for HE.
- **Jinwoo:** Checked the embedding evaluation and proposed using embeddings in both LLM matching and search. Menu extraction gives good results on ordinary menu boards picked at random, but heavily distorted boards remain uncertain. The API key allows only 4 to 5 extraction tests a day, since one extraction uses about 90 requests.
- **Hojin:** The owner flow UI needs one more round on its direction before it is finished. Next is fixing the key issues from the Codex review, then connecting the APIs, which should take about an hour once the customer UI work is done.
- **Hojin:** Registering a menu from photos has many edge cases: how to show an existing menu item whose value changed on the board, how to show one item with two volumes, and fixing one item keeps surfacing other errors. Extraction returns the volume (ml) when the board has one and an empty value otherwise. The customer screen shows volumes only as "잔" (glass); the cause, missing volumes in the API response or in the database, is not yet confirmed.

**Decisions:**
- Apply embeddings to matching and search.
- Build and upload the APK as soon as the APIs are connected, with 19:00 as the target.

**Action items:**
- **Hojin:** Settle the owner flow UI direction, fix the key Codex review issues, connect the owner APIs, and upload the APK.
- **Haeul:** Add `PATCH /api/me` and owner removal, the new bar cover photo and business pre-check, and the CI build of the HE APK against the deployed server.
- **Jinwoo:** Test menu extraction on the live server on 11/4.
- **All:** Decide how to show one menu item with several volumes, how a bar's default volume fills an empty value, and why the customer screen shows only "잔"; fix the errors that reappear after an edit during menu review; confirm the HE session plan.

## 2026-11-01 — Daily Standup

**Attendees:** Hojin, Haeul, Jinwoo

**Updates:**
- **Haeul, Hojin:** Implementing the owner flow on the backend and in Android, respectively.
- **Jinwoo:** Running embedding experiments.

**Decisions:**
- Remove the carousel of bars within 1 km, since it adds little value. Its area will be filled by the map view.
- Once the database is stable, adding a "drink discovery" feature was proposed as a better use of that place.

## 2026-10-26 — Design Process Discussion (online)

**Attendees:** Hojin, Haeul, Jinwoo

**Updates:**
- Early in the kick-off we generated UI drafts with several DESIGN.md files as references and compared them. A DESIGN.md worked well for basic elements (colors, fonts, button shapes) and forbidden patterns, but not for layout: layouts needed screen-level reference screenshots, or several AI options to choose from and refine.
- Jinwoo shared a dark draft in the style of Toss and Spotify with a light map. The team liked keeping the map area light and the search bar and bottom modules dark.

**Decisions:**
- DESIGN.md starts from a plain, widely used base (e.g. Toss or Daangn) and is customized. Hojin applies DESIGN.md and Tokens.kt to the current app first, and the team reviews fonts, colors, and button sizes on it, not screen layout.
- Each member then designs the screens of their area with AI, using DESIGN.md, Tokens.kt, reference screenshots, and the intended behavior. Design areas are split by flow, not by role, so related screens stay with one person.
- Reviews are asynchronous: when a feature's design is ready, its owner opens a thread with the Figma link, and everyone comments within a set period until it is settled. Designs go into a new Figma file, since we no longer follow the old wireframe.
- The app no longer asks users to pick customer or owner at launch. It opens as a customer with the search bar. Owners start from a small "Are you a bar owner?" button on My Page, and after registration My Page shows a "Manage my bar" button, where more bars can be added.
- Design areas:
  - **Jinwoo:** the customer flow (home, search results, finding bars on the map) except the customer bar detail page, owner menu registration from photos, and icons (they depend on the catalog ground truth).
  - **Hojin:** bar detail pages, starting from My Page and bar management for owners; the customer bar detail page is derived from the owner version.
  - **Haeul:** My Page and the owner registration entry, and the web dashboard where operators approve or reject applications (no Android dependency).
- Proposals not yet decided: restructuring search results into a list of bottles that opens a map with a bar list at the bottom (straight to the map for a single bottle), and an owner feed for events and notices on the bar detail page.

**Action items:**
- **Hojin:** Create DESIGN.md and Tokens.kt by 10/27 and apply them to the app; create a new Figma file; design bar management and bar detail pages.
- **Haeul:** Design My Page, the owner registration entry, and the operator dashboard.
- **Jinwoo:** Design the customer flow, owner menu registration, and icons.
- **All:** Post each finished feature design in a thread with its Figma link and review the others' designs.

## 2026-10-26 — Iteration 3 Kick-off

**Attendees:** Hojin, Haeul, Jinwoo

**Updates:**
- Presented the Iteration 3 plan.
- Shared our experience with Naver Map CLOVA AI: searches for bottles we had recently drunk at real bars often returned no result or an inaccurate location, because it draws on blog posts that can differ from a bar's actual address and business details.

**Decisions:**
- Owner registration: the applicant enters the business registration number, representative name, and opening date, which are first checked through a public data API. An operator reviews every application on a web dashboard and approves it after confirming that the bar actually exists. Identity verification (PASS) to confirm the account holder is the business owner is not used because of its cost.
- Our differentiator against Naver Map CLOVA AI is telling users **accurately** which nearby bars serve a specific bottle. Rare-bottle searches will be written as a UAT scenario and used in the comparison with other services.
- Users with little interest in alcohol find it hard to think of a search term, so we will build recommended and popular search term UI.
- Besides registering a menu from a photo, owners need to add items such as food or other menu items by hand. Automatic registration stays as a convenience, and manual entry must also be easy to use; a tag feature was suggested.

**Action items:**
- **All:** Look for design references (apps and screens to learn from) for the redesign.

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
