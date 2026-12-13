# Release Readiness Report

- **App:** BottleMap, an Android app (ONE store) with an owner web
- **Evaluated build:** the beta APK, versionName `0.1.0`. The server ran `main` with catalog v2.8 (PR #276); its backend code did not change from 2026-12-04 to the end of the beta.
- **Submitted build:** the APK in the final submission is built from `main` [`dc4c138f`](https://github.com/snuhcs-course/swpp-2026-project-team-19/commit/dc4c138f). It adds the fixes made after the beta (PRs [#279](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/279) to [#287](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/287), section 4.1).
- **Beta period:** December 7 to 11, 2026
- **Checked against:** [[Beta Testing Plan]] (written 2026-11-29)
- **Related pages:** [[Testing Documentation]] (chapter 4 for the AI, chapter 7 for the alpha and beta), [[Design Documentation]]

## Table of Contents

1. [Executive Summary and Release Decision](#1-executive-summary-and-release-decision)
2. [Quantitative Telemetry Analysis](#2-quantitative-telemetry-analysis)
3. [App-specific AI Quality Evaluation](#3-app-specific-ai-quality-evaluation)
4. [Defects, Regression Evidence and Test Readiness](#4-defects-regression-evidence-and-test-readiness)
5. [Final Readiness Assessment and Hypothetical Action Plan](#5-final-readiness-assessment-and-hypothetical-action-plan)

---

## 1. Executive Summary and Release Decision

**In short**
- **Decision: Conditional Go** for a limited release in Gwanak-gu, where its bar data is. The evidence is small (a week, 15 user-days, no real whisky menu published), so a wider release needs more bars, more field data and a few fixes first (section 5).
- From 11/13 to 12/10, which covers the alpha and the beta, 40 of 51 whisky searches found a bar that serves the whisky (78%, target 70%). In the beta week, 7 of 8 searches that led to a bar page got there within a minute (target 70%). Crashlytics showed no crash and no ANR in 15 observed user-days.
- In our tests, no line the AI confirmed on its own was shown to be wrong after PR #276 (2 were unclear in the 10-menu test). The owner tester's only menu, a beer menu, went online on 12/6, the evening before the beta, so the AI's quality comes from controlled tests (section 3).
- The bar owner we invited used the app and liked the backbar. The owner's requests were all about showing more, such as bar information and drink categories, and they shape the next steps in 5.2.

| Item | Value |
|---|---|
| Build | `0.1.0` |
| Beta period | 2026-12-07 to 12-11 |
| In-class testers | 4, assigned by the course (the same 4 as in the alpha) |
| Out-of-class testers | 3 people invited by the team: 1 bar owner and 2 customers |
| Devices | 12 app installs were active in the beta window in Firebase. This includes the team's phones, which we could not filter out in this report (2.4) |

**Why Conditional Go and not Go.** The core tasks work and are stable. Everything a tester could not do or found awkward is a usability issue with a workaround (section 4). But the app is only as useful as its bar list: 11 of the 51 searches found no bar. A real public release outside Gwanak-gu would mostly show empty results. That is a data problem, not a code problem, and section 5 puts it first.

**Why not No-Go.** No severity 1 or 2 defect is open, the guardrails we could observe held (no crash, no ANR, no server error, and server p95 far under 2 s in the beta request log), the owner tester reported nothing that blocked a task, and LLM and similarity matches always need the owner's tap. The deterministic rules can still confirm a wrong product, but none of their confirmations was shown to be wrong on our labeled set after PR #276.

---

## 2. Quantitative Telemetry Analysis

**In short**
- Both customer targets were met: 78% of searches found a bar (target 70%; 11/13 to 12/10), and 88% of the searches that led to a bar page got there within a minute (target 70%).
- Stability looked clean: Crashlytics shows no crash and no ANR in the beta window (0 of 15 user-days), and none from users in the last 30 days apart from one crash we triggered on purpose. The sample is small and covers only installs that turned telemetry on.
- The owner side has almost no beta data. Firebase shows one owner application start and no menu import from the app in the beta week, and the server log shows no menu import or publish in those five days.

### 2.1 Data Sources

| Source | What we used | Window |
|---|---|---|
| Google Analytics for Firebase | Event counts, the `result` and `seconds_since_search` parameters, and daily active installs for the user-day count | 2026-12-07 to 12-11 (12/11 up to the time we read it) |
| Firebase Crashlytics | Crashes, ANRs and non-fatal errors | Last 7 and last 30 days (to 12-11) |
| Load test (I5-P49) | Server latency and errors under 30 virtual users | 2026-12-04, before the beta |
| `api_error` event (Firebase) | Failed API calls seen by the app, with the HTTP status | 2026-12-07 to 12-11 |
| Server request log (journald), `backend/scripts/request_stats.py` | Duration and status per request, by route template | 2026-12-07 to 12-11 KST |

Definitions are in [Beta Testing Plan 4](Beta-Testing-Plan#4-telemetry-and-instrumentation-plan). We read the numbers in the Firebase console on 2026-12-11. Both Analytics and Crashlytics send data only from installs where the user turned on "사용 기록 보내기", so everything here covers those installs only.

**User-days.** Daily active installs were 3 (12/7), 1 (12/8), 3 (12/9), 7 (12/10) and 1 (12/11), so 15 user-days.

### 2.2 Results Against the Plan

| Metric | Target | Result | Met? |
|---|---|---|---|
| Search success (O1): product and brand searches with `found` | ≥ 70% | **40 of 51 (78%)**, 11/13 to 12/10 (alpha and beta). We did not read the reasons for the other 11 over this period | Yes |
| Time to a bar (O2): search episodes whose first bar page opened within 60 s | ≥ 70% | **7 of 8 (88%)**: 4 under 30 s, 3 in 30–60 s, 1 in 60–180 s | Yes |
| Owner funnel (O3): reviews opened that end in a publish; publishes under 10 minutes | ≥ 90%; ≥ 70% | No data: no `menu_review_opened` or `menu_published` event from the app in the beta week | – |
| Crash-affected user-days | < 1% of user-days | **0 of 15 (0%)** in the beta window. The one crash in the 30-day view is our own test crash (`DebugCrashReceiver`) | Yes, on a small sample |
| ANR rate (ANR-affected user-days) | < 1% | **0 of 15 (0%)**; no ANR in 30 days | Yes, on a small sample |
| Server response time, search and bar page p95 | ≤ 2 s (NFR-10: search < 500 ms) | Beta, from the request log (12/7–12/11 KST): search p95 96 ms (108 requests), bar menu p95 508 ms (97), all bars p95 48 ms (12). One bar-page request took 6.0 s (12/9, 03:36); the next slowest took 1.8 s. These are server times and leave out the network. Load test before the beta: p95 81 ms over all routes and 218 ms for the bar menu | Yes |
| Server 5xx | ≤ 1% | Beta: 0 of 11,136 requests in the request log (0 of 1,272 API requests). The app sent no `api_error` event either. Load test: 0 of 5,644 | Yes |
| Menu reading time per photo | Reported (60 s reference) | 37–89 s per whisky menu in the 12/11 test (3.3) | Above the reference |

### 2.3 Feature Usage in the Beta Week

| Event | Count | Installs |
|---|---|---|
| App sessions (`session_start`) | 15 | 10 |
| Searches (`search_completed`) | 38 | 6 |
| Bar pages opened (`bar_detail_opened`) | 38 | 8 |
| Nearby screen (`nearby_opened`) | 12 | 3 |
| Sign-in results (`sign_in_result`) | 15 | 4 |
| New installs (`first_open`) | 6 | 6 |
| Problem report form opened (`report_problem_opened`) | 3 | 2 |
| Owner application started | 1 | 1 |
| App removed | 2 | 2 |
| Owner application submitted or failed (`owner_application_submitted`, `owner_application_failed`) | 0 | 0 |
| Menu import started or failed (`menu_import_started`, `menu_import_failed`) | 0 | 0 |
| Menu review opened, published or failed (`menu_review_opened`, `menu_published`, `menu_publish_failed`) | 0 | 0 |
| Failed API calls (`api_error`) | 0 | 0 |

Events with 0 did not appear in the beta window at all. We did not break `bar_detail_opened` down by source. Comparing bars (4.2), different names for one whisky (4.6), guest or member use (4.8) and managing bar information (4.10) have no event of their own. `sign_in_result` counts sign-in attempts, not how many people used the app as members. The owner tester's beer menu does not appear here because it was published on 12/6, before the beta window, and owner-web activity is not in Firebase.

Searches and bar pages are the core loop, and they make up most of the use. Most of it came on 12/10, the day most testers wrote their feedback.

### 2.4 Limits

- **Small numbers.** 51 searches over four weeks, and 15 user-days in the beta week. One search moves the success rate by about 2 points, and 0 of 15 does not prove the crash or ANR rate is under 1%.
- **Opt-in only.** Installs that did not turn on usage data send nothing, so they are not in any number here.
- **Team phones are included.** The plan was to count only the `beta` release channel. The console view we used does not filter by it, so the counts above include the team's own phones.
- **Installs, not people.** Firebase counts an app install as a user. One phone model appears 14 times over the last month because the team reinstalled it many times.
- **No owner data.** The one beer menu was published on 12/6, the evening before the beta window. During the beta the server shows no menu import started from a photo and no menu published, so O3 and the AI-on-real-menus measures (3.2) have no beta data. With no review opened, the review-to-publish rates are N/A, not 100%. What we do have from the owner side is the owner tester's comments (4.1, 5.2).
- **The busiest day dominates.** 788 of the 1,272 API requests came on 12/10, so the server numbers mostly reflect one day of use.
- **Cold start was not measured** on a real phone; we dropped it from this report.

---

## 3. App-specific AI Quality Evaluation

**In short**
- The AI can read a menu photo and match its lines to our catalog well enough for a limited release. After PR #276, no line it confirmed on its own was shown to be wrong on any set we checked. Before #276 there was one such line, so this is evidence, not a guarantee.
- It confirms 77.7% of lines by itself, short of the 90% in NFR-3. Looser rules and letting the LLM confirm both raised that number in our tests but also confirmed wrong products, so we left the other lines to a one-tap check by the owner. With the one-tap recommendations added, 94.9% of lines get the right whisky with at most one tap from the owner.
- We have no beta data for this part. No owner published a whisky menu during the beta (the one beer menu was published the day before), so we tested on 10 new menus from the web instead.

### 3.1 What the AI Does

The AI is used on the owner side only ([[Design Documentation]] 2.6).

1. It reads the photo. CLOVA OCR finds the text, and Gemini 3.8 Flash (through OpenRouter, prompt v2.2) turns it into menu lines with a name, a category, a pour size and a price.
2. It matches each whisky line to a product in our catalog. Rules try first. If they can't decide, an LLM looks the line up in the catalog with tool calls, and a text-similarity step adds more candidates.
3. It gives each line a review state: confirmed (the owner does nothing), recommended (one tap), or choose (the owner picks a candidate or adds a product).

Only the deterministic rules can mark a line as confirmed. The LLM and the similarity step can only suggest. This keeps LLM mistakes away from automatic confirmation, but the rules can still be wrong: they confirmed one wrong product on our labeled set until the catalog fix of PR #276. The zero below is what we observed, not a guarantee for future menus.

### 3.2 Results Against the Plan

These are the targets from [Beta Testing Plan 5](Beta-Testing-Plan#5-ai-quality-evaluation), measured on labeled photos. Details are in [[Testing Documentation]] 4.2 to 4.6. The one-tap row comes from the I3 `full` runs re-measured for PR #276 (both runs give the same counts).

| What we measured | Target | Result | Met? |
|---|---|---|---|
| Whisky names read correctly (F1, NFR-1) | ≥ 0.90 | 0.931 (I3), 0.935 (I4) | Yes in those evaluations; not rerun on the final build |
| Prices read correctly (NFR-2) | ≥ 0.95 | 0.966 (I3), 0.959 (I4); after the I5 model change, 572 of 572 cells on 17 regression photos | Yes in those evaluations; I5 regression passed |
| Lines confirmed correctly without the owner (Top-1, NFR-3) | ≥ 0.90 | **0.777** (502 of 646) | **No** |
| Lines right with at most one owner tap (confirmed + correct one-tap) | reported | **0.949** (613 of 646: 502 confirmed + 111 correct one-tap; 2 one-tap lines were wrong) | – |
| Lines confirmed wrongly (false merges, NFR-4) | ≤ 0.02 | **0 of 675** on the labeled set with catalog v2.8 (1 before PR [#276](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/276), now in production) | Yes, on the labeled set |
| Menu lines put in the right tab (whisky, other spirits, cocktail, food) | ≥ 95%, no whisky lost | 100% of the 328 non-whisky lines the model returned (332 labeled; 4 set or flight lines were not returned; 2 labels revised after the first run). No whisky line lost (1,143 of 1,143) | Yes |
| Cocktail base spirit | ≥ 95% right | 93.6% | No, so the app doesn't show it |

The plan also had measures for menus that owners publish during the beta (wrong confirmed lines ≤ 5%, price fixes ≤ 5%, how much work the AI saved). We have no data for them, because no owner published a whisky menu during the beta. The 10-menu test in 3.3 stands in for them, and we report it as a controlled test, not as beta use.

| Beta-plan measure | Target | 10 new web menus (3.3) | Beta use |
|---|---|---|---|
| Wrong confirmed lines | ≤ 5% | 0 of 68 shown wrong; 2 unclear | Not measured |
| Wrong prices on confirmed lines | ≤ 5% | 0 of 68 | Not measured |
| Lines the owner had to look at | reported | 67 of 135 (50%) | Not measured |
| Lines that could be published with no owner action | reported | 68 of 135 (50%): 66 right, 0 shown wrong, 2 unclear. Nothing was actually published | Not measured |
| Photos read by the backup model | reported | 0 of 10 | Not measured |

### 3.3 Test on 10 Menus We Had Never Seen

This test was not in the plan. We ran it on 12/11 because almost all our earlier photos had been used during development.

We took 10 menu photos from public blog posts about bars outside our area: 3 in Busan and 7 in Seoul. Four were cocktail menus, two were handwritten, and five had two or three columns. We ran them through the server code on Jinwoo's PC, with the seed catalog (v2.8) instead of the production database. The code was `main` `613ea3d2`; its backend and matching code are the same as on the server during the beta, catalog v2.8 included. It cost about $0.40. Then Jinwoo checked every confirmed and recommended line against the photo.

- All 10 photos were read. The 51 non-whisky lines all stayed out of the whisky list.
- Of the 135 whisky lines, 68 were confirmed automatically. 66 were right, none was shown to be wrong, and 2 could not be judged because the menu didn't print the edition. No confirmed line had a wrong price.
- 48 lines were recommended for one tap. 41 were right, 3 were wrong, and 4 were unclear (Macallan with no cask printed).
- 19 lines were left for the owner to choose. No line was left without any candidate.
- A whisky menu took 37 to 89 seconds to process. Most of that is the extraction call and the LLM lookups. This is slower than the 60-second reference we used in Testing 4.5.

### 3.4 What We Saw from Real Users

- **Alpha (11/30, 4 testers).** All four uploaded a menu and published it without help. All four said the menu was read correctly. One tester checked all 6 lines the app asked about, and they were all right.
- **Alpha web menus.** A tester uploaded a menu table with a 200 ml column. We added it to the test set. The new prompt now reads all 50 price cells correctly in 6 of 6 runs.
- **Beta.** Firebase shows no failed menu import and no failed owner application. No tester comment was about a wrong menu line. Their comments were about the customer screens (section 4).

### 3.5 Where It Works and Where It Fails

It handled hard cases well:
- A crumpled handwritten menu with broken OCR: "Lagayulin lby" became Lagavulin 16, and "g 17. b 250." became a 17,000 won glass and a 250,000 won bottle.
- Prices written in units of 10,000 won ("1.3 / 24") came out as 13,000 and 240,000 won. When glare hid a price, it left the price empty instead of guessing.
- Renamed or misspelled bottles: Glenmorangie Infinita became Glenmorangie 18, and "용키숄더" became Monkey Shoulder.
- The similarity step raised the share of lines whose right product appears in the top 5 candidates from 0.71 to 0.95 on our 5 development bars (P24). Lines the owner had to type in by hand dropped from 71 to 0.

It failed in these ways:

| What went wrong | Example | Effect |
|---|---|---|
| The edge of the photo was cut off | "dour 워12년" (Edradour 12) was recommended as Dewar's 12 | If the owner taps without looking, a wrong bottle goes online |
| The basic bottle is missing from our catalog | "커티삭" was recommended as Cutty Sark Prohibition | Same as above |
| A line has both English and Korean names | "Glenfiddich 15 y.o 글렌피딕 15년" | The rules don't confirm it, so one menu needed 25 taps. The answers were right |
| The menu doesn't say which cask | "Macallan 12" became 12 Sherry Oak | One tap, but it might be the other cask |
| OCR typos in non-whisky names | "팥바도스 하이롤" (Calvados Highball) | The owner has to fix it by hand |

### 3.6 Is It Ready?

Yes, with two things still to do.

A wrong whisky can still go online in two ways: the rules confirm a wrong product, or the owner accepts a wrong recommendation. After PR #276 we saw no rule confirmation shown to be wrong, but the 10-menu test had 2 unclear confirmations and 3 wrong one-tap recommendations out of 48. The app shows the cropped photo of each line next to the recommendation, and the owner sees the whole menu again before publishing. That lowers the risk but does not remove it. If the AI fails, owners can still type the menu in by hand.

Still to do:
1. Check the first real owner menus line by line once owners publish whisky menus.
2. Keep adding missing bottles to the catalog, and tell owners to keep the whole menu in the photo.

### 3.7 Limits

- Claude wrote the labels and one person (Jinwoo Park) reviewed them. 19 category lines are not reviewed yet.
- We used the I3 test set during development after 11/21, and some I5 rule fixes came from looking at it. Only the 10-menu test uses menus we had never seen, and it is small.
- Most runs were done once. LLM answers change a little from run to run.

---

## 4. Defects, Regression Evidence and Test Readiness

**In short**
- No severity 1 or 2 defect is open. All 9 alpha issues were closed before the beta (8 fixed, 1 kept by design), and each fix was checked on a real phone.
- Beta testers found 7 problems, all severity 3 or 4 with a workaround. None is a release blocker for Gwanak-gu. Five of them are fixed in the build we submit (PRs #279 and #280), and two are open.
- All component CI checks passed on the commits listed in 4.3: backend 3,988 tests, Android 971 JVM and 148 instrumentation tests, AI 453 passed with 1 allowed skip, owner web 639. These are runs on component commits, not one test run on the APK itself.

### 4.1 Defects by Severity and Status

| Source | Sev. 1 | Sev. 2 | Sev. 3 | Sev. 4 | Status |
|---|---|---|---|---|---|
| Alpha (11/30), issues [#239](https://github.com/snuhcs-course/swpp-2026-project-team-19/issues/239)–[#247](https://github.com/snuhcs-course/swpp-2026-project-team-19/issues/247) | 0 | 1 | 4 | 4 | 8 fixed, 1 kept by design (#244). Details in [[Testing Documentation]] 7.2 |
| Beta (12/7–12/11) | 0 | 0 | 3 | 4 | Not fixed during the beta, because the deployment was frozen. After it, 5 were fixed in the submitted build (PRs #279, #280) and 2 are open. Details below |

**Beta problems** (also in [[Testing Documentation]] 7.2, Beta Bugs & Fixes):

| Problem | Severity | Workaround | In the submitted build |
|---|---|---|---|
| Bars tagged "cocktail" show an empty cocktail tab | 3 | Our seed data has whisky lines only. Owners can add other drinks from a photo | Open (5.2) |
| The map loads bars slowly, and bars drop off while the map moves | 3 | Use the list or the nearby screen | Fixed in [#279](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/279): every bar is pinned at once and stays while the map moves |
| After a reinstall, going back from the business-certificate step signs in with the previous Google account | 3 | Sign out in My Info | Fixed in [#280](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/280): going back clears the sign-in started during registration |
| Price shows only after tapping a bottle on the backbar | 4 | Tap the bottle, or switch to the list view | Open (5.2) |
| Bar names overlap when the map is zoomed out | 4 | Zoom in | Fixed in #279 and #280: dots when zoomed out, then pins, then names as the user zooms in |
| Page dots of a long backbar run off the screen | 4 | None needed; scrolling still works | Fixed in #280: a current/total counter replaces the dots |
| No search on the backbar | 4 | Switch to the list view and search there | Fixed in #280: the backbar has the same search as the list |

**Other fixes after the beta.** [#281](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/281) fixed photos being dropped when the camera returned right after an in-app sign-in. [#282](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/282) fixed the preview quality of registration photos, a resumed draft that went back to the business-check step, and a pending application hidden on the dashboard. On 12/13 a code check of `0647f191` led to five more PRs:
- [#283](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/283), owner screens: the application review now says whether customers see the phone, a business certificate is never filled with example values, the owner's customer preview shows brand bottles and the backbar, and a new glass option starts with the bar's default glass size.
- [#284](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/284), server: GPS and other metadata are removed from menu and certificate photos before they go to the AI model and CLOVA OCR. The stored originals stay as they were, in the private bucket.
- [#286](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/286), customer app: recent search words are left out of phone backup and device transfer.
- [#287](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/287), server: a menu upload retried with the same key gets the first upload back instead of an error, as the API spec says.
- [#285](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/285): line endings for Windows checkouts of the AI files, with no change to the app or the server.

Android CI (unit tests and lint) passed on the submitted commit `dc4c138f` ([Android CI #2231](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/49119990516)). The beta testers did not use these fixes, since they came after the beta.

**What the owner tester said.** The bar owner the team invited used the app and gave us comments. The owner liked the backbar, the menu shown as bottles on a shelf, and called it cute and pretty. The owner reported no error, and every request was about showing more. They fall into three groups: information that presents the bar (the price visible on the backbar right away, a line that says what kind of bar it is, the info tab first), drink names and categories (grouping by whisky type or region, one Korean name per whisky on customer screens), and where the map starts (the user's own location). We summarized this feedback and put the next steps in 5.2.

**Release blockers:** none. Under the plan's rules ([Beta Testing Plan 6.2](Beta-Testing-Plan#62-bug-handling)) a blocker is severity 1 or 2, and there is none open.

### 4.2 How Fixes Were Verified

- **Alpha fixes.** Each was checked on a Galaxy S23 with the build that contained it, and the issue was closed with the PR link. The beta build was then installed over the alpha build on the same phone, and sign-in, search and the owner flow still worked (I5-P72).
- **AI fix before the beta (PR [#276](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/276)).** One false merge was left on the AI test set. We added the missing catalog product, ran the AI tests, and measured matching again: false merges went from 1 to 0, and no correct confirmation was lost. The catalog was then loaded into production.
- **Regression sets that run in CI.** The AI regression set (17 menu photos) checks extraction and the review states on every AI change, and the owner web has a browser E2E test of the whole owner flow (apply, approve, set up the bar, review and publish the menu).

### 4.3 Test Status

Results are on the end-of-Iteration-5 commits of 2026-12-04 listed below. Details and coverage are in [[Testing Documentation]] 2.2.

| Part | Latest run | Result |
|---|---|---|
| Backend | `38e9144`, 2026-12-04, [run #389](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47161625085). Two backend fixes went in on 12/13 (#284, #287; 4.1), and their CI tests passed | 3,988 tests passed, coverage 99.80% |
| Android, JVM | `d7bc72d`, 2026-12-04, [Android CI #2184](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47319855117) | 971 tests passed. 76.32% line coverage on the I5 criterion (gate 70%) |
| Android, on an emulator | PR #272 head `3c9e41a`, 2026-12-04 | 148 tests passed on API 35 |
| AI | `53b051e`, 2026-12-04, [AI CI #2123](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47339593321) | 453 passed, 1 allowed skip. Every component meets its coverage target |
| Owner web | `7a69f85`, 2026-12-04, [Owner web CI/CD #262](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47294349264) | 639 tests passed. The browser E2E test passed (PR #270) |
| Acceptance (UAT, Cycle 2) | 2026-11-23; Android `c72d9c3f`, backend `a53e623b` | All 42 executed rows accepted, satisfaction 4.95 of 5. 31 of the 39 acceptance criteria were fully verified; the other 8 were partly verified or not exercised ([[Testing Documentation]] 5.2). Later changes to the sold-out display and the final menu check were not re-run in UAT |


---

## 5. Final Readiness Assessment and Hypothetical Action Plan

**In short**
- The app works and is stable. What stands between it and a real public release is data: more bars, and whiskies that are not in our catalog yet.
- The second priority is what the bar owner asked for: more about the bar itself, and drink names and categories that are easier to read. The map and most of the backbar comments are already fixed in the submitted build.
- The AI is ready if the first real owner menus are checked line by line.

### 5.1 Readiness by Area

| Area | Readiness | Evidence | Main risk |
|---|---|---|---|
| Core functionality | Ready for a limited release | Alpha 20 of 20 tasks unaided; UAT 42 of 42 executed rows (31 of 39 criteria fully verified); search success 78% | Empty results outside Gwanak-gu |
| Data coverage | **Not ready for a wide release** | About a dozen bars, all in Gwanak-gu; 11 of 51 searches found no bar | Users outside the area find nothing |
| Usability | Mostly ready | SUS 84.4 in the alpha; testers and the owner tester liked the backbar; the map and backbar fixes of #279 and #280 | No price on the backbar; little information about the bar itself |
| Stability | Provisionally ready | 0 crashes, 0 ANRs in 15 user-days | Small, opt-in exposure: a week, about a dozen installs |
| Performance | Fast for customers; slow for menu reading | Beta request log: search p95 96 ms, bar menu p95 508 ms, no 5xx; menu reading 37–89 s per photo (a separate background job) | One bar-page request took 6.0 s and we did not find why |
| AI quality | Conditional | No automatic confirmation shown wrong after #276; 2 unclear in the 10-menu test (section 3) | A wrong rule match, or an owner accepting a wrong one-tap suggestion; no real owner menu checked yet |
| Privacy and security | Ready | Opt-in telemetry with no free text; tokens checked against Supabase keys; private database and S3 bucket, photos through 15-minute links | Business certificates are personal data and must stay private |
| Deployment and operations | Ready | Auto-restart, readiness watchdog, rollback on a failed deploy, AI kill switches | One EC2 server, no second instance |

### 5.2 What We Would Do Next

This is a hypothetical plan, assuming the team keeps building toward a public release. Each item comes from something the beta showed, in order of priority.

| # | Action | What the beta showed | Done when |
|---|---|---|---|
| 1 | Add the whiskies people searched for but we don't have, and more bars | 11 of 51 searches found no bar (telemetry, 2.2) | `no_product` is under 5% of searches |
| 2 | Fill the cocktail and other-drink tabs, not only whisky | A tester saw "cocktail" in a bar's tags but an empty cocktail tab, and suggested covering more kinds of drinks before a real launch | No bar with a cocktail tag has an empty cocktail tab |
| 3 | Show more about each bar: the price under each bottle on the backbar, the bar's own pitch and main photo on the map card and at the top of the bar page, and the info tab first for customers who come from the map | The owner tester said the price is not visible right away on the backbar, the tags say little about a bar, and the bar information is thin on the map and on the bar page. Three beta testers also asked for the price under the bottle. Already there: the bar page has a menu tab and an info tab, and owners edit their own introduction, tags, hours and photos | A customer can tell what kind of bar it is and what a glass costs without tapping a bottle |
| 4 | Make names and categories easier to read: group the backbar by whisky type or region, and show the catalog's Korean name on customer screens while owner screens keep the wording of the menu | The owner tester wanted to browse by type (bourbon, single malt) or region, wanted one name per whisky for customers, and saw long names cut off. Already there: tabs by drink type, and Korean spellings for the products in the catalog | No name is cut off on the backbar, and a customer can browse a bar by whisky type |
| 5 | Ask for location permission when the map first opens | The owner tester saw the map start at the Gwanak-gu office. The map already starts at the user's location when permission is granted and falls back to the Gwanak-gu office when it is not | Most new users see the map start where they are |

Two items that were on this list during the beta are done: the map rework (all bars as fixed pins, dots and names by zoom level) in PRs #279 and #280, and search and a page counter on the backbar in #280.
