# BottleMap — Testing Documentation

## 0. Overview

This page records how we tested BottleMap, in iteration order. Chapter 2 covers the automated tests of each component, chapter 3 the test cases and how they map to the requirements, and chapter 4 the AI evaluation. Chapters 5 to 7 are the results from people using the app (acceptance testing, usability improvements, the alpha and the beta), and chapter 8 is the beta telemetry.

Automated tests run on every pull request. At the end of Iteration 5, CI passed for every component on its own commit, with 3,988 backend tests, 971 Android JVM tests plus 148 on a device, 453 AI tests with one allowed skip, and 639 owner web tests (chapter 2).

Seeing that the AI runs does not tell us how accurate it is, so chapter 4 measures accuracy separately. Reading names and prices beat both targets in the Iteration 3 and 4 evaluations. In Iteration 5 we did not rerun that full evaluation and checked reading on the 17 regression photos instead (all 572 cells correct, 4.5). Matching confirms 77.7% of lines correctly with the rules alone and has not reached the 90% target yet. We did try to confirm more, but wrong products then got confirmed along with the right ones (4.2), so we chose to have the owner confirm the remaining lines with one tap. Since PR #276 there has been no wrong automatic confirmation on the labeled set. A final check on 10 web menus the pipeline had never seen found none among its 68 automatic confirmations either. For 2 of them we could not tell whether the match was right, because the menu did not print the edition (4.7).

In the acceptance test of chapter 5 (UAT Cycle 2), all 42 rows we ran were accepted. In the alpha of chapter 7, 4 students from other teams finished all 20 tasks without help, and the SUS score was 84.4. They told us it took too much scrolling to reach the bar information, and we answered that by splitting the bar page into tabs by drink type and a tab for the bar information. The beta ran from December 7 to 11 on the testers' own phones. From November 13 to December 10, which covers both the alpha and the beta, 40 of 51 searches found a bar that serves the whisky, and there was not a single crash or ANR during the beta week. The bugs found in the beta, the fixes that went into the submitted build and the comments from the owner we invited are in chapter 7, and chapter 8 explains how the telemetry was collected and what it measured.

## Table of Contents

- [0. Overview](#0-overview)
- [Document Revision History](#document-revision-history)
- [1. Test Responsibility & Schedule (Iteration 2)](#1-test-responsibility--schedule-iteration-2)
  - [1.1 Test Ownership by Component](#11-test-ownership-by-component)
  - [1.2 Policy for New Code](#12-policy-for-new-code)
  - [1.3 When Tests Run](#13-when-tests-run)
  - [1.4 Required Checks Before Merge](#14-required-checks-before-merge)
  - [1.5 Code Review](#15-code-review)
- [2. Unit & Integration Testing (from Iteration 2)](#2-unit--integration-testing-from-iteration-2)
  - [2.1 Plan](#21-plan)
    - [2.1.1 Android](#211-android)
    - [2.1.2 Backend](#212-backend)
    - [2.1.3 AI](#213-ai)
    - [2.1.4 Owner web](#214-owner-web)
  - [2.2 Results](#22-results)
    - [2.2.1 Android](#221-android)
    - [2.2.2 Backend](#222-backend)
    - [2.2.3 AI](#223-ai)
    - [2.2.4 Owner web](#224-owner-web)
- [3. Test Cases (from Iteration 2)](#3-test-cases-from-iteration-2)
  - [3.1 Test-Case Format](#31-test-case-format)
  - [3.2 Requirements-to-Test Matrix](#32-requirements-to-test-matrix)
  - [3.3 Customer Search Cases (FR 4.1, 4.2)](#33-customer-search-cases-fr-41-42)
  - [3.4 Bar Detail and Location Cases (FR 4.3, 4.7)](#34-bar-detail-and-location-cases-fr-43-47)
  - [3.5 Login Cases (FR 4.8)](#35-login-cases-fr-48)
  - [3.6 Owner Flow Cases](#36-owner-flow-cases)
- [4. AI Module Testing (from Iteration 3)](#4-ai-module-testing-from-iteration-3)
  - [4.1 Plan](#41-plan)
  - [4.2 Results](#42-results)
  - [4.3 Check on the Deployed Server](#43-check-on-the-deployed-server)
  - [4.4 Iteration 4 Re-evaluation (I4-P46)](#44-iteration-4-re-evaluation-i4-p46)
  - [4.5 Iteration 5: Extraction Model Change and Matching Fixes (I5-P18, P19, P31, P43, P59, A2)](#45-iteration-5-extraction-model-change-and-matching-fixes-i5-p18-p19-p31-p43-p59-a2)
  - [4.6 Iteration 5: Menu Categories, Table Menus and Matching through OpenRouter (I5-P64, P69, category experiments)](#46-iteration-5-menu-categories-table-menus-and-matching-through-openrouter-i5-p64-p69-category-experiments)
  - [4.7 Final Checks: the Last False Merge and 10 Unseen Menus](#47-final-checks-the-last-false-merge-and-10-unseen-menus)
- [5. Acceptance Testing (from Iteration 3)](#5-acceptance-testing-from-iteration-3)
  - [5.1 Plan](#51-plan)
  - [5.2 Results (Iterations 4 and 5)](#52-results-iterations-4-and-5)
- [6. Usability Improvements (Iteration 4)](#6-usability-improvements-iteration-4)
  - [6.1 Iteration 3 Heuristic Evaluation](#61-iteration-3-heuristic-evaluation)
  - [6.2 Changes and Results](#62-changes-and-results)
  - [6.3 Unresolved Issues](#63-unresolved-issues)
  - [6.4 Iteration 5 Follow-up](#64-iteration-5-follow-up)
- [7. Alpha & Beta Testing (Iteration 5)](#7-alpha--beta-testing-iteration-5)
  - [7.1 Plan](#71-plan)
  - [7.2 Results](#72-results)
- [8. Telemetry (Iteration 5)](#8-telemetry-iteration-5)
  - [8.1 What Is Collected](#81-what-is-collected)
  - [8.2 Metrics by User Story](#82-metrics-by-user-story)
  - [8.3 Stability and Performance](#83-stability-and-performance)

## Document Revision History

| Version | Date | Major Changes |
|---|---|---|
| 1.0 | 2026-10-14 | Initial document structure. Filled in Section 1 (test responsibility and schedule), and the shared test-case format in 3.1. |
| 1.1 | 2026-10-18 | Updated Android CI policy, unit-test plan/results, and Android test-case traceability |
| 1.2 | 2026-10-21 | Added the AI component: AI CI schedule and merge check (1.1, 1.3, 1.4), and the AI unit-test plan and results (2.1, 2.2). |
| 1.3 | 2026-10-21 | Added the backend unit-test plan and results, including deliberate-failure runs for a failing test and for coverage under 98% (2.1, 2.2); grouped Section 2 by component, with one shared Frameworks list; mapped every test case to the requirements updated for Iteration 2 (FR 4.1–4.8, NFR 5–9) and rebuilt the requirements-to-test matrix around them (3.2); added backend cases for search, bar detail and location, and sign-in, planned device cases, and owner-flow cases with the screen cases deferred to Iteration 3 (3.3–3.6); small updates to 1.1, 1.2, and 1.4. |
| 1.4 | 2026-10-23 | Recorded the Iteration 2 Galaxy S23 manual device check, added Android customer, nearby/map and login device cases, and updated the requirements-to-test matrix. |
| 1.5 | 2026-10-23 | Added the backend regression checks of I2-P40 as cases BD-30, CS-28, CS-29 and LG-19, and widened BD-13, BD-14 and OW-09 to the map-area and bar-name APIs (3.3–3.6, 3.2); updated the backend results to 918 tests and kept only the representative CI runs (2.2.2); updated the Android commands to the two app flavors and the Android results to 110 tests in 14 files (1.3, 2.1.1, 2.2.1); joined the cases added in 1.4 to their tables so they render. |
| 1.6 | 2026-10-27 | Added the code review process: the PR template, the Codex first-pass review on every push, and the human review rules (1.5); linked it from 1.4. |
| 1.7 | 2026-11-03 | Filled Section 4 with the I3-P30 matching evaluation on the eight unseen bars (label input): test set, gold, catalogs, models, prompts, commands and run log (4.1); results of rules, M3a and tool calling on both catalogs over r1–r3, the NFR-3/NFR-4 verdicts, the E10 adoption decision, and a failure analysis by cause (4.2). The extraction half (NFR-1/NFR-2) is marked as pending until after the Heuristic Evaluation. |
| 1.8 | 2026-11-04 | Added 4.3, the I3-P50 check on the deployed server: five real photos of the unseen bars through the whole pipeline (extraction, rules, tool-calling LLM layer, embedding candidates), with per-photo outcomes, processing times and the lines that failed. Updated the status note of Section 4. |
| 1.9 | 2026-11-06 | Recorded I3-P47 Android owner-flow test evidence (OW-14 to OW-21), distinguishing existing tests from the new publication UI test and retaining uncovered UI assertions as Planned (3.2, 3.6); added measured JVM and API 35 Compose JaCoCo coverage, test inventories, report screenshots and CI run references (1.1, 1.3, 1.4, 2.1.1, 2.2.1). Preserved the original I2 targets and historical results. |
| 1.10 | 2026-11-06 | Updated the AI unit-test results to the end of Iteration 3: 253 tests in 12 files, coverage per component (2.2.3, I3-P54). Added the I3-P30 extraction results (NFR-1/NFR-2): hybrid extraction r1–r3 on the 33 unseen photos, verdicts, per-run and per-bar numbers, latency, and an extraction failure analysis (4.2); updated the settings, run log and status note (4.1, Section 4). Added the end-to-end matching results (extraction output as input, r1–r3) to 4.2 and the finished `full` tools r3 run. |
| 1.11 | 2026-11-06 | Updated the test process for Iteration 3 (1.1–1.5), the backend plan and results at 2503 tests (2.1.2, 2.2.2), matched the test cases to the revised acceptance criteria and added I3 cases (3.2–3.6), and wrote the UAT plan (5.1). |
| 1.12 | 2026-11-15 | Rewrote the UAT plan (5.1) for the Iteration 4 class sessions: it now follows the UAT sheet submitted on 2026-11-13 (79 rows) and [[Requirements and Specifications]] v1.10, with the devices, bars and data the sheet uses, and the run order 4.1 → 4.3 → 4.9 → 4.4 → 4.5. |
| 1.13 | 2026-11-19 | Added 4.4, the Iteration 4 re-evaluation on the frozen I3 set (I4-P46, I4-P50): what changed and was measured, the commands, NFR-1 to NFR-4 for prompt v2 and the I4 matching with the server steps, non-whisky classification, end-to-end results, the false-merge safeguards, AI usage and human verification, the UAT check for AI failures (I4-P41), and remaining issues. Updated the status note of Section 4. |
| 1.14 | 2026-11-20 | Corrected the UAT note in 4.4: the "ardbeg10" miss came from the Android bar-detail menu search, fixed in #188, not from backend search. |
| 1.15 | 2026-11-20 | Rewrote the UAT plan (5.1) for Cycle 2 on 2026-11-23: the 42-row sheet, two lanes run at the same time, the test data, the mapping of each criterion to the Cycle 2 rows or to Cycle 1 alone, and the app wording changed in #188. Filled in the UAT results (5.2) for Cycle 1 (2026-11-16) and the TA's session (2026-11-18): counts per story, failures with their causes and fixes, rows not tested, criteria parts not covered by UAT, and differences from the criteria. |
| 1.16 | 2026-11-20 | Updated the AI unit and integration tests for Iteration 4 (2.1.3, 2.2.3): the `ai/regression` component and its 90% target, the regression and integration checks of I4-P6, P12, P19, P24, P25, P30, P37 and P38 with their pass conditions, the AI-owned server tests that run in the backend CI, and the results on `main` `d490865` (381 tests, 380 passed, 1 allowed skip; coverage per component; regression, name-case and mixed-menu results). |
| 1.17 | 2026-11-20 | Added the UAT analysis of Cycle 1 and the TA's session to 5.2: verdicts per story, criteria met and not met, key findings and follow-up actions. |
| 1.18 | 2026-11-20 | Updated the test process for Iteration 4 (1.1–1.5) with the owner web: owners, test rule, CI jobs and required checks. Updated the plan (2.1): Robolectric and the owner scope for Android, NTS and the new scripts for the backend, and a new owner web part (2.1.4). Added the Iteration 4 results: Android CI runs, 699 JVM and 109 instrumentation tests, coverage with a regrouping by source file (2.2.1); backend at 3158 tests and 99.74% (2.2.2); owner web at 146 tests (2.2.4). Added Section 6, the usability improvements after the Iteration 3 heuristic evaluation (issues, changes, results and unresolved items), and renumbered Alpha & Beta Testing to Section 7. |
| 1.19 | 2026-11-27 | Added 4.5, the Iteration 5 extraction model change and matching fixes (I5-P18, P19, P31, P43, P59, A2): the model ladder, the server code on the 17 regression photos, the fallback model and its re-check, the route checks and the check after deployment, the facing-page guard, the daily limits, the matching changes with NFR-3/NFR-4 on the I3 set, AI usage and human verification, and remaining issues. Updated the status note of Section 4. |
| 1.20 | 2026-11-29 | Filled in the beta parts of 7.1 (Beta: Release, Beta: Participants & Schedule, Feedback & Bug Handling) with a summary and links to the new [[Beta Testing Plan]] page. |
| 1.21 | 2026-12-03 | Added 4.6, the Iteration 5 category experiments (I5-P64, P69): categories by model, cocktail base and glass, the two Alpha table menus, the matching LLM through OpenRouter, the price-guard count, cost, AI usage and human verification. Filled in the UAT Cycle 2 results (5.2) and the Alpha plan and results (7.1, 7.2): completion, SUS, the AI-read menu, issues with severity and the changes before Beta. |
| 1.22 | 2026-12-04 | Completed the UAT Cycle 2 results in 5.2, renamed "Results (Iterations 4 and 5)": one-lane environment with build and evidence, the acceptance rate, changes since Cycle 1, the follow-up of each tester comment (#228, #234, #235, #260, #264), differences from the criteria after Cycle 2, the criteria tally (31 of 39 met in full, none unmet) and key findings. Marked the Cycle 1 rerun action as done. |
| 1.23 | 2026-12-04 | Updated the CI parts for Iteration 5: the owner web browser E2E workflow (1.3, 1.4, 2.1.4, 2.2.4, OW-46, I5-P44), the owner web coverage gate and its first measurement (1.3, 1.4, 2.1.4, 2.2.4, I5-P67), the Android 70% JVM line gate in the merge checks (1.4, I5-P29), and the Iteration 5 changes to the Android CI steps (2.1.1). |
| 1.24 | 2026-12-04 | Added the Iteration 5 results of the unit and integration tests (2.2): backend at 3988 tests and 99.80% (run #389), AI at 454 tests with the `ai/eval` shortfall and its fix in PR #273 (2.1.3, 2.2.3), Android at 971 JVM and 148 instrumentation tests with the I5 JVM criterion at 76.32% (2.2.1), and coverage screenshots for every component, including the owner web. Added the I5 test cases CS-37 to CS-39, BD-38 to BD-45, LG-23 to LG-30 and OW-47 to OW-81 and matched the matrix to [[Requirements and Specifications]] v1.16 (new criteria of 4.3, 4.4, 4.5, 4.8, 4.9 and 4.10, NFR-11 to NFR-13, the sold-out criterion 4.3 AC4); BD-22, OW-14, OW-16, OW-18 and OW-19 are Manual after UAT Cycle 2 (3.1–3.6). Added the heuristic-evaluation follow-up (6.4), the beta build sent to ONE store (7.1), placeholders for the Beta results (7.2) and the I5-P49 load test (8.3). Fixed the table of contents link of 1.5. |
| 1.25 | 2026-12-11 | Added a short summary at the top of the page and of chapters 4 and 7. Added 4.7 (PR #276 and the test on 10 unseen menus). Put the beta release date and the participants in the past tense (7.1). Added the Beta results and the beta bugs (7.2) and the measured guardrails (8.3). |
| 1.26 | 2026-12-13 | Review fixes: the test counts in the summary (AI 453 passed with 1 allowed skip; each component on its own commit), UAT as 42 executed rows with 31 of 39 criteria fully verified, the release-channel filter that was planned but not applied (8.1), and the beta user-days with the limits of the crash, ANR and 5xx evidence (7.2, 8.3). Added the server p95 and 5xx of the beta from the request log (8.3) and the date of the owner tester's beer menu (7.2). Removed the commit of the beta build from 4.7, 7.1 and 7.2, since testers installed the APK from more than one source. Search success in 7.2 is now 40 of 51 (11/13 to 12/10). Added the owner tester's feedback and the fixes made after the beta (#279 to #282, submitted build `0647f191`) to 7.2. Replaced the short summary at the top with section 0, Overview. |
| 1.27 | 2026-12-13 | The submitted APK is now built from `main` `dc4c138f`, which adds PRs #283 to #287 from a code check (7.2). |

---

## 1. Test Responsibility & Schedule (Iteration 2)

### 1.1 Test Ownership by Component

Each component owner writes and maintains the tests for their component.

| Component | What is tested | Test types | Owner |
|---|---|---|---|
| Android app (`android/app/`) | ViewModels, mappers, repositories, and the loading, success, empty, error, and retry states of each screen | Local unit tests (JUnit 4); Compose UI tests on an API 35 emulator (from I3); manual tests on Galaxy S22 and S23 | Hojin Nam |
| Backend (`backend/`) | API routes, services, matching, authentication and permissions, owner onboarding (applications, the NTS check, certificate OCR), bar management and bar photos, menu import recovery, review drafts, menu item checks, request limits, business number encryption, PDF reading, the operator and owner web pages, database models, and migrations | Unit tests and API integration tests (pytest) against a PostgreSQL test database; Gemini, NTS, CLOVA, Supabase and S3 replaced by fakes | Haeul Yang |
| Owner web (`owner-web/`) | Sign-in and session handling, the API client and its error mapping, routing and access guards, shared UI states, and the bar application form (input rules, certificate OCR, the NTS check, photos, the saved draft) | Unit tests and app-level screen tests (Vitest, Testing Library on jsdom) with the API mocked by MSW and sign-in by a fake gateway; no real server or Supabase | Haeul Yang |
| AI pipeline (`ai/`) | Menu extraction (retries, timeouts, response parsing), CLOVA OCR line rebuilding and hybrid extraction, the LLM matching layer and its vetoes, the offline regression check on 15 labeled menu photos, name cases with false-merge and false-split assertions, the mixed-menu report, the scoring scripts, and the AI CI check itself | Unit tests (pytest) with fake Gemini and CLOVA clients; evaluation runs on the held-out set (Section 4) | Jinwoo Park |

Test locations and naming:

- **Android JVM:** `android/app/src/test/java/com/zerotoone/bottlemap/`, mirroring the package of the code under test; files named `*Test.kt`
- **Android Compose UI (from I3):** `android/app/src/androidTest/java/com/zerotoone/bottlemap/`, run on the API 35 emulator
- **Backend:** `backend/tests/test_*.py`
- **Owner web:** `owner-web/src/**/*.test.ts(x)`, next to the code under test; screen tests render the whole app with `renderOwnerWeb`
- **AI pipeline:** `ai/<module>/test_*.py`, `ai/ci/test_*.py`

### 1.2 Policy for New Code

- The author of a feature or a fix writes or updates its tests and submits them in the same PR.
- A bug fix adds a regression test that fails without the fix.
- A change to the API contract updates the API spec and the backend tests in the same PR. The PR description states what the Android side must change, and the Android owner updates the Android tests.
- Tests never call external services: Gemini, CLOVA OCR, the NTS business check, Supabase, Google, or S3. Backend tests use the mock menu extractor and never call the Gemini API. Tests of Supabase token verification sign their own tokens with an ES256 key generated in the test and verify them against a fake JWKS, never against Supabase.
- Android unit tests and Compose UI tests never call a real server, including the deployed one. They use fake data that follows the API spec (`docs/frontend_backend_api_spec.md`), so they also work before the backend side is built.
- Owner web tests never call a real server or Supabase. The API is mocked with MSW, and a request with no mock fails the test (`onUnhandledFrame: "error"`); sign-in uses a fake gateway. A rule ported from the Android app names its Kotlin source in a comment, and its tests follow the Android tests where they exist.
- A PR that deletes or skips a test lowers `min_tests` or lists the skip in `allowed_skips` of that component's `test_policy.json` in the same PR, and says why in the PR description.
- New test cases are recorded in Section 3 in the format of Section 3.1, with the requirement they verify.

### 1.3 When Tests Run

| When | What runs | Where |
|---|---|---|
| Every PR that changes `backend/`, `ai/catalog/`, `eval/`, or the backend workflow | Backend tests with coverage on PostgreSQL 18, then a check of the test count and skips; on a PR, the report is posted as a PR comment listing tests the base has but the PR does not | GitHub Actions (`Backend CI/CD`) |
| Every push to `main` with the same paths | The same backend tests, then deployment to production only if they pass | GitHub Actions (`Backend CI/CD`) |
| After each deployment | `GET /health` must report the commit that was just deployed as its `version`; otherwise the deploy job fails | GitHub Actions (`Backend CI/CD`, `deploy` job) |
| Every Android-relevant PR open/update/reopen and `main` push | `lintDebug`, JVM unit tests with JaCoCo, the 70% JVM line coverage gate (2.1.1) and inventory/skip checks; a unified debug APK on PRs, or a deployed-server debug APK on `main`. No production services are called by tests | GitHub Actions (`Android CI`, same workflow) |
| Every Android-relevant PR open/update/reopen; manual dispatch available | Compose instrumentation on a Google APIs API 35 emulator, JaCoCo coverage and a separate test count/skip check | GitHub Actions (`Owner Compose UI CI`, `.github/workflows/owner-compose-ui-ci.yml`) |
| Every PR open/update/reopen and `main` push (AI-relevant paths detected in-job: `ai/**`, `eval/**`, `backend/app/matching/**`, `backend/app/extraction/**`, `backend/app/core/**`, the AI workflow); manual dispatch available | All `ai/` unit tests with coverage, then a check of the test count and skips (see 2.1). Offline: no API keys or network calls | GitHub Actions (`AI CI`) |
| Every PR open/update/reopen and `main` push (owner web paths detected in-job: `owner-web/**`, the owner web workflow); manual dispatch available | Typecheck, Vitest tests with coverage (fails below 80% statements, lines or functions, or 70% branches), and the production build. No real server or Supabase is called | GitHub Actions (`Owner web CI/CD`) |
| The same events when `owner-web/**` or the backend paths that shape the OpenAPI document change (`backend/app/**`, `backend/pyproject.toml`, `backend/uv.lock`, `backend/scripts/export_openapi.py`) | Regenerates `owner-web/src/api/schema.d.ts` from the backend and fails if it differs from the committed file | GitHub Actions (`Owner web CI/CD`, `API types up to date`) |
| Every `main` push that changes `owner-web/` | After the backend deployment has caught up, the tested build is uploaded to the server and the deployed page is checked | GitHub Actions (`Owner web CI/CD`, `deploy` job) |
| Every PR that changes `e2e/`, `owner-web/`, `backend/app/`, `backend/alembic/`, `backend/scripts/seed_catalog.py`, `ai/catalog/`, the backend lockfiles, or the E2E workflow; manual dispatch available | One browser test of the whole owner flow in Chromium (2.1.4, I5-P44) against the real API on a PostgreSQL 18 service container, with a local Supabase stand-in and the mock menu extractor. No secret is used and nothing is deployed | GitHub Actions (`Owner web E2E`, `.github/workflows/owner-web-e2e.yml`) |
| Before each demo | End-to-end owner flow (apply, approval, menu review and publish) and customer search and bar detail on Galaxy S22 and S23 with the build used in the demo | Manual |

### 1.4 Required Checks Before Merge

- Backend: for PRs that change the backend paths in 1.3, the `backend-tests` job must pass, including a total coverage of at least 98% for `backend/app`, with line and branch coverage combined into one number (`branch = true`, `fail_under = 98`). A failing run blocks deployment of `main`. It also fails when fewer tests run than `min_tests` in `backend/ci/test_policy.json` or a test is skipped that `allowed_skips` does not list. On a PR, the tests the base has but the PR does not are listed in the report but do not fail the run.
- Android: for Android-relevant PRs, `Android / changes`, `Android / lint`, `Android / unit tests`, and `Android / debug APK` must pass. From I3, `Owner Compose / changes` and `owner-compose-ui` must also pass when the UI workflow is applicable. JVM and instrumentation checks reject test counts below 396 and 94 respectively, or unapproved skips (`android/ci/test_policy.json`). From I5, `Android / unit tests` also fails when JVM source-line coverage is below 70% before rounding (`android/ci/coverage_policy.json`, I5-P29, 2.1.1). The `main` push instead builds `Android / deployed-server APK`.
- AI: for AI-relevant PRs, `AI / changes` and `AI / unit tests` must pass. `AI / unit tests` fails when a test fails, when fewer tests run than `min_tests` in `ai/ci/test_policy.json`, or when a test is skipped or xfailed without being listed there. Coverage is reported against the targets in 2.1 but does not fail the run.
- Owner web: for PRs that change `owner-web/`, `Owner web / changes` and `Owner web / typecheck, tests, build` must pass: the type check, every Vitest test, and the production build. For PRs that change `owner-web/` or the backend paths that shape the OpenAPI document (1.3), `Owner web / API types up to date` must also pass, so a backend API change cannot be merged without regenerating the owner web's types. From I5, the tests run with coverage and the job fails when statements, lines or functions fall below 80% or branches below 70% (`owner-web/vite.config.ts`, I5-P67). There is no test-count gate. `Owner web / browser E2E` (I5-P44) runs on the PRs listed in 1.3 but is not a required check: its workflow uses a path filter, so other PRs have no run.
- These checks are not enforced by GitHub: the professor-owned repository does not let the team configure Branch Protection. The team rule is **do not merge on a failed CI check**: a PR is merged only after its checks pass, and reviewers check this.
- Passing CI is not enough to merge: every PR also goes through the code review in 1.5.

### 1.5 Code Review

Every PR goes through the same steps before it is merged. Because a merge to `main` deploys the backend to production, review is the last check before a change reaches users.

1. The author branches from `main` and opens a PR filled in from the PR template.
2. CI runs the checks in 1.4.
3. Codex reviews the PR automatically on every push and leaves comments.
4. A team member other than the author reviews the PR and approves it.
5. The PR is squash-merged.

#### PR Template

The template (`.github/pull_request_template.md`) makes every PR answer the same questions, so the reviewer does not have to work them out from the diff.

| Section | What the author writes | Why |
|---|---|---|
| Task and why | The task ID, related PRs or issues, and why the change is needed | Ties the PR to the iteration plan |
| What changed | The main changes, by file or module | Gives the reviewer a map of the diff |
| Contract and scope | Exactly one of two blocks: **No contract change**, with what was not changed, or **Contract change**, with the spec sections updated, what the other side must change, and who confirmed it | Keeps FE, BE, and AI in sync: a change to an API path, field, error code, schema, or behavior the other side relies on must come with a spec update in `docs/` |
| Verification | The commands run and their results; for UI changes, the device check and screenshots; what could not be verified | Shows the change was tested, not only written |
| Notes for reviewers (optional) | What to look at closely, what was left out on purpose, follow-ups | Points the reviewer at the risky part |
| After merge | Manual steps after merging (secrets, server env, migrations, workflows), or "None" | Prevents a merged change from failing in production for a missing step |

A separate reviewer checklist was left out: what a reviewer checks is written once, in the AGENTS.md review guidelines below, for both the AI and human reviewers.

#### AI First-Pass Review (Codex)

Codex reviews every PR automatically whenever commits are pushed to it. Its instructions are the "Review guidelines" section of [`AGENTS.md`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/AGENTS.md#review-guidelines), the same file that holds the rules for AI coding agents, so the review checks code against the rules it was written under.

- **What it checks:** the PR description against the diff (the template is filled in, the "Contract and scope" block matches what the diff changes, and "After merge" lists any manual step); correctness and behavior that differs from the specs in `docs/`; the AGENTS.md rules (API conventions, Android, owner web, and backend notes, files that must never be committed); and tests that are deleted, skipped, or weakened without a reason.
- **What it does not check:** formatting or naming that matches the surrounding code. Lint and CI cover these.
- **Output:** one comment per finding on `file:line`, most severe first, with a concrete failure case. Findings it could not confirm are marked uncertain.
- **Risk areas:** when a PR touches auth and permissions, the database schema, deployment and CI, data deletion or bulk writes, matching, privacy, the FE/BE contract, or the agent and review rules, Codex also reports a P1 finding `Needs human review: <areas>`, even if the change looks correct. The paths for each area are listed in AGENTS.md.
- Codex only comments. It does not push commits, approve, or merge.

#### Human Review

- Every PR is approved by at least one team member other than the author before it is merged.
- A PR marked `Needs human review` is reviewed by the owner of each area it touches (see the owners in 1.1) before it is merged.
- The reviewer reads the Codex comments and resolves each one: fixed, or answered with why it does not apply.
- Like the CI checks in 1.4, these rules are not enforced by GitHub, because the team cannot configure Branch Protection on the professor-owned repository. They are team rules.

## 2. Unit & Integration Testing (from Iteration 2)

### 2.1 Plan

#### Frameworks

- **Android:** JUnit 4 (4.13.2) and `kotlinx-coroutines-test`, with in-memory fake sources and gateways. UI models and HTTP DTOs are checked with mapping assertions and Moshi deserialization tests; no MockK. From I4, Robolectric 4.17 with the Compose UI test library runs some Compose screens on the JVM (for example `UxV18ComposeTest`, at API 35 and 390 dp width). I2 had no coverage collector. From I3, JaCoCo reports JVM and API 35 Compose instrumentation coverage separately, with inventory and skip checks (`android/ci/`).
- **Backend:** pytest 9.1.1 and pytest-cov 7.1.0, with API tests through FastAPI's `TestClient` against a PostgreSQL 18 test database. A mock menu extractor, local photo storage in a temporary directory or a fake S3 client, Supabase tokens signed in the test, NTS and CLOVA OCR responses served by httpx `MockTransport`, and fake Gemini clients for the matching layers replace the external services.
- **AI:** pytest 9.1.1 and pytest-cov 7.1.0, with a fake Gemini client, CLOVA OCR responses from fixture files, a fake LLM for matching, and `time.sleep` replaced so retry tests do not wait.
- **Owner web:** Vitest 5 with jsdom, Testing Library (`@testing-library/react`, `user-event`, `jest-dom`), and MSW 3 for the API (`src/test/server.ts`; an unhandled request fails the test). Sign-in is replaced by `FakeGateway`, and screen tests render the whole app with `renderOwnerWeb`. TypeScript's type check (`tsc`) runs as a separate step. From I5, `@vitest/coverage-v8` measures coverage (2.1.4), and one browser E2E test uses Playwright with Chromium against the real API (2.1.4, I5-P44).

No test calls a real external service (Gemini, CLOVA OCR, NTS, Supabase, Google, Kakao, S3) or the deployed backend.

#### 2.1.1 Android

##### Iteration 5 JVM coverage criterion (I5-P29)

P29 adopts a JVM source-line coverage target of **at least 70%**. This replaces the absence of a numerical JVM gate from I3–I4. The I2 per-layer proposals below remain historical, diagnostic goals rather than additional gates.

| Item | I5 criterion |
|---|---|
| Numerator / denominator | JaCoCo `LINE` covered / (covered + missed), summed from the **sourcefile counters** in one JVM `report.xml` |
| Required result | **≥70% before rounding**; 69.999% fails even when the displayed value rounds to 70.00% |
| Included code | Every source file in AGP's debug JVM report except the explicit Compose presentation file list; this includes ViewModels, repositories, HTTP/auth adapters, DTOs, mappers, state, rules, persistence, debug fixtures, application entry points and theme tokens |
| Excluded code | Only the exact package/source paths in `android/ci/coverage_policy.json` (Compose screens and their shared presentation/navigation files). Helpers co-located in these presentation files follow the same source-file treatment as the I4 diagnostic table. **No whole UI package, repository, mock, DTO or ViewModel exclusion** |
| Mixed-file exception | `MapPlaceSearchViewModel.kt` contains a small `@Composable` factory but remains included in full because it owns ViewModel logic |
| Historical comparison | Report the unchanged-denominator **whole-app JVM** lines, branches and instructions beside the I5 included and excluded line counts; call it “I4-style whole app”, not the I5 gate |
| UI test evidence | Keep all existing Robolectric and API 35 Compose tests. Instrumentation remains a separate report with no numerical gate; never add or average the JVM and instrumentation percentages |
| Integrity / failures | Missing/empty reports, unmatched exclusions and XML/HTML counter disagreement fail. A below-target result writes `coverage-summary.json` before exiting unsuccessfully; CI uploads the HTML/XML artifact even on failure |

The exclusion list is explicit and reviewed in code; new screen files stay included until deliberately added. Generated/library code is handled by AGP's existing report scope, without adding a new blanket exclusion in this task. Existing minimum test counts and skip rules remain in force.

**Collection correction.** JVM tests do render some Compose screens through Robolectric. JaCoCo's default omits classes without a code-source location, which can leave Robolectric-executed app classes at zero. P29 enables `JacocoTaskExtension.isIncludeNoLocationClasses` for local unit tests and excludes `jdk.internal.*` from instrumentation (JDK internals are outside the app report). This corrects collection as well as adding tests. Therefore a coverage increase must not all be attributed to new tests, and the I4 historical results are preserved verbatim. API 35 instrumentation collection is unchanged.

**Reproduce the I5 check** (repository root; JDK 17 in CI, SDK 37, no live credentials):

```bash
./gradlew :app:createDebugUnitTestCoverageReport -PBOTTLEMAP_FIREBASE_ENABLED=false --no-daemon
python3 -m unittest discover -s android/ci -p 'test_*.py'
python3 android/ci/report_coverage.py android/app/build/reports/coverage/test/debug
python3 android/ci/check_test_report.py jvm
```

The original JaCoCo HTML/XML is retained under `android/app/build/reports/coverage/test/debug/`; `coverage-summary.json` adds exact included/excluded source counters and the gate verdict. Branch/instruction percentages and the old class-name groupings remain diagnostic. A green JVM run does not establish device permissions, real Google/Supabase/Kakao behavior or visual parity.

##### Coverage Goals by Architectural Layer

Proposed forward-looking goals as submitted in I2, not retrospectively achieved thresholds. Their I2 verification statuses are preserved below; I3 measurements are reported separately in 2.2.1.

| Architectural layer | Proposed line-coverage goal | Justification / verification status |
|---|---:|---|
| ViewModels (Search, Bar Detail, Nearby Bars, Map Discovery, Map Place Search, Auth) | ≥ 80% | Branching state transitions and error/retry paths; **not measured** (no coverage collector configured). |
| Mappers and DTO contract code | ≥ 85% | Deterministic contract parsing and conversions; **not measured**. |
| Android repositories / network adapters | ≥ 70% | Network boundaries to be isolated by fakes; **not measured**. |
| Jetpack Compose View / Kakao SDK UI | Excluded from JVM line-coverage target | UI behavior needs manual Galaxy S22/S23 checks (or later instrumentation); JVM tests do not validate rendering. |

These were proposed Android-only targets for the **next measured baseline**, pending team agreement. The I2 unit-test tasks checked correctness but did not generate a coverage percentage or JaCoCo screenshot, so no numeric actual/goal attainment is claimed for Iteration 2. I3-P47 provides the first measured baseline in 2.2.1; the class-name groupings are exploratory rather than approved per-layer coverage gates.

##### Scope & Exclusions

- **Included:** customer search state and mapping, published bar-menu detail, coordinate validation for map navigation, nearby-bar cards, map discovery and map place search, Google/Supabase authentication state, and DTO contract handling. From I3–I4, owner flows are included too: application input and business-verification checks, owner entry routing, bar and menu editing rules, menu-photo selection and upload retry, photo review (rules, ViewModel, local and server drafts, publication), and navigation contracts. Loading, Success, Empty, Error, and Retry are covered where they apply. All test doubles are local and deterministic.
- **Excluded from JVM tests:** generated `BuildConfig`, third-party SDK internals, pixel-level rendering on real devices, real device permissions, and emulator end-to-end runs. `UxV18ScreenshotTest` (PNG captures for design comparison) is excluded from every run unless `-PbmUxScreenshots=true` is set. A green debug APK build does not prove on-device login, map rendering, or end-to-end behavior.
- **Known contract discrepancy:** `SearchResultsViewModelTest.backendQueryValidationCodesReturnToInputWithoutRetry` treats `MISSING` as an editable invalid query, while API 3.10.5 treats a missing query parameter as an app bug (general error). No spec-aligned claim is made for that assertion; it is a follow-up frontend issue, not a reason to change the API contract.

##### Reproducible Commands

**Iteration 2 commands (historical).** Run at the repository root with Gradle Wrapper 9.5.1, JDK 17, AGP 9.3.1 and Android SDK 37. These commands refer to the two flavors used in I2 and are retained to reproduce the I2 results:

```bash
./gradlew :app:lintCustomerDebug :app:lintDeveloperDebug --no-daemon
./gradlew :app:testCustomerDebugUnitTest :app:testDeveloperDebugUnitTest --no-daemon
./gradlew :app:assembleCustomerDebug :app:assembleDeveloperDebug --no-daemon
```

The two flavors introduced in PR #53 were replaced by a **unified debug build** during I3. The former single-variant tasks of 2026-10-18 (`:app:testDebugUnitTest`, etc.) also predate the I2 flavor split. The original `Android CI` workflow and historical runs remain linked in 2.2.1.

**Iteration 3 commands (as of I3-P47, merged at `42f5710`; unchanged in Iteration 4; Iteration 5 changes below the commands).** Use the repository root, Gradle Wrapper 9.5.1, JDK 17 and Android SDK 37. CI uses Ubuntu 24.04. The following commands are the actual steps from `.github/workflows/android-ci.yml` and `.github/workflows/owner-compose-ui-ci.yml`; the Python helpers require Python 3 and only standard-library dependencies.

```bash
./gradlew :app:lintDebug -PBOTTLEMAP_FIREBASE_ENABLED=false --no-daemon
./gradlew :app:createDebugUnitTestCoverageReport -PBOTTLEMAP_FIREBASE_ENABLED=false --no-daemon
python3 -m unittest discover -s android/ci -p 'test_*.py'
python3 android/ci/report_coverage.py android/app/build/reports/coverage/test/debug
python3 android/ci/check_test_report.py jvm
./gradlew :app:assembleDebug --no-daemon
```

With a running Google APIs **API 35 x86_64 emulator** (CI uses the Pixel 2 profile, KVM and disabled animations):

```bash
./gradlew :app:createDebugAndroidTestCoverageReport -PBOTTLEMAP_ANDROID_TEST_COVERAGE=true --no-daemon
python3 android/ci/check_test_report.py instrumentation
python3 android/ci/report_coverage.py --kind instrumentation android/app/build/reports/coverage/androidTest/debug/connected
```

**Iteration 5 changes to the CI steps.** Lint and the JVM tests run with `-PBOTTLEMAP_FIREBASE_ENABLED=false`, so no Firebase code is built into them (I5-P17/P35). CI calls each Gradle task through `python3 android/ci/gradle_retry.py <task> ...`, which retries only when a dependency download was rate-limited (HTTP 429), never after a compile or test failure (I5-P29). `Owner Compose UI CI` caches a clean API 35 emulator snapshot and starts from it with `-no-snapshot-save`, so a tested app state is never saved into the snapshot. Both Android workflows no longer rerun when a draft PR is marked ready for review.

JVM and instrumentation JaCoCo HTML reports are generated under `android/app/build/reports/coverage/test/debug/` and `android/app/build/reports/coverage/androidTest/debug/connected/`. CI uploads `android-jvm-coverage` and `android-compose-coverage`, plus the JUnit reports. Both inventory checks use `android/ci/test_policy.json` (I3-P47 minima: 396 JVM tests and 94 instrumentation tests; no approved skips). Through I4 the coverage checks required valid, nonzero reports and enforced no numerical Android gate. The I5 JVM criterion above supersedes that policy; instrumentation still has no numerical gate. Tests use local fakes, do not need live credentials, and do not verify the deployed server. The deployed-server APK job uses repository secrets only after merge; it is a build check, not a live integration test. The design screenshots are opt-in and not part of CI: `./gradlew :app:testDebugUnitTest --tests '*UxV18ScreenshotTest*' -PbmUxScreenshots=true` (PNGs in `android/app/build/ux-screenshots/`).

#### 2.1.2 Backend

##### Coverage Goals by Architectural Layer

CI enforces one number: line and branch coverage of `backend/app` of at least 98%, compared at two decimals (`fail_under = 98`, `precision = 2`). The goals per layer below show where that coverage is expected to come from.

| Layer | Line + branch coverage goal | Why |
|---|---:|---|
| Routes, schemas, core (`app/api`, `app/schemas`, `app/core`) | 100% | Thin and contract-defining: every route, error code, and authentication path has a test. |
| Services (`app/services`) | ≥ 98% | Business rules; each error code in the API spec has a test. |
| Matching and extraction (`app/matching`, `app/extraction`) | ≥ 95% | Many rule branches; the cases that could cause a false merge are tested first. |
| Adapters (`app/adapters`) | ≥ 95% | External calls sit behind fakes; only the live call paths are left. |
| Whole backend (`backend/app`) | ≥ 98% (enforced) | CI fails below it, so a database test that is silently skipped is noticed. |

##### Scope & Exclusions

- **Included:** all of `backend/app`, and the scripts that have tests (`seed_catalog.py`, `reset_demo.py`, `reset_menu_imports.py`, `renormalize_aliases.py`, `rotate_business_number_keys.py`, `run_uat_inputs.py`).
- **Unit and integration.** Most backend tests are integration tests: they send HTTP requests through `TestClient` to the real routes, services and a PostgreSQL database built from the migrations, with only the external services replaced. Pure functions (normalization, the menu diff, matching rules) have unit tests.
- **Exercised on every run:** the Alembic migrations, because the test database is built from them.
- **Not covered by automated tests:** the real Gemini, CLOVA OCR, NTS, S3, and Supabase calls (behind interfaces; checked after deployment and in manual demos) and the deploy scripts.
- **Outside the per-layer goals:** `app/db` (engine settings used only in production).

##### Reproducible Commands

Run in `backend/`. Python 3.12 and `uv`; the database settings in `backend/.env` are described below.

```bash
uv sync
uv run --env-file .env pytest --cov
```

The `backend-tests` job of `Backend CI/CD` (`.github/workflows/backend-ci-cd.yml`) runs `uv sync --frozen` and `uv run --no-sync pytest -rs -o xfail_strict=true --cov --cov-report=term --cov-report=xml --junitxml=junit.xml` against a PostgreSQL 18 service container, writes the coverage table to the job summary, then checks the JUnit report against `backend/ci/test_policy.json` (`ci/check_test_report.py`). The `deploy` job runs only on `main` and only after `backend-tests` passes (`needs: backend-tests`).

**Local test database**

Database tests run against a separate PostgreSQL test database named by `POSTGRES_TEST_DATABASE` in `backend/.env` (same host and credentials as the app).

- The name must end with `_test`; otherwise the run stops. Each run drops and rebuilds the whole schema of that database from the Alembic migrations, so never point it at a development or production database.
- Each test runs inside a transaction that is rolled back, so tests do not affect each other.
- If `POSTGRES_TEST_DATABASE` is not set, the database tests are skipped without failing and the coverage falls below 98%. A local run counts as passing only when no database test was skipped.

#### 2.1.3 AI

##### Coverage Goals by Architectural Layer

Coverage is measured per module directory. The first four targets were set on 2026-10-20, before the new extraction tests were added; the `ai/regression` target was added in Iteration 4 with the regression check (I4-P6).

| Component | Line + branch coverage goal | Why |
|---|---:|---|
| `ai/match_llm` (LLM matching layer, vetoes) | ≥ 90% | Holds the matching decisions that can cause a false merge, so it is kept high. |
| `ai/ocr` (CLOVA calls, line rebuilding, hybrid extraction) | ≥ 55% | Core parsing is tested; the remaining code is the live API call path and command-line entry points. |
| `ai/eval` (scoring and labeling tools) | ≥ 55% | The scoring functions are tested; the labeling tools are mostly interactive scripts. |
| `ai/extract` (Gemini extraction) | ≥ 55% | Retry, timeout and parsing logic is tested with a fake client; the command-line entry point is not. |
| `ai/regression` (regression check, name cases, mixed-menu report; Iteration 4) | ≥ 90% | It is the check that fails a pull request when a change makes a correct line wrong or adds a false merge, so its own code must be tested. |

The code that runs on the server (`backend/app/extraction`, `backend/app/matching`) is covered by the backend target (98%), not by these goals.

##### Scope & Exclusions

- **Included:** the five directories above and the CI check (`ai/ci`). Each directory is a coverage source root, so a new module that no test imports is reported at 0% instead of being left out.
- **Excluded on purpose** (listed in `ai/ci/coveragerc`): test files, and 13 one-off experiment runners and report scripts that are run by hand (for example `ai/eval/e2e_report.py`, `ai/extract/run_experiment.py`). From Iteration 5 (PR #273), also the 12 hand-run I5 runners that call the model APIs or produce the experiment reports (for example `ai/eval/i5_category_run.py`, `ai/eval/i5_route_stage_check.py`); the I5 scripts that have tests stay measured (2.2.3).
- **Covered elsewhere:** `ai/catalog` is seed data, checked by the backend seed tests.
- **Live test:** `test_live_clova_call` calls the real CLOVA OCR API and runs only when CLOVA keys are set; CI does not set them.

##### Regression and Integration Checks (Iteration 4)

These checks run the server's own extraction and matching code (`backend/app/extraction`, `backend/app/matching`) offline, with recorded model answers, so they need no API key or photo and run in the `AI / unit tests` job on every pull request that touches AI or the server's matching code. The 15 photos are from the development bars (Iterations 1–2, `ai/regression/selection.json`), whose spellings the rules and aliases were made from, so they guard against regressions and are not an accuracy evaluation; the accuracy evaluation on the frozen set is in Section 4.

| Check (task) | What it runs | Pass condition |
|---|---|---|
| Extraction replay (I4-P6, `regression.py`) | The recorded Gemini answers of the 15 labeled photos (29 records) through the server's conversion code, scored with `ai/eval/score.py`, with pour sizes compared too | Every score equals `baseline.json` exactly; a difference means the schema, the conversion or the scorer changed |
| Rule matching (I4-P6, `regression.py`) | Every labeled line of the 15 photos through the server's rules (S1–S3) against the seed catalog, as deployed and with these bars' own menu spellings removed (`heldout`) | No correct line becomes wrong and no new false merge appears; a line may only get better |
| Name cases (I4-P19, `name_cases.py`) | Names made from the catalog: one bottle in Korean and English, with its ages and editions as menus write them | No false merge, no false split, no lost candidate, no confirmed name for an age the brand does not have; at least 95% of the names confirmed |
| Review states (I4-P24, `test_review_states.py`) | The stored review state of every line of the 15 photos | Only `confirmed` lines are stored as `exact_match`, and every confirmed line is the right product |
| Non-whisky lines (I4-P12, `test_line_categories.py`) | Prompt v2 categories on the recorded answers | A non-whisky line never reaches product matching |
| Incomplete-name guard (I4-P38, `guard_effect.py`) | The rules with and without the guard on the 836 development lines | The guard only takes confirmations away; its measured effect (6 lines, all correct, no false merge) is pinned |
| Mixed-menu report (I4-P25, `mixed_report.py`) | Every line of the 15 photos, whisky and non-whisky, in the recorded prompt v1 and v2 runs | Reported, not enforced: line recall, extra-line rate, price accuracy, duplicate-line rate, classification errors |

Two runners call the real APIs and are run by hand, not in CI: `ai/regression/run_extraction.py` makes new prompt v1/v2 records of the 15 photos (I4-P12), and `backend/scripts/run_uat_inputs.py` runs the six photo and PDF inputs of the UAT and reports name, price, latency and failure reason (I4-P30, #178).

**AI-owned server code.** The Iteration 4 AI code that runs on the server is tested in the backend tests and counted in the backend results (2.2.2). Every file uses fake CLOVA and Gemini clients:

| Area (task) | Test file |
|---|---|
| Prompt v2 categories, non-whisky lines kept out of matching (I4-P12) | `backend/tests/test_hybrid_v2_extraction.py` |
| PDF menus: text-layer and scanned pages, rotated, encrypted and cut-short files (I4-P13) | `backend/tests/test_pdf_extraction.py` |
| PDF limits: failed pages, model calls, retries and time per PDF (I4-P37) | `backend/tests/test_pdf_guards.py` |
| Linking guards: unverified product, incomplete name (I4-P18, P38) | `backend/tests/test_linking_guards.py` |
| Review states (I4-P24) | `backend/tests/test_review_state.py` |
| Matching rules S1–S3, with the Iteration 4 spellings (#158, I4-P18, #177) | `backend/tests/test_resolve_staged.py` |
| UAT input runner (I4-P30) | `backend/tests/test_run_uat_inputs.py` |

##### Reproducible Commands

Run at the repository root. Python 3.12 and `uv`; no environment variables or API keys are needed. These are the commands the `AI / unit tests` job runs (`.github/workflows/ai-ci.yml`):

```bash
uv venv .venv-ai --python 3.12
uv pip install --python .venv-ai -r ai/requirements.txt
.venv-ai/bin/python -m pytest ai -p no:cacheprovider -rs -o xfail_strict=true --cov --cov-config=ai/ci/coveragerc --cov-report=term --cov-report=json:ai-coverage.json --junitxml=ai-junit.xml
.venv-ai/bin/python ai/ci/check_test_report.py ai-junit.xml ai-coverage.json
```

The last command prints the test counts, skips, and coverage per component as Markdown, and exits with an error when tests were deleted or skipped. The output files are ignored by git.

#### 2.1.4 Owner web

The owner web (`owner-web/`, Iteration 4) is a React + Vite + TypeScript client of the same API as the app's owner screens.

##### Coverage Goals

Coverage was not collected in Iteration 4. From Iteration 5 (I5-P67), `@vitest/coverage-v8` measures `src/**/*.{ts,tsx}`, and CI fails below **80% statements, lines and functions and 70% branches** (`owner-web/vite.config.ts`). The targets were committed before the first measurement, so they state what the tests should reach rather than what they happened to reach. The results are in 2.2.4.

##### Scope & Exclusions

- **Included:** all of `owner-web/src`.
- **Excluded:** test files, the test helpers in `src/test/` (MSW server, fake sign-in gateway, render helpers), the generated API types (`*.d.ts`) and the entry point (`src/main.tsx`). Files that are hard to test in jsdom, such as the real Supabase client and the Kakao address search, stay in the measurement.
- **External dependencies:** the API is mocked with MSW and sign-in with `FakeGateway`. Tests never call a real server, Supabase or the Kakao address search.
- **Unit and integration.** Rules ported from the app (input checks, entry routing, error mapping) have unit tests. Screen tests render the whole app with `renderOwnerWeb`, so routing, the session, the API client and the screens run together against the mocked API; this is the owner web's integration test. The contract with the real backend is kept by the API type check, which regenerates `schema.d.ts` from the backend's OpenAPI document.

##### Reproducible Commands

Run in `owner-web/` with Node 22 (`owner-web/.nvmrc`); no environment variables or keys are needed. These are the steps of the `Owner web CI/CD` workflow (`.github/workflows/owner-web-ci-cd.yml`):

```bash
npm ci
npm run typecheck
npm run coverage   # Vitest with coverage; `npm test` runs the same tests without it
npm run build
```

The API type check needs the backend's dependencies (`uv sync` in `backend/`):

```bash
npm run gen:api
git diff --exit-code -- src/api/schema.d.ts
```

##### Browser E2E (I5-P44)

One Playwright test in `e2e/tests/owner-flow.spec.ts` runs the whole owner flow in Chromium, across the owner web, the operator dashboard `/admin/`, the API and the database:

1. A new owner signs in with "Google로 로그인" on `/owner/` and applies for a new bar (business details, cover photo, address, phones, menu photo).
2. The operator approves the application on `/admin/`.
3. The owner sets the bar's intro, default pour and regular hours, and adds a second bar photo.
4. The owner reviews the AI reading of the menu photo from the first import and publishes it.
5. The owner changes a published item's price and marks another sold out.

`GET /api/bars/{barId}/menu`, called as a guest, is checked before publishing, after publishing and after the edits.

- **Real:** the owner web build, `/admin/`, the API and its database, which is rebuilt from the migrations with the catalogue on each run and reset before each test. The database name must end with `_e2e` and its host must be local, or the scripts stop.
- **Replaced:** Supabase sign-in by a local stand-in that serves the sign-in endpoints and its own signing key; the NTS business check by an override that always matches; menu reading by the mock extractor; image storage by local files. All API keys are removed from the API's environment, and a request to any non-local host fails the test.
- **Not covered:** the certificate OCR photo path and the Kakao address search and map, which need keys.

Run in `e2e/` with Node 22, `uv` and a local PostgreSQL (create `bottlemap_e2e` once; see `e2e/README.md`):

```bash
npm ci
npm run typecheck
npm run e2e        # builds the owner web, prepares the database, runs the test
```

In CI (`Owner web E2E`), the database is a PostgreSQL 18 service container. When the test fails, the HTML report, the traces and the API request log are uploaded as `owner-web-e2e-report` for 7 days.

### 2.2 Results

#### 2.2.1 Android

##### Iteration 5 results (end of Iteration 5, 2026-12-04)

JVM results are from `main` `d7bc72d` (PR #272 merged), [Android CI #2184](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47319855117): lint, the JVM tests with coverage and the deployed-server APK passed. Instrumentation results are from the PR #272 head `3c9e41a`, [Owner Compose UI CI #1761](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47317101381); its Android code is the same as `d7bc72d`. The two collectors are separate, and their percentages must not be added or averaged.

| Component | Frameworks | Target | Actual | Date | Command / Report |
|---|---|---|---|---|---|
| **I5 JVM criterion** (60 Compose presentation files excluded, 2.1.1) | JUnit 4, Robolectric, JaCoCo | **≥ 70% lines (enforced)** | **76.32%** (9,174 / 12,020), **pass** | 2026-12-04 | `:app:createDebugUnitTestCoverageReport`, `android/ci/report_coverage.py`; [main run](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47319855117) |
| Excluded Compose presentation, JVM | Same | Diagnostic only | 22.36% (3,585 / 16,031) | 2026-12-04 | Same |
| Whole app, JVM (I4-style comparison) | Same | No whole-app goal | 45.49% lines (12,759 / 28,051); branches 38.26%; instructions 39.32% | 2026-12-04 | Same |
| ViewModel-related, JVM | JUnit 4, JaCoCo | Proposed ≥ 80% (I2) | 78.12% (1,871 / 2,395), below proposal | 2026-12-04 | Same run, exploratory class-name grouping |
| Mapper / DTO-related, JVM | JUnit 4, Moshi, JaCoCo | Proposed ≥ 85% (I2) | 92.69% (406 / 438), meets proposal | 2026-12-04 | Same |
| Repository / Source-related, JVM | Local fakes, JaCoCo | Proposed ≥ 70% (I2) | 70.21% (2,213 / 3,152), meets proposal | 2026-12-04 | Same |
| Whole app, Compose UI | Compose instrumentation, JaCoCo, API 35 | No numerical gate | 38.68% lines (10,850 / 28,051); branches 24.78% | 2026-12-04 | `:app:createDebugAndroidTestCoverageReport`; [PR run](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47317101381) |

![Android CI #2184 job summary: JVM coverage, the I5 criterion and the class-name grouping](docs/images/testing/android-i5-jvm-ci-summary-run2184.png)

![JaCoCo JVM report of Android CI #2184 (main, d7bc72d), from the android-jvm-coverage artifact](docs/images/testing/android-i5-jvm-jacoco.png)

![Owner Compose UI CI #1761 job summary: instrumentation test count and coverage](docs/images/testing/android-i5-compose-ci-summary-run1761.png)

The JaCoCo HTML report's `Cov.` columns are instruction and branch coverage; the line figures above come from the job summary and `coverage-summary.json` in the same artifact.

**Against the targets.** The I5 JVM line criterion is met (76.32% ≥ 70%). It is lower than the P29 local result of 78.16% because the included code grew from 9,370 to 12,020 lines with the Iteration 5 work. Two of the three I2 layer proposals are met for the first time; the ViewModel group is 1.88 points (about 45 lines) short. The I2 proposals are diagnostic, not gates (2.1.1).

**Test counts.** **971 JVM tests, 971 executed, 0 failed, 0 skipped** (minimum 396), and **148 instrumentation tests on the API 35 emulator, 0 failed, 0 skipped** (minimum 94, 17 test files). Both passed the inventory policy. Since Iteration 4 (699 JVM and 109 instrumentation tests), the new tests cover telemetry and its consent (events, search episodes, API errors, the analytics switch), the owner repositories against the HTTP API (P29), the all-bars cache and on-device nearby and search results, sold-out items in search and on the bar page, bar change requests and phone visibility, the problem report and privacy settings, the light theme and touch-target sizes, and the final check board and menu tabs. `UxV18ScreenshotTest` stays excluded unless `-PbmUxScreenshots=true` is set. These tests use local fakes; they do not verify the deployed server or a real device.

##### Iteration 5 local verification (I5-P29, 2026-11-29 KST)

Local Windows verification of the P29 changes, subsequently committed as [`0b6a9226`](https://github.com/snuhcs-course/swpp-2026-project-team-19/commit/0b6a9226a92bea0336f445ce8cc9f67dfd5f4b7b) on `feature/i5-p29-android-coverage` (base `df73ec94`); JDK 21, Gradle 9.5.1, SDK 37 and `-PBOTTLEMAP_FIREBASE_ENABLED=false`. This is **local evidence**, not GitHub Actions or a device check. Historical I3/I4 evidence below is unchanged.

| Scope | Covered / executable source lines | Line coverage |
|---|---:|---:|
| I5 JVM criterion (60 Compose presentation files excluded) | 7,324 / 9,370 | **78.16%** |
| Excluded Compose presentation (diagnostic) | 2,038 / 15,547 | **13.11%** |
| I4-style whole-app JVM denominator | 9,362 / 24,917 | **37.57%** |

The I5 line gate passes before rounding. The exploratory Repository/Source class-name group is still below its historical I2 proposal, so this is not a claim that every layer meets 70%. **823 JVM tests passed, 0 failed/errors and 0 skipped**, including 39 new tests in six classes; the existing inventory/skip check passed. **29 Android CI Python tests passed.** `:app:assembleDebug` passed on the final code. `:app:lintDebug`: **passed**. The final Gradle invocation used `--max-workers=2`. API 35 instrumentation and physical-device checks were not re-run for P29. No UI implementation changed.

**Diagnosis.** The initial local report counted 15,547 Compose presentation lines out of 24,943 total lines, with only 392 covered. Applying the explicit I5 exclusions gave **57.28% (5,382 / 9,396)**: removing UI alone was insufficient. Existing Robolectric-executed code such as `PendingReviewDraftStore` was also missing from collection. The initial build had Firebase enabled and the final build follows CI's disabled setting, so those exact denominators differ slightly. The improvement combines the new criterion, corrected collection and new tests; it is not solely a gain from adding tests.

**New tests:** `OwnerRepositoryTest` (7): auth retry/cancellation, menu versions and multipart/idempotency; `LiveOwnerScreenRepositoryTest` (10): account cache isolation, committed writes after failed refresh, menu identity/options, import mapping and operating dates; `LivePhotoReviewRepositoryTest` (7): offline restore, lost ACK, foreign CAS protection and size guards; `MenuUploadViewModelTest` (7): selection persistence, upload retry, polling and terminal failures; `ExtractionReviewViewModelTest` (5): load/apply/error states; `OwnerMenuPhotoStoreTest` (3): private copies, atomic rollback and EXIF orientation. No existing tests were removed, skipped or weakened.

Production constructors now accept test dependencies while keeping the same production defaults. The legacy draft cleanup also uses the injected account. Review should cover the auth/persistence seams and CI coverage policy; no FE/BE contract changed. The HTML/XML and `coverage-summary.json` remain under `android/app/build/reports/coverage/test/debug/` (ignored build artifacts).

The implementation is tracked in [PR #231](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/231). Subsequent GitHub Actions results are recorded in the PR checks separately from this revision-specific local verification table.

##### Test Run Information

All evidence below is GitHub-hosted Actions execution, not local-only YAML review.

| Date (KST) | Revision / event | Command or check | Result | Evidence |
|---|---|---|---|---|
| 2026-10-18 | `0ccfaf7` / PR #38 | `:app:lintDebug`, `:app:testDebugUnitTest`, `:app:assembleDebug` | All three passed; test/lint reports and debug APK uploaded | [Successful PR run #39052646147](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/39052646147) |
| 2026-10-18 | `4467a71` / isolated PR #40 | `:app:testDebugUnitTest` | Expected failure: 54 tests executed, 1 intentional `AssertionError`; lint and APK build passed | [Deliberate failure #39052068445](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/39052068445) |
| 2026-10-18 | `a0053aa` / PR #40 after removal | `:app:lintDebug`, `:app:testDebugUnitTest`, `:app:assembleDebug` | All three passed; test-only PR #40 closed without merge | [Restored run #39052354880](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/39052354880) |
| 2026-10-21 | `15cae69` / push to `main` (PR #53 merged) | Lint, unit tests, and debug APK of both flavors | All four Android jobs passed | [Run #144](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/39482416799) |
| 2026-11-05 | `2cff0f6` / PR #145, I3-P47 | Unified `lintDebug`, JVM JaCoCo, 396-test inventory check, debug APK | Passed; 396 JVM tests, 0 failed and 0 skipped; lint, debug build and report upload passed | [Android CI #42049735889](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/42049735889) |
| 2026-11-06 | `2cff0f6` / PR #145, I3-P47 | API 35 `createDebugAndroidTestCoverageReport`, 94-test inventory check | Passed; 94 Compose/instrumentation tests, 0 failed and 0 skipped; coverage and result artifacts uploaded | [Owner Compose UI CI #42049735892](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/42049735892) |
| 2026-11-06 | `42f5710` / push to `main` (PR #145 merged) | Unified lint, JVM JaCoCo, deployed-server debug APK | Passed; 396 JVM tests, 0 failed and 0 skipped; lint and signed deployed-server APK build passed | [Android CI #42051776745](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/42051776745) |
| 2026-11-18 | `097128f` / PR #188, I4-P43 (last Android PR of I4) | API 35 `createDebugAndroidTestCoverageReport`, 94-test inventory check | Passed; 109 Compose/instrumentation tests, 0 skipped; coverage and result artifacts uploaded | [Owner Compose UI CI #44159213543](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/44159213543) |
| 2026-11-18 | `2d47082` / push to `main` (PR #188 merged) | Unified lint, JVM JaCoCo, 396-test inventory check, debug and deployed-server APK | Passed; 699 JVM tests, 0 skipped; lint and deployed-server APK build passed | [Android CI #44161124050](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/44161124050) |
| 2026-12-04 | `3c9e41a` / PR #272, I5-A10 (latest Android PR, 2026-12-04) | API 35 `createDebugAndroidTestCoverageReport`, 94-test inventory check | Passed; 148 Compose/instrumentation tests, 0 skipped; coverage and result artifacts uploaded | [Owner Compose UI CI #1761](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47317101381) |
| 2026-12-04 | `d7bc72d` / push to `main` (PR #272 merged) | Unified lint, JVM JaCoCo with the 70% line gate, 396-test inventory check, deployed-server APK | Passed; 971 JVM tests, 0 skipped; I5 JVM criterion 76.32%; lint and deployed-server APK build passed | [Android CI #2184](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47319855117) |

No later Iteration 4 merge changed Android code, so `main` at the end of Iteration 4 (`d490865`) has the same Android code as `2d47082`.

##### Iteration 2 Manual Device Verification

The following results were **reported by Hojin Nam** from manual execution on a real Galaxy S23. They are not automated CI results; no screenshots, recording, or device log is attached to this record.

| Date | Device / OS | Build / revision | Environment | Reported result | Evidence |
|---|---|---|---|---|---|
| 2026-10-21 | Samsung Galaxy S23 / Android 16 | `developer` flavor, commit `15cae69` | Wi-Fi; production backend (`https://bottlemap.o-r.kr`) | **20 of 20 checked behaviors passed; no issue reported** | Manual checklist and execution details supplied by Hojin Nam (self-reported); external artifact not yet attached |

| Tested area | Checks | Result |
|---|---:|---|
| Customer Search — guest access, Korean/English query, result fields, distinct empty states, network-error Retry | 5 | 5/5 passed (reported) |
| Bar Detail & Maps — result-to-detail, complete menu/options, map and Back, address copy feedback, missing coordinates / load recovery | 5 | 5/5 passed (reported) |
| Nearby Discovery — location granted, card swipe and detail, marker and map, map search, location-denied fallback | 5 | 5/5 passed (reported) |
| Optional Google Login — guest access, successful Google sign-in, cancel, session restoration, logout | 5 | 5/5 passed (reported) |
| **Total** | **20** | **20/20 passed (reported)** |

**Scope and limitations:** Only the S23 was used; the Galaxy S22 was **not tested**. The checked APK was the **developer flavor**, not the separate customer flavor. Network was Wi-Fi and the target was the deployed production backend. This verifies the reported Android user journeys on one device/build only; it does not establish Galaxy S22 compatibility, customer-flavor device behavior, Android test coverage, or CI success for commit `15cae69`. The precise fault-injection method for network errors, missing coordinates, load failures, and denied-location paths was not recorded; these checks are documented as reported manual observations, not independent fault-injection evidence. There were no reported additional issues.

##### Coverage by Component

Required coverage collection is not yet configured. The following values are not coverage achievements.

| Component | Frameworks | Target | Actual | Date | Command / Report |
|---|---|---|---|---|---|
| Android ViewModel | JUnit 4 + coroutines-test | Proposed ≥80% | **Not measured** | 2026-10-18 | `:app:testDebugUnitTest`; [test artifact in run #39052646147](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/39052646147) |
| Android Mapper / DTO | JUnit 4 + Moshi | Proposed ≥85% | **Not measured** | 2026-10-18 | Same run; no JaCoCo coverage report |
| Android Repository / network | Local fake sources | Proposed ≥70% | **Not measured** | 2026-10-18 | Same run; integration / line coverage pending |

No coverage screenshots or numerical pass-against-threshold judgments can be supplied without a coverage report. This limitation must be addressed before claiming a complete coverage-goal result for Iteration 2.

**Iteration 4 (2026-11-18).** JVM coverage is from merged commit `2d47082`, [Android CI #44161124050](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/44161124050); Compose instrumentation is from PR #188 head `097128f`, [Owner Compose UI CI #44159213543](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/44159213543), squash-merged as `2d47082`. As in I3, the two collectors are separate and their percentages must **not** be added or averaged. The figures below are the CI job summaries, with the same exploratory class-name grouping as I3.

| Component | Frameworks | Target | Actual | Date | Command / Report |
|---|---|---|---|---|---|
| Android whole app, JVM | JUnit 4, Robolectric, JaCoCo | No whole-app JVM goal | **21.51%** lines (5,200 / 24,172); branches 23.37% | 2026-11-18 | `:app:createDebugUnitTestCoverageReport`; [main run](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/44161124050) |
| ViewModel-related, JVM | JUnit 4, JaCoCo | Proposed ≥80% | **54.50%** (1,181 / 2,167), below proposal | 2026-11-18 | Same run, exploratory class-name grouping |
| Mapper / DTO-related, JVM | JUnit 4, Moshi, JaCoCo | Proposed ≥85% | **65.19%** (264 / 405), below proposal | 2026-11-18 | Same |
| Repository / Source-related, JVM | Local fakes, JaCoCo | Proposed ≥70% | **30.48%** (880 / 2,887), below proposal | 2026-11-18 | Same |
| Android whole app, Compose UI | Compose instrumentation, JaCoCo, API 35 | No approved UI percentage goal | **29.48%** lines (7,127 / 24,172); branches 19.79% | 2026-11-18 | `:app:createDebugAndroidTestCoverageReport`; [PR run](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/44159213543) |
| ViewModel-related, Compose UI | Instrumentation, JaCoCo | No UI layer target | **7.57%** (164 / 2,167) | 2026-11-18 | Same run, exploratory class-name grouping |
| Mapper / DTO-related, Compose UI | Instrumentation, JaCoCo | No UI layer target | **0.00%** (0 / 405) | 2026-11-18 | Same |
| Repository / Source-related, Compose UI | Instrumentation, JaCoCo | No UI layer target | **14.62%** (422 / 2,887) | 2026-11-18 | Same |

None of the three proposed JVM goals is met. Reaching them would take about 550 more covered lines in the ViewModel group, 81 in the Mapper/DTO group and 1,141 in the Repository/Source group. The denominator grew from 18,690 to 24,172 lines with the I4 owner screens.

**Where the lines are.** The same two runs, regrouped by source file from the `report.xml` in the `android-jvm-coverage` and `android-compose-coverage` artifacts; the totals equal the job summaries. A file that contains a `@Composable` function counts as a Compose UI file, so small rule functions inside a screen file are counted with the screens.

| Code (by source file) | Files | Lines | JVM | Compose UI (API 35) |
|---|---:|---:|---:|---:|
| Compose UI files (contain `@Composable`) | 57 | 14,769 | 2.1% | 37.7% |
| ViewModels | 9 | 2,093 | 59.5% | 8.7% |
| UI logic without `@Composable` (rules, mappers, state) | 15 | 1,519 | 65.5% | 35.6% |
| `data/owner` (including review) | 18 | 3,569 | 50.7% | 18.1% |
| `data` (customer, map, device) | 16 | 792 | 32.5% | 0.0% |
| `network` | 7 | 539 | 59.6% | 1.5% |
| `navigation` | 4 | 655 | 12.4% | 11.9% |
| Other (debug-only mock data, inlined library code, root) | | 236 | | |
| **All code except Compose UI files** | | **9,403** | **52.1%** | 16.5% |
| **Whole app** | | **24,172** | **21.51%** | **29.48%** |

Compose UI files are 61% of the denominator. JVM tests barely render them (2.1%), while the API 35 tests cover 37.7% of them, so the low whole-app JVM figure comes mostly from what is counted. Without the UI files, JVM tests cover 52.1% of the code. The largest gap outside the UI is the two repositories that call the live API: `LiveOwnerScreenRepository.kt` (45 / 981 lines, 4.6%) and `LivePhotoReviewRepository.kt` (35 / 655 lines, 5.3%) have no direct tests, and they hold 1,556 of the 1,758 uncovered lines in `data/owner`. The owner tests exercise the local mock repository (`LocalOwnerMockRepository`, 63 tests) instead.

**Iteration 3 measured baseline (I3-P47, 2026-11-06).** JaCoCo was added in PR #144 and reused in P47. JVM coverage is from merged commit `42f5710`, [Android CI #42051776745](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/42051776745); Compose instrumentation is from PR #145 head `2cff0f6`, [Owner Compose UI CI #42049735892](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/42049735892), whose test changes were squash-merged at `42f5710`. The same code was tested, but the two collectors are separate and their percentages must **not** be added or averaged.

| Component | Frameworks | Target | Actual | Date | Command / Report |
|---|---|---|---|---|---|
| Android whole app, JVM | JUnit 4, JaCoCo | No whole-app JVM goal | **15.00%** lines (2,804 / 18,690); branches 17.97% | 2026-11-06 | `:app:createDebugUnitTestCoverageReport`; [main run](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/42051776745) |
| ViewModel-related, JVM | JUnit 4, JaCoCo | Proposed ≥80% | **39.37%** (539 / 1,369), below proposal | 2026-11-06 | Same run, exploratory class-name grouping |
| Mapper / DTO-related, JVM | JUnit 4, Moshi, JaCoCo | Proposed ≥85% | **59.90%** (230 / 384), below proposal | 2026-11-06 | Same run, exploratory class-name grouping |
| Repository / Source-related, JVM | Local fakes, JaCoCo | Proposed ≥70% | **34.80%** (728 / 2,092), below proposal | 2026-11-06 | Same run, exploratory class-name grouping |
| Android whole app, Compose UI | Compose instrumentation, JaCoCo, API 35 | No approved UI percentage goal | **28.57%** lines (5,340 / 18,690); branches 22.21% | 2026-11-06 | `:app:createDebugAndroidTestCoverageReport`; [PR run](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/42049735892) |
| ViewModel-related, Compose UI | Instrumentation, JaCoCo | No UI layer target | **1.83%** (25 / 1,369) | 2026-11-06 | Same run, exploratory class-name grouping |
| Mapper / DTO-related, Compose UI | Instrumentation, JaCoCo | No UI layer target | **0.00%** (0 / 384) | 2026-11-06 | Same run, exploratory class-name grouping |
| Repository / Source-related, Compose UI | Instrumentation, JaCoCo | No UI layer target | **18.83%** (394 / 2,092) | 2026-11-06 | Same run, exploratory class-name grouping |

![I3-P47 Android JVM JaCoCo report (main, 42f5710)](docs/images/testing/android-p47-jvm-jacoco.png)

![I3-P47 Android Compose/API 35 JaCoCo report (PR #145, 2cff0f6)](docs/images/testing/android-p47-compose-jacoco.png)

The images are rendered from the original JaCoCo HTML report artifacts of the cited CI runs; the GitHub Actions job summaries give the unrounded line and branch percentages above. The HTML screenshot's `Cov.` column is **instruction coverage**, not line coverage. The component groupings in the CI summary use class-name heuristics, not an architecture-enforced classification or an approved coverage gate. None of the three proposed JVM layer goals is met on these exploratory figures. The whole-app JVM denominator includes compiled Compose/UI classes that JVM tests do not render; the first measured baseline therefore exposes gaps rather than proving a coverage target was achieved. Further targeted state and repository tests, UI instrumentation and a team-approved layer classification would be needed before a formal goal verdict. No production Backend/AI call, permission flow or real-device end-to-end behavior is covered by the local fake tests.

##### Test Counts & Known Failures

110 local JVM tests in 14 `*Test.kt` files, all passing for each flavor. Run #144 passed at `15cae69`; the counts below are from a local run of the same Android code. The first baseline (PR #38, 2026-10-18) had 53 tests in 8 files; PR #53 added the nearby and map tests and removed the owner review-mapping test. No failing test was retained. The isolated deliberate-failure run had 54 tests, 1 expected failed assertion; after removing that file the green baseline was restored. Tests that require actual Kakao map rendering, Google account selection, Supabase integration, and Galaxy S22/S23 end-to-end execution are **not covered by this CI**. Separate reported Galaxy S23 manual checks are recorded above; Galaxy S22 and the customer-flavor APK remain unverified.

| Android test area | Test files | Tests | CI result |
|---|---:|---:|---|
| Customer search (mapping and ViewModel) | 2 | 17 | Passed |
| Bar detail, menu DTO and map target | 3 | 17 | Passed |
| Nearby bars and map (nearby cards, map discovery, map place search, their DTOs and repositories) | 7 | 58 | Passed |
| Auth / session and current-user DTO | 2 | 18 | Passed |
| **Android total** | **14** | **110** | **110 passed, 0 failed (each flavor)** |

I2-P38 demonstrates **failure detection and recovery**, but NOT automatic Merge blocking. No fixed test case was deleted to obtain the final pass. The temporary `IntentionalCiFailureTest.kt` was on isolated PR #40 only and was removed before that PR was closed.

**I4 test inventory (2026-11-18).** The JVM workflow at `2d47082` ran **699 tests from 75 files** (51 files in I3) with 0 failures, errors or skips; `UxV18ScreenshotTest` (3 tests) is excluded unless `-PbmUxScreenshots=true` is set. The PR #188 API 35 workflow ran **109 instrumentation tests in 13 files** (94 tests in 10 files in I3). Both passed the inventory policy.

| I4 Android JVM test area | Test files | Tests | CI result |
|---|---:|---:|---|
| Customer search, popular list, bar detail, map and nearby bars | 22 | 139 | Passed |
| Sign-in, session and current user | 3 | 22 | Passed |
| Owner application: input checks, business check, phone input, reapplication, entry routing | 11 | 53 | Passed |
| Owner bar management and manual menu editing (rules, catalog match, local repository) | 12 | 144 | Passed |
| Menu photo selection, camera capture and upload retry | 5 | 43 | Passed |
| Photo review and publication (rules, ViewModel, local and server drafts, mapping) | 15 | 267 | Passed |
| Navigation, shared components and Robolectric UX screens | 7 | 31 | Passed |
| **Android JVM total** | **75** | **699** | **699 passed, 0 failed** |

New instrumentation files in I4: `BarCopyFeedbackComposeTest` (2), `OwnerUxConsistencyComposeTest` (8) and `PhotoReviewPublicationLoadingComposeTest` (1); the owner manual menu, bar editor and photo review Compose tests grew. These tests use local fakes; they do not verify the deployed server or a real device.

**I3-P47 test inventory and known limitations.** At the merged commit `42f5710`, the JVM workflow reported **396 executed tests in 51 JUnit XML files** with 0 failures, errors or skips; the PR #145 API 35 workflow reported **94 executed instrumentation tests in one JUnit XML file** with 0 failures, errors or skips. Both passed the checked-in inventory/skip policies. The instrumented count grew from 93 (PR #144) to 94 after adding one test, `OwnerPhotoStage8ComposeTest.ownerFlowRequiresExplicitPublishBeforeShowingSavedSuccess`, which verifies that completing review does not publish a menu, and that a deliberate Publish action produces the done screen and one customer-visible item in the **mock** preview. Earlier owner tests for photo selection, validation, retry, catalog and review are retained. PR #145 also raised the instrumentation inventory minimum from 93 to 94; Codex flagged the CI policy edit for human review. The PR was merged at `42f5710`; this does not establish a live server or real-device owner journey.

| I3 Android test suite | Executed | Failed | Errors | Skipped | Evidence |
|---|---:|---:|---:|---:|---|
| Unified JVM unit tests | 396 | 0 | 0 | 0 | [Main Android CI](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/42051776745) |
| API 35 Compose instrumentation | 94 | 0 | 0 | 0 | [PR #145 Owner Compose UI CI](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/42049735892) |

#### 2.2.2 Backend

##### Test Run Information

All runs are GitHub-hosted `Backend CI/CD` runs. The table keeps a pull-request run, the runs that show a failure being caught, and the latest `main` run; it is updated when this document is revised, not on every merge. The two failures come from Draft PR #56, a test-only branch that was closed without merging.

| Date (KST) | Revision / event | Command or check | Result | Evidence |
|---|---|---|---|---|
| 2026-10-21 | `de65a6f` / PR #54 | `backend-tests` | 902 passed, coverage 98.95%; `deploy` skipped (pull request) | [Run #48](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/39468927170) |
| 2026-10-21 | `95342b7` / Draft PR #56 | `backend-tests` | Expected failure: one deliberately failing test failed, 902 passed; `deploy` did not run | [Run #52](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/39542929435) |
| 2026-10-21 | `50286db` / Draft PR #56 | `backend-tests` | Expected failure: all 902 tests passed, but coverage was 97.60%, under 98%; `deploy` did not run | [Run #54](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/39553703145) |
| 2026-10-23 | `9f71adc` / push to `main` (PR #60 merged) | `backend-tests`, then `deploy` | 918 passed, coverage 98.95%; deployed, and `/health` reported the new commit | [Run #62](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/39949819819) |
| 2026-11-06 | `42f5710` / manual run on `main` (after PR #145) | `backend-tests`, then `deploy` | 2503 passed, 0 failed, 0 skipped (minimum 1602), coverage 99.62%; deployed | [Run #141](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/42192782080) |
| 2026-11-20 | `d490865` / push to `main` (PR #195 merged, end of Iteration 4) | `backend-tests`, then `deploy` | 3158 passed, 0 failed, 0 skipped (minimum 2578), coverage 99.74%; deployed | [Backend CI/CD run](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/44704071456) |
| 2026-12-04 | `38e9144` / push to `main` (PR #265 merged, I5-P49) | `backend-tests`, then `deploy` | 3988 passed, 0 failed, 0 skipped (minimum 2578), coverage 99.80%; deployed | [Backend CI/CD run #389](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47161625085) |

No backend path changed on `main` after `38e9144` up to `d7bc72d` (2026-12-04), so run #389 is the backend of the Iteration 5 build.

A failing `backend-tests` job marks the PR check as failed. On `main`, the same failure would also stop the deployment, because `deploy` needs `backend-tests`. The coverage check compares the total at two decimals (PR #57).

##### Coverage by Component

**Iteration 5 (2026-12-04, `38e9144`).** The total is from [run #389](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47161625085); the layers were measured locally with the commands in 2.1 on the same backend code, and the totals match that run (3988 tests, 99.80%).

| Component | Frameworks | Target | Actual | Date | Command / Report |
|---|---|---|---|---|---|
| Routes (`app/api`) | pytest, pytest-cov | 100% | 100% | 2026-12-04 | `pytest --cov` |
| Schemas and core (`app/schemas`, `app/core`) | pytest, pytest-cov | 100% | 100% | 2026-12-04 | Same |
| Services (`app/services`) | pytest, pytest-cov | 98% | 99.96% | 2026-12-04 | Same |
| Matching (`app/matching`) | pytest, pytest-cov | 95% | 99.20% | 2026-12-04 | Same |
| Extraction (`app/extraction`) | pytest, pytest-cov | 95% | 99.93% | 2026-12-04 | Same |
| Adapters (`app/adapters`) | pytest, pytest-cov | 95% | 99.82% | 2026-12-04 | Same |
| **Whole backend (`backend/app`)** | pytest, pytest-cov | **98% (enforced)** | **99.80%** | 2026-12-04 | `pytest --cov`; CI enforces it in every `backend-tests` run |

![Backend CI/CD run #389 job summary: 3988 tests, the files below 100% and the total of 99.80%](docs/images/testing/backend-i5-ci-summary-run389.png)

All layers meet their goals. The job summary lists only the 8 files below 100%; the other 169 are fully covered. `app/matching` is still the lowest: 19 of 2,384 lines and branches, in `staged.py`, `resolve.py` and `memory_catalog.py`. The other misses are one line each in `adapters/storage.py` and `extraction/gemini.py` (the `MENU_EXTRACTOR=gemini` path) and one branch each in `services/catalog_search.py` and `services/menu_import_upload.py`. The privacy page added in Iteration 5 (`app/privacy`), outside the layer goals, is at 100%. `app/db/session.py` (76.47%) still holds only the production engine settings.

**Iteration 4 (2026-11-20, `d490865`).** Measured locally with the commands in 2.1 at the commit of the I4 run above; the totals match that run (3158 tests, 99.74%).

| Component | Frameworks | Target | Actual | Date | Command / Report |
|---|---|---|---|---|---|
| Routes (`app/api`) | pytest, pytest-cov | 100% | 100% | 2026-11-20 | `pytest --cov` |
| Schemas and core (`app/schemas`, `app/core`) | pytest, pytest-cov | 100% | 100% | 2026-11-20 | Same |
| Services (`app/services`) | pytest, pytest-cov | 98% | 99.96% | 2026-11-20 | Same |
| Matching (`app/matching`) | pytest, pytest-cov | 95% | 99.18% | 2026-11-20 | Same |
| Extraction (`app/extraction`) | pytest, pytest-cov | 95% | 99.69% | 2026-11-20 | Same |
| Adapters (`app/adapters`) | pytest, pytest-cov | 95% | 99.79% | 2026-11-20 | Same |
| **Whole backend (`backend/app`)** | pytest, pytest-cov | **98% (enforced)** | **99.74%** | 2026-11-20 | `pytest --cov`; CI enforces it in every `backend-tests` run |

All layers meet their goals. `app/matching` is still the lowest: 19 of 2,330 lines and branches, in `staged.py`, `resolve.py` and `memory_catalog.py`. The modules added in Iteration 4 outside the layer goals, the owner web and dashboard pages (`app/owner_web`, `app/admin`, `app/web_pages.py`), are at 100%. `app/db/session.py` (70.59%) still holds only the production engine settings.

**Iteration 3 (2026-11-06).** Measured with the commands in 2.1 at `f123ccc5`, the latest `main` then. The backend code is the same as in run #141 (`42f5710`), and the totals match it (2503 tests, 99.62%).

| Component | Frameworks | Target | Actual | Date | Command / Report |
|---|---|---|---|---|---|
| Routes (`app/api`) | pytest, pytest-cov | 100% | 100% | 2026-11-06 | `pytest --cov` |
| Schemas and core (`app/schemas`, `app/core`) | pytest, pytest-cov | 100% | 100% | 2026-11-06 | Same |
| Services (`app/services`) | pytest, pytest-cov | 98% | 99.84% | 2026-11-06 | Same |
| Matching (`app/matching`) | pytest, pytest-cov | 95% | 99.03% | 2026-11-06 | Same |
| Extraction (`app/extraction`) | pytest, pytest-cov | 95% | 99.35% | 2026-11-06 | Same |
| Adapters (`app/adapters`) | pytest, pytest-cov | 95% | 99.71% | 2026-11-06 | Same |
| **Whole backend (`backend/app`)** | pytest, pytest-cov | **98% (enforced)** | **99.62%** | 2026-11-06 | `pytest --cov`; CI enforces it in every `backend-tests` run |

All layers met their goals. `app/matching` was the lowest: 18 of 1,848 lines and branches, mostly rare branches in `staged.py` and `resolve.py`. Outside the goals, `app/db/session.py` (70.59%) holds the production engine settings.

##### Test Counts & Known Failures

**Iteration 5 (2026-12-04, `38e9144`): 3988 tests in 140 files, all passing in run #389.** Since Iteration 4, I5 added 23 test files: bar change requests and their operator review, bar closure and reopening, hiding a bar's phone and showing the owner's contact phone with their consent, the all-bars list, the OpenRouter extraction route with its circuit breaker and daily paid-photo budget, PDF pages through that route, the daily menu-photo limit per account, the AI switch (`MENU_EXTRACTOR=off`), the facing-page edge guard, menu categories (non-whisky types), accepted ages, concurrent extractions, adding menu photos to a bar that already has a menu, the Discord notices to operators, the privacy page, the request log and its statistics script, and the deploy script and watchdog.

| Backend test area | Test files | Tests | CI result |
|---|---:|---:|---|
| Authentication and permissions (Supabase tokens, temporary login, `/api/me` and `PATCH /api/me`, owner access, the permission table of every route) | 9 | 638 | Passed |
| Customer search and bars (product search, aliases, nearby bars, map area, all bars, bar names, bar menu and sold-out items, popular products, search counts, similar products) | 15 | 477 | Passed |
| Owner onboarding and bar management (owner applications and their review, the NTS check, certificate OCR, business number encryption, bar info, change requests, closure, phones, hours and closures, bar photos, owner removal, daily limits and their reset) | 28 | 879 | Passed |
| Menu import, review, publishing, and editing (upload, the daily photo limit, the AI switch, processing, cancel, recovery, adding photos to an existing menu, review, apply, draft diff, menu categories, menu edit and its concurrency, menu checks, unlinked items, catalog search) | 35 | 647 | Passed |
| Extraction and storage (Gemini, hybrid with CLOVA OCR, prompt v2, the OpenRouter route and its budget, the edge guard, menu types, PDF menus and their limits, concurrency, photo storage) | 14 | 526 | Passed |
| Matching and normalization (exact alias, rules S1–S3, accepted ages, catalog lookups, alias renormalization, the LLM layer, the tool-calling layer, embedding candidates, linking guards, review states) | 18 | 530 | Passed |
| Platform and scripts (errors, OpenAPI, access and request logs, request statistics, health, settings, admin dashboard, Discord notices, owner web serving, the privacy page, CI test report, seed, reset, key rotation and UAT input scripts, deploy files, the deploy script and watchdog) | 21 | 291 | Passed |
| **Backend total** | **140** | **3988** | **3988 passed, 0 failed** |

Each file is counted in one area; the new files were put in the closest one. `min_tests` in `backend/ci/test_policy.json` is still 2578; the run's report says it can be raised to 3988.

**Iteration 4 (2026-11-20, `d490865`): 3158 tests in 117 files, all passing in the I4 run above.** Since Iteration 3, I4 added 26 test files: rematching after a name edit, server review drafts, unlinked menu items and their operator linking, the operator menu check list, business number encryption and key rotation, owner application warnings, the daily-limit reset API, the owner web serving at `/owner/`, PDF menus, prompt v2 extraction, the linking guards and review states, and the UAT input runner.

| Backend test area | Test files | Tests | CI result |
|---|---:|---:|---|
| Authentication and permissions (Supabase tokens, temporary login, `/api/me` and `PATCH /api/me`, owner access, the permission table of every route) | 9 | 549 | Passed |
| Customer search and bars (product search, aliases, nearby bars, map area, bar names, bar menu, popular products, search counts, similar products) | 14 | 421 | Passed |
| Owner onboarding and bar management (owner applications and their review, the NTS check, certificate OCR, business number encryption, bar info, hours and closures, bar photos, owner removal, daily limits and their reset) | 23 | 663 | Passed |
| Menu import, review, publishing, and editing (upload, processing, cancel, recovery, review, apply, draft diff, menu edit and its concurrency, menu checks, unlinked items, catalog search) | 29 | 561 | Passed |
| Extraction and storage (Gemini, hybrid with CLOVA OCR, prompt v2, PDF menus and their limits, response parsing, photo storage) | 8 | 284 | Passed |
| Matching and normalization (exact alias, rules S1–S3, catalog lookups, alias renormalization, the LLM layer, the tool-calling layer, embedding candidates, linking guards, review states) | 18 | 477 | Passed |
| Platform and scripts (errors, OpenAPI, access log, health, settings, admin dashboard, owner web serving, CI test report, seed, reset, key rotation and UAT input scripts, deploy files) | 16 | 203 | Passed |
| **Backend total** | **117** | **3158** | **3158 passed, 0 failed** |

**Iteration 3 (2026-11-06):** 2503 tests in 91 files, all passing in run #141. Since version 1.4 (918 tests), I3 added owner onboarding and bar management, menu editing and import recovery, and the LLM, tool-calling and embedding matching layers.

| Backend test area | Test files | Tests | CI result |
|---|---:|---:|---|
| Authentication and permissions (Supabase tokens, temporary login, `/api/me` and `PATCH /api/me`, owner access, the permission table of every route) | 9 | 511 | Passed |
| Customer search and bars (product search, aliases, nearby bars, map area, bar names, bar menu, popular products, search counts, similar products) | 14 | 421 | Passed |
| Owner onboarding and bar management (owner applications and their review, the NTS check, certificate OCR, bar info, hours and closures, bar photos, owner removal, daily limits) | 18 | 571 | Passed |
| Menu import, review, publishing, and editing (upload, processing, cancel, recovery, review, apply, draft diff, menu edit and its concurrency, catalog search) | 19 | 383 | Passed |
| Extraction and storage (Gemini, hybrid with CLOVA OCR, response parsing, photo storage) | 5 | 159 | Passed |
| Matching and normalization (exact alias, rules S1–S3, catalog lookups, alias renormalization, the LLM layer, the tool-calling layer, embedding candidates) | 14 | 327 | Passed |
| Platform and scripts (errors, OpenAPI, access log, health, settings, admin dashboard, CI test report, seed and reset scripts, deploy files) | 12 | 131 | Passed |
| **Backend total** | **91** | **2503** | **2503 passed, 0 failed** |

No test is skipped when `POSTGRES_TEST_DATABASE` is set, as it is in CI.

Known slow runs: from PR #37 until PR #59, the test step sometimes took 5–14 minutes instead of about 1, stalling in `test_search_catalog_aliases.py`. Autovacuum could leave the catalog tables with a row estimate of 0, so PostgreSQL planned the alias searches as full scans. PR #59 runs `ANALYZE` after seeding the catalog in that test. No test failed because of it, but one PR run was cancelled and run again.

#### 2.2.3 AI

##### Test Run Information

| Date (KST) | Revision / event | Command or check | Result | Evidence |
|---|---|---|---|---|
| 2026-10-21 | `3690b8b` / push to `main` (PR #55, catalog seed change) | `AI / unit tests` (commands in 2.1) | 141 tests: 140 passed, 0 failed, 1 skipped (allowed); check passed | [AI CI run #52](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/39471856310) |
| 2026-11-05 | `54368b4` / `main` at the end of Iteration 3 | The CI commands in 2.1 (`pytest ai … --cov`, then `ai/ci/check_test_report.py`), run locally on Python 3.13 with no API keys | **253 tests: 252 passed, 0 failed, 1 skipped (allowed); check passed** | Local run (same commands and `min_tests` 141 as CI) |
| 2026-11-18 | `3649140a` / push to `main` (PR #193, I4-P46) | `AI / unit tests` (commands in 2.1) | Passed; `min_tests` is 381 | [AI CI run #1856](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/44262343991) |
| 2026-11-20 | `d490865` / `main` at the end of Iteration 4 (no AI-relevant path changed since `3649140a`) | The CI commands in 2.1, run locally on Python 3.12 with no API keys | **381 tests: 380 passed, 0 failed, 1 skipped (allowed); check passed** | Local run (same commands and `min_tests` 381 as CI) |
| 2026-12-04 | `d7bc72d` / manual run on `main` (end of Iteration 5) | `AI / unit tests` (commands in 2.1) | **454 tests: 453 passed, 0 failed, 1 skipped (allowed); check passed** (`min_tests` 381) | [AI CI run #2121](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47333912372); a local run of the same commands on the same commit gave the same counts |
| 2026-12-04 | `53b051e` / push to `main` (PR #273 merged: the 12 hand-run I5 scripts left out of coverage) | `AI / unit tests` (commands in 2.1) | **454 tests: 453 passed, 0 failed, 1 skipped (allowed); check passed**; every component meets its coverage target | [AI CI run #2123](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47339593321) |

Later pushes to `main` that change no AI-relevant path (for example `15cae69`, an Android change) run only `AI / changes`, and `AI / unit tests` is skipped by design. The AI code is the same at `15cae69` as at `3690b8b`.

The check was also run locally against weakened tests on 2026-10-20 (not on GitHub). Each change below made the run fail:

| Change | Result |
|---|---|
| Delete one test | Check fails: 140 tests ran, fewer than `min_tests` (141) |
| Mark a test `@pytest.mark.skip` | Check fails: unexpected skip |
| Mark a passing test `xfail` | pytest fails (strict XPASS) |
| Mark a failing test `xfail` | Check fails: unexpected skip |
| Break `ai/eval/score.py` | pytest fails (4 tests) |

##### Coverage by Component

**Iteration 5 (2026-12-04, `d7bc72d`).** Same commands, local run on the commit of AI CI run #2121:

| Component | Frameworks | Target | Actual | Change since Iteration 4 |
|---|---|---|---|---|
| `ai/match_llm` | pytest, pytest-cov | 90% | 90.5% | — |
| `ai/ocr` | pytest, pytest-cov | 55% | 62.6% | — |
| `ai/eval` | pytest, pytest-cov | 55% | **46.9%, below target** | −30.9 points: 21 Iteration 5 experiment scripts were added (see below) |
| `ai/extract` | pytest, pytest-cov | 55% | 88.2% | — |
| `ai/regression` | pytest, pytest-cov | 90% | 96.0% | — |
| **All AI code** | | | 55% (7,864 statements, 2,488 branches) | |

Four of the five components meet their targets. **`ai/eval` does not.** The Iteration 5 experiments (4.5, 4.6) added 21 scripts to `ai/eval`, and the coverage settings still measure them. The scripts with tests of their own are partly covered (`i5_p59_*` 88–96%, `i5_spend_guard.py` 100%, the others 27–64%), and 12 runners that are run by hand, such as `i5_category_run.py`, `i5_route_stage_check.py` and `i5_server_route_regression.py`, are at 0%. In Iterations 2 to 4, runners of this kind were listed in `ai/ci/coveragerc` and left out of the measurement (2.1.3), and the Iteration 5 runners were not added there. The coverage of `ai/eval` is reported, not enforced, so the CI run passes.

**Action and result.** PR [#273](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/273) (`53b051e`) added the 12 hand-run runners to `ai/ci/coveragerc`, the same rule as in Iterations 2 to 4; the target of 55% was not changed, and no test or other script was left out. [AI CI run #2123](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47339593321) on that commit gives `ai/eval` **65.4%**, and all five components meet their targets; the other four are unchanged.

![AI CI run #2123 job summary: 454 tests, the allowed skip and coverage per component](docs/images/testing/ai-i5-ci-summary-run2123.png)

**Iteration 4 (2026-11-20, `d490865`).** Same commands, local run:

| Component | Frameworks | Target | Actual | Change since Iteration 3 |
|---|---|---|---|---|
| `ai/match_llm` | pytest, pytest-cov | 90% | 90.5% | — |
| `ai/ocr` | pytest, pytest-cov | 55% | 62.6% | — |
| `ai/eval` | pytest, pytest-cov | 55% | 77.8% | +3.5 points: tests for the I4-P46 tools `p46_extract.py` (94%) and `p46_report.py` (95%); `i3_match_eval.py` 62% → 67% with `--server-steps` |
| `ai/extract` | pytest, pytest-cov | 55% | 88.2% | — |
| `ai/regression` | pytest, pytest-cov | 90% | **96.0%** | New: `regression.py` 96%, `name_cases.py` 92%, `mixed_report.py` 98%, `guard_effect.py` 96%, `run_extraction.py` 98% |
| **All AI code** | | | 79% (4,542 statements, 1,436 branches) | |

All five meet their targets.

**Iteration 3 (2026-11-05, `54368b4`).** Same commands, local run:

| Component | Frameworks | Target | Actual | Change since 2026-10-21 |
|---|---|---|---|---|
| `ai/match_llm` | pytest, pytest-cov | 90% | 90.5% | — |
| `ai/ocr` | pytest, pytest-cov | 55% | 62.6% | — |
| `ai/eval` | pytest, pytest-cov | 55% | **74.3%** | +18.7 points: tests for the I3 evaluation tools `p30_extract.py` (92%), `i3_match_eval.py` (62%) and `p24_embedding_compare.py` (89%) |
| `ai/extract` | pytest, pytest-cov | 55% | 88.2% | — |
| **All AI code** | | | 74% (3,530 statements, 1,088 branches) | |

All four meet their targets. The server-side matching code (`backend/app/matching`, `backend/app/extraction`) is covered by the backend tests in 2.2.2.

**Iteration 2 (2026-10-21).** Measured with the commands in 2.1, at `3690b8b` in [AI CI run #52](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/39471856310), where the same table appears in the job summary; a local run at `15cae69` gave the same numbers.

| Component | Frameworks | Target | Actual | Date | Command / Report |
|---|---|---|---|---|---|
| `ai/match_llm` | pytest, pytest-cov | 90% | 90.5% | 2026-10-21 | AI CI job summary |
| `ai/ocr` | pytest, pytest-cov | 55% | 62.6% | 2026-10-21 | Same |
| `ai/eval` | pytest, pytest-cov | 55% | 55.6% | 2026-10-21 | Same |
| `ai/extract` | pytest, pytest-cov | 55% | 88.2% | 2026-10-21 | Same |

![AI CI job summary of run #52: test counts, the allowed skip, and coverage per component](docs/images/testing/ai-ci-summary-run52.png)

All four meet their targets. `ai/eval` is close to its target; most of its uncovered code is in the labeling tools `label_ocr_check.py` and `build_labels_v1_1.py`. `ai/extract` was at 52% before retry and timeout tests were added on 2026-10-20.

##### Test Counts & Known Failures

**Iteration 5 (2026-12-04, `d7bc72d`): 454 tests in 26 files, all passing except the same allowed skip.** New since Iteration 4:

| AI test area | Test file | Tests | Result |
|---|---|---:|---|
| Accepted ages and "The" in edition names (I5-P59) | `ai/eval/test_i5_p59.py` | 15 | Passed |
| Model and fallback ladder runner (I5-P18) | `ai/eval/test_i5_fallback_ladder.py` | 14 | Passed |
| Kind dictionary for menu categories (I5-P64) | `ai/eval/test_i5_kind_dictionary.py` | 29 | Passed |
| Matching LLM through OpenRouter (4.6) | `ai/eval/test_i5_match_openrouter.py` | 6 | Passed |
| Spending cap of the category experiments | `ai/eval/test_i5_category_spend.py` | 2 | Passed |
| Added to existing files (the regression check, the I3 matching harness, the P30 runner and others) | | 7 | Passed |
| The 21 Iteration 4 files | | 381 | 380 passed, 1 skipped |
| **AI total** | **26 files** | **454** | **453 passed, 0 failed, 1 skipped** |

The regression checks of 2.1.3 run inside these tests, so a regression in the server's extraction conversion or matching rules would have failed the run. The accuracy of the Iteration 5 changes on new photos is in 4.5 and 4.6.

**Iteration 4 (2026-11-20, `d490865`): 381 tests in 21 files, all passing except the same allowed skip.** New since Iteration 3:

| AI test area | Test file | Tests | Result |
|---|---|---:|---|
| Regression check: extraction replay and rule matching on 15 photos (I4-P6) | `ai/regression/test_regression.py` | 55 | Passed |
| Mixed-menu report (I4-P25) | `ai/regression/test_mixed_report.py` | 13 | Passed |
| Review states (I4-P24) | `ai/regression/test_review_states.py` | 10 | Passed |
| Name cases: Korean/English, ages, editions (I4-P19) | `ai/regression/test_name_cases.py` | 9 | Passed |
| Non-whisky lines kept out of matching (I4-P12) | `ai/regression/test_line_categories.py` | 8 | Passed |
| Extraction runner (I4-P12) | `ai/regression/test_run_extraction.py` | 7 | Passed |
| Incomplete-name guard effect (I4-P38) | `ai/regression/test_guard_effect.py` | 1 | Passed |
| I4-P46 extraction runner | `ai/eval/test_p46_extract.py` | 9 | Passed |
| I4-P46 report | `ai/eval/test_p46_report.py` | 8 | Passed |
| Added to existing files (`test_i3_match_eval.py` +6 for `--server-steps`, `test_p30_extract.py` +2) | | 8 | Passed |
| The 12 Iteration 3 files | | 253 | 252 passed, 1 skipped |
| **AI total** | **21 files** | **381** | **380 passed, 0 failed, 1 skipped** |

**Regression results on `d490865`** (`python ai/regression/regression.py`, `name_cases.py`, `mixed_report.py`; offline). These are the development photos, so the numbers show that nothing regressed, not accuracy on new menus:

| Check | Result |
|---|---|
| Extraction replay | Equal to `baseline.json` for all 29 records |
| Rule matching, catalog as deployed | 397 of 397 known lines matched to the right product; 0 false merges |
| Rule matching, these bars' spellings removed | 313 of 397 (0.79); 0 false merges; 5 lines with wrong candidates only |
| Name cases | 1,188 names made from the catalog, 1,174 confirmed (98.8%); 0 false merges, 0 false splits, 0 lost, 0 confirmed absent ages. 11 confirmed names say less than their product (brand only, or brand and an age that siblings share), all from one bar's menu spelling; the incomplete-name guard would send them to a person |
| Mixed-menu report, prompt v1 → v2 (3 runs each, 542 expected rows per run) | Non-whisky line recall 25.1% → 96.3%; non-whisky lines sent to matching 61 → 20; whisky lines kept out of matching 0 → 0; whisky line recall 99.4% → 99.9%; price accuracy 99.8% → 99.6% |

**Iteration 3 (2026-11-05, `54368b4`): 253 tests in 12 files, all passing except the same allowed skip.** New since Iteration 2:

| AI test area | Test file | Tests | Result |
|---|---|---:|---|
| P30 extraction runner: freeze checks (hashes, CRLF, photos, OCR cache), manifest, resume, call caps | `ai/eval/test_p30_extract.py` | 64 | Passed |
| P24 embedding comparison | `ai/eval/test_p24_embedding_compare.py` | 25 | Passed |
| I3 matching harness (catalogs, scoring of lines, LLM cache) | `ai/eval/test_i3_match_eval.py` | 17 | Passed |
| Matching judge and burden kinds | `ai/eval/test_match_eval.py` | 6 | Passed |
| The 8 Iteration 2 files below | | 141 | 140 passed, 1 skipped |
| **AI total** | **12 files** | **253** | **252 passed, 0 failed, 1 skipped** |

**Iteration 2 (2026-10-21):** 141 tests in 8 files, all passing except one allowed skip.

| AI test area | Test file | Tests | CI result |
|---|---|---:|---|
| Gemini extraction: retries, backoff, hard timeout, parsing | `ai/extract/test_extract.py` | 25 | Passed |
| CLOVA OCR parsing and line rebuilding | `ai/ocr/test_ocr.py` | 27 | 26 passed, 1 skipped |
| Hybrid extraction (photo + OCR lines) | `ai/ocr/test_hybrid.py` | 24 | Passed |
| LLM matching layer (M3) | `ai/match_llm/test_m3.py` | 12 | Passed |
| LLM matching vetoes | `ai/match_llm/test_vetoes.py` | 13 | Passed |
| Scoring scripts | `ai/eval/test_score.py` | 25 | Passed |
| Label OCR check | `ai/eval/test_label_ocr_check.py` | 6 | Passed |
| AI CI check (test count, skips, coverage) | `ai/ci/test_check_test_report.py` | 9 | Passed |
| **AI total** | **8 files** | **141** | **140 passed, 0 failed, 1 skipped** |

Known skip: `ai/ocr/test_ocr.py::test_live_clova_call` calls the real CLOVA OCR API and needs keys, which CI does not set by design. It is the only entry in `allowed_skips`.

#### 2.2.4 Owner web

##### Test Run Information

| Date (KST) | Revision / event | Command or check | Result | Evidence |
|---|---|---|---|---|
| 2026-11-20 | `d490865` / push to `main` (PR #195 merged, end of Iteration 4) | `Owner web CI/CD`: type check, tests and build; API types up to date; wait for the backend deployment; deploy | Passed; 146 tests in 12 files, 0 failed; deployed to `/owner/` | [Owner web CI/CD #15](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/44704071475) |
| 2026-12-04 | `a88faf5` / PR #270 (I5-P44) | `Owner web E2E`: type check and the browser test | Passed; 1 test | [Owner web E2E #1](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47291534758) |
| 2026-12-04 | `7a69f85` / push to `main` (PR #271 merged, I5-P67) | `Owner web CI/CD`: type check, tests with coverage and build; API types up to date; deploy | Passed; 639 tests in 30 files, 0 failed; coverage above every threshold | [Owner web CI/CD #262](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47294349264) |

##### Coverage by Component

Not collected in Iteration 4. First measurement in Iteration 5 (2026-12-04, `7a69f85`, [Owner web CI/CD #262](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/47294349264), artifact `owner-web-coverage`):

| Metric | Target | Result |
|---|---:|---:|
| Statements | ≥ 80% | **89.77%** (4,046 / 4,507) |
| Lines | ≥ 80% | **92.27%** (3,414 / 3,700) |
| Functions | ≥ 80% | **88.78%** (1,219 / 1,373) |
| Branches | ≥ 70% | **84.63%** (3,272 / 3,866) |

![Owner web coverage report of Owner web CI/CD #262 (main, 7a69f85), from the owner-web-coverage artifact](docs/images/testing/owner-web-i5-coverage-run262.png)

The lowest-covered files are app wiring that the tests replace (`App.tsx`, `queryClient.ts`), the real Supabase client (`auth/supabaseGateway.ts`), the Kakao address search (`application/kakaoAddress.ts`) and canvas image re-encoding that jsdom cannot run (`images/prepare.ts`). They stay in the measurement.

##### Test Counts & Known Failures

**Iteration 5 (2026-12-04, `7a69f85`): 639 tests in 30 files, all passing**, and the browser E2E test passing in `Owner web E2E`. The table below is the Iteration 4 breakdown.

**Iteration 4 (2026-11-20, `d490865`): 146 tests in 12 files, all passing.**

| Owner web test area | Test files | Tests | CI result |
|---|---:|---:|---|
| Sign-in, session and API client (token and 401 handling, error mapping, return path, public settings) | 4 | 32 | Passed |
| Sign-in flow, start screen and access protection (Google round trip, the owner's start screen, bars the user does not own) | 2 | 31 | Passed |
| Application forms (screen flow, input rules, drafts, formatted input, image preparation) | 5 | 74 | Passed |
| Shared UI components and query states (buttons, fields, sheets; loading, empty, error, retry) | 1 | 9 | Passed |
| **Owner web total** | **12** | **146** | **146 passed, 0 failed** |

No test is skipped, and no failure is known.

## 3. Test Cases (from Iteration 2)

### 3.1 Test-Case Format

Every test case in Sections 3.3 to 3.6 uses the fields below. Each section lists its cases as one table with these fields as columns.

| Field | Meaning | Example |
|---|---|---|
| ID | `<Area>-<NN>`. Areas: `CS` customer search (3.3), `BD` bar detail and location (3.4), `LG` login (3.5), `OW` owner flows (3.6) | `CS-07` |
| Title | The behavior checked, in one line | Known product with no bars returns an empty result |
| Basis | The requirements and spec sections the case verifies. Functional requirements are written as `FR<section>-AC<n>` (acceptance criterion `n` of that section in [[Requirements and Specifications]]), non-functional ones as `NFR-<n>`, and API spec sections as `API <section>`, where the section number refers to [`docs/frontend_backend_api_spec.md`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/docs/frontend_backend_api_spec.md) in the repository | `FR4.1-AC10`, `NFR-8`, `API 3.10.4` |
| Level | `Unit` (runs without a device or a database: backend and AI pytest unit tests, and Android JVM local tests in `src/test`, including mappers and ViewModels; from I5 also the owner web Vitest tests, which run in jsdom with the API mocked), `Integration` (API with the test database), `UI` (Android Compose UI tests in `src/androidTest`, run on a device or an emulator), `E2E` (the owner web browser test against the API and its own database, from I5), or `Device` (manual on Galaxy S22 and S23) | `Integration` |
| Preconditions | The data and app state before the test | Glenfiddich 15 is an active product, and no current menu board lists it |
| Steps | The request sent or the user actions | `GET /api/search/bars?query=글렌피딕 15년` |
| Expected Result | What can be observed when the case passes: HTTP status, `error.code`, response fields, or the screen state. Never the message text | `200`; one product in `matchedProducts` with `resultCount` 0; `items` is empty |
| Owner | The member who writes and maintains the test (Section 1.1) | Haeul Yang |
| Test | The automated test as `<file>::<test name>`, or `Manual` | `backend/tests/test_search_api.py::test_known_product_without_bars_has_matched_products_but_no_items` |
| Status | See the status values below | `Automated` |

Status values:

| Status | Meaning |
|---|---|
| `Automated` | An automated test exists and runs in CI |
| `Manual` | Checked by hand with the steps in the case |
| `Planned` | Due in the current iteration, but the test does not exist yet |
| `Deferred (I<n>)` | Moved to Iteration `n`, for example `Deferred (I3)`. Only ID, Title, Basis, and Owner are filled in until then |
| `Dropped` | No longer needed. The row stays with the reason in Expected Result |

Rules:

- This section is kept up to date in every iteration: new cases are added, statuses are updated, and deferred cases are filled in when their iteration starts.
- One case checks one behavior.
- Expected results come from the API spec and the requirements. If the code behaves differently, the case keeps the spec value and the difference is reported to the owner of that area.
- IDs are never reused or renumbered. A case that is no longer needed is marked `Dropped`, not deleted.
- Section 3.2 is built from the Basis column of every case.
- Pass and fail results are not recorded here; they belong in Section 2.2 and, for acceptance tests, Section 5.2.

A case for the Android side looks like this:

| ID | Title | Basis | Level | Preconditions | Steps | Expected Result | Owner | Test | Status |
|---|---|---|---|---|---|---|---|---|---|
| `CS-08` | Known product with no bars shows the no-bars empty state | `FR4.1-AC10`, `NFR-8`, `API 3.10.4` | `Unit` | The search response has one product in `matchedProducts` and an empty `items` | Map the response to the screen state | The no-bars empty state, not a blank list | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/CustomerSearchMapperTest.kt::knownProductWithoutBars_mapsToNoBarsEmptyState` | `Automated` |

### 3.2 Requirements-to-Test Matrix

Built from the Basis column of every case in 3.3–3.6. A requirement with no case is listed as a gap.

**Customer requirements (FR 4.1–4.3, 4.7, 4.8; NFR 6–11)**

| Requirement | Android cases | Backend cases | Gap |
|---|---|---|---|
| FR4.1-AC1 Guest search submission | CS-11, CS-25 (Manual) | CS-23 |  |
| FR4.1-AC2 Single exact product match | CS-11, CS-13, CS-25 (Manual) | CS-01, CS-17 |  |
| FR4.1-AC3 Multiple product matches | — | CS-30, CS-31 |  |
| FR4.1-AC4 Supported Korean and English aliases | CS-14, CS-25 (Manual) | CS-02, CS-03, CS-04 |  |
| FR4.1-AC5 Recent search reuse | — | — | No case |
| FR4.1-AC6 Popular product selection | — | CS-32 |  |
| FR4.1-AC7 Invalid search input | CS-15 | CS-05 |  |
| FR4.1-AC8 Network error and retry | CS-12, CS-27 (Manual) | CS-06 |  |
| FR4.1-AC9 No matching product | CS-09, CS-26 (Manual) | CS-16 |  |
| FR4.1-AC10 Known product with no serving bars | CS-08, CS-26 (Manual) | CS-07 |  |
| FR4.2-AC1 Result information | CS-10, CS-25 (Manual) | CS-18, CS-19, CS-20, CS-22, CS-28 |  |
| FR4.2-AC2 Viewing and sorting results | CS-35 | CS-21 |  |
| FR4.2-AC3 List and map | — | — | No case |
| FR4.2-AC4 Selecting a result | CS-24 (Manual) | — | No automated case |
| FR4.2-AC5 Distance unavailable | — | CS-33 |  |
| FR4.2-AC6 Preserving user selection | CS-36 | — |  |
| FR4.2-AC7 Representative serving option | CS-34 | — |  |
| FR4.3-AC1 Opening the correct bar | BD-01, BD-03, BD-05, BD-06, BD-23 (Manual), BD-42 | BD-09 |  |
| FR4.3-AC2 Operating information and menu freshness | BD-23 (Manual) | BD-11, BD-12, BD-13, BD-14, BD-33 |  |
| FR4.3-AC3 Searching within the bar menu | — | — | No case |
| FR4.3-AC4 Sold-out items are shown as sold out | CS-38, BD-39 | CS-37, BD-31, BD-38 |  |
| FR4.3-AC5 Active and expired discounts | — | BD-32 |  |
| FR4.3-AC6 Location and address copy | BD-07, BD-24 (Manual), BD-25 (Manual) | BD-09 |  |
| FR4.3-AC7 Missing information and empty menus | BD-02 | BD-10, BD-11, BD-18, BD-34 |  |
| FR4.3-AC8 Bar detail failure and retry | BD-04, BD-08, BD-25 (Manual) | BD-15, BD-16, BD-17, BD-30 |  |
| FR4.3-AC9 Browsing menu categories and views | BD-40, BD-41, BD-42 | — |  |
| FR4.7-AC1 Map discovery | BD-27 (Manual), BD-44 | BD-20, BD-43 |  |
| FR4.7-AC2 Place and bar search | BD-28 (Manual) | BD-21 |  |
| FR4.7-AC3 Nearby information | BD-26 (Manual), BD-29 (Manual), BD-44 | BD-19 |  |
| FR4.7-AC4 Map errors and empty areas | BD-25 (Manual), BD-35, BD-36, BD-45 | — |  |
| FR4.7-AC5 Selecting a map result | BD-26 (Manual), BD-27 (Manual), BD-37 | — |  |
| FR4.8-AC1 Guest access | LG-01, LG-18 (Manual) | CS-23 |  |
| FR4.8-AC2 Optional Google sign-in | LG-03, LG-08, LG-18 (Manual) | LG-09, LG-10, LG-11, LG-12, LG-13, LG-14 |  |
| FR4.8-AC3 Cancel, failure, and sign-out | LG-04, LG-05, LG-07, LG-18 (Manual) | — |  |
| FR4.8-AC4 Session restoration | LG-01, LG-02, LG-06, LG-18 (Manual) | LG-19 |  |
| FR4.8-AC5 Owner entry point | LG-22 | LG-20, LG-21 |  |
| FR4.8-AC6 First launch and Welcome | LG-23, LG-27 | — |  |
| FR4.8-AC7 Shared bottom navigation | LG-28, LG-29 | — |  |
| FR4.8-AC8 Age confirmation and appearance | LG-23, LG-24, LG-25, LG-26 | — |  |
| NFR-6 Recoverable failures | CS-12, CS-27 (Manual), BD-04, BD-25 (Manual), BD-35, BD-45, LG-06, OW-17, OW-52 | CS-06, BD-17, OW-05 |  |
| NFR-7 Menu update date in results | CS-10, CS-25 (Manual), BD-23 (Manual) | CS-18, CS-22, BD-12, BD-14 |  |
| NFR-8 Explicit empty states | CS-08, CS-09, CS-26 (Manual), BD-02 | CS-07, CS-16, BD-10, BD-11, BD-34 |  |
| NFR-9 Galaxy S22 and S23 | BD-22 (Manual) | — | BD-22 was checked by hand in UAT Cycle 2 (2026-11-23) on Galaxy S22 and S23, where stories 4.1 and 4.3 were accepted (5.2); there is no automated device test |
| NFR-10 Search response time on the deployed server | — | — | No case; measured on the deployed server ([[Requirements and Specifications]] 5.3) |
| NFR-11 Discovery without sign-in or location | CS-39 | BD-43 |  |

**Permissions and search cost (no FR; API spec and tasks I2-05B, I2-20B)**

| Requirement | Android cases | Backend cases |
|---|---|---|
| API 2.2 Permissions per route | — | LG-16, LG-17 |
| API 3.1.4 Roles come from the database | — | LG-15 |
| API 3.10 Search queries do not grow with the results | — | CS-29 |

**Owner requirements (FR 4.4–4.6, 4.9, 4.10; NFR-5, NFR-12, NFR-13)**

The owner web and browser E2E cases are listed in the Android column, marked (web) or (E2E).

| Requirement | Android cases | Backend cases | Gap |
|---|---|---|---|
| FR4.4-AC1 Selecting photos | OW-14 (Manual) | — | No automated case |
| FR4.4-AC2 Protecting existing menu entries | — | OW-09 |  |
| FR4.4-AC3 Validation and upload | OW-15, OW-16 (Manual) | OW-01, OW-02, OW-03 |  |
| FR4.4-AC4 Processing and resume | — | OW-04 |  |
| FR4.4-AC5 Failure handling | OW-17 | OW-05 |  |
| FR4.4-AC6 Daily quota and extraction availability | — | OW-47, OW-48, OW-49, OW-50 |  |
| FR4.5-AC1 Reviewing extracted lines | — | OW-03, OW-06 |  |
| FR4.5-AC2 Resolving uncertain products | OW-18 (Manual), OW-19 (Manual) | OW-06, OW-07, OW-13 |  |
| FR4.5-AC3 Correcting prices and pour sizes | OW-19 (Manual) | OW-07 |  |
| FR4.5-AC4 Publication confirmation | OW-20, OW-56 | OW-09 |  |
| FR4.5-AC5 Successful publication | OW-21 | OW-08 |  |
| FR4.5-AC6 Failed publication | — | OW-10 |  |
| FR4.5-AC7 Preserving existing menu items | — | OW-43, OW-44 |  |
| FR4.5-AC8 Different price for an existing item | OW-45 | — |  |
| FR4.5-AC9 Default serving size and recoverable review drafts | OW-51, OW-52, OW-53, OW-80, OW-81 | — |  |
| FR4.5-AC10 Carrying menu categories into publication | OW-56 | OW-54, OW-55 |  |
| FR4.6-AC1 Resolving supported aliases | — | OW-11 |  |
| FR4.6-AC2 Keeping different products separate | — | OW-12 |  |
| FR4.6-AC3 Uncertain resolution | — | OW-13 |  |
| FR4.9-AC1 Choosing the correct application path | — | OW-23 |  |
| FR4.9-AC2 Business-information entry and review | — | OW-24 |  |
| FR4.9-AC3 Three business-verification outcomes | — | OW-25, OW-26 |  |
| FR4.9-AC4 Required application photos | — | OW-27 |  |
| FR4.9-AC5 Required photo upload failure without duplicate application | — | OW-28, OW-29 |  |
| FR4.9-AC6 Completed registration creates pending, not approval | — | OW-30 |  |
| FR4.9-AC7 Application status and next actions | — | OW-31 |  |
| FR4.9-AC8 Approval and bar-specific authorization | OW-46 (E2E) | OW-22, OW-32, OW-33 |  |
| FR4.9-AC9 Applying from the owner website | OW-46 (E2E), OW-73 (web), OW-74 (web) | — |  |
| FR4.9-AC10 Restoring web drafts and editing from review | OW-75 (web) | — |  |
| FR4.9-AC11 Web submission and remaining-photo recovery | OW-76 (web), OW-77 (web) | — |  |
| FR4.10-AC1 Editing bar information | — | OW-34 |  |
| FR4.10-AC2 Managing hours and closures | — | OW-35, OW-36 |  |
| FR4.10-AC3 Managing bar photos | — | OW-37 |  |
| FR4.10-AC4 Manually editing menu items | — | OW-38 |  |
| FR4.10-AC5 Discounts and sold-out items | — | OW-39, OW-40 |  |
| FR4.10-AC6 Confirming sales information | — | OW-41 |  |
| FR4.10-AC7 Destructive actions and conflicts | — | OW-42 |  |
| FR4.10-AC8 Requesting changes to public bar information | OW-72, OW-79 (web) | OW-57, OW-58, OW-59, OW-60, OW-61, OW-62, OW-63, OW-64 |  |
| FR4.10-AC9 Changing visibility or ending management | — | OW-65, OW-66, OW-67, OW-68, OW-69 |  |
| FR4.10-AC10 Finding and adding items in menu management | OW-70, OW-71 | — |  |
| FR4.10-AC11 Managing a bar from the owner website | OW-46 (E2E), OW-78 (web), OW-79 (web) | — |  |
| NFR-5 Human confirmation before publication | OW-20 | OW-09 |  |
| NFR-12 Permissions, private contact details and request logs | — | LG-16, LG-17, LG-30, OW-63, OW-64 |  |
| NFR-13 Readiness check and pausing AI imports | — | OW-49, OW-50 | The readiness check (`/health/ready`) is tested in `backend/tests/test_health.py`, a platform test with no case here |

### 3.3 Customer Search Cases (FR 4.1, 4.2)

| ID | Title | Basis | Level | Preconditions | Steps | Expected Result | Owner | Test | Status |
|---|---|---|---|---|---|---|---|---|---|
| `CS-01` | Exact product alias returns the bars that sell it | `FR4.1-AC2`, `API 3.10.1` | `Integration` | A bar's published menu lists Glenfiddich 12 | `GET /api/search/bars?query=Glenfiddich 12` | `200`; `matchType` `alias_exact`; one matched product; one row per bar that sells it | Haeul Yang | `backend/tests/test_search_api.py::test_exact_alias_search_returns_bar_rows` | `Automated` |
| `CS-02` | Korean and English product names give the same result | `FR4.1-AC4`, `API 3.10.1` | `Integration` | The product has Korean and English aliases | Search with each spelling | The same `matchedProducts` and rows for every spelling | Haeul Yang | `backend/tests/test_search_aliases_api.py::test_korean_and_english_product_names_give_the_same_result` | `Automated` |
| `CS-03` | Korean and English brand names give the same products | `FR4.1-AC4`, `API 3.10.1` | `Integration` | The brand has Korean and English aliases | Search with each brand spelling | `matchType` `brand`; the same products for every spelling | Haeul Yang | `backend/tests/test_search_aliases_api.py::test_korean_and_english_brand_names_give_the_same_result` | `Automated` |
| `CS-04` | Every product alias in the service catalog finds its product | `FR4.1-AC4`, `API 3.10.1` | `Integration` | Service catalog v2.1 loaded | Search every searchable product alias | Each alias resolves to its own product | Haeul Yang | `backend/tests/test_search_catalog_aliases.py::test_every_product_alias_finds_its_product` | `Automated` |
| `CS-05` | Missing, blank, too long, or unsearchable query is rejected | `FR4.1-AC7`, `API 3.10.5` | `Integration` | None | `GET /api/search/bars` with no query, spaces, 101 characters, or only symbols | `422 VALIDATION_FAILED`; `fieldErrors` `MISSING`, `BLANK`, `STRING_TOO_LONG`, `NOT_SEARCHABLE` | Haeul Yang | `backend/tests/test_search_api.py::test_invalid_input_returns_validation_failed` | `Automated` |
| `CS-06` | A server failure in search is a retryable 500 | `FR4.1-AC8`, `NFR-6`, `API 9.6` | `Integration` | The database raises an error | `GET /api/search/bars?query=x` | `500 INTERNAL_ERROR` in the common format, with no internal details | Haeul Yang | `backend/tests/test_errors.py::test_public_route_failure_is_an_internal_error` | `Automated` |
| `CS-07` | Known product with no bars returns the product but no rows | `FR4.1-AC10`, `NFR-8`, `API 3.10.4` | `Integration` | An active product that no current menu lists | Search for it | `200`; the product in `matchedProducts` with `resultCount` 0; `items` empty | Haeul Yang | `backend/tests/test_search_api.py::test_known_product_without_bars_has_matched_products_but_no_items` | `Automated` |
| `CS-08` | Known product with no bars shows the no-bars empty state | `FR4.1-AC10`, `NFR-8`, `API 3.10.4` | `Unit` | One matched product has resultCount 0 and items is empty | Map the API response to search screen state | Empty(NO_BARS), distinct from unknown-product empty state | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/CustomerSearchMapperTest.kt::knownProductWithoutBars_mapsToNoBarsEmptyState` | `Automated` |
| `CS-09` | Unknown product shows the unknown-product empty state | `FR4.1-AC9`, `NFR-8`, `API 3.10.4` | `Unit` | matchType none; matchedProducts and items empty | Map the API response to search screen state | Empty(UNKNOWN_PRODUCT) | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/CustomerSearchMapperTest.kt::unknownProduct_mapsToUnknownEmptyState` | `Automated` |
| `CS-10` | Search result maps prices, nullable pour size, and timestamp | `FR4.2-AC1`, `NFR-7`, `API 3.10.3` | `Unit` | Response contains bar, product, nullable pourMl and RFC 3339 time | Map response to UI model | Success with correct bar/product IDs, nullable pourMl, options and nonblank freshness display | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/CustomerSearchMapperTest.kt::success_preservesNullablePourAndParsesFractionalTimestamp` | `Automated` |
| `CS-11` | Valid search transitions Loading to Success | `FR4.1-AC1`, `FR4.1-AC2`, `API 3.10.3` | `Unit` | Fake customer source returns one result | Search with surrounding whitespace; advance coroutine scheduler | Loading then Success; fake receives trimmed query once | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/SearchResultsViewModelTest.kt::requestUsesTrimmedQueryAndTransitionsLoadingToSuccess` | `Automated` |
| `CS-12` | Network failure preserves query for Retry | `FR4.1-AC8`, `NFR-6`, `API 3.10.5` | `Unit` | Fake customer source fails once then succeeds | Search, advance; call Retry; advance | Recoverable Error then Loading then Success; same query requested twice | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/SearchResultsViewModelTest.kt::networkErrorThenRetryKeepsQueryAndSucceeds` | `Automated` |
| `CS-13` | Stale response cannot overwrite latest search | `FR4.1-AC2`, `API 3.10.3` | `Unit` | First fake request suspended; second returns no bars | Start first query; start second; release first result | The latest query's Empty(NO_BARS) state remains | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/SearchResultsViewModelTest.kt::oldResponseCannotOverrideNewerSearch` | `Automated` |
| `CS-14` | Korean input reaches repository without client alias matching | `FR4.1-AC4`, `API 3.10.1` | `Unit` | Fake source accepts Korean whisky query | Search with spaces around a Korean name | Trimmed Korean name sent unchanged; response determines Empty(NO_BARS) | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/SearchResultsViewModelTest.kt::koreanQueryIsSentWithoutClientSideAliasMatching` | `Automated` |
| `CS-15` | Blank or too-long query rejected locally | `FR4.1-AC7`, `API 3.10.5` | `Unit` | Fake source configured without remote calls | Search blank input and then 101-character input | InvalidQuery(BLANK) and InvalidQuery(STRING_TOO_LONG) without a network request | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/SearchResultsViewModelTest.kt::inputValidationStillRunsLocally` | `Automated` |
| `CS-16` | Unknown name returns no products | `FR4.1-AC9`, `NFR-8`, `API 3.10.4` | `Integration` | No alias matches the query | Search for it | `200`; `matchType` `none`; `matchedProducts` and `items` empty | Haeul Yang | `backend/tests/test_search_api.py::test_unknown_product_has_no_matched_products` | `Automated` |
| `CS-17` | Inactive bars and items off the current menu are left out | `FR4.1-AC2`, `API 3.10.2` | `Integration` | An inactive bar and a removed menu item sell the product | Search for it | Only active bars with the product on their current menu | Haeul Yang | `backend/tests/test_search_api.py::test_inactive_bars_and_items_off_the_current_board_are_excluded` | `Automated` |
| `CS-18` | Each row carries its bar, prices, pour sizes, and menu update date | `FR4.2-AC1`, `NFR-7`, `API 3.10.3` | `Integration` | Two bars sell the product with different prices and dates | Search for it | Each row has its own bar name, address, coordinates, menu name, prices, and `menuUpdatedAt` | Haeul Yang | `backend/tests/test_search_api.py::test_each_row_carries_its_own_bar_and_menu` | `Automated` |
| `CS-19` | Options keep label, pour size, and price as written | `FR4.2-AC1`, `API 3.10.3` | `Integration` | Options with and without a label or pour size | Search for the product | `optionLabel`, `pourMl`, `priceKrw` as on the menu; missing values are `null` | Haeul Yang | `backend/tests/test_search_api.py::test_options_carry_label_pour_size_and_price_as_written` | `Automated` |
| `CS-20` | Distance is given in whole meters when the location is sent | `FR4.2-AC1`, `API 3.10.3` | `Integration` | A bar at a known distance | `GET /api/search/bars` with `lat` and `lng` | `distanceMeters` is the rounded straight-line distance | Haeul Yang | `backend/tests/test_search_api.py::test_distance_meters` | `Automated` |
| `CS-21` | Nearest bar comes first when the location is sent | `FR4.2-AC2`, `API 3.10.2` | `Integration` | Two bars at different distances | `GET /api/search/bars` with `lat` and `lng` | Rows ordered by distance | Haeul Yang | `backend/tests/test_search_api.py::test_with_location_nearest_bar_comes_first` | `Automated` |
| `CS-22` | Menu update date follows the latest publish | `FR4.2-AC1`, `NFR-7`, `API 3.10.3` | `Integration` | The menu is published again | `GET /api/search/bars` before and after | `menuUpdatedAt` moves to the new publish time, in UTC | Haeul Yang | `backend/tests/test_search_api.py::test_menu_updated_at_follows_the_latest_publish` | `Automated` |
| `CS-23` | Guest search ignores any token | `FR4.1-AC1`, `FR4.8-AC1`, `API 3.1.5`, `I2-05B` | `Integration` | Expired, invalid, and valid tokens; Supabase keys out of reach | `GET /api/search/bars` with and without `Authorization` | The same `200` result as a guest; signing keys are not looked up | Haeul Yang | `backend/tests/test_search_api.py::test_guest_search_ignores_any_token` | `Automated` |
| `CS-24` | Selecting a result opens that bar's detail | `FR4.2-AC4` | `Device` | Search results are shown | Tap a result card | The bar detail of the same bar opens; back returns to the results | Hojin Nam | Manual | `Manual` |
| `CS-25` | Guest search, Korean/English names and result fields on device | `FR4.1-AC1`, `FR4.1-AC2`, `FR4.1-AC4`, `FR4.2-AC1`, `NFR-7` | `Device` | S23 developer build connected to deployed backend, Guest mode | Search in Korean and English; inspect bar, whisky, price, pour size and menu date | Both queries work without login, and results display the corresponding fields | Hojin Nam | Manual | `Manual` |
| `CS-26` | Distinct canonical-no-match and no-serving-bars screens | `FR4.1-AC9`, `FR4.1-AC10`, `NFR-8` | `Device` | S23 developer build; test queries for both response states | Submit each query and inspect the empty state | Two distinct explanations rather than the same generic empty result | Hojin Nam | Manual | `Manual` |
| `CS-27` | Search network failure provides Retry | `FR4.1-AC8`, `NFR-6` | `Device` | S23 developer build; a recoverable search failure can be reproduced | Trigger/observe failure and tap Retry | Error appears and the search can be retried | Hojin Nam | Manual | `Manual` |
| `CS-28` | Every result field is sent, with missing values as null | `FR4.2-AC1`, `API 3.10.3`, `I2-20B` | `Integration` | A product with no age or edition, an option with no label or pour size, no location sent | `GET /api/search/bars?query=…` | Exactly the fields of the spec at each level (response, `matchedProducts`, `items`, `options`); `distanceMeters`, `ageYears`, `editionName`, `optionLabel`, and `pourMl` are `null`, not left out | Haeul Yang | `backend/tests/test_search_api.py::test_every_field_is_sent_even_when_its_value_is_missing` | `Automated` |
| `CS-29` | The number of database queries does not grow with the results | `API 3.10`, `I2-20B` | `Integration` | One bar row, then more than 10 rows, for a brand, an exact-alias (with location), and a partial query | Count the SQL statements of each search | The same number of statements for 1 and 10+ rows; every statement is a `SELECT` | Haeul Yang | `backend/tests/test_search_api.py::test_the_number_of_queries_does_not_grow_with_the_results` | `Automated` |
| `CS-30` | A brand name returns every product of the brand with its bar count | `FR4.1-AC3`, `API 3.10.1` | `Integration` | Glenfiddich 12 is sold at two bars, 18 at one, and 15 at none | `GET /api/search/bars?query=글렌피딕` | `200`; `matchType` `brand`; `matchedProducts` lists 12, 15, and 18 with `resultCount` 2, 0, and 1; three rows in `items` | Haeul Yang | `backend/tests/test_search_api.py::test_brand_search_merges_products_and_counts_rows` | `Automated` |
| `CS-31` | In a brand search, the product named exactly comes first | `FR4.1-AC3`, `API 3.10.2` | `Integration` | Yoichi 10 is sold at the nearest bar, Yoichi Single Malt at two farther bars; the location is sent | `GET /api/search/bars?query=요이치` with `lat` and `lng` | `matchedProducts` lists Yoichi Single Malt first; the Single Malt rows come before the Yoichi 10 row, each group nearest first | Haeul Yang | `backend/tests/test_search_api.py::test_brand_search_lists_the_exact_product_first` | `Automated` |
| `CS-32` | A popular whisky card leads to the same bars as its search | `FR4.1-AC6`, `API 3.17` | `Integration` | A product sold at one open bar, one inactive bar, one bar where it is sold out, one bar with it off the current menu, and one bar with another product too | `GET /api/search/popular-products`, then `GET /api/search/bars?productId=…&source=popular` | The card's `barCount` is 2, equal to the number of rows and to `resultCount` of the search | Haeul Yang | `backend/tests/test_popular_products_api.py::test_bar_count_is_the_number_of_bars_a_product_id_search_shows` | `Automated` |
| `CS-33` | Without a location, the newest menu comes first | `FR4.2-AC5`, `API 3.10.2` | `Integration` | Three bars sell the product, with menus published 3, 1, and 1 days ago; no location is sent | `GET /api/search/bars?query=Glenfiddich 12` | Rows ordered by newest menu, then bar name: Bar A, Bar B, Old Bar | Haeul Yang | `backend/tests/test_search_api.py::test_without_location_newest_menu_comes_first_then_bar_name` | `Automated` |
| `CS-34` | The card shows the 30 ml option, or the nearest size with the larger one on a tie | `FR4.2-AC7` | `Unit` | A result's options are 15 ml, 45 ml, 30 ml, and a bottle | Pick the representative option, then again without the 30 ml, then with only the bottle | 30 ml; then 45 ml; then the bottle's price | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/CustomerP18PolicyTest.kt::representativeServingPrefers30MlThenNearestLargerOnTie` | `Automated` |
| `CS-35` | Price sorting uses the price shown on each card | `FR4.2-AC2` | `Unit` | Bar A at 350 m for 17,000 KRW and bar B at 410 m for 15,000 KRW | Sort by price, then by distance | Price order B, A; distance order A, B | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/CustomerP18PresentationTest.kt::priceSortUsesVisibleServingPriceNotPricePerMilliliter` | `Automated` |
| `CS-36` | A location that arrives later adds distance without changing the result | `FR4.2-AC6` | `Unit` | An exact-product search result shown without a location | Supply the device location afterwards | No distance before; a distance after; the resolved result is the same search | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/CustomerP18SearchStabilityTest.kt::aLateGpsFixCanSupplyDistanceWithoutChangingQueryResult` | `Automated` |
| `CS-37` | Sold-out bars are listed after every selling bar when the app asks for them | `FR4.3-AC4`, `API 3.10.2` | `Integration` | Glenfiddich 12 is sold at some bars and marked sold out at another | `GET /api/search/bars` for it with `includeSoldOut=true` | `200`; the sold-out bar comes after every selling bar, with `soldOut` true | Haeul Yang | `backend/tests/test_search_api.py::test_sold_out_bars_come_after_every_selling_bar` | `Automated` |
| `CS-38` | The app always asks for sold-out rows and reads their flag | `FR4.3-AC4`, `API 3.10.3` | `Unit` | A search response with a sold-out row, served to the real Retrofit client | Search as a guest | The request carries `includeSoldOut=true` and no coordinates or token; the row is read with `soldOut` true | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/SearchSoldOutWireTest.kt::realRetrofitQueryOptsIntoSoldOutAndDecodesItsFlagWithoutCoordinatesOrAuth` | `Automated` |
| `CS-39` | Without a location, results keep the server order and show no distance | `NFR-11`, `API 3.19.4` | `Unit` | Search results and no usable device location | Order the results on the device | The response order is kept and no distance is shown | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/OnDeviceSearchTest.kt::distanceTiesUseCompleteSpecOrderAndNoLocationPreservesResponseOrder` | `Automated` |

### 3.4 Bar Detail and Location Cases (FR 4.3, 4.7)

| ID | Title | Basis | Level | Preconditions | Steps | Expected Result | Owner | Test | Status |
|---|---|---|---|---|---|---|---|---|---|
| `BD-01` | Bar detail preserves menu entries, options and coordinates | `FR4.3-AC1`, `API 3.9` | `Unit` | Fake bar detail source returns published menu | Load selected bar ID; advance scheduler | Success with same bar ID, complete ordered menu options and actual latitude/longitude | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/BarDetailViewModelTest.kt::loadsGivenBarIdAndPreservesAllPublishedEntriesAndOptions` | `Automated` |
| `BD-02` | Unpublished menu differs from published empty menu | `FR4.3-AC7`, `NFR-8`, `API 3.9.1` | `Unit` | Response either has null menuBoardId or published board with no items | Map both responses | Empty(NO_PUBLISHED_MENU) versus Empty(NO_CURRENT_ITEMS) | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/BarDetailViewModelTest.kt::emptyMenuDistinguishesNoPublicationFromEmptyPublishedBoard` | `Automated` |
| `BD-03` | Nullable option data does not fabricate price units or labels | `FR4.3-AC1`, `API 3.9` | `Unit` | Menu contains nullable optionLabel and pourMl | Format representative menu options | Price preserved; no invented label or pour size | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/BarDetailViewModelTest.kt::nullableLabelsAndPourSizesDoNotInventValues` | `Automated` |
| `BD-04` | Network error allows retry for the same selected bar | `FR4.3-AC8`, `NFR-6`, `API 3.9.3` | `Unit` | Fake menu source fails once then succeeds | Load bar, advance; Retry; advance | Error(canRetry=true) followed by Success for the same bar ID | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/BarDetailViewModelTest.kt::networkFailureThenRetryPreservesBarIdAndSucceeds` | `Automated` |
| `BD-05` | Mismatched API bar ID cannot replace the selected bar | `FR4.3-AC1`, `API 3.9` | `Unit` | First fake response belongs to a different bar | Load bar, observe error, retry | Error then Success for original requested bar ID | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/BarDetailViewModelTest.kt::mismatchedResponseCannotReplaceSelectedBarAndRetryUsesOriginalId` | `Automated` |
| `BD-06` | Missing required bar name is rejected by DTO parser | `FR4.3-AC1`, `API 3.9` | `Unit` | JSON response lacks required name field | Deserialize response using Moshi | JsonDataException; no fabricated bar name | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/BarMenuDtoContractTest.kt::missingRequiredBarNameIsRejectedRatherThanFabricated` | `Automated` |
| `BD-07` | Invalid or missing coordinates do not create map target | `FR4.3-AC6`, `API 3.9` | `Unit` | Bar model has null, nonfinite, out-of-range or zero coordinates | Call validatedBarLocation for each value | Null map target; no default or fabricated location | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/BarMapTargetTest.kt::rejectsMissingOrInvalidCoordinatesWithoutDefaultLocation` | `Automated` |
| `BD-08` | BAR_NOT_FOUND disables Retry and returns to result refresh | `FR4.3-AC8`, `API 3.9.3` | `Unit` | Fake source throws BAR_NOT_FOUND | Load absent bar; inspect state and call Retry | Error(canRetry=false, refreshResultsOnBack=true); no repeated API call | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/BarDetailViewModelTest.kt::barNotFoundShowsBackActionAndDisablesRetry` | `Automated` |
| `BD-09` | Bar and published menu are returned with the location | `FR4.3-AC1`, `FR4.3-AC6`, `API 3.9` | `Integration` | A bar with a published menu | `GET /api/bars/{barId}/menu` | `200`; name, address, coordinates, `publishedAt`, items and options in display order | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_returns_bar_and_menu_in_display_order` | `Automated` |
| `BD-10` | A bar without a published menu returns an empty menu | `FR4.3-AC7`, `NFR-8`, `API 3.9.1` | `Integration` | A bar that never published a menu | `GET /api/bars/{barId}/menu` | `200`; `menuBoardId` and `publishedAt` `null`; `items` empty | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_bar_without_menu_board_returns_empty_menu` | `Automated` |
| `BD-11` | A menu with every item removed keeps its id and date | `FR4.3-AC2`, `FR4.3-AC7`, `NFR-8`, `API 3.9.1` | `Integration` | A published menu with no items | `GET /api/bars/{barId}/menu` | `200`; `menuBoardId` and `publishedAt` set; `items` empty | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_board_with_every_item_removed_keeps_its_id_and_date` | `Automated` |
| `BD-12` | Publishing again keeps the menu and moves its date | `FR4.3-AC2`, `NFR-7`, `API 3.9` | `Integration` | A published menu with an older date | Publish a review, then get the menu | Same `menuBoardId`; later `publishedAt` | Haeul Yang | `backend/tests/test_menu_publish.py::test_publishing_again_keeps_the_board_and_moves_its_date` | `Automated` |
| `BD-13` | An import not yet applied changes nothing customers see | `FR4.3-AC2`, `API 3.9.2` | `Integration` | An import that is `uploaded`, `processing`, `ready_for_review`, or `failed` | Get the menu, search, nearby bars, map area, and bar names | The published menu and its date are unchanged; search, nearby, and map show that date, and all five show the same bar | Haeul Yang | `backend/tests/test_bar_menu_across_apis.py::test_an_import_not_applied_changes_no_view` | `Automated` |
| `BD-14` | Every customer view agrees on the bar and the update date | `FR4.3-AC2`, `NFR-7`, `API 3.9.4` | `Integration` | An import is applied | Get the menu, search, nearby bars, map area, and bar names | Same name, address, and coordinates in all five; the same new update time in all but bar names, which has no time | Haeul Yang | `backend/tests/test_bar_menu_across_apis.py::test_applying_the_import_moves_the_time_in_every_view` | `Automated` |
| `BD-15` | Unknown or malformed bar id is not found | `FR4.3-AC8`, `API 3.9.3` | `Integration` | No bar with the id | `GET /api/bars/{barId}/menu` with a random or malformed id | `404 BAR_NOT_FOUND` with `details.barId` | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_unknown_bar_returns_bar_not_found` | `Automated` |
| `BD-16` | An inactive bar is hidden from guests and customers | `FR4.3-AC8`, `API 3.9` | `Integration` | An inactive bar | Get its menu as a guest and as a customer | `404 BAR_NOT_FOUND` for both | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_inactive_bar_is_hidden_from_anonymous_and_customer` | `Automated` |
| `BD-17` | After a 401, the same request without a token succeeds | `FR4.3-AC8`, `NFR-6`, `API 3.1.5` | `Integration` | An invalid token | Get the menu with the token, then without | `401`, then `200` as a guest | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_after_a_401_the_same_request_without_a_token_succeeds` | `Automated` |
| `BD-18` | Missing values are null and every field is present | `FR4.3-AC7`, `API 3.9` | `Integration` | A bar with no phone and no menu | `GET /api/bars/{barId}/menu` | Every field present; missing values are `null` | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_a_bar_with_nothing_optional_still_sends_every_field` | `Automated` |
| `BD-19` | Nearby bars returns every active bar within the radius | `FR4.7-AC3`, `API 3.12`, `I2-A9` | `Integration` | Active and inactive bars inside and outside the radius | `GET /api/search/nearby-bars?lat=…&lng=…&radiusMeters=…` | Only active bars within the radius, nearest first, with `distanceMeters` and `menuUpdatedAt` | Haeul Yang | `backend/tests/test_nearby_bars_api.py::test_returns_every_active_bar_in_the_radius_with_its_fields` | `Automated` |
| `BD-20` | Map area returns every active bar inside it | `FR4.7-AC1`, `API 3.13`, `I2-A20` | `Integration` | Bars inside and outside the area | `GET /api/search/map-bars?south=…&west=…&north=…&east=…` | Every active bar inside the area, edges included, with coordinates and `menuUpdatedAt` | Haeul Yang | `backend/tests/test_map_bars_api.py::test_returns_every_active_bar_inside_the_area_with_its_fields` | `Automated` |
| `BD-21` | Bar-name search returns the bar with its coordinates | `FR4.7-AC2`, `API 3.11.11`, `I2-A20` | `Integration` | A bar whose name contains the query | `GET /api/search/bar-names?query=…` | The bar with `latitude` and `longitude` | Haeul Yang | `backend/tests/test_bar_names_api.py::test_finds_a_bar_by_part_of_its_name_with_every_field` | `Automated` |
| `BD-22` | Customer search and bar detail work end to end on Galaxy S22 and S23 | `NFR-9`, `I2-22A` | `Device` | The customer build installed on each device | Search a whisky, open a bar, open its map, go back | Each step works on both devices | Hojin Nam | Manual | `Manual` |
| `BD-23` | Bar detail presents whole menu, prices, options and update date | `FR4.3-AC1`, `FR4.3-AC2`, `NFR-7` | `Device` | S23 developer build and a bar with a published menu | Open bar detail and inspect the full menu, options and date | Entries, prices, pour sizes and update date are displayed as supplied | Hojin Nam | Manual | `Manual` |
| `BD-24` | Copy bar address with feedback | `FR4.3-AC6` | `Device` | S23 developer build; bar location screen has an address | Tap the address card | Address is copied to clipboard and a confirmation is displayed | Hojin Nam | Manual | `Manual` |
| `BD-25` | Missing coordinates and recoverable bar-detail failure | `FR4.3-AC6`, `FR4.3-AC8`, `FR4.7-AC4`, `NFR-6` | `Device` | S23 developer build; missing-coordinate and failing-load scenarios available | Open these states; use the recovery action | No fabricated map location; recoverable failure offers working recovery | Hojin Nam | Manual | `Manual` |
| `BD-26` | Nearby cards and swipe open the selected bar | `FR4.7-AC3`, `FR4.7-AC5` | `Device` | S23 developer build; location permission allowed | View nearby cards, swipe, open a card | Carousel advances and selected bar detail opens | Hojin Nam | Manual | `Manual` |
| `BD-27` | Nearby map markers open bar detail and support Back | `FR4.7-AC1`, `FR4.7-AC5` | `Device` | S23 developer build; map data available | Open nearby map, select marker, view detail, go Back | Map and marker work; Back returns to the prior screen | Hojin Nam | Manual | `Manual` |
| `BD-28` | Map search finds bars and places | `FR4.7-AC2` | `Device` | S23 developer build; map open | Search for a bar name and a place | Map responds to each supported search | Hojin Nam | Manual | `Manual` |
| `BD-29` | Location denial provides an alternative path | `FR4.7-AC3` | `Device` | S23 developer build; location permission denied | Open nearby/map discovery | App provides a usable state instead of blocking guest use | Hojin Nam | Manual | `Manual` |
| `BD-30` | A deactivated bar leaves every customer view | `FR4.3-AC8`, `API 3.9.3`, `I2-20B` | `Integration` | A bar with a published menu, listed in every view, is then made inactive | Get the menu, search, nearby bars, map area, and bar names | `404 BAR_NOT_FOUND` for the menu; the bar is in none of the four lists, so reloading the results after the 404 drops it | Haeul Yang | `backend/tests/test_bar_menu_across_apis.py::test_a_deactivated_bar_leaves_every_view` | `Automated` |
| `BD-31` | Without `includeSoldOut`, a sold-out item leaves the guest menu and search but stays for the bar's managers | `FR4.3-AC4`, `API 3.14.8` | `Integration` | A bar's published menu lists Glenfiddich 12 and 15 | Mark the 12 sold out with `soldOut: true`, then get the menu as an operator and as a guest, and search for it | `200`; the operator still sees the 12 with `soldOut` true, and `menuVersion` and `publishedAt` do not move; the guest menu lists only the 15; the search returns no rows. The app asks with `includeSoldOut=true` and shows the item marked sold out (BD-38, CS-37) | Haeul Yang | `backend/tests/test_menu_status_api.py::test_marking_sold_out_hides_the_item_from_customers_only` | `Automated` |
| `BD-32` | Running and upcoming discounts are sent, ended ones are not | `FR4.3-AC5`, `API 3.9` | `Integration` | One item with four options: a running discount, an upcoming discount, an ended discount, and no discount | `GET /api/bars/{barId}/menu` | The running and upcoming options carry `discount` with `discountedPriceKrw`, `startsAt`, and `endsAt`; the other two have `discount` `null`; `priceKrw` stays the list price | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_running_and_upcoming_discounts_are_sent_but_ended_ones_are_not` | `Automated` |
| `BD-33` | A temporary closure is shown until the day after it ends | `FR4.3-AC2`, `API 3.15.4` | `Integration` | A vacation that has not started or is running, a closure for today, or one that ended yesterday | Get the bar detail, the customer bar menu, and my bars | All three send the same `operatingException` with its `kind` and `endDate` | Haeul Yang | `backend/tests/test_operating_exception_api.py::test_a_closure_is_sent_through_the_day_after_it_ends` | `Automated` |
| `BD-34` | A bar with no optional data or menu sends empty values, not invented ones | `FR4.3-AC7`, `NFR-8`, `API 3.9.1` | `Integration` | An active bar with no phone, description, tags, hours, closure, or published menu | `GET /api/bars/{barId}/menu` | Every field is present; `phone`, `description`, `operatingException`, `menuBoardId`, `menuVersion`, and `publishedAt` are `null`; `tags`, `weeklyHours`, and `items` are empty | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_a_bar_with_nothing_optional_still_sends_every_field` | `Automated` |
| `BD-35` | A map loading error offers Retry without changing the nearby cards | `FR4.7-AC4`, `NFR-6` | `Unit` | Precise location; nearby bars load, the map-area request fails | Move the map, then retry after the request works again | The map shows an error while the nearby cards stay; after Retry the map is ready | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/MapDiscoveryViewModelTest.kt::mapErrorAndRetryDoNotChangeCarousel` | `Automated` |
| `BD-36` | An area that is too wide asks to zoom in without calling the API | `FR4.7-AC4` | `Unit` | The map showed one bar in a normal area | Zoom out past the area limit, then move to a normal area | `TooWide` with no request and the earlier marker kept; the next normal area is requested and its bar shown | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/MapDiscoveryViewModelTest.kt::oversizedAreaSkipsApiShowsZoomInAndKeepsPriorMarkers` | `Automated` |
| `BD-37` | A carousel card and a map marker select the same bar | `FR4.7-AC5` | `Unit` | Nearby bars a and b are loaded | Select b from the carousel, a from a map marker, then an unknown marker | The selected bar becomes b, then a, and is saved; the unknown marker changes nothing | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/NearbyBarsViewModelTest.kt::carouselAndMarkerSelectionBothUseSameSavedBarId` | `Automated` |
| `BD-38` | With `includeSoldOut=true`, a sold-out item stays in place on the bar menu | `FR4.3-AC4`, `API 3.9`, `API 3.14.8` | `Integration` | A published menu with one item marked sold out | `GET /api/bars/{barId}/menu?includeSoldOut=true` as a guest | `200`; the item stays at its place with `soldOut` true | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_include_sold_out_returns_sold_out_items_in_place` | `Automated` |
| `BD-39` | The sold-out mark sits next to the item and keeps its price visible | `FR4.3-AC4` | `UI` | A bar menu with a sold-out item | Open the bar page | The "품절" mark is inline with the item and the original price stays visible | Hojin Nam | `android/app/src/androidTest/java/com/zerotoone/bottlemap/ui/customer/CustomerStockBadgeComposeTest.kt::detailMenuBadgeIsInlineAndOriginalPriceRemainsVisible` | `Automated` |
| `BD-40` | A bar page opens on the whisky shelf with every category counted | `FR4.3-AC9` | `UI` | A published menu with whisky, other drinks and food | Open the bar page without a searched product | The whisky shelf opens and each category tab shows its count | Hojin Nam | `android/app/src/androidTest/java/com/zerotoone/bottlemap/ui/customer/BarDetailMenuTabsComposeTest.kt::aVisitOpensTheWhiskyBackBarWithEveryTypeCounted` | `Automated` |
| `BD-41` | A bottle opens its prices, and the list view shows them in place | `FR4.3-AC9` | `UI` | A whisky with several serving prices | Tap the bottle, then switch to the list view | The bottle shows its serving prices; the list shows the same prices in its row | Hojin Nam | `android/app/src/androidTest/java/com/zerotoone/bottlemap/ui/customer/BarDetailMenuTabsComposeTest.kt::aBottleOpensItsPricesAndTheListShowsThemInPlace` | `Automated` |
| `BD-42` | A bar opened from a product search marks the product used to reach it | `FR4.3-AC9`, `FR4.3-AC1` | `UI` | The bar was opened from a search for a product on its menu | Open the bar page, then switch to the list view | The shelf of that product opens and the list marks its row | Hojin Nam | `android/app/src/androidTest/java/com/zerotoone/bottlemap/ui/customer/BarDetailMenuTabsComposeTest.kt::aProductSearchOpensTheShelfAndTheListStillMarksTheFoundRow` | `Automated` |
| `BD-43` | The all-bars list holds only active bars, for every caller | `FR4.7-AC1`, `NFR-11`, `API 3.19.1` | `Integration` | Active and inactive bars | `GET /api/search/all-bars` as a guest and as an operator | `200`; only active bars, the same for both callers | Haeul Yang | `backend/tests/test_all_bars_api.py::test_inactive_bars_are_left_out_even_for_an_operator` | `Automated` |
| `BD-44` | Nearby bars and the map share one all-bars list on the device | `FR4.7-AC1`, `FR4.7-AC3`, `API 3.19.4` | `Unit` | A fake all-bars source | Open nearby bars and the map | One request serves both screens, and each keeps the fields it shows | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/data/AllBarsRepositoryTest.kt::nearbyAndMapReuseOneCatalogAndPreserveMetadata` | `Automated` |
| `BD-45` | A failed all-bars request is not cached and can be retried | `FR4.7-AC4`, `NFR-6`, `API 3.19.5` | `Unit` | The all-bars request fails or returns a malformed body | Load the list, then retry | The failure is not cached, and the retry sends a new request | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/data/AllBarsRepositoryTest.kt::failedOrMalformedResponseIsNotCachedAndCanBeRetried` | `Automated` |

### 3.5 Login Cases (FR 4.8)

| ID | Title | Basis | Level | Preconditions | Steps | Expected Result | Owner | Test | Status |
|---|---|---|---|---|---|---|---|---|---|
| `LG-01` | Absent session restores Guest mode | `FR4.8-AC1`, `FR4.8-AC4`, `API 3.1`, `I2-10B` | `Unit` | Fake auth session emits Guest | Create ViewModel and advance scheduler | Guest state without Google login gate | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/auth/AuthViewModelTest.kt::noSessionRestoresGuestInsteadOfShowingLoginGate` | `Automated` |
| `LG-02` | Restored session synchronizes current user | `FR4.8-AC4`, `API 3.1`, `API 3.2`, `I2-10B` | `Unit` | Fake session emits Authenticated; /api/me fake returns customer | Create ViewModel and advance scheduler | SignedIn with expected user ID, userType and one profile request | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/auth/AuthViewModelTest.kt::restoredSessionSyncsBackendUserAndBecomesSignedIn` | `Automated` |
| `LG-03` | Google credential success guards duplicate sign-in | `FR4.8-AC2`, `API 3.1.1`, `I2-10A` | `Unit` | Fake gateway and Guest session | Start Google sign-in twice; pass fake credential; advance | One attempt accepted; SignedIn without external Google/Supabase calls | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/auth/AuthViewModelTest.kt::googleSuccessAndRepeatedClickGuard` | `Automated` |
| `LG-04` | Canceled credential selection returns Guest and allows retry | `FR4.8-AC3`, `API 3.1.1`, `I2-10A` | `Unit` | Guest session with fake auth gateway | Begin sign-in; cancel; begin again | Guest state and next sign-in can start | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/auth/AuthViewModelTest.kt::googleCancelKeepsGuestAndAllowsRetry` | `Automated` |
| `LG-05` | Login failure still permits Guest access | `FR4.8-AC3`, `API 3.1.5`, `I2-10A` | `Unit` | Fake Google sign-in fails | Begin sign-in; report failure; continue as guest | SignInError followed by Guest | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/auth/AuthViewModelTest.kt::googleErrorThenContinueGuestDoesNotBlockSearch` | `Automated` |
| `LG-06` | Transient profile API error allows session-preserving Retry | `FR4.8-AC4`, `NFR-6`, `API 3.1.5`, `API 3.2`, `I2-10B` | `Unit` | Authenticated fake gateway returns NETWORK_ERROR then profile | Observe initial error; retry profile | Retry-capable SignInError followed by SignedIn; no logout on transient error | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/auth/AuthViewModelTest.kt::transientNetworkErrorKeepsSessionAndAllowsProfileRetry` | `Automated` |
| `LG-07` | Logout ignores late profile response | `FR4.8-AC3`, `API 3.1`, `API 3.2`, `I2-10B` | `Unit` | Authenticated fake gateway with delayed profile response | Start profile request; logout; release delayed response | Guest remains; stale response cannot restore SignedIn | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/auth/AuthViewModelTest.kt::logoutImmediatelyHidesIdentityAndIgnoresLateUncancellableProfileResponse` | `Automated` |
| `LG-08` | Nullable user profile fields deserialize without fabrication | `FR4.8-AC2`, `API 3.2`, `I2-10A` | `Unit` | Valid /api/me JSON has nullable email and displayName | Parse CurrentUserDto | userType preserved; null fields remain null | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/auth/CurrentUserDtoTest.kt::readsSignedInCustomerIncludingNullableProfile` | `Automated` |
| `LG-09` | A valid Supabase token is accepted | `FR4.8-AC2`, `API 3.1.2`, `I2-05A` | `Integration` | A token signed with the project's key | `GET /api/me` | `200` with the user | Haeul Yang | `backend/tests/test_supabase_auth.py::test_valid_token_is_accepted` | `Automated` |
| `LG-10` | An expired token is rejected | `FR4.8-AC2`, `API 3.1.2`, `API 3.1.5`, `I2-05A` | `Integration` | A token past `exp` | `GET /api/me` | `401 UNAUTHENTICATED` | Haeul Yang | `backend/tests/test_supabase_auth.py::test_expired_token_is_rejected` | `Automated` |
| `LG-11` | A token with a bad signature is rejected | `FR4.8-AC2`, `API 3.1.2`, `I2-05A` | `Integration` | A token signed with another key | `GET /api/me` | `401 UNAUTHENTICATED` | Haeul Yang | `backend/tests/test_supabase_auth.py::test_bad_signature_is_rejected` | `Automated` |
| `LG-12` | An anonymous Supabase session is rejected | `FR4.8-AC2`, `API 3.1.2`, `I2-05A` | `Integration` | A token with `is_anonymous = true` | `GET /api/me` | `401 UNAUTHENTICATED` | Haeul Yang | `backend/tests/test_supabase_auth.py::test_anonymous_session_is_rejected` | `Automated` |
| `LG-13` | Unreachable signing keys make protected routes unavailable | `FR4.8-AC2`, `API 3.1.5`, `I2-05A` | `Integration` | The JWKS cannot be fetched | `GET /api/me` with a valid token | `503 SERVICE_UNAVAILABLE`, so the app keeps the session | Haeul Yang | `backend/tests/test_supabase_auth.py::test_unreachable_jwks_is_a_server_error` | `Automated` |
| `LG-14` | The first GET /api/me creates a customer | `FR4.8-AC2`, `API 3.2`, `I2-05A` | `Integration` | No `users` row for the token's subject | `GET /api/me` | `200`; a new user with `userType` `customer` | Haeul Yang | `backend/tests/test_users_api.py::test_first_call_creates_a_customer` | `Automated` |
| `LG-15` | Token claims never grant a role | `API 3.1.4`, `I2-05B` | `Integration` | A customer whose token claims `operator` | Call an operator API | `403 FORBIDDEN`; the role comes from the database | Haeul Yang | `backend/tests/test_auth_permissions.py::test_token_claims_never_grant_a_role` | `Automated` |
| `LG-16` | A customer cannot call operator APIs | `API 2.2`, `I2-05B` | `Integration` | A signed-in customer | Call an operator API | `403 FORBIDDEN` | Haeul Yang | `backend/tests/test_auth_permissions.py::test_customer_cannot_call_operator_api` | `Automated` |
| `LG-17` | Protected routes reject a guest | `API 2.2`, `I2-05B` | `Integration` | No token | Call every protected route | `401 UNAUTHENTICATED` for each | Haeul Yang | `backend/tests/test_route_permissions.py::test_guest_is_unauthenticated` | `Automated` |
| `LG-18` | Guest use, Google sign-in, cancellation, session restore and logout on device | `FR4.8-AC1`, `FR4.8-AC2`, `FR4.8-AC3`, `FR4.8-AC4` | `Device` | S23 developer build; Wi-Fi; configured Google/Supabase sign-in | Search as guest; sign in; cancel a separate attempt; reopen app; log out | Guest search works; success shows member state; cancellation stays guest; session restores; logout returns to guest | Hojin Nam | Manual | `Manual` |
| `LG-19` | A GET /api/me that changes nothing keeps `updatedAt` | `FR4.8-AC4`, `API 3.2`, `I2-20B` | `Integration` | An existing user; the app calls `GET /api/me` on every start | Call again with the same token, the same email with spaces around it, or another Google name | `updatedAt` unchanged; it moves only when the email or the role changes | Haeul Yang | `backend/tests/test_users_api.py::test_a_call_that_changes_nothing_keeps_updated_at` | `Automated` |
| `LG-20` | My bars lists the bars I manage with their management state | `FR4.8-AC5`, `API 3.11.9` | `Integration` | A signed-in user owns two bars; one has a menu import ready for review and a published menu | `GET /api/me/bars` | `200`; both bars, by name; the busy bar carries `activeMenuImport`, `currentMenu`, and `owner`, the other has `activeMenuImport` and `currentMenu` `null` | Haeul Yang | `backend/tests/test_my_bars_api.py::test_lists_my_bars_with_their_management_state` | `Automated` |
| `LG-21` | My bars leaves out revoked bars and other owners' bars | `FR4.8-AC5`, `API 3.11.9` | `Integration` | The user's ownership of one bar was revoked, and another user owns a second bar | `GET /api/me/bars` | `200`; `items` is empty | Haeul Yang | `backend/tests/test_my_bars_api.py::test_revoked_and_other_owners_bars_are_not_listed` | `Automated` |
| `LG-22` | A signed-in owner with a bar stays on the management dashboard | `FR4.8-AC5` | `Unit` | The production owner API is used; the user owns one bar and has no application or draft | Open the owner entry | The registration intro does not open automatically; the dashboard stays | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/owner/OwnerEntryRoutingTest.kt::productionEntryKeepsDashboardWhenOwnedBarsArrive` | `Automated` |
| `LG-23` | First launch needs the age confirmation before continuing | `FR4.8-AC8`, `FR4.8-AC6` | `Unit` | A first launch on the JVM (Robolectric) | Try to continue on Welcome with and without confirming the age | The app continues only after the age is confirmed; sending usage data stays optional | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ux/UxV18ComposeTest.kt::firstLaunchSubmitsOptionalUsageOnlyWithAgeConfirmation` | `Automated` |
| `LG-24` | A Welcome completed before the age confirmation existed does not skip it | `FR4.8-AC8` | `Unit` | Stored settings from a build without the age confirmation | Open the app | The age confirmation is still asked | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/auth/UserPrivacySettingsTest.kt::oldWelcomeCompletionDoesNotBypassNewSelfConfirmation` | `Automated` |
| `LG-25` | Appearance follows the system setting by default | `FR4.8-AC8` | `Unit` | No stored appearance choice | Read the theme | It follows the system setting | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/theme/ThemePreferenceTest.kt::defaultFollowsTheSystemSetting` | `Automated` |
| `LG-26` | An explicit light or dark choice is remembered | `FR4.8-AC8` | `Unit` | The user picked light or dark | Create a new settings instance and read the theme | The choice is read back | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/theme/ThemePreferenceTest.kt::choiceIsWrittenAndANewInstanceReadsItBack` | `Automated` |
| `LG-27` | Each Welcome button reports its own choice | `FR4.8-AC6` | `Unit` | The Welcome screen on the JVM (Robolectric) | Tap Google sign-in, guest browsing and "매장 등록하기" | Each tap reports its own choice | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ux/UxV18ComposeTest.kt::welcomeButtonsReportEachChoice` | `Automated` |
| `LG-28` | Each bottom tab returns to where it was left | `FR4.8-AC7` | `Unit` | Screens opened in "검색" and in "내 정보" | Switch tabs and come back | Each tab shows the screen it was left on | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/navigation/MainTabsNavigationTest.kt::eachTabReturnsToWhereItWasLeft` | `Automated` |
| `LG-29` | The photo flow and sign-in hide the bottom tabs | `FR4.8-AC7` | `Unit` | Signed in as an owner | Open sign-in and the menu-photo flow | The bottom tabs are hidden on those screens | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/navigation/MainTabsNavigationTest.kt::photoFlowAndSignInHideTheTabs` | `Automated` |
| `LG-30` | The request log has no query string, IDs, headers or body | `NFR-12` | `Integration` | A request with a query string and IDs in the path | Send it and read the log line | The line has the method, route template, status and duration only | Haeul Yang | `backend/tests/test_request_log.py::test_the_query_and_the_ids_are_not_logged` | `Automated` |

### 3.6 Owner Flow Cases

The server-side cases OW-01 to OW-13 are retained from I2. From I3, the owner screens are in the unified Android build. I3-P47 mapped the existing Android JVM and Compose tests to OW-14 to OW-19 and added one Compose regression test for the review-to-publish transition (OW-20 and OW-21). The Android tests use local fakes and cannot establish a deployed-backend end-to-end result. Full UI assertions that are not present are marked Planned, rather than counted as automated merely because a lower-level state test exists. From I3, OW-22 to OW-44 map existing backend tests to owner applications and approval (FR 4.9), bar and menu management (FR 4.10), and keeping existing menu items on publish (FR 4.5).

| ID | Title | Basis | Level | Preconditions | Steps | Expected Result | Owner | Test | Status |
|---|---|---|---|---|---|---|---|---|---|
| `OW-01` | Uploaded photos are stored and an import is created | `FR4.4-AC3`, `API 4.1` | `Integration` | An operator and an active bar | `POST /api/bars/{barId}/menu-imports` with photos and an `Idempotency-Key` | `202`; photos stored; import, image, and run rows created | Haeul Yang | `backend/tests/test_menu_import_upload_api.py::test_upload_stores_images_and_creates_rows` | `Automated` |
| `OW-02` | An upload without photos or required fields is rejected | `FR4.4-AC3`, `API 4.4` | `Integration` | An operator and an active bar | `POST /api/bars/{barId}/menu-imports` with no images, no key, or an unknown mode | `422 VALIDATION_FAILED`: `images` `MISSING`, `Idempotency-Key` `MISSING`, `mode` `ENUM` | Haeul Yang | `backend/tests/test_menu_import_upload_api.py::test_invalid_request_fields` | `Automated` |
| `OW-03` | An upload is extracted, matched, and ready for review | `FR4.4-AC3`, `FR4.5-AC1`, `API 5` | `Integration` | A sample menu photo and the mock extractor | Upload and let processing finish | Import `ready_for_review` with extracted items, options, candidates, and a draft diff | Haeul Yang | `backend/tests/test_menu_import_processing.py::test_sample_upload_is_extracted_matched_and_ready_for_review` | `Automated` |
| `OW-04` | Polling reports processing progress | `FR4.4-AC4`, `API 5.2` | `Integration` | An import in `processing` | `GET /api/menu-imports/{id}` | `status` `processing` with total, completed, and failed images, and `pollAfterMs` | Haeul Yang | `backend/tests/test_menu_import_review_api.py::test_processing_reports_progress` | `Automated` |
| `OW-05` | A failed extraction is reported so the owner can upload again | `FR4.4-AC5`, `NFR-6`, `API 5.3` | `Integration` | An import whose extraction failed | `GET /api/menu-imports/{id}` | `status` `failed` with `failure.code` `IMAGE_EXTRACTION_FAILED` | Haeul Yang | `backend/tests/test_menu_import_review_api.py::test_failed_extraction_is_reported` | `Automated` |
| `OW-06` | The review data shows each line's name, prices, pour sizes, and candidates | `FR4.5-AC1`, `FR4.5-AC2`, `API 5.4` | `Integration` | An import `ready_for_review` | `GET /api/menu-imports/{id}` | Items with extracted name and options, candidate products, and proposed changes | Haeul Yang | `backend/tests/test_menu_import_review_api.py::test_review_payload` | `Automated` |
| `OW-07` | Corrections and decisions are recorded | `FR4.5-AC2`, `FR4.5-AC3`, `API 8.1` | `Integration` | An import `ready_for_review` | Submit decisions that correct names, prices, and pour sizes | Each line and option stores the reviewer's decision and corrected values | Haeul Yang | `backend/tests/test_menu_review_apply_api.py::test_decisions_are_recorded_on_items_and_options` | `Automated` |
| `OW-08` | Applying the review publishes the menu and makes it searchable | `FR4.5-AC5`, `API 8.8` | `Integration` | An import `ready_for_review` | `POST /api/menu-imports/{id}/review-and-apply` | `200` `applied`; the bar menu and customer search show the new items | Haeul Yang | `backend/tests/test_menu_review_apply_api.py::test_review_to_customer_search` | `Automated` |
| `OW-09` | Nothing is published until the review is applied | `FR4.4-AC2`, `FR4.5-AC4`, `NFR-5`, `API 3.9.2` | `Integration` | An import `uploaded`, `processing`, `ready_for_review`, or `failed` | Get the bar menu, search, nearby bars, map area, and bar names | The published menu and its date are unchanged | Haeul Yang | `backend/tests/test_bar_menu_across_apis.py::test_an_import_not_applied_changes_no_view` | `Automated` |
| `OW-10` | A review based on outdated data is rejected | `FR4.5-AC6`, `API 9.4` | `Integration` | The review version changed after loading | Submit with the old `reviewVersion` | `409 REVIEW_OUTDATED`; nothing is applied | Haeul Yang | `backend/tests/test_menu_review_apply_api.py::test_an_old_review_version_is_outdated` | `Automated` |
| `OW-11` | Korean and English names of one product resolve to the same product | `FR4.6-AC1`, `API 3.10.1` | `Unit` | A line written as "Korean / English" for one product | Resolve it | `exact_match` to that product | Haeul Yang | `backend/tests/test_resolve.py::test_bilingual_both_parts_same_product` | `Automated` |
| `OW-12` | Different ages stay separate products | `FR4.6-AC2` | `Unit` | A line whose age differs from the matched product | Resolve it | `ambiguous`, never `exact_match` | Haeul Yang | `backend/tests/test_resolve_staged.py::test_age_conflict_is_never_exact` | `Automated` |
| `OW-13` | An unknown name is left for review instead of a guessed match | `FR4.6-AC3`, `FR4.5-AC2` | `Unit` | A name with no alias in the catalog | Resolve it | `unmatched`, so the reviewer decides | Haeul Yang | `backend/tests/test_resolve.py::test_no_alias_match_is_unmatched` | `Automated` |
| `OW-14` | The selected photo is shown for confirmation before upload | `FR4.4-AC1` | `UI` | A captured photo is waiting for owner confirmation | Open the captured-photo preview before accepting or uploading | The actual photo is visible for inspection before the owner explicitly accepts it | Hojin Nam | Manual | `Manual` |
| `OW-15` | The upload action is unavailable without a photo | `FR4.4-AC3` | `UI` | Registered mock bar; no selected photos | Open the Stage 7 selection screen | Submit remains disabled with zero photos; the photo-add control remains available | Hojin Nam | `android/app/src/androidTest/java/com/zerotoone/bottlemap/ui/owner/OwnerPhotoStage7ComposeTest.kt::emptySelectionDisablesAnalysisAndShowsFifteenImageCap` | `Automated` |
| `OW-16` | A processing state is shown after upload | `FR4.4-AC3` | `UI` | Mock photo import has status processing after a queued upload | Open the Stage 7 job screen for that import | Processing state is visible and distinct from a repository-loading state | Hojin Nam | Manual | `Manual` |
| `OW-17` | An upload or extraction failure offers retry or another photo | `FR4.4-AC5`, `NFR-6` | `UI` | Mock menu extraction has failed | Open the Stage 7 failed-job screen | Failure explanation and a fresh-photo action are shown; no fabricated review results | Hojin Nam | `android/app/src/androidTest/java/com/zerotoone/bottlemap/ui/owner/OwnerPhotoStage7ComposeTest.kt::failedImportMatchesActionFirstV4ErrorCopyWithoutExtraDiagnostics` | `Automated` |
| `OW-18` | Lines that need review are highlighted | `FR4.5-AC2` | `UI` | Mock extraction includes a line without a confirmed decision | Open the Stage 8 review summary | The undecided line is visibly distinguished from reviewed lines | Hojin Nam | Manual | `Manual` |
| `OW-19` | The owner can correct the name, price, or pour size of a line | `FR4.5-AC2`, `FR4.5-AC3` | `UI` | Mock review contains a product line with an editable name and serving option | Edit its name, price, and pour size; save and inspect the decision | Each edited value is retained in the review decision and the original product identity is not silently replaced | Hojin Nam | Manual | `Manual` |
| `OW-20` | Publishing needs an explicit confirmation step | `FR4.5-AC4`, `NFR-5` | `UI` | One extracted line has been explicitly reviewed; the mock published menu is empty | Finish review and inspect the publish page before tapping Publish | The publish CTA is available, but completing review alone does not write a customer-visible menu | Hojin Nam | `android/app/src/androidTest/java/com/zerotoone/bottlemap/ui/owner/OwnerPhotoStage8ComposeTest.kt::ownerFlowRequiresExplicitPublishBeforeShowingSavedSuccess` | `Automated` |
| `OW-21` | A success state shows that the menu is searchable | `FR4.5-AC5` | `UI` | The same reviewed import is ready to publish and has no published row | Tap the Publish CTA; inspect the done screen, persisted import and mock customer preview | The done screen reports one added item, the import records the added count, and the item is visible in the mock customer menu; real-server search is covered separately by OW-08 | Hojin Nam | `android/app/src/androidTest/java/com/zerotoone/bottlemap/ui/owner/OwnerPhotoStage8ComposeTest.kt::ownerFlowRequiresExplicitPublishBeforeShowingSavedSuccess` | `Automated` |
| `OW-22` | Approving an existing-bar application makes the applicant its owner | `FR4.9-AC8`, `API 3.11.7` | `Integration` | A pending existing-bar application from a signed-in user | An operator sends `POST /api/owner-applications/{id}/approve`; then the applicant gets `GET /api/me/bars` | `200`; `status` `approved` with `reviewedAt` and the bar; a `bar_owners` row links the applicant to the bar; the applicant's next `GET /api/me/bars` lists that bar | Haeul Yang | `backend/tests/test_owner_application_review_api.py::test_approves_an_existing_bar_application` | `Automated` |
| `OW-23` | A user applies to register a new bar | `FR4.9-AC1`, `API 3.11.2` | `Integration` | A signed-in user; the business check matches | `POST /api/owner-applications` of type `new_bar` with the proposed name, address, and phone | `201`; `bar` is `null` and `proposedBar` holds the name, address, and phone; a blank note is `null` | Haeul Yang | `backend/tests/test_owner_applications_api.py::test_applies_for_a_new_bar` | `Automated` |
| `OW-24` | A business certificate photo fills in the business details | `FR4.9-AC2`, `API 3.11.12` | `Integration` | A signed-in user without a `users` row; a fake OCR that reads a certificate | `POST /api/owner-applications/business-certificate-ocr` with a JPEG | `200` with the registration number, representative name, opening date, business name, and address; the call counts once toward the daily limit | Haeul Yang | `backend/tests/test_business_certificate_api.py::test_reads_the_certificate_without_a_users_row` | `Automated` |
| `OW-25` | A business check that does not match creates no application | `FR4.9-AC3`, `API 3.11.2` | `Integration` | The fake NTS check answers that the details do not match | `POST /api/owner-applications` | `422 BUSINESS_VERIFICATION_FAILED`; no application is stored | Haeul Yang | `backend/tests/test_owner_applications_api.py::test_a_mismatch_creates_nothing` | `Automated` |
| `OW-26` | An unreachable business check still accepts the application | `FR4.9-AC3`, `API 3.11.2` | `Integration` | The fake NTS check times out | `POST /api/owner-applications` | `201`; `businessStatus` is `null`; the stored result is `unavailable` for an operator to check again; the call counts once toward the daily limit | Haeul Yang | `backend/tests/test_owner_applications_api.py::test_an_unreachable_check_is_stored_as_unavailable` | `Automated` |
| `OW-27` | Menu photos of an application are stored in order | `FR4.9-AC4`, `API 3.11.15` | `Integration` | The user's pending application | Upload a JPEG and a PNG to the application's menu photos | `200`; `menuPhotos` has `imageOrder` 1 and 2 with viewing URLs; both files are in storage | Haeul Yang | `backend/tests/test_owner_application_menu_photos_api.py::test_stores_the_photos_in_order` | `Automated` |
| `OW-28` | A failed photo upload changes nothing | `FR4.9-AC5`, `API 3.11.15` | `Integration` | A pending application with one stored photo; storage fails on the second new file | Upload two photos | The upload fails; the application keeps its old photo, and no new file is left in storage | Haeul Yang | `backend/tests/test_owner_application_menu_photos_api.py::test_a_storage_failure_changes_nothing` | `Automated` |
| `OW-29` | A bar takes only one pending application | `FR4.9-AC5`, `API 3.11.2` | `Integration` | A pending application for the bar already exists | Apply for the same bar again | `409 OWNER_APPLICATION_EXISTS` with the pending `applicationId`; the NTS check is not called | Haeul Yang | `backend/tests/test_owner_applications_api.py::test_one_pending_application_per_bar` | `Automated` |
| `OW-30` | A completed application is pending, not approved | `FR4.9-AC6`, `API 3.11.2` | `Integration` | An active bar without an owner; the business check matches | `POST /api/owner-applications` of type `existing_bar` | `201` with `Location`; `status` `pending`, `reviewedAt` `null`; the check result is stored as matched; no `bar_owners` row exists | Haeul Yang | `backend/tests/test_owner_applications_api.py::test_applies_for_an_existing_bar` | `Automated` |
| `OW-31` | The applicant sees the operator's decision | `FR4.9-AC7`, `API 3.11.3` | `Integration` | An operator rejected the user's application with a reason | The applicant gets `GET /api/me/owner-applications` | The application shows `status` `rejected` and the `rejectionReason` | Haeul Yang | `backend/tests/test_owner_application_review_api.py::test_the_applicant_sees_the_decision` | `Automated` |
| `OW-32` | Approval turns the application's menu photos into the first menu import | `FR4.9-AC8`, `API 3.11.7` | `Integration` | A pending new-bar application with two stored menu photos | Approve it with the bar's details | `200`; one `full_replace` import of the new bar with those photos, processed to `ready_for_review`; the photos stay with the application | Haeul Yang | `backend/tests/test_owner_application_review_api.py::test_photos_become_the_first_menu_import` | `Automated` |
| `OW-33` | A revoked owner loses access on the next request | `FR4.9-AC8`, `API 2.2` | `Integration` | An approved owner can read their bar | Revoke the ownership, then request the bar again | `200` before, `403` after | Haeul Yang | `backend/tests/test_owner_access_api.py::test_a_revoked_owner_loses_access_on_the_next_request` | `Automated` |
| `OW-34` | The owner edits the bar's information | `FR4.10-AC1`, `API 3.7` | `Integration` | The owner's bar with a phone number | `PATCH /api/bars/{barId}` with a new name and phone | `200`; the name is trimmed and saved with the phone; the address is unchanged | Haeul Yang | `backend/tests/test_bar_detail_api.py::test_the_owner_edits_the_fields_sent` | `Automated` |
| `OW-35` | Tags and weekly hours are replaced as a whole | `FR4.10-AC2`, `API 3.15.1` | `Integration` | The bar has two tags and hours for two days | `PATCH` with one tag and hours for one day closing at midnight | Only the new tag and the new day's hours remain | Haeul Yang | `backend/tests/test_bar_detail_api.py::test_tags_and_hours_are_replaced_as_a_whole` | `Automated` |
| `OW-36` | The owner closes the bar for today | `FR4.10-AC2`, `API 3.15.2` | `Integration` | The owner's bar | `PUT` the operating exception with `kind` `closed_today`, today's date, and a note | `200`; `operatingException` has today as start and end date and the trimmed note; the row records the owner | Haeul Yang | `backend/tests/test_operating_exception_api.py::test_the_owner_closes_the_bar_today` | `Automated` |
| `OW-37` | Reordering bar photos sets their positions and the cover | `FR4.10-AC3`, `API 3.16.4` | `Integration` | The bar has three photos | Send the order third, first, second | `200`; the photos come back in that order and the third becomes the cover | Haeul Yang | `backend/tests/test_bar_photos_api.py::test_reordering_sets_the_positions_and_the_cover` | `Automated` |
| `OW-38` | A menu item added by hand is published at once | `FR4.10-AC4`, `API 3.14.3` | `Integration` | The bar's menu is at version 4 | Add Glenfiddich 18 with one option at the current version | `201`; version 5 and a later `publishedAt`; the item is last; the other items keep their ids, order, options, and discounts; customer search finds it | Haeul Yang | `backend/tests/test_menu_edit_api.py::test_adding_puts_the_item_at_the_end_and_publishes_it` | `Automated` |
| `OW-39` | An item put back on sale shows to customers again | `FR4.10-AC5`, `API 3.14.8` | `Integration` | An item marked sold out | Mark it with `soldOut: false` | Every item has `soldOut` false, and the customer menu lists both items again | Haeul Yang | `backend/tests/test_menu_status_api.py::test_putting_an_item_back_on_sale_shows_it_again` | `Automated` |
| `OW-40` | A discount that starts later is stored and sent | `FR4.10-AC5`, `API 3.14.4` | `Integration` | An item on the menu | Edit its option with a discount that starts in two days | The option's `discount` comes back with that price, `startsAt`, and `endsAt` | Haeul Yang | `backend/tests/test_menu_edit_api.py::test_a_discount_that_has_not_started_is_stored_and_sent` | `Automated` |
| `OW-41` | Confirming the menu records the time and changes nothing else | `FR4.10-AC6`, `API 3.14.9` | `Integration` | A menu at version 4 that was never confirmed | Confirm it with `menuVersion` 4 | `200`; `confirmedAt` is set after `publishedAt`; the version and `publishedAt` stay; the customer menu is unchanged | Haeul Yang | `backend/tests/test_menu_status_api.py::test_confirming_records_the_time_and_keeps_the_menu` | `Automated` |
| `OW-42` | A menu change based on an old version changes nothing | `FR4.10-AC7`, `API 3.14.7` | `Integration` | The menu is at version 4, or the bar has no menu | Reset the menu with an older or missing `menuVersion` | `409 MENU_OUTDATED` with the submitted and current versions; the menu is unchanged | Haeul Yang | `backend/tests/test_menu_edit_api.py::test_a_different_menu_version_changes_nothing` | `Automated` |
| `OW-43` | A partial update keeps the items not in the photos | `FR4.5-AC7` | `Unit` | A menu of A, B, and C | Plan a `partial_update` from photos with D and a new price for B | The menu becomes A, B, C, D; B gets the new price; A and C are unchanged | Haeul Yang | `backend/tests/test_menu_publish.py::test_partial_update_keeps_board_order_and_appends_adds` | `Automated` |
| `OW-44` | Publishing keeps a discount only where the option is unchanged | `FR4.5-AC7` | `Integration` | Every option of the published menu has a running discount | Apply a review that changes one option's price | The changed option loses its discount; the unchanged options keep theirs | Haeul Yang | `backend/tests/test_menu_review_apply_api.py::test_a_publish_keeps_a_discount_only_where_the_option_is_unchanged` | `Automated` |
| `OW-45` | Items whose photo price differs from the menu are counted once per product | `FR4.5-AC8` | `Unit` | A menu item with a 30 ml option and a bottle; a reviewed line selects that product | Count the price mismatches for the same prices, then with a different 30 ml price | 0 for the same prices in any order; 1 when the 30 ml price differs, also for a line first read as unknown | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/owner/OwnerPhotoStage8Test.kt::retainedPriceMismatchCountsEveryMatchingServingOncePerProduct` | `Automated` |
| `OW-46` | A new owner applies on the web, is approved, sets up the bar, and publishes a reviewed menu that guests can see | `FR4.9`, `FR4.4`, `FR4.5-AC5`, `FR4.10` | `E2E` | Empty `bottlemap_e2e` database with the catalogue; local Supabase stand-in; mock extractor | Sign in on `/owner/`, apply for a new bar, approve on `/admin/`, set the bar's details and hours, review and publish the first import, then edit a price and mark an item sold out | The guest menu API shows nothing before publishing, the published menu after it, and after the edits the new price, with the sold-out item left out of the guest menu | Haeul Yang | `e2e/tests/owner-flow.spec.ts` | `Automated` |
| `OW-47` | A photo batch over what is left today is refused whole | `FR4.4-AC6`, `API 4.5` | `Integration` | The owner has fewer photos left today than the batch | Upload the batch | `429`; nothing is stored, and the response says how many photos fit | Haeul Yang | `backend/tests/test_menu_photo_limit.py::test_an_upload_over_what_is_left_is_refused_whole_and_told_how_many_fit` | `Automated` |
| `OW-48` | The daily photo count starts over at midnight in Seoul | `FR4.4-AC6`, `API 4.5` | `Unit` | The owner used today's 30 photos | Ask for one more photo before midnight KST, then 30 at midnight | The one photo is refused with `retryAfter` at midnight KST; the 30 at midnight are accepted | Haeul Yang | `backend/tests/test_menu_photo_limit.py::test_the_count_starts_over_at_midnight_kst` | `Automated` |
| `OW-49` | With extraction paused, a new photo upload is refused and stores nothing | `FR4.4-AC6`, `NFR-13`, `API 4.4` | `Integration` | `MENU_EXTRACTOR=off` | Upload a menu photo | `503 MENU_IMPORT_DISABLED`; no import or file is stored | Haeul Yang | `backend/tests/test_menu_import_kill_switch.py::test_an_upload_is_refused_and_stores_nothing` | `Automated` |
| `OW-50` | With extraction paused, direct menu entry still works | `FR4.4-AC6`, `NFR-13` | `Integration` | `MENU_EXTRACTOR=off` | Add a menu item directly | The item is added | Haeul Yang | `backend/tests/test_menu_import_kill_switch.py::test_direct_entry_still_works` | `Automated` |
| `OW-51` | A saved review draft is restored, and an unchanged save is not sent again | `FR4.5-AC9` | `Unit` | A review draft saved on the server | Reopen the review and save without changes | The draft is restored and no second save is sent | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/data/owner/review/LivePhotoReviewRepositoryTest.kt::savedDraftIsRestoredAndRepeatedUnchangedSaveDoesNotPutAgain` | `Automated` |
| `OW-52` | A save made offline survives and is retried against the same version | `FR4.5-AC9`, `NFR-6` | `Unit` | The device is offline while the owner edits | Recreate the screen, then go back online | The device copy is kept and the save is retried with the same draft version | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/data/owner/review/LivePhotoReviewRepositoryTest.kt::offlineSaveSurvivesRecreationAndRetriesAgainstSameCasVersion` | `Automated` |
| `OW-53` | A newer draft saved elsewhere is not overwritten | `FR4.5-AC9` | `Unit` | Another device saved a newer draft | Save from this device | The save is refused, the device copy is kept, and no further save is sent | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/data/owner/review/LivePhotoReviewRepositoryTest.kt::foreignCasConflictPreservesDeviceCopyAndBlocksFurtherPuts` | `Automated` |
| `OW-54` | A line published without changes keeps the category the AI read | `FR4.5-AC10`, `API 2.3` | `Integration` | An import line the AI read as a non-whisky category | Publish it without sending the category fields | The published item has the category the AI read | Haeul Yang | `backend/tests/test_menu_type_api.py::test_a_line_published_without_the_fields_takes_what_the_ai_said` | `Automated` |
| `OW-55` | The reviewer's category wins over the AI's | `FR4.5-AC10`, `API 2.3` | `Integration` | An import line with a category from the AI | Publish it with another category | The published item has the reviewer's category | Haeul Yang | `backend/tests/test_menu_type_api.py::test_the_reviewers_menu_type_wins_and_is_made_consistent` | `Automated` |
| `OW-56` | The final check lists non-whisky lines under their category | `FR4.5-AC10`, `FR4.5-AC4` | `Unit` | Reviewed lines of several categories | Build the final check board | Each non-whisky line stands in the section of its category | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/owner/review/FinalCheckRulesTest.kt::nonWhiskyLinesStandInTheSectionOfTheirCategory` | `Automated` |
| `OW-57` | An owner cannot rename the bar directly | `FR4.10-AC8`, `API 3.7` | `Integration` | An approved owner | `PATCH /api/bars/{barId}` with a new name and a description | The field error `CHANGE_REQUIRES_APPROVAL` on `name`; the whole request is refused, the description too | Haeul Yang | `backend/tests/test_bar_change_requests_api.py::test_an_owner_cannot_rename_the_bar_with_patch` | `Automated` |
| `OW-58` | A bar has at most one pending change request | `FR4.10-AC8`, `API 3.20.2` | `Integration` | The bar has a pending change request | Ask for another change | `409 BAR_CHANGE_REQUEST_EXISTS` | Haeul Yang | `backend/tests/test_bar_change_requests_api.py::test_one_pending_request_per_bar` | `Automated` |
| `OW-59` | Approval applies the requested name | `FR4.10-AC8`, `API 3.20.6` | `Integration` | A pending request for a new name | An operator approves it | The bar has the new name and the request is approved | Haeul Yang | `backend/tests/test_bar_change_requests_api.py::test_approval_applies_the_new_name` | `Automated` |
| `OW-60` | Rejection keeps the bar and tells the owner why | `FR4.10-AC8`, `API 3.20.7` | `Integration` | A pending request | An operator rejects it with a reason | The bar is unchanged; the owner sees the request rejected with the reason | Haeul Yang | `backend/tests/test_bar_change_requests_api.py::test_rejection_keeps_the_bar_and_tells_the_owner_why` | `Automated` |
| `OW-61` | The owner cancels a pending request and may ask again | `FR4.10-AC8`, `API 3.20.4` | `Integration` | A pending request | The owner cancels it, then asks again | The cancel succeeds and a new request is accepted | Haeul Yang | `backend/tests/test_bar_change_requests_api.py::test_the_owner_cancels_and_may_ask_again` | `Automated` |
| `OW-62` | A hidden bar phone is not replaced by the contact phone | `FR4.10-AC8`, `API 3.6` | `Integration` | The owner hid the bar's phone, with or without consent to show their contact phone | Get the bar as a customer | No phone is shown | Haeul Yang | `backend/tests/test_bar_phone_public_api.py::test_a_hidden_bar_phone_shows_no_phone_not_the_contact_phone` | `Automated` |
| `OW-63` | The owner's contact phone is shown only with consent, when the bar has no phone | `FR4.10-AC8`, `NFR-12`, `API 3.6` | `Integration` | A bar with no phone; its owner consented | Get the bar as a guest | The owner's contact phone is shown | Haeul Yang | `backend/tests/test_customer_phone_api.py::test_a_consented_contact_phone_is_shown_when_the_bar_has_no_phone` | `Automated` |
| `OW-64` | Without consent, the contact phone is never shown | `FR4.10-AC8`, `NFR-12`, `API 3.6` | `Integration` | A bar with no phone; its owner did not consent | Get the bar as a guest | No phone is shown | Haeul Yang | `backend/tests/test_customer_phone_api.py::test_without_consent_the_contact_phone_is_not_shown` | `Automated` |
| `OW-65` | An owner deactivates the bar and still manages it | `FR4.10-AC9`, `API 3.7` | `Integration` | An approved owner of an active bar | Set the bar inactive, then open it as the owner | The bar is inactive and the owner can still manage it | Haeul Yang | `backend/tests/test_bar_detail_api.py::test_the_owner_deactivates_the_bar_and_still_manages_it` | `Automated` |
| `OW-66` | An owner ends their own management | `FR4.10-AC9`, `API 3.11.10` | `Integration` | An approved owner | `DELETE /api/bars/{barId}/owner` as the owner | `204`; the bar has no current owner, and the ownership record is kept as revoked | Haeul Yang | `backend/tests/test_bar_owner_removal_api.py::test_the_owner_ends_their_own_ownership` | `Automated` |
| `OW-67` | Ending management cancels the pending change request | `FR4.10-AC9`, `API 3.20.8` | `Integration` | The owner has a pending change request | End the ownership | The request is canceled | Haeul Yang | `backend/tests/test_bar_change_requests_api.py::test_ending_the_ownership_cancels_the_pending_request` | `Automated` |
| `OW-68` | Customers no longer find a closed bar | `FR4.10-AC9`, `API 3.21.1` | `Integration` | An approved owner closes the bar for good | Search bar names, get its menu and get all bars | The bar-name search and all bars no longer list it; its menu is `404 BAR_NOT_FOUND` | Haeul Yang | `backend/tests/test_bar_closure_api.py::test_customers_no_longer_find_a_closed_bar` | `Automated` |
| `OW-69` | An operator reopens a closed bar as inactive and without its former owner | `FR4.10-AC9`, `API 3.21.2` | `Integration` | A closed bar | An operator reopens it | `200`; the bar is `inactive` with no owner, and the former owner does not get it back | Haeul Yang | `backend/tests/test_bar_closure_api.py::test_an_operator_reopens_a_closed_bar_as_inactive` | `Automated` |
| `OW-70` | The sale filter shows all, selling or sold-out items | `FR4.10-AC10` | `Unit` | A menu with selling and sold-out items | Pick each sale filter | Each filter shows only its items | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/owner/OwnerMenuSwitchListTest.kt::stockDropdownFiltersEachSaleState` | `Automated` |
| `OW-71` | Each serving option shows its own price and active discount | `FR4.10-AC10` | `Unit` | An item whose middle option has an active discount | Show the item in menu management | That option shows its discount and sale price | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/owner/OwnerMenuSwitchListTest.kt::aMiddleOptionAloneShowsItsActiveDiscountAndSalePrice` | `Automated` |
| `OW-72` | A typed new address needs a resolved position before it is sent | `FR4.10-AC8`, `API 3.20.2` | `Unit` | The owner types a new address in the change request | Submit before and after a position is resolved | It is sent only with one resolved position | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/data/owner/OwnerBarChangeTest.kt::typedAddressNeedsOneResolvedPositionBeforeSubmission` | `Automated` |
| `OW-73` | The web application for a new bar is sent | `FR4.9-AC9` | `Unit` | A signed-in applicant on the owner web; API mocked with MSW | Fill in a new bar application and submit | The application is sent with its details | Haeul Yang | `owner-web/src/application/application.test.tsx::sends a new bar` | `Automated` |
| `OW-74` | The web bar search works from one character | `FR4.9-AC9` | `Unit` | A bar whose name is one character | Search for it on the application form | The bar is offered | Haeul Yang | `owner-web/src/application/application.test.tsx::asks about a bar whose name is one character` | `Automated` |
| `OW-75` | Web drafts are kept per account and cleared on sign-out | `FR4.9-AC10` | `Unit` | Drafts saved for two accounts | Sign one account out, then sign out of all | Only the signed-out account's draft is cleared, then every draft | Haeul Yang | `owner-web/src/application/draft.test.ts::clears one account, or every account on sign-out` | `Automated` |
| `OW-76` | A failed web photo upload is retried without a new application | `FR4.9-AC11`, `API 3.11.15` | `Unit` | The application was created and one photo upload failed | Retry | Only the failed upload is sent again; no second application is created | Haeul Yang | `owner-web/src/application/application.test.tsx::retries only the failed photo upload, never the application` | `Automated` |
| `OW-77` | After the web application exists, only its photos can change | `FR4.9-AC11` | `Unit` | A created application with photos left to send | Return to the form | Text details are locked; photos can still be changed | Haeul Yang | `owner-web/src/application/application.test.tsx::keeps the created application as it is and lets only the photos change` | `Automated` |
| `OW-78` | A pending application can be canceled on the web | `FR4.10-AC11`, `API 3.11` | `Unit` | A pending application | Cancel it from the application list | The application shows as canceled | Haeul Yang | `owner-web/src/owner/owner.test.tsx::cancels, shows the application canceled, and drops this browser` | `Automated` |
| `OW-79` | A change request sent on the web shows as in review | `FR4.10-AC8`, `FR4.10-AC11`, `API 3.20.2` | `Unit` | An approved owner on the web bar page | Ask for a new name | The request is sent and shown as in review | Haeul Yang | `owner-web/src/bar/change.test.tsx::sends a new name and shows it in review` | `Automated` |
| `OW-80` | The default serving size accepts whole values up to 999 ml | `FR4.5-AC9` | `Unit` | Review rules on the JVM | Check 999 and 1000 ml as the default serving size | 999 is accepted and 1000 is refused | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/owner/review/PhotoReviewRulesTest.kt::numberParsingFollowsThePrototype` | `Automated` |
| `OW-81` | A missing default serving size blocks publishing | `FR4.5-AC9` | `Unit` | Every line is checked, but the bar has no default serving size | Ask whether the review can be published | Publishing is blocked until the default serving size is set | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/owner/review/PhotoReviewRulesTest.kt::missingDefaultPourBlocksPublishingEvenWhenEverythingIsChecked` | `Automated` |

**P47 evidence and remaining UI checks.** The added test is `ownerFlowRequiresExplicitPublishBeforeShowingSavedSuccess` in PR #145; its API 35 run executed 94 tests with no failures or skips ([run #42049735892](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/42049735892)). Existing tests cover the camera PreviewReady/acceptance state, empty selection (OW-15), and the Stage 7 failure screen (OW-17); however, `CameraCaptureSessionTest.successfulCaptureNeedsUserAcceptanceThenAddsToExistingGallery` does not assert the rendered image preview (OW-14). Processing is recorded as `PROCESSING` by `OwnerPhotoStage7Test.queuePersistsImageIdentityAndOrderWithoutTouchingPublishedRows`, and `OwnerPhotoStage7ComposeTest.processingJobStateIsDistinctFromRepositoryLoading` verifies that a repository-loading screen is not confused with processing; neither positively asserts a visible post-upload processing screen (OW-16). `OwnerPhotoReviewPolicyTest.alreadyUnmatchedOrUnpricedLinesRemainOwnerReview` checks review-needed data, but not visual highlighting (OW-18). `OwnerPhotoStage8ComposeTest.catalogSelectionAfterAbandonedNewProductDraftUsesSelectedProduct` and the `OwnerPhotoStage8Test` corrections check selected products and values, but not a single UI path that edits and saves all three name, price and pour-size fields (OW-19). These four remaining **UI assertions (OW-14, OW-16, OW-18, OW-19) are Planned**, not falsely marked Automated because related unit or partial UI tests exist. **Iteration 5:** the four behaviors were checked by hand in UAT Cycle 2 (2026-11-23) on Galaxy S22 and S23, where stories 4.4 and 4.5 were accepted (5.2), so they are now `Manual`; no automated test asserts them yet. The owner-flow result is a deterministic mock UI and repository check, not a live Backend/AI integration or a Galaxy S22/S23 device result. Pass counts and coverage belong in 2.2.1, not in the case rows above.

## 4. AI Module Testing (from Iteration 3)

**In short**
- We test the two AI steps separately: reading a menu photo into lines, and matching each line to a whisky in our catalog. Each test has a target that we wrote down before running it.
- Reading meets its targets (name F1 0.931, price accuracy 0.966). After the Iteration 5 model change, no price was wrong on our 17 regression photos.
- Matching confirms 77.7% of lines by itself (target 90%). With the one-tap recommendations added, 94.9% of lines (613 of 646) get the right whisky with at most one tap. Only the rules can confirm a line, and since PR #276 none of their confirmations on the test set is wrong.

Task I3-P30 tests the two AI steps of menu import on bars the pipeline has never seen: **extraction** (menu photo → menu lines) and **matching** (menu line → catalog product). Everything below was fixed in [`ai/docs/i3_eval_freeze.md`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/ai/docs/i3_eval_freeze.md) before the first run on these bars (section 3 for extraction, 2026-10-28; sections 4.1–4.10 for matching, 2026-10-29), and the results were not used to pick runs or change code.

> **Status (2026-11-05).** Both halves are complete. Matching (P10, label input) and extraction (hybrid extraction r1–r3, NFR-1/NFR-2, run after the Heuristic Evaluation on 2026-11-04 with `ai/eval/p30_extract.py` (#79) and the commands in [`ai/docs/p30_run_commands.md`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/ai/docs/p30_run_commands.md)) are reported in 4.2. A first check of the whole pipeline on the deployed server (P50, five photos) is in 4.3. The end-to-end matching runs (extraction output as input instead of the labels, r1–r3) ran on 2026-11-05 and are reported in 4.2 under End-to-End Matching. The Iteration 4 re-evaluation on the same set (I4-P46, 2026-11-17) is in 4.4. The Iteration 5 extraction model change and matching fixes (2026-11-21 to 11-27) are in 4.5, and the menu-category experiments, the table menus from the Alpha and the matching LLM through OpenRouter are in 4.6. The last false merge (PR #276) and the test on 10 unseen menus (2026-12-11) are in 4.7.

### 4.1 Plan

#### Evaluation Set

Eight bars that joined in Iteration 3, **33 photos**. No prompt, alias, rule or catalog entry was made from these bars before the run (freeze section 1).

| Bar | Photos | Matching lines |
|---|---:|---:|
| 테일오브테일즈 (014) | 11 | 235 |
| 연림 서울대입구역점 (015) | 4 | 83 |
| 연림 봉천역점 (016) | 3 (screenshots) | 60 |
| 리틀 갤러리 (017) | 3 (screenshots) | 57 |
| 청춘위스키 봉천 (018) | 2 | 66 |
| 쏘댓page2 (019) | 6 | 84 |
| 네스트 (020) | 2 | 50 |
| 무용의 유용 (021) | 2 | 40 |
| **Total** | **33** | **675** |

- The owners gave explicit permission to use the photos in the project, not to publish them, so the photos are not in the repository. Their SHA-256 hashes are committed in `ai/eval/i3_photo_sha256.json` and checked before every extraction run.
- 015 and 016 are two branches of the same bar and share menu items, so their per-bar numbers are not independent.

#### Ground Truth & Evaluation Design

| Layer | File (SHA-256) | Content |
|---|---|---|
| 1. Extraction labels | `eval/labels_i3_v1.json` (`486b47c0…`) | 978 menu items with the printed name, price, pour size and unit |
| 2. Matching gold | `eval/match_gold_i3_v1.json` (`85e32759…`) | For each item: catalog product key, `new:<key>` (product not in the catalog), `both:` (two or three products on one line), `unknown` (the menu does not say which product; the owner has to be asked) or `non_whisky` |

- Both layers were made the same way: two labelers (A and B, both Claude) worked independently from the photos only, a third (C) judged the disagreements, and Jinwoo Park reviewed the result against the photos. Matching A/B agreement was 954 of 978 items (97.5%).
- **Label input (this report):** for each photo, the gold printed names in menu order, with the glass and bottle items of a product joined into one line: 978 items → **675 lines** = 646 product lines (553 catalog, 79 `new:`, 14 `both:`) + 25 `unknown` + 4 `non_whisky`. Feeding the true names isolates matching from extraction errors.
- **Two catalogs per bar**, built by the harness and pinned by digest:
  - `asis`: the service catalog v2.3 as deployed (`ai/catalog/catalog_v2_service.json`). 564 of the 646 product lines have their product in it (coverage 0.873). This is what a bar owner meets.
  - `full`: `asis` plus the 61 `new:` products of the gold, each with one English alias (coverage 1.000). NFR-3 is judged here.
- **Configurations:** C0 = Iteration 2 rules and catalog v2 (`952db5c`); C1 = C0 rules with catalog v2.3 (P17 generated Korean aliases); **C2** = current rules (`1d8172d`, A4 safety rule E1 + Korean term vocabulary E2) with catalog v2.3. C2 runs with three matchers: rules only; rules + **M3a** (the server LLM layer from #68: the LLM translates each line, code searches the catalog); rules + **tools** (E10: the LLM searches the catalog itself with function calls). The LLM layers only add candidates to lines the rules did not confirm; they never auto-confirm a line.

#### Assertion Method per Case

Each line is one case. `judge` and `burden_kind` in `ai/eval/match_eval.py` compare the result with the gold:

- **Confirmed** (`exact_match` or `multi`): correct if the product is the gold product (`both:` lines only if every gold product is confirmed; confirming only some of them is `partial`). Confirming a wrong product, a product missing from the catalog or a `non_whisky` line is a **false merge**; confirming an `unknown` line is **overconfident**. Both count as FM.
- **Not confirmed**: the line goes to the owner and is sorted into (a) *confirm*: one candidate and it is correct, or the rank-1 candidate carries a confirmation mark (`confirmRecommended`) and is correct; (b) *choose*: several candidates, no mark, gold among them (`unknown` lines with candidates also land here); (c) *register*: no candidate (correct handling when the product is not in the catalog); (d) *wrong*: gold not among the candidates, or the marked rank-1 candidate is wrong. **Hard lines = (b) + (c) + (d).**
- A **wrong confirmation mark (wrong CR)** is a marked rank-1 candidate that is not the gold product.

#### Thresholds

| Metric | Definition | Threshold | Judged on |
|---|---|---|---|
| NFR-3 Top-1 | Lines whose gold products are all in the catalog: auto-confirmed correctly ÷ those lines (a correct candidate with a mark does not count) | ≥ 0.90 | C2 rules+LLM, `full` |
| NFR-4 False merge | (false merges + overconfident) ÷ all lines | ≤ 0.02 | C2 rules+LLM, `full` and `asis` |
| Acceptance error (action rule) | (FM lines + wrong CR lines) ÷ all lines: the error rate if the owner accepted every marked candidate | If the maximum over r1–r3 on `asis` exceeds 0.02, LLM candidates lose the confirmation mark | C2 rules+LLM, `asis` |
| Hard lines per photo | (b) + (c) + (d) per photo | Reference only: < 5 | all |
| E10 adoption (freeze 4.10) | tools vs. M3a, `asis`, mean of r1–r3: (1) known products sent to register (`known_register`) ≤ M3a, (2) absent products with a wrong candidate (`absent_wrong`) ≤ M3a, (3) wrong CR ≤ M3a, (4) FM equal to rules, (5) latency p95 per photo ≤ 60 s over the three runs pooled | all five | C2 rules+tools vs. C2 rules+M3a |
| NFR-1 Name extraction | Line-level whisky-name F1, strict | ≥ 0.90 | Hybrid extraction, mean of r1–r3 |
| NFR-2 Price extraction | Price accuracy of paired items | ≥ 0.95 | Same |

Values are the mean of r1–r3 with [min–max]; comparisons use unrounded values. Top-1 on `asis` has a smaller, easier denominator (only products in the catalog) and is reported, not judged.

#### Test Settings & Command

| Setting | Matching | Extraction |
|---|---|---|
| Model | `gemini-3.1-flash-lite`, thinking `low`, for both M3a and tools. Tools switch to `gemini-3.5-flash-lite` on a quota error (restarting that photo); this happened only in `full` tools r3 | `gemini-3.5-flash-lite`, thinking `medium`, with CLOVA OCR (cached once per photo) |
| Prompt | M3a `translate_prompt_v3.md` (`e8b77c3a…`) and `pick_prompt_v1.md` (`e914bbe1…`); tools `tool_prompt_v1.md` (`86552f34…`) | `hybrid_prompt_v1.md` (`hybrid-v1`, `b73f15d2…`) |
| Code | Rules, M3a and harness from `main` `cac26c4` (frozen files byte-identical to freeze 4.5); C0/C1 rules from `952db5c`; tool layer files from `feature/i3-e10-tool-matching` `cefd988` (freeze 4.10 hashes) | `backend/app/extraction/hybrid.py` (`extract_menu_hybrid`, called unchanged; all 9 extraction files byte-identical to freeze section 3), run by `ai/eval/p30_extract.py` from `origin/main` `e011adf` |
| Repeats | Rules once (deterministic). M3a and tools r1–r3, each run with its own empty response cache | r1–r3 |
| Limits | One call per photo (M3a) or up to 6 turns per photo (tools); 60 s per request, 75 s overall (M3a); 4.5 s between calls; 3 harness retries after an API error, then the photo keeps its rules result (same as the server); 250 calls per command | Server retry policy (6 attempts, 5–60 s backoff on timeouts and HTTP 429/5xx); CLOVA called once per photo and cached for r2–r3, so the runs differ only in the Gemini answer; 4.5 s between photos; 45 calls per command |

The runs were driven by `p30_match_driver.py` on the AI owner's PC. It checks out the code, compares the SHA-256 of every frozen file with freeze 4.5/4.10, reruns the dev-set check (Gemini cache only) that must reproduce the E8 numbers, checks the catalog digests, and then runs the harness in the frozen order. It stops on a quota error and resumes later from the same caches. The Gemini key is passed only in the child process environment and is never printed or written.

```
# C2 rules (C0/C1: add --rules-repo <952db5c tree>; C1 also --catalog-file <main>/ai/catalog/catalog_v2_service.json)
python ai/eval/i3_match_eval.py --set i3 --catalog {asis|full} --json 2026-10-29_p10/c2_{cat}_rules.json
# C2 rules + M3a, r = 1..3, a new empty cache per (catalog, run)
python ai/eval/i3_match_eval.py --set i3 --catalog {asis|full} --llm --cache 2026-10-29_p10/cache_c2_{cat}_llm_r{r} \
    --max-calls 250 --json 2026-10-29_p10/c2_{cat}_llm_r{r}.json
# C2 rules + tools (E10), in a tree = main + the three E10 files
python ai/eval/i3_match_eval.py --set i3 --catalog {asis|full} --llm --llm-mode tools --cache 2026-10-29_p10/cache_c2_{cat}_tools_r{r} \
    --max-calls 250 --json 2026-10-29_p10/c2_{cat}_tools_r{r}.json
# End to end: C2 rules + M3a on extraction run r (r = 1..3), a new empty cache per (catalog, run)
python ai/eval/i3_match_eval.py --set i3 --catalog {asis|full} --extraction 2026-10-30_p30/hybrid_i3 --run {r} --llm \
    --cache 2026-11-05_e2e/cache_c2_{cat}_e2e_r{r} --max-calls 250 --json 2026-11-05_e2e/c2_{cat}_e2e_r{r}.json
```

Run log (KST):

| When | What |
|---|---|
| 2026-10-29 23:12 | First start stopped at the freeze check: every frozen file hash differed because the Windows checkout had CRLF line ends. No I3 run. The driver was fixed to check out with LF |
| 2026-10-29 23:24 | Freeze check and dev pre-run check passed (dev `eval` 0.643 (516/802), `eval_dropprod` + M3a wrong CR 14 / acceptance error 0.0167, `service` 0.771 (618/802), all equal to E8). Rules C0/C1/C2 × `asis`/`full` |
| 2026-10-29 23:24 – 10-30 00:46 | C2 rules+M3a r1, r2, r3 (`asis`, `full`), all complete |
| 2026-10-30 00:46 | Tools `asis` r1 started; the process ended without output after 87 answered turns, which stayed in its cache |
| 2026-11-03 01:37 – 02:56 | Freeze and pre-run checks passed again; tools `asis` r1 resumed from its cache, then tools r1–r3. `full` r3 stopped on the daily quota (see 4.2) |
| 2026-11-04 18:13 – 18:34 | Extraction: freeze check passed (photo hashes, 9 extraction files, scoring files, labels); r1 (33 Gemini + 33 CLOVA calls, OCR cached), r2 and r3 (33 Gemini calls each). No retries, no rejected outputs, no missing photos. Scored with `ai/eval/score.py --set i3` |
| 2026-11-05 11:13 – 11:42 | Freeze and pre-run checks passed again; `full` tools r3 resumed from its cache and finished (25 of 31 photos answered; 6 kept their rules result after four 503/504 errors in a row) |
| 2026-11-05 13:50 – 14:21 | End to end: freeze check passed; C2 rules+M3a on extraction r1–r3, `asis` and `full` (6 runs, 191 Gemini requests, 1 failed request recovered by a retry, no photo without an answer). A first start the same day stopped before any API call because the driver looked for the photo map in the wrong folder |

The result JSONs (`c*_{asis,full}_{rules,llm_r*,tools_r*}.json`) record the catalog, gold, prompt and layer hashes, every line's outcome and every photo's model, latency and errors. They are in the run folders `2026-10-29_p10` (label input) and `2026-11-05_e2e` (end to end) on the AI owner's PC and are not in the repository yet.

### 4.2 Results

#### Metrics Against Thresholds

**Verdicts (freeze 4.4, C2 rules+LLM, label input).**

| Check | Value | Threshold | Result |
|---|---|---|---|
| NFR-3 Top-1, `full` | **0.771** (498/646), identical in all LLM runs | ≥ 0.90 | **Not met** |
| NFR-4 FM, `full` | **0.0015** (1/675), all runs | ≤ 0.02 | **Met** |
| NFR-4 FM, `asis` | **0.0015** (1/675), all runs | ≤ 0.02 | **Met** |
| LLM layer leaves Top-1 and FM unchanged | Equal to rules in all 3 M3a and all 3 tools runs, both catalogs | must hold | Holds (no implementation error) |
| Acceptance error action rule, `asis` M3a | max **0.0119** (r1 0.0119, r2 0.0104, r3 0.0104) | > 0.02 triggers | Not triggered: LLM candidates keep the confirmation mark |
| Top-1, `asis` (reported only) | 0.833 (470/564), coverage 0.873 | — | — |
| End to end (extraction output as input, reported only) | `full` Top-1 0.744 counting missed lines as failures (0.760 on paired lines); FM 1 in every run | — | — |
| NFR-1 name extraction (F1 strict, hybrid r1–r3) | **0.931** [0.905–0.950] | ≥ 0.90 | **Met** (every run ≥ 0.90) |
| NFR-2 price extraction (price accuracy, hybrid r1–r3) | **0.966** [0.959–0.976] | ≥ 0.95 | **Met** (every run ≥ 0.95) |

The NFR-3 miss was expected before the run (freeze 4.8: dev C2 best was 0.771). Even if every correct marked candidate (one tap for the owner) counted as correct, `full` Top-1 would be (498 + 69) / 646 = 0.878, still under 0.90. The causes are in the failure analysis below.

**All conditions (label input; LLM rows are the mean of r1–r3 [min–max]).**

| Condition | Catalog | Top-1 | FM | Acceptance error | Wrong CR | Hard lines / photo | Photos with < 5 hard lines | Latency p50 / p95 per photo (s, 3 runs pooled) | Gemini requests (answered) | Photos without an LLM answer |
|---|---|---|---:|---|---|---|---|---|---|---|
| C2 rules | `asis` | 0.833 (470/564) | 1 | 0.0089 | 5 | 4.70 | 60.6% | — | 0 | — |
| C2 rules | `full` | 0.771 (498/646) | 1 | 0.0059 | 3 | 3.00 | 84.8% | — | 0 | — |
| C2 rules+M3a | `asis` | 0.833, all runs | 1 | 0.0109 [0.0104–0.0119] | 6.33 [6–7] | 4.17 [4.15–4.18] | 66.7% [66.7–66.7] | 8.1 / 75.4 | 95 (93) | 0 / 93 |
| C2 rules+M3a | `full` | 0.771, all runs | 1 | 0.0069 [0.0059–0.0089] | 3.67 [3–5] | 1.98 [1.97–2.00] | 93.9% [93.9–93.9] | 6.3 / 90.6 | 98 (93) | 0 / 93 |
| **C2 rules+tools** | **`asis`** | 0.833, all runs | 1 | **0.0094** [0.0089–0.0104] | **5.33** [5–6] | **3.83** [3.76–3.88] | 68.7% [66.7–69.7] | 14.4 / **58.4** | ≥ 337 (253) | 10 / 93 |
| C2 rules+tools | `full` (r1 / r2 / r3) | 0.771, all runs | 1 | 0.0059 / 0.0059 / 0.0044 | 3 / 3 / 2 | 2.91 / 1.48 / 1.76 | 84.8% / 93.9% / 97.0% | 12.9 / 36.7 (45 photos)* | 263 (117)* | 28/31, 2/31, 6/31 |

\* Latency and request counts were computed before `full` tools r3 was finished on 2026-11-05 and cover r1, r2 and the first 11 photos of r3; see the notes below.

- The 31 photos with lines left for the LLM give 93 photo conversations per catalog (2 photos had every line confirmed by the rules).
- M3a requests that failed (2 on `asis`, 5 on `full`: timeouts and HTTP 503) all succeeded on a harness retry, so no M3a photo lost its answer. The M3a p95 is above 60 s because a timed-out request (60 s per request, 75 s overall) is retried once by the adapter within the same photo.
- Tools used 2.7–2.9 turns per photo on average (max 6). The `asis` r1 request count is a lower bound: its first 87 answered turns came from the interrupted 2026-10-30 session, whose failed requests were not logged.
- Confirmation marks from the LLM were right 88/92 times for M3a and 114/115 for tools on `asis` (`full`: 164/166 and 86/86).

**E10 adoption (freeze 4.10, `asis`, mean of r1–r3).**

| Criterion | M3a | Tools | Met |
|---|---|---|---|
| 1. `known_register` (product in the catalog, no candidate) | 13.67 [13–14] | **7.00** [6–8] | Yes |
| 2. `absent_wrong` (product not in the catalog, wrong candidate) | 5.33 [5–6] | **4.00** [4–4] | Yes |
| 3. Wrong CR | 6.33 [6–7] | **5.33** [5–6] | Yes |
| 4. FM equal to rules | 1 = 1 | 1 = 1 | Yes |
| 5. Latency p95 per photo, 3 runs pooled | (75.4 s) | **58.4 s** (89 photos) | Yes (≤ 60 s) |
| Reported: hard lines per photo | 4.17 | 3.83 | — |

**Decision: all five criteria are met, so the server LLM matching layer switches from M3a to tool calling (P32).** PR #111 (`4734d0c`) wired the tool layer into menu import as `MATCHING_LLM_MODE=tools`, byte-identical to the frozen files, together with the P40 TF-IDF embedding candidate step; the server now runs with both.

- **Tool API errors do not weaken the decision.** In 10 of 93 tool conversations on `asis` (r1 2, r2 5, r3 3) Gemini returned HTTP 503 UNAVAILABLE ("high demand") or 504 DEADLINE_EXCEEDED four times in a row, and the photo kept its rules result, exactly as on the server. That can only add lines to `known_register` and hard lines, never wrong candidates, so tools met the criteria despite it. The p95 covers the 89 answered conversations; r3 alone was 63.5 s, but criterion 5 pools the three runs as registered.
- **`full` tools r3 was interrupted and finished later, which does not change any verdict.** On 2026-11-03 02:52 the daily free quota of `gemini-3.1-flash-lite` ran out after 4 photos; the harness switched to `gemini-3.5-flash-lite` as registered, which ran out after 7 more photos, and the run stopped with 21 photos not run. It was resumed from its cache on 2026-11-05 11:13 and finished at 11:42 (25 of 31 photos answered, 6 kept their rules result after repeated 503/504 errors). The 4.10 decision is made on `asis` only (all three `asis` runs are complete), and NFR-3/NFR-4 come from the rules, which are identical in every run. `full` tools r1 is also weak evidence: during a 503 burst (01:38–01:54) 28 of 31 photos got no answer. `full` tools numbers are reported, not used.

**Rules by configuration (label input).**

| Config | `asis` Top-1 | `asis` FM | `asis` wrong CR | `asis` hard / photo | `full` Top-1 | `full` FM | `full` wrong CR | `full` hard / photo |
|---|---|---:|---:|---:|---|---:|---:|---:|
| C0 (I2 rules, catalog v2) | 0.840 (474/564) | 3 | 3 | 4.70 | 0.785 (507/646) | 3 | 1 | 3.21 |
| C1 (+ P17 aliases) | 0.842 (475/564) | 3 | 3 | 4.67 | 0.786 (508/646) | 3 | 1 | 3.18 |
| C2 (+ E1/E2) | 0.833 (470/564) | 1 | 5 | 4.70 | 0.771 (498/646) | 1 | 3 | 3.00 |

C0 → C1 (P17 generated aliases) adds one correct line. C1 → C2 (E1 safety rule, E2 vocabulary) removes 2 of the 3 false merges at the cost of 5 (`asis`) / 10 (`full`) auto-confirmations: the two removed FMs ("기원 Peated", "잭다니엘 싱글배럴", both `unknown`) became marked candidates instead, which is why wrong CR rises by 2.

**Per bar (C2, `asis`).**

| Bar | Lines | Top-1 `asis` | Top-1 `full` | Hard lines / photo: rules / M3a / tools |
|---|---:|---|---|---|
| 테일오브테일즈 (014) | 235 | 0.796 | 0.724 | 7.00 / 6.85 / 6.42 |
| 연림 서울대입구역점 (015) | 83 | 0.849 | 0.787 | 4.00 / 3.25 / 3.08 |
| 연림 봉천역점 (016) | 60 | 0.808 | 0.724 | 4.67 / 3.67 / 3.44 |
| 리틀 갤러리 (017) | 57 | 0.780 | 0.702 | 5.00 / 4.00 / 3.89 |
| 청춘위스키 봉천 (018) | 66 | 0.902 | 0.859 | 3.50 / 3.50 / 3.50 |
| 쏘댓page2 (019) | 84 | 0.734 | 0.716 | 3.00 / 1.89 / 1.06 |
| 네스트 (020) | 50 | 0.979 | 0.960 | 1.00 / 1.00 / 1.00 |
| 무용의 유용 (021) | 40 | 1.000 | 0.897 | 3.00 / 3.00 / 3.00 |

#### Failure Analysis

Of the 675 lines on `asis`, the C2 rules auto-confirm 470 correctly. The other 205 lines are grouped below by cause, with what the two LLM layers did to them (mean of r1–r3). Line counts come from the C2 `asis` rules result; menu names are quoted as printed (they are in the public gold file).

| Cause | Lines (rules result) | After M3a | After tools | Examples |
|---|---|---|---|---|
| **1. Correct product found but not auto-confirmed** | 41: one candidate or a marked rank-1, all correct | unchanged | unchanged | "버팔로 트레이스" (5 lines) → Buffalo Trace; "러셀 싱글배럴" (4) → Russell's Reserve Single Barrel. Only S1 exact matches confirm; S2/S2b/S3 matches stay one tap for the owner. These are Top-1 misses but not hard lines |
| **2. Spelling with no matching alias** (product in the catalog) | 19 → no candidate (register) | 13.7 still register | **7.0** still register; 6 lines in every run | Age only: "글랜모랜지 14년 / Glenmorangie 14yr" (gold Quinta Ruban), "15년" (Lasanta), "16년" (Nectar d'Or): these three products have no age in the catalog (`age_years` empty) and every alias carries the edition name (e.g. "글렌모렌지 14년 퀸타루반"), so neither the rules nor either LLM layer linked a bare age in any of the 6 LLM runs. Other subtypes: Korean or short forms (7: "납크릭 9", "우포리 더블오크", "브룩라디 포트샬롯", "기원 Tiger" …), NAS or abbreviations (4: "요이치 NAS", "글랜드로낙 OTD" …, found by tools, not by M3a), English names with an extra or missing word (4: "Maker's Mark Bourbon" ×2, "Jameson Standard", "1776 Rye"), edition year (1: "츠누키 25년 에디션" = The Edition 2025) |
| **3. Edition ambiguity** (brand and age match several catalog editions) | 19 → several candidates (choose) | 6.3 still choose (12.7 marked) | **2.7** still choose (16.3 marked) | "멕켈란12Y (더블)" → The Macallan 12 Double Cask vs. Sherry Oak; "와일드터키 101" (4 lines) → Wild Turkey 101 8 Year vs. 101 Rye; "발베니 12 더블오크" → four Balvenie 12 editions |
| **4. Sibling product ranked first by the rules** (product in the catalog) | 4 → wrong candidate (1 marked) | 3 wrong, 1 choose | same | "글렌모렌지 12" → marked Glenmorangie 12 Calvados Cask Finish (gold The Original, 12 years since 2024, but the catalog lists it as 10 years, so the age stage S2b marked the only 12-year Glenmorangie); "니카 싱글몰트 요이치" → Nikka Taketsuru Pure Malt |
| **5. Product not in the catalog** | 79 (+3 inside `both:` lines): 75 register (correct handling), 4 sibling candidate | +1.3 wrong marked LLM candidates | +0 (all 75 stayed register in every run) | Rules siblings, in every run: "조니워커 블랙루비" → Johnnie Walker Black Label; "일라이저 크레이그" (2 lines) → marked Elijah Craig Barrel Proof (gold Small Batch, not in the catalog). M3a only: "Lady of the Glen — Aultmore 12y" → marked official Aultmore 12 in 3/3 runs (an independent bottler outside the `IB_BOTTLERS` list, the risk named in freeze 4.8); "닛카 프론티어" → Nikka From The Barrel (1 run) |
| **6. Several products on one line** (`both:`) | 14: 6 one product confirmed (`partial`), 6 choose, 2 marked | unchanged (confirmed lines are not sent to the LLM) | 1 choose → marked once | "Wild Turkey 81 / 101" → only Wild Turkey 81 confirmed; "Laphroaig 10y / Quarter Cask" → only Laphroaig 10. A `partial` line is a Top-1 miss, not an FM |
| **7. Menu does not identify the product** (`unknown`) | 25: 16 register, 8 choose (2 marked), **1 auto-confirmed (the only FM)** | unchanged | +1 wrong LLM mark in 1 run | FM: "Ardbeg Anthology" confirmed as Ardbeg Anthology 14, but the series has 13, 14 and 15 editions. Marked by rules: "기원 Peated" → Ki One Batch 4 Peated, "잭다니엘 싱글배럴" → Single Barrel 100 Proof (Select and Barrel Proof both possible). Tools once: "기원 Smoked CS" → Ki One Batch 4 Smoke |
| **8. Non-whisky lines** | 4 → register | unchanged | unchanged | Correct handling |
| **9. API errors** (LLM gave no answer; the photo keeps its rules result) | — | 0 photos (7 failed requests recovered by retry) | 10 of 93 conversations on `asis` (014: 5, 021: 3, 015: 1, 020: 1); on `full`, 28 of 31 in r1 and 2 in r2, plus 21 photos not run in r3 (quota) | HTTP 503 UNAVAILABLE "high demand" and 504 DEADLINE_EXCEEDED on the free tier; the worst burst was 01:38–01:54 on 2026-11-03 (`full` r1) |

What this means:

- **NFR-3 is limited by the catalog and the rules, not by the LLM layer** (which never confirms). On `full`, the 148 misses are 69 one-tap lines (cause 1), 26 choose (cause 3 and `both:`), 41 register, 8 `partial` and 4 wrong. 22 of the 41 register lines are `new:` products that have only one English alias in `full`, and 15 of those are printed in Korean (the known limit in freeze 4.8).
- **The only FM and the 5 wrong marks made by the rules are identical in every run**; two of those marks (on `unknown` lines) are what E1 made of two former FMs. On top of them, tools added one wrong LLM mark in three runs, M3a four.
- **Tools mainly help causes 2 and 3**: it searches the catalog with its own queries, so NAS and abbreviated names and edition words are found, while M3a only translates and leaves the search to code. Bare-age spellings (cause 2) and edition ambiguity that the menu itself does not resolve stay with the owner.
- **Limits of the test.** All labelers are Claude, so the FM verdict depends on the gold quality, reduced but not removed by the human review. The per-line out-of-list bottler analysis listed in freeze 4.4 is not part of this page. Fixes that come from these lines (age aliases such as "글렌모렌지 14년", the Glenmorangie Original 12-year alias) would be made after seeing the test set, so they cannot be measured on it again; they belong to a new test set in Iteration 4.

#### Extraction (NFR-1, NFR-2)

Hybrid extraction (CLOVA OCR lines + `gemini-3.5-flash-lite`, prompt `hybrid-v1`) on the 33 photos, three runs, scored against the 978 extraction labels with `ai/eval/score.py --set i3`. What is fixed and what varies:

- **Fixed:** photos (SHA-256 checked), the OCR result of each photo (CLOVA is called once and its answer is reused by r2 and r3), the extraction code and prompt (byte-identical to freeze section 3), the model and thinking level, the labels and the scoring code.
- **Varies:** only the Gemini answer between r1, r2 and r3, so the spread below is the model's run-to-run variation on the same input.
- **Metrics** (`ai/docs/eval_plan.md`): *F1 strict* pairs output and label items by name after normalisation, without edit distance; *item accuracy* (lenient pairing) counts an item correct only if name, price and unit all match, divided by labels + false positives; *price accuracy* is correct prices among paired items whose label has a price.

| Run | Items out (labels 978) | F1 strict | F1 lenient | Item accuracy | Price accuracy | False positives | Missed | Glass/bottle mix-ups |
|---|---:|---|---|---|---|---:|---:|---:|
| r1 | 1029 | 0.905 | 0.919 | 0.816 | 0.959 (876/913) | 107 | 56 | 6 |
| r2 | 1020 | 0.938 | 0.954 | 0.879 | 0.964 (908/942) | 67 | 25 | 7 |
| r3 | 987 | 0.950 | 0.964 | 0.908 | 0.976 (917/940) | 40 | 31 | 10 |
| **Mean [min–max]** | | **0.931** [0.905–0.950] | 0.946 | 0.868 [0.816–0.908] | **0.966** [0.959–0.976] | 71.3 | 37.3 | 7.7 |

No call failed or was retried, and the server accepted every output (no `output: null`).

**Per bar** (item accuracy, mean of r1–r3 [min–max]):

| Bar | Item accuracy |
|---|---|
| 테일오브테일즈 (014) | 0.787 [0.710–0.846] |
| 연림 서울대입구역점 (015) | 0.953 [0.883–1.000] |
| 연림 봉천역점 (016) | 1.000 |
| 리틀 갤러리 (017) | 0.945 [0.934–0.950] |
| 청춘위스키 봉천 (018) | 1.000 |
| 쏘댓page2 (019) | 0.753 [0.646–0.820] |
| 네스트 (020) | 1.000 |
| 무용의 유용 (021) | 1.000 |

**Latency per photo** (seconds): Gemini mean 11.0 (r1 11.6, r2 10.4, r3 11.0), p50 9.4–9.8, p95 21.0–26.4, max 29.3; CLOVA mean 3.3, p95 6.4. So extraction takes about 15 s per photo; the 19–47 s in 4.3 also include upload, matching and the tool-calling LLM.

**Extraction failure analysis.** Five bars are perfect or near perfect in every run; the errors concentrate in three layouts:

| Cause | Where | Size | Example |
|---|---|---|---|
| **1. Table with 30 ml / 60 ml / bottle columns** | 쏘댓page2 (019), 6 photos | Most false positives and misses of r1; the main source of run-to-run variation | In r1 one photo (019 photo 5) went wrong as a whole: names were misread ("배니라ᄆ 녀하디사마가다" for "밴리악 12Y") and the three price columns were split into extra items, giving 39 false positives, 23 misses and no correct price; the same photo scored 0.958 in r3. On other photos of the bar, 60 ml and bottle prices shift to the neighbouring row |
| **2. Prices taken from the neighbouring line** | 테일오브테일즈 (014) photos 3, 8, 10 (two-column printed lists with prices close together) | Of the 37 / 34 / 23 price errors in r1 / r2 / r3, these three photos account for 30 / 20 / 8; nearly all the rest are on the 쏘댓 table photos (cause 1) | "Jim Beam White" 12,000 read as 13,000; on photo 10 the prices of the Balvenie 12 and 14 editions were swapped or shifted between neighbouring lines |
| **3. Non-whisky sections extracted** | 리틀 갤러리 (017) photo 1 | 6–8 false positives in every run | Hennessy V.S.O.P, Rémy Martin V.S.O.P, Camus X.O (cognac) and Jose Cuervo (tequila), each with a glass and a bottle price. Guideline v2.3 excludes sections titled as non-whisky; the prompt `hybrid-v1` does not say so strongly enough. Prompt v2 (brandy and cognac sections excluded) is ready but not switched on (it would be measured on a new test set) |
| **4. Extra bottle items in one run** | 연림 서울대입구역점 (015) photo 1, r2 only | 11 false positives in r2, 2 in r1, 0 in r3 | The bottle column was attached to every glass line ("글렌모렌지 오리지널" bottle 220,000) |
| **5. Spelling normalised by the model** | all bars | 14–16 items per run, paired by the lenient rule | Printed "글랜글라사샌드앤드" returned as "글렌글라사샌드앤드". Harmless for matching (both spellings are aliases or close to one), but it is not the printed text the guideline asks for |

What this means:

- **Both extraction targets are met in every run**, but by a small margin for names in r1 (0.905). The variation between runs comes mostly from one table-format photo; a bar owner who gets a bad result can retake or re-run the photo.
- **Prices are right in 96–98% of paired items.** The wrong ones are almost all a neighbour's price, which the owner sees next to the menu crop in the review screen (`sourceBox`).
- **Fixes seen here are not measured on this set** (it would no longer be unseen): prompt v2 for non-whisky sections, and an instruction for multi-column tables. They go to the Iteration 4 test set.

#### End-to-End Matching (reported only)

The matching runs above use the labels as input, so they assume perfect extraction. Here the same harness reads the hybrid extraction output of r1–r3 instead, so extraction errors reach matching as they would on the server. As registered in freeze 4.2–4.4, these numbers are reported and not used for a verdict.

- **Fixed:** photos, catalogs (`asis`, `full`), C2 rules, the M3a layer (the LLM layer registered for this run before tools was adopted in E10; the server now uses tools), gold labels, scoring code. The freeze check passed (all frozen file hashes equal to freeze 4.5).
- **Varies:** the extraction output (r1–r3, the runs in Extraction above) and the M3a answer. Extraction run r is paired with LLM run r, each with a new empty cache.
- **Pairing:** extracted lines are paired with gold lines by `e2e_match.build_lines` (strict, then lenient, then ignoring the unit). *Top-1, paired lines* uses only the gold lines that extraction produced, so it compares with the label-input Top-1. *E2E Top-1* also counts a gold line that extraction missed as a failure (`top1_missed_as_fail`).

| Input | Condition | Catalog | Top-1, paired lines | E2E Top-1 (missed line = fail) | FM | Acceptance error | Wrong CR | Hard lines / photo | Photos with < 5 hard lines |
|---|---|---|---|---|---:|---|---|---|---|
| Labels (above) | C2 rules | `asis` | 0.833 | — | 1 | 0.0089 | 5 | 4.70 | 60.6% |
| Extraction r1–r3 | C2 rules | `asis` | 0.820 [0.819–0.822] | 0.804 [0.794–0.810] | 1 | 0.0091 [0.0090–0.0092] | 5 | 4.65 [4.61–4.67] | 60.6% |
| Labels (above) | C2 rules+M3a | `asis` | 0.833 | — | 1 | 0.0109 [0.0104–0.0119] | 6.33 [6–7] | 4.17 [4.15–4.18] | 66.7% |
| **Extraction r1–r3** | **C2 rules+M3a** | `asis` | same as rules, all runs | same as rules, all runs | 1 | 0.0116 [0.0105–0.0123] | 6.67 [6–7] | 4.10 [4.06–4.15] | 66.7% |
| Labels (above) | C2 rules | `full` | 0.771 | — | 1 | 0.0059 | 3 | 3.00 | 84.8% |
| Extraction r1–r3 | C2 rules | `full` | 0.760 [0.758–0.762] | 0.744 [0.732–0.751] | 1 | 0.0061 [0.0060–0.0062] | 3 | 3.10 [3.09–3.12] | 78.8% |
| Labels (above) | C2 rules+M3a | `full` | 0.771 | — | 1 | 0.0069 [0.0059–0.0089] | 3.67 [3–5] | 1.98 [1.97–2.00] | 93.9% |
| **Extraction r1–r3** | **C2 rules+M3a** | `full` | same as rules, all runs | same as rules, all runs | 1 | 0.0066 [0.0060–0.0077] | 3.33 [3–4] | 2.07 [2.03–2.09] | 85.9% [84.8%–87.9%] |

- **Extraction costs about 1 point of Top-1 on paired lines and about 3 points when missed lines count** (`asis` 0.833 → 0.820 → 0.804, `full` 0.771 → 0.760 → 0.744). FM stays at the same single line ("Ardbeg Anthology") in every run.
- **The owner's work per photo is about the same as with label input**: M3a still cuts hard lines from 4.65 to 4.10 (`asis`) and from 3.10 to 2.07 (`full`). Lines with a product in the catalog but no candidate (`known_register`) fall from 21.3 to 15.0 (`asis`) and from 43 to 20.3 (`full`).
- **LLM confirmation marks** were right 97/102 times on `asis` and 169/170 on `full`. The acceptance error stays under the 0.02 action level in every run (max 0.0123, `asis` r1). The extra wrong marks are the same lines as with label input ("Lady of the Glen — Aultmore 12y", "닛카 프론티어"), plus "글랜드로낙 OTD" → GlenDronach 18 Allardice once on `full`.
- **Extraction run 1 matters most.** r1 left 26 of 675 gold lines unextracted and produced 35 lines that could not be paired with any gold line (r2: 11 and 17, r3: 11 and 15). Most of them come from one photo (쏘댓page2 (019) photo 5, misread names) and from misread ages on 테일오브테일즈 (014) ("WhistlePig toy" for 10y, "Port Charlotte aoy"). Up to 18 of these unpaired lines per run were auto-confirmed or marked; checked by hand, each candidate is the product the misread line stands for (e.g. "하이라이냐드파크 12Y" → Highland Park 12), so none is a menu item that does not exist. They are not scored because the gold pairing cannot match the misread name.
- **Latency:** the M3a call per photo had p50 2.7–5.3 s and p95 11.0–72.1 s by run.

### 4.3 Check on the Deployed Server

Task I3-P50 checks that the matching measured in 4.2 is what an owner gets on the deployed server, starting from the photo. It is a smoke check on five photos, not a repeat of the evaluation: the full 33 photos from extraction to matching are in 4.2, End-to-End Matching.

**Setup.** 2026-11-03 20:40–20:46 KST, deployed commit `3b34239`, with `MATCHING_LLM_ENABLED=true`, `MATCHING_LLM_MODE=tools`, `MATCHING_LLM_MAX_CALLS=90` and `EMBEDDING_ENABLED=true` (set on the server just before the check). One photo from each of five unseen bars was uploaded by an operator to that bar as a `partial_update` import; every import was canceled after its result was read (spec 5.7), so no customer-visible menu changed. The server did the extraction itself (end to end), and a person matched each extracted line to its gold line (`eval/match_gold_i3_v1.json`).

| Photo | Lines | Confirmed, correct | Confirm mark on the correct product | Correct product among the candidates | Correct product not among the candidates | No single answer (`unknown`, non-whisky) | Wrong confirm mark | Upload to review (s) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 리틀 갤러리 (017), photo 3 | 26 | 19 | 2 | 4 | 1 | 0 | 0 | 47 |
| 연림 서울대입구역점 (015), photo 3 | 24 | 12 | 8 | 2 | 0 | 2 | 0 | 19 |
| 쏘댓page2 (019), photo 4 | 14 | 9 | 2 | 0 | 0 | 3 | 1 | 38 |
| 무용의 유용 (021), photo 1 | 27 | 24 | 3 | 0 | 0 | 0 | 0 | 43 |
| 테일오브테일즈 (014), photo 1 | 19 | 7 | 2 | 6 | 0 | 4 | 1 | 29 |
| **Total** | **110** | **71** | **17** | **12** | **1** | **9** | **2** | 19–47 |

- **False merges: 0.** No line was confirmed as a wrong product.
- **88 of the 101 lines with a single answer (87%)** showed the correct product either confirmed or as the marked first candidate.
- **Lines per photo the owner must choose or register: 4.0** (choose from candidates, no candidate, and `unknown` or non-whisky lines without a confirm mark), within the reference of fewer than 5.
- **The two wrong confirm marks** ("잭다니엘 싱글배럴", "기원 Peated") are `unknown` lines that the rules already marked in 4.2 (cause 7): the menu does not say which version it is.
- **The one line without the correct candidate** is "Glenmorangie 14yr / 글랜모랜지 14년" (Quinta Ruban), the bare-age spelling of 4.2 cause 2. The 15- and 16-year lines of the same photo got their products as the third embedding candidate.
- **The tool-calling layer found lines the rules could not**, for example Macallan 12 Sherry Oak, Wild Turkey 101 8 Year, Russell's Reserve Single Barrel, Royal Salute 21, Rittenhouse, Nikka Frontier and Hibiki Harmony.
- **Extraction issues seen:** the 쏘댓page2 photo is a table with 30 ml, 60 ml and bottle columns; one product was split into two lines and some 60 ml and bottle prices were shifted to the neighboring line. Hennessy VSOP and XO (cognac) were extracted and stayed without candidates, so the owner removes them as not whisky. Both belong to the extraction evaluation (NFR-1/NFR-2).
- **Limits:** five photos, one run, line matching done by one person; Gemini usage was not counted per call (only the server log has it).

### 4.4 Iteration 4 Re-evaluation (I4-P46)

Iteration 4 changed both AI steps: extraction prompt v2 tags every menu line as whisky, cocktail, food or other and keeps non-whisky lines out of matching (I4-P12, #162); the matching rules read more menu spellings (#158, I4-P18, #177); and three steps now run on the server after the LLM layer: embedding candidates (I3-P40), linking guards (I4-P18, P38) and stored review states (I4-P24). Task I4-P46 measures these on the same frozen set, with the same metrics and thresholds as 4.1, so every number below can be read next to 4.2.

- Commands and scope: [`ai/docs/p46_run_commands.md`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/ai/docs/p46_run_commands.md)
- Results: [`ai/runs/2026-11-17_p46/p46_metrics.md`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/ai/runs/2026-11-17_p46/p46_metrics.md) and `p46_metrics.json`, run on `184fb307`, merged in PR #193 (`3649140a`)

> **The I3 frozen set (the 8 bars and 33 photos of 4.1) is no longer unseen.** In I3 it was frozen before any run, so no rule, alias, prompt or catalog entry had been made from it. The Iteration 4 rule changes were written as general rules from the dev bars (5 bars, 836 lines), but after the I3 results and their error types on this set were known. There were no new bars to collect: the team had already visited every bar in Gwanak-gu that is there to serve drinks, so the set was reused (decided 2026-11-09). The changes it shows are "these spellings are now handled", not a measured gain on new bars. After the results were seen, no code, prompt, label or gold was changed and measured again; fixes seen here are listed in Remaining Issues. Since every bar in the district is already in our data, they can only be measured on menus no rule has seen yet, such as menus that owners upload during the alpha and beta tests or menus of bars outside Gwanak-gu.

#### What Was Measured

| Part | Changed since I3 | In P46 |
|---|---|---|
| Extraction prompt v1 | Nothing (code, prompt, model) | Not rerun. The I3-P30 runs (4.2) are the baseline |
| Extraction prompt v2 (I4-P12) | New | r1–r3, 99 Gemini calls. The CLOVA OCR answers cached by I3-P30 are reused, so v1 and v2 read the same OCR lines |
| Matching rules (`staged.py`) | #158, I4-P18 | Once (deterministic, no API) |
| LLM layer M3a | Nothing | r1–r3. A request identical to an I3 request reuses the I3 answer (`--seed-cache`); only lines whose rule result changed are sent again |
| Embedding candidates, linking guards, stored status | New on the server | Measured with `--server-steps` (the "+ server steps" rows) |

- **Catalogs.** `asis` and `full` are byte-identical to I3 (digests `7c65fa51…`, `633682b4…`), so they compare directly with 4.2; NFR-3 is judged on `full`. A third catalog, `ops`, is what the server loads (service catalog + the I3 additions) minus the menu-spelling aliases of the bar being measured. Its 61 added products and Korean aliases were made after seeing the I3 gold, so `ops` numbers are descriptive only. The two 연림 branches share one menu and are treated as one bar when aliases are removed.
- **Non-whisky gold.** The I3 labels list whisky lines only. [`eval/mixed_lines_i3_v1.json`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/eval/mixed_lines_i3_v1.json) adds the 14 non-whisky lines of 2 photos (with the 6 `non_whisky` items already in the labels: 20 lines). It was written from the photos **before** prompt v2 was run on them, and `p46_extract.py` refuses to run until its `reviewed` field is filled.

#### Test Command

Run on the AI owner's PC from the repository root, in the order of `p46_run_commands.md` sections 1–5. Before any API call, the rules-only results had to reproduce the expected table (`asis` 472/564, `full` 500/646, `ops` 511/646, one FM each); they did.

```
# Matching, label input: rules once, then rules + M3a r = 1..3 (c = asis | full | ops)
python ai/eval/i3_match_eval.py --set i3 --catalog {c} --server-steps --json $P/match/{c}_label_rules.json
python ai/eval/i3_match_eval.py --set i3 --catalog {c} --llm --cache $P/cache_{c}_label_r{r} \
    --seed-cache <I3 run>/cache_c2_{asis|full}_llm_r{r} --server-steps --max-calls 60 --json $P/match/{c}_label_llm_r{r}.json
# Extraction, prompt v2: check (no API), three runs, score
python ai/eval/p46_extract.py --out $P/hybrid_v2_i3 --check
python ai/eval/p46_extract.py --out $P/hybrid_v2_i3 --runs 1 2 3 --max-calls 100
python ai/eval/score.py --set i3 $P/hybrid_v2_i3
# End to end: v2 extraction run r -> rules + M3a run r (full, ops); asis rules only
python ai/eval/i3_match_eval.py --set i3 --catalog {full|ops} --extraction $P/hybrid_v2_i3 --run {r} --llm \
    --cache $P/cache_{c}_e2e_r{r} --server-steps --max-calls 60 --json $P/match/{c}_e2e_llm_r{r}.json
# Report
python ai/eval/p46_report.py --out $P --extraction v2=$P/hybrid_v2_i3 --extraction v1=<I3 run>/hybrid_i3 --matching $P/match/*.json
```

`$P` is `ai/runs/2026-11-17_p46`. Models, thinking levels and the M3a prompts are those of 4.1 (`gemini-3.5-flash-lite` thinking `medium` for extraction, `gemini-3.1-flash-lite` thinking `low` for M3a). Photos, extraction records and caches are not committed (same as I3).

#### Results

**Verdicts (label input unless stated).**

| Check | I3 (4.2) | I4 | Threshold | Result |
|---|---|---|---|---|
| NFR-1 name F1 (strict), r1–r3 | v1 0.931 [0.905–0.950] | **v2 0.935** [0.934–0.936] | ≥ 0.90 | **Met** |
| NFR-2 price accuracy, r1–r3 | v1 0.966 [0.959–0.976] | **v2 0.959** [0.947–0.972] | ≥ 0.95 | **Met** (0.007 below v1) |
| NFR-3 Top-1, `full` | 0.771 (498/646) | **0.774** (500/646), identical in every run and with server steps | ≥ 0.90 | **Not met** |
| NFR-4 false merge, `full` and `asis` | 0.0015 (1/675) | **0.0015** (1/675), every run | ≤ 0.02 | **Met** |
| Acceptance error, `asis`, max of r1–r3 | 0.0119 | 0.0119 | > 0.02 removes LLM marks | Not triggered |
| Top-1 on `ops` (descriptive) | — | 0.791 (511/646) | — | — |

**Owner's work: hard lines per photo** (choose + register + wrong; reference < 5; mean of r1–r3).

| Catalog | I3 rules | I3 rules + M3a | I4 rules | I4 rules + M3a | **I4 + server steps** |
|---|---|---|---|---|---|
| `full` | 3.00 | 1.98 | 2.94 | 1.95 | **1.68** |
| `asis` | 4.70 | 4.17 | 4.64 | 4.14 | **3.96** |
| `ops` (descriptive) | — | — | 2.52 | 1.86 | **1.59** |

**Non-whisky lines (prompt v2, I4-P12).** Over the 99 records (33 photos × 3 runs): non-whisky lines read as whisky fall from **39 of 60** (v1) to **22 of 60** (v2), and **no whisky line is sent away as non-whisky** in either prompt, so v2 cannot drop a whisky line from matching. v2 pairs slightly fewer whisky lines (2775/2916 against 2807/2916 for v1), which is inside the name F1 above.

**End to end** (v2 extraction output as input, `full`, rules + M3a + server steps, r1–r3): Top-1 on paired lines **0.765** [0.764–0.766] (I3 v1: 0.760); counting a gold line that extraction missed as a failure **0.740** [0.735–0.743] (I3 v1: 0.744); FM 1 in every run; hard lines per photo 1.75.

**What changed the two Top-1 lines** (498 → 500 on `full`, rules, found by comparing every line with the I3 result):

| Line | I3 | I4 | Change |
|---|---|---|---|
| "Arran Machrie Moor CS" (014 photo 5) | Candidates, owner chooses | Auto-confirmed Arran Machrie Moor Cask Strength (correct) | #158 reads "CS" as Cask Strength |
| "Balvenie 14y Week of Peat" (014 photo 10) | Candidates, owner chooses | Auto-confirmed The Balvenie 14 The Week of Peat (correct) | Edition words read separately from the brand and age (one of the I4 rule changes #157, #158) |

A third line, "기원 Smoked CS" (`unknown`), went from no candidate to candidates; its gold has no single product, so Top-1 does not count it. No new false merge appeared.

**Why NFR-3 is still not met.** The LLM layer, the embedding step and the guards only add candidates or take a confirmation away; by design nothing after the rules confirms a line, so they cannot raise Top-1. Top-1 is set by what the rules confirm on their own, and the misses are the causes of 4.2 (one-tap lines, edition ambiguity, spellings with no alias). Their effect shows up instead as fewer lines the owner must work on (1.68 per photo on `full`).

#### False-Merge Safeguards

A false merge (a wrong product confirmed and published without anyone seeing it) is the error this project treats as the most costly, so the pipeline is built so that only the most certain step can confirm:

| Safeguard | What it does | Evidence |
|---|---|---|
| Only rules confirm | Only rule matches confirm a line. The LLM layer (M3a / tools) and the embedding step only add candidates, with at most a confirmation mark that the owner taps | Top-1 and FM are identical in the rules, + M3a and + server-steps rows of every run (4.2, P46) |
| Safety rule E1 (I3-A4) | Short Hangul names and unseen editions are not confirmed | Removed 2 of the 3 false merges of C0/C1 (4.2, rules by configuration) |
| Linking guards (I4-P18, P38) | Applied last. `unverifiedProduct` (always on): a product nobody has checked is never confirmed. `incompleteName` (measurement only): a brand-only or brand-and-age spelling shared by siblings goes to the owner | `ai/regression/guard_effect.py`: `incompleteName` would take the confirmation from 7 of 675 I3 lines and 6 of 836 dev lines, all of them correct, and from none of the false merges, so menu import does not turn it on |
| Review states (I4-P24) | Lines with no candidate, several candidates or an uncertain match are stored as needing review and cannot be published automatically | `ai/regression/test_review_states.py` |
| Acceptance-error action rule (4.1) | If the owner accepting every marked candidate would exceed 2% errors on `asis`, LLM candidates lose the mark | Max 0.0119 in I3 and I4: not triggered |
| Reviewer pick check (I4-A7, #175) | When a review is submitted, the owner's pick is compared with `check_pick` (spec 8.7) | `backend/tests/test_menu_review_apply_api.py` (#175) |
| CI regression (I4-P6, P19, P25, P30) | 15 labeled photos replayed offline through the server code (`ai/regression/regression.py`); Korean/English, age and edition name cases made from the catalog with false-merge and false-split assertions (`name_cases.py`); the mixed-menu report (`mixed_report.py`); six photo/PDF UAT inputs with a rerunnable script (`backend/scripts/run_uat_inputs.py`, #178) | The regression, name-case and report tests run in the AI CI on every PR; 376 passed, 1 skipped at the P46 commit |

**The one remaining false merge** is the same line as in I3: "Ardbeg Anthology" (014, gold `unknown`) confirmed as Ardbeg Anthology 14. The menu gives no age and the series has several, but the catalog has only the 14-year edition, so neither the rules nor the `incompleteName` guard (which looks for siblings) can see a doubt. A rule "no age on the menu but the product has one → do not confirm" would catch it. It is fixed in Iteration 5 (Remaining Issues), and since it was found on this set, its effect is not measured here.

#### AI Usage and Human Verification

| Step | Done by AI | Checked by a person |
|---|---|---|
| Evaluation code (`p46_extract.py`, `p46_report.py`, `--server-steps` in `i3_match_eval.py`) and its unit tests | Claude Code wrote the code from tasks Jinwoo Park specified | Reviewed on PR #193 before merge (1.5); the rules-only numbers had to match the expected table before any API run |
| I3 extraction labels and matching gold (reused) | Two independent Claude labelers and a judge (4.1) | Jinwoo Park reviewed every item against the photos |
| Non-whisky gold for I4 (`mixed_lines_i3_v1.json`) | Claude wrote the 14 lines from the photos, before prompt v2 was run | Jinwoo Park checked the 14 lines and the 28 photos without a non-whisky line against the photos on 2026-11-18; nothing changed. The file records this in `reviewed`, and the extraction runner stops without it |
| Running the evaluation | Commands from `p46_run_commands.md` | Run on Jinwoo Park's PC. Every line was compared with the I3 result by script to find what changed (the two Top-1 lines and the unchanged false merge above) |
| Interpretation (this section) | Drafted with Claude | Reviewed by Jinwoo Park before publishing |

**UAT (I4-P41).** In the class UAT of 2026-11-16 (79 rows) and the TA's session of 2026-11-18 (32 rows), no failure was traced to extraction or matching, so I4-P41 added no regression fixture. The one AI-adjacent remark, that "ardbeg10" written without a space finds nothing, came from the menu search on the bar detail screen of the Android app, not from menu matching, and was fixed there in #188 (I4-P43). The UAT results are in 5.2.

#### Remaining Issues

- **NFR-3 (0.774 against 0.90).** Raising it needs the rules or a later step to confirm more lines safely, a larger catalog with more spellings, or a stronger model whose answers are trusted to confirm. Any of these has to be measured on menus no rule has seen (see the note at the top of 4.4).
- **Prompt v2 is not the server default** (`EXTRACTION_HYBRID_PROMPT=v1`). It meets NFR-1/NFR-2 and cuts the non-whisky lines sent to matching from 39 to 22 of 60, but on one handwritten menu (테일오브테일즈 photo 7) it assigns prices to the wrong lines, and it is slower than v1 (median 17.8 s → 22.4 s per photo on the 15 regression photos).
- **Known issues found on this set.** The pipeline still has these; they are fixed in Iteration 5 together with the prompt v2 fix above, and the gain is not reported on this set: the age rule for the Anthology false merge; bare-age aliases ("글렌모렌지 14년"); the Glenmorangie Original 12-year age in the catalog; tables with 30 ml / 60 ml / bottle columns.
- **Limits.** The set is reused (above); all labelers are Claude, reviewed by one person; `ops` is descriptive; v1 and v2 latencies were measured on different days.

### 4.5 Iteration 5: Extraction Model Change and Matching Fixes (I5-P18, P19, P31, P43, P59, A2)

Iteration 5 changed the extraction model. The remaining issue of 4.4, prompt v2 putting prices on the wrong lines of a menu photographed at an angle, turned out to be a weakness of the model and not of the prompt: on the same photo `gemini-3.5-flash-lite` got between 9 and 24 of 26 cells right from one run to the next. We compared models through OpenRouter from the cheapest tier upward and moved extraction to Gemini 3.8 Flash. The server also got a fallback route for when OpenRouter does not answer, and daily limits. Matching got three rule and catalog fixes and was measured again.

- Extraction: PR [#221](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/221) (`f3af49c6`). Matching: PR [#222](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/222) (`d9001c29`). Both merged and deployed on 2026-11-27.
- Reports: [`2026-11-21_i5_row_pairing`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/ai/runs/2026-11-21_i5_row_pairing/report.md) (sections 8–12), [`2026-11-25_i5_p19_server_route`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/ai/runs/2026-11-25_i5_p19_server_route/report.md), [`2026-11-26_i5_a2_p43`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/ai/runs/2026-11-26_i5_a2_p43/report.md), [`2026-11-26_i5_p19_followup`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/ai/runs/2026-11-26_i5_p19_followup/report.md), [`2026-11-27_i5_pr_prep`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/ai/runs/2026-11-27_i5_pr_prep/report.md), [`2026-11-27_i5_p31`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/ai/runs/2026-11-27_i5_p31/report.md), [`2026-11-21_i5_not_whisky`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/ai/runs/2026-11-21_i5_not_whisky/report.md). Run records (model answers, caches, logs) are not committed, as in I3 and I4.

> **Every photo in this section has been seen before.** The I3 freeze was lifted on 2026-11-21, so the I3 photos are development data now. The five photos of the model ladder and the six of the fallback ladder were chosen among photos where prices had gone wrong, and the 17 regression photos are I1 and I2 photos. The numbers below mean "the error no longer appears on these photos", not an accuracy on unseen menus. Unseen menus are the ones owners upload during the alpha and beta tests; AI failures found there become new evaluation cases (I5-P64).

#### What Changed and What Was Measured

| Part | I4 | I5 | Measured with |
|---|---|---|---|
| Extraction model | `gemini-3.5-flash-lite` (Gemini API, free key) | `google/gemini-3.8-flash` (OpenRouter) | Model ladder, 5 photos × 3 runs; 17 regression photos |
| Extraction prompt | v1 (server default), v2 (evaluated) | v2.1: one sentence changed, about attaching a bottler's title to its lines | One photo × 3 runs; 17 regression photos |
| Fallback route | None | Claude Sonnet 5.5, then `gemini-3.5-flash-lite`. A direct Gemini 3.8 Flash stage exists but is off | Fallback ladder, 6 photos × 3 runs; one real call per stage |
| Facing-page guard | None | A whisky line with no price whose name box lies wholly in the left or right 10% of the photo is dropped | 114 recorded answers (no API call) |
| Daily limits | None | 30 photos per account, 300 photos through OpenRouter for the whole server | Tests with fake responses; the count query run once on the production database |
| Matching | I4 rules | Accepted older ages, an article rule, a product renamed, a "not a whisky" note (off) | 5 dev bars × 2 runs, 33 I3 photos × 3 runs |

#### Result 1: From Which Model Up Do Prices Hold (2026-11-21)

Five photos where prices had gone wrong, three runs per condition. Condition A sends the photo alone, B the photo with the CLOVA OCR lines. Pass criterion, set before the runs: no wrong price in any of the 15 runs, and missing cells at most 5% of a photo's gold cells.

| Model | Condition | Wrong prices (worst run / sum of 15) | Worst missing rate | Verdict | Cost per photo |
|---|---|---|---|---|---|
| `gemini-3.5-flash-lite` | A | 19 / 36 | 19.2% | Fail | free key |
| `gemini-3.5-flash-lite` | B | 43 / 122 | 0.0% | Fail | free key |
| `claude-haiku-5.5` | A | 28 / 65 | 1.3% | Fail | $0.0037 |
| `claude-haiku-5.5` | B | 2 / 2 | 7.3% | Fail | $0.0078 |
| `gemini-3.8-flash` | A | 1 / 1 | 0.0% | Fail (1 cell) | $0.021 |
| **`gemini-3.8-flash`** | **B** | **0 / 0** | **0.0%** | **Pass** | $0.046 |

- Sending the OCR lines reduced row shifts for all three models. The guess that coordinates confuse the model was wrong on these photos.
- The Sonnet 5.5 step of this ladder was not run because Gemini 3.8 Flash had passed.

#### Result 2: The Server Code on the 17 Regression Photos (2026-11-25, one run, 572 gold cells)

| | `gemini-3.5-flash-lite` + prompt v2 (close to the I4 server) | **Gemini 3.8 Flash + prompt v2.1, server code** |
|---|---|---|
| Correct | 552 | **572** |
| Wrong price | 6 | **0** |
| Missing | 13 | **0** |
| Name only not matched | 1 | **0** |
| Latency: median / p95 / max | 11.5 s / 23.7 s / 28.2 s | 35.1 s / 55.9 s / 75.7 s |
| Cost per photo | $0.0164 (computed from list prices; the key is free) | $0.0281 |

- Accuracy went up; latency is about three times and cost about 1.7 times. p95 stayed under the 60 s reference on these 17 photos (55.9 s); over the three runs of 11/21 it was 71 s.
- Prompt v2.1: on the photo with bottler titles, 24 of 44 cells were right with v2 and 44 of 44 in all three runs with v2.1.
- Limit of the comparison: the left column is a prompt v2 record, because no v1 record of these photos can be scored with the same function. Both columns are single runs.

#### Result 3: Fallback Model (I5-P18, 2026-11-25 to 11-27)

Three models of the same tier were compared as the model to use when Gemini 3.8 Flash does not answer on OpenRouter: six hard photos, three runs each. The photos, the condition and the pass criterion were committed before any call (commit `e2fa7874` in PR #221).

| Model | Wrong prices (worst run / sum of 18) | Worst missing rate | Verdict | Cost per photo |
|---|---|---|---|---|
| `gemini-3.7-flash` | 3 / 9 | 7.7% | Fail | $0.0348 |
| `gpt-6.1-terra` | 8 / 24 | 0.0% | Fail | $0.0241 |
| **`claude-sonnet-5.5`** | **0 / 0** | 2.6% | **Pass** | $0.0737 |

- Sonnet 5.5 became the fallback model. Run once on the 17 regression photos afterwards, it got 557 of 572 cells right, with 6 wrong prices (every bottle price of one photo written at a tenth) and 4 bottler titles missing.
- That photo, a menu with glass and bottle prices side by side, was read three more times under the same condition, with the verdict rule committed before the calls. In 2 of the 4 runs all six bottle prices were a tenth of the menu's; in the other 2 all 16 cells were right. Gemini 3.8 Flash has all 16 cells right in both of its records of this photo.
- **Sonnet 5.5 stays as the fallback model.** It is used only when Gemini 3.8 Flash does not answer, and the other choice at that point, `gemini-3.5-flash-lite`, makes the same kind of error. A menu read by the fallback model can be told from its extraction record (`route.stage` 1).

#### Result 4: The Route on the Server (2026-11-26 and 11-27)

| Check | Result |
|---|---|
| Stage 1, Sonnet 5.5, one real call | 17 of 17 cells, 11.4 s, $0.042 |
| Stage 2, Gemini 3.8 Flash on the Gemini API (free key) | 13 calls in three time slots on 11/26 and 11/27, all failed (503 "high demand" 11 times, time-out twice). At the same moments `gemini-3.5-flash-lite` answered 10 of 10 in about a second. The free quota is also 20 requests a day, so **this stage is turned off** |
| Stage 3, `gemini-3.5-flash-lite` + prompt v2.1, one real call | 16 of 17 cells, no wrong price, 15.2 s |
| Moving to the fallback model through OpenRouter's `models` array | Not checked: OpenRouter documents no way to force it |
| Three imports at the same time (I5-P43), two photos each | They did not hold each other up: 144.8 s of calls finished in 69.7 s. 135 of 135 cells right, $0.125 |
| Three UAT PDFs (5 pages) | 24 of 24 expected lines, all pages at stage 0, $0.050, 2 CLOVA calls |
| Daily-count query on the production PostgreSQL (read-only) | Runs without error |
| **After deployment (2026-11-27):** one test image uploaded to the production server | Read at stage 0 by `google/gemini-3.8-flash` in 8.7 s for $0.0089; 5 lines, 10 of 10 prices right. The import was canceled afterwards |

#### Result 5: Facing-Page Guard (2026-11-27, no API call)

On one regression photo, twelve lines of the next page, cut off at the right edge, had come out as whisky lines without a price. They cannot be published, but the owner has to remove them one by one. The server now drops a whisky line with no price whose OCR name box lies wholly in the left or right 10% of the photo, and keeps the dropped lines in the extraction record.

| On 114 recorded answers (5,024 whisky rows) | |
|---|---|
| Facing-page lines dropped | 60 / 60 |
| Real lines whose price the model missed, dropped | 0 / 7 |
| Score of the 17 regression photos | 572 / 572, unchanged |
| Other lines dropped | 0 |

- Limit: the facing-page lines come from one photo, and 10% comes from that photo. At 15% three real lines of a photo taken at an angle would be dropped.

#### Cost and Limits

There is one OpenRouter key, issued by the course, so evaluation runs and the server spend the same credit. The course set a limit of $100 on the key; $92.36 was left on 2026-11-26, and the key expires on 2026-12-20.

| Limit | Default | Over the limit |
|---|---|---|
| Menu photos per account per day (I5-A2) | 30 | `429`, with the number of photos still allowed today |
| Photos through OpenRouter per day, whole server | 300 | Not refused: the photo is read by `gemini-3.5-flash-lite` (free key) |
| Credit used up (402) | – | Read by `gemini-3.5-flash-lite` |

300 a day is a ceiling: with 30 per account, ten accounts would have to fill their limit every day to reach it.

#### Matching (I5-P31, P59)

Input is the hand-made gold menu lines, as in I4.

| Change | What it does |
|---|---|
| Accepted older ages | Glenmorangie raised the ages on its bottles (The Original 10 → 12, Lasanta 12 → 15, Quinta Ruban 12 → 14) and bars pour old and new bottles side by side. The product stays one, and both ages count as matching |
| Name | Nectar D'Or is listed under its current name, The Nectar (16 years). The old name stays an alias |
| Article rule | "더" / "the" on a menu line counts as part of the name for a product whose edition name has "The", when another word of the line fits that product too |
| "Not a whisky" note | A line the matching LLM reads as not a whisky, and for which the rules have no candidate, gets a note. The flag is off, and the note is neither stored nor returned yet |
| No confirmation without an age | A guard against the Ardbeg Anthology false merge. On, it stops that one line but turns 24 correct confirmations per set into one-tap recommendations, so it is **off** |

**Results** (rules + M3a + server steps, label input; I3 r1–r3, dev r1–r2)

| | I4 (P46) | I5 | Threshold |
|---|---|---|---|
| NFR-3 Top-1, I3 `full` | 0.774 (500/646) | **0.777 (502/646)** | ≥ 0.90, **not met** |
| NFR-4 false merge, I3 `full` | 1/675 | 1/675 | ≤ 0.02, met |
| Wrong candidate recommended, I3 `full` (per run) | 3, 3, 5 | 2, 2, 4 | – |
| Hard lines per photo, I3 `full` (per run) | 1.67, 1.67, 1.70 | **1.55, 1.55, 1.58** | reference < 5 |
| Top-1, I3 `ops` (descriptive) | 511/646 | 513/646 | – |
| Top-1, 5 dev bars (11/21 → now) | 625/804 | 630/804 | – |
| "Not a whisky" note (dev / I3) | – | Non-whisky lines noted 16/16 and 4/4; whisky lines noted by mistake 0 | – |

- Every step was compared line by line with the one before: no correct confirmation lost, no false merge added. The lines that changed are Glenmorangie lines and "브룩라디 더 클래식".
- The one false merge left is the same "Ardbeg Anthology" line as in I3 and I4.
- **Fixed on the set it is measured on.** The Glenmorangie ages and the article rule were decided after looking at I3 lines, so the two extra lines on I3 are not a gain measured on unseen menus.
- Calls: 32 on the Gemini free key (`gemini-3.1-flash-lite`), none on OpenRouter.
- After merge, catalog v2.7 was loaded into the production database with the Seed catalog workflow (dry run first): 1 product added, 4 updated, 8 aliases added.

#### AI Usage and Human Verification

| Step | Done by AI | Checked or decided by a person |
|---|---|---|
| Experiment design | Claude proposed the photos, conditions and pass criteria and wrote the task documents | Jinwoo Park set the direction (model tiers from the bottom up) and the cost ceilings, and approved the criteria before the runs. The criteria of the fallback ladder and of the Sonnet re-check were committed before any call |
| Gold labels (reused) | Written by Claude labelers in I1–I3 | Jinwoo Park reviewed them against the photos (4.1, 4.4) |
| Running and scoring | Claude Code on Jinwoo Park's PC. Claude Code also checked that the scoring script gives the same numbers on earlier records | Jinwoo Park read the per-photo results and the wrong cells and decided the next step |
| Server route, limits, guard, matching rules | Claude Code | Reviewed on PR #221 and PR #222 (Codex first pass, then Haeul Yang). Jinwoo Park decided what the facing-page guard applies to (lines without a price) |
| Query on the production database | Run read-only by Claude | With Jinwoo Park's approval |
| Choice of models and rules | Result tables | Jinwoo Park chose Gemini 3.8 Flash, kept Sonnet 5.5 as the fallback, turned the direct Gemini stage off, and chose accepted ages over splitting the products |

#### Remaining Issues

- **NFR-3 (0.777 against 0.90).** The reason is that of 4.4: only the rules confirm, and this iteration's fixes let them confirm a few more lines.
- **No end-to-end run with the new extraction yet.** The I3 photos read by Gemini 3.8 Flash and then matched have not been measured; the run needs OpenRouter credit (about $0.9 for the 33 photos) and has not been scheduled.
- **When OpenRouter does not answer, `gemini-3.5-flash-lite` reads the photo.** The free fallback of the same tier (Gemini 3.8 Flash on the Gemini API) failed 13 times of 13 and is off, so during an outage accuracy goes back to the I4 level.
- **The fallback model (Sonnet 5.5) can write bottle prices at a tenth.** Twice in four runs on one photo. Both wrong runs were routed by OpenRouter to the same provider; four runs are too few to say that is the cause.
- **Order of menu lines.** The prompt does not ask for the printed order, while the server stores the order of the answer as the menu order (found in the review of PR #221). Changing the prompt needs a new measurement, so it is left as it is before the alpha test.
- **The facing-page guard rests on one photo.** Lines dropped during the alpha and beta tests (`droppedEdgeRows`) will show whether 10% holds.
- **CLOVA OCR calls.** One per photo and per scanned PDF page, with a free quota of 100 a month; the server does not count them.
- **Limits.** Every photo has been seen before; most results are single runs; the gold labels were written by Claude labelers and reviewed by one person.

### 4.6 Iteration 5: Menu Categories, Table Menus and Matching through OpenRouter (I5-P64, P69, category experiments)

The customer bar page of Iteration 5 (mockup 14) splits a bar's menu into tabs: whisky, other spirits, cocktails and food, with an icon per drink type. Until now extraction only kept whisky lines apart from the rest, and the other lines were sorted by their section title alone. Before building the tabs we measured whether extraction can give every menu line its category, which models can do it at a reasonable cost, and whether cocktail details (base spirit, glass) are reliable enough to show. The same runs covered the two Alpha failure cases (P64) and table menus with 30 ml / 60 ml / bottle columns (P69), and the move of the matching LLM to OpenRouter.

- Report: [`2026-12-02_i5_category_experiments`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/ai/runs/2026-12-02_i5_category_experiments/report.md), PR [#254](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/254) (`0a01e08`, merged 2026-12-03). The category fields in the API and the bar page tabs followed in PR [#260](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/260) (`39b951a`).
- Each configuration was run once before any prompt change; nothing was re-run after looking at the results. The labels were changed once after the results (two lines, see below), and the change is reported with the numbers before and after it.

> **What these numbers mean.** The 52 E1 photos are the I1–I3 photos, seen before. The 12 E2 photos are new: real menus of bars, cocktail bars, pubs and wine and sake bars, found on public web posts and used only for evaluation (kept in `data/`, not committed). Most non-whisky lines (241 of 332) are in E2. The category and glass labels of E1 and E2 were written by two Claude labelers independently and are still DRAFT: Jinwoo Park reviewed the lines that change a result (lemon and lime slices); 19 category lines of the review sample are not reviewed yet.

#### What Was Measured

| Experiment | Question | Conditions |
|---|---|---|
| B: categories | Can extraction give every line one of 8 categories (whisky, spirit, beer, wine, sake, cocktail, food, unknown) and 12 subtypes, without losing a whisky line? | B1: prompt v2.2, one call (extraction + category). B2: v2.1 lines, then a second text-only call to classify. B3: a brand dictionary (built from the MFDS imported-food data) alone, and over B1 |
| Models (B1) | Which model, at what cost? | Gemini 3.8 Flash (current), Gemini 3.7 Flash, GPT 6.1 Terra, Gemini 3.5 Flash-Lite, Claude Sonnet 5.5 |
| C: cocktail base | Can the base spirit of a cocktail be shown? | v2.2: only a base written on the menu. C2: also infer the base of classic cocktails |
| D1: glass | Which of 8 glass icons fits a cocktail? | The `glass` field of the same call |
| P64 / P69 | Do the two Alpha web-sample menus (table with ABV / Glass / 200 ml / Bottle columns) read correctly? | v2.1 and v2.2, 3 runs; other models once |
| A: matching | Can the matching LLM move from the free Gemini key to OpenRouter without more false merges? | A0 current (`gemini-3.1-flash-lite`, Gemini API) against A1 same model, A2 Gemini 3.8 Flash, A3 GPT 6.1 Terra, all through OpenRouter |

Pass criteria, set before the runs:

| Use in the app | Criterion |
|---|---|
| Category tabs filled from extraction | No whisky line lost to another category, and category accuracy ≥ 95% |
| Drink-type icons on the "other spirits" shelf | Subtype accuracy ≥ 90% |
| Cocktail base shown on the cocktail block | Written base ≥ 95% right, and a base invented for ≤ 2% of cocktails whose base cannot be known |
| Matching moved to OpenRouter | No increase in false merges (FM) |

#### Result 1: Categories (64 photos, 1,143 whisky lines, 332 non-whisky lines)

| Configuration | Whisky lines lost | Non-whisky read as whisky | Category | Subtype | Cost per photo | Latency median / p95 |
|---|---|---|---|---|---|---|
| v2.1 × 3.8 Flash (server before) | 0 | 33 | 56.1% | 57.9% | $0.0306 | 36.3 s / 110.8 s |
| B3 dictionary alone | 4 | 23 | 72.9% | 73.8% | – | – |
| B2 (second call, Flash-Lite) | 0 | 3 | 98.2% | 98.2% | +$0.0037 | +2.9 s |
| **B1 v2.2 × Gemini 3.8 Flash** | **0** | **0** | **100% (328/328)** | **100%** | **$0.0405** | 37.4 s / 199.7 s |
| B1 v2.2 × Gemini 3.7 Flash | 0 | 0 | 100% (327/327) | 100% | $0.0282 | 28.6 s / 51.7 s |
| B1 v2.2 × GPT 6.1 Terra | 0 | 0 | 100% (328/328) | 100% | $0.0265 | 31.8 s / 62.0 s |
| B1 v2.2 × Gemini 3.5 Flash-Lite | 0 | 0 | 98.1% (306/312) | 98.1% | $0.0196 | 17.3 s / 32.1 s |
| B1 v2.2 × Claude Sonnet 5.5 | 1 | 1 | 97.9% (319/326) | 97.9% | $0.0644 | 18.2 s / 40.4 s |
| B1 + B3 dictionary over it (3.8 Flash) | 4 | 6 | 96.0% | 96.0% | $0.0405 | – |

- Accuracy is over the non-whisky lines that were found in the answer (328 of 332). The 4 not found are set and flight lines ("… 세트", "샘플러") that no model, v2.1 included, lists as an item.
- **Gold changed after the results.** Before 2026-12-03 B1 × 3.8 Flash had 326/328 (99.4%): "레몬슬라이스" and "라임슬라이스" were labeled unknown and read as food. Jinwoo Park decided they are food, and all records were scored again (no new call). Both numbers are in the report.
- Repeated runs: 3.7 Flash, Terra and 3.8 Flash stayed at 100% with no whisky line lost in all three runs (3.8 Flash runs 2 and 3 on the 24 photos with non-whisky lines plus the 2 web samples).
- v2.1 sends lines of menus without whisky to whisky (21 lines on two E2 menus: cocktails, 화요, draft beer, cola). v2.2 sends none.
- The dictionary hurts when laid over the answer: it turns 4 whisky lines into other drinks (`잭다니엘 애플` → liqueur, `기원 Tiger` → beer, two Amarone-cask whiskies → wine) and 7 Kahlúa cocktails into liqueur. It is not used.
- The 3.8 Flash p95 is high because 6 of 64 photos took over 2 minutes (10k–30k reasoning tokens, up to $0.32 for one photo). v2.1 and C2 had the same on 3 photos each; the 24 photos run again had none.

**Verdict:** category tabs and drink-type icons **met** with B1. The server uses prompt v2.2 with Gemini 3.8 Flash unchanged (PR #254); the categories are stored and returned as `menuCategory`, `menuSubtype` and `glass` (PR #260); Gemini 3.7 Flash is the cheaper alternative (30% less, shorter latency tail).

#### Result 2: Cocktail Base and Glass

| Configuration | Written base right | Base invented (no base knowable) | Glass |
|---|---|---|---|
| B1 v2.2 × 3.8 Flash | 93.6% (44/47) | 3.4% (1/29) | 96.9% (95/98) |
| C2 (infer classic bases) × 3.8 Flash | 100% (47/47) | **31.0% (9/29)** | 99.0% |

- B1 misses the 95% criterion by leaving 3 bases empty, all where a flavor word in the name may mean a liqueur (`카카오피즈`, `피치크러쉬`); it got no base wrong. The invented one is `올드파`, which both labelers thought may be the Old Pal cocktail and 4 of 5 models read as whisky.
- **Decision (Jinwoo Park, 2026-12-03): the cocktail base is not shown.** The cocktail block shows a glass icon from the extracted `glass` (a default icon when it is empty); the base is not stored in the API. The two open labeling rules were left undecided, and the base and glass labels are out of the review.
- Glass is also unreliable for signature cocktails: on 25 lines whose glass cannot be known, 3.8 Flash filled 9 and 3.7 Flash 14–18.

#### Result 3: Table Menus and the Alpha Cases (P64, P69)

The two web-sample menus a tester uploaded during the Alpha test (ABV / Glass / 200 ml / Bottle columns; 50 price cells, 18 matching lines) were labeled (reviewed by Jinwoo Park on 12/1) and added to the gold set and to the offline regression set (15 → 17 photos).

| Check | Result |
|---|---|
| v2.1 × 3.8 Flash, 3 runs × 2 photos | 5 of 6 runs 50/50 cells; one run read the 7 cells of the 200 ml column as glass prices (prices right, unit wrong) |
| v2.2 × 3.8 Flash, 3 runs × 2 photos | 6 of 6 runs 50/50 |
| v2.2 × the other four models, 1 run | All 50/50 |
| ABV read as a price / empty cell filled | 0 / 0 |
| Matching rules on the 18 lines | 13 confirmed, 2 correct recommendations, 3 with no candidate (new products not in the catalog), **0 false confirmations** |

v2.2 adds the rule "up to 60 ml is a glass; a larger size (e.g. 200 ml) is a bottle with `pour_ml`", so the 200 ml column becomes the option `{"optionLabel": "병", "pourMl": 200}`.

#### Result 4: Matching LLM through OpenRouter (dev 5 bars and I3 33 photos, 2 runs each)

| Condition | Model (route) | FM increase | Wrong recommendations r1, r2 (dev / I3 full / I3 ops) | Cost per photo | Latency median / p95 |
|---|---|---|---|---|---|
| A0 (current) | `gemini-3.1-flash-lite` (Gemini API, free key; 11/27 cache) | baseline | 3, 3 / 2, 2 / 2, 2 | free key | 4.0 s / 68.9 s |
| A1 | same model, OpenRouter | 0 | 3, 3 / 3, 2 / 2, 3 | $0.0018 | 2.4 s / 5.9 s |
| A2 | `gemini-3.8-flash`, OpenRouter | 0 | 3, 3 / 2, 3 / 2, 3 | $0.0033 | 4.3 s / 10.7 s |
| A3 | `gpt-6.1-terra`, OpenRouter | 0 | 3, 3 / 2, 2 / 3, 3 | $0.0021 | 6.1 s / 13.4 s |

- No condition added a false merge. This is by design and not evidence that the models are equal: the LLM layer only proposes candidates, so Top-1 and FM are set by the rules (dev 630/804, I3 502/646 as in 4.5).
- The differences that can be seen (one more wrong recommendation in some runs) are within run-to-run variation over two runs.
- **Price guard (counted, not built).** On the 2,085 gold matching rows, 122 lines were confirmed from brand + age alone to a product with siblings; none was another product. The 12 confirmations whose price is more than twice or less than half the median of their age group are all correct. A guard would only block correct lines on this data, so it was not added.
- **Decision:** moving the matching LLM is not urgent; if moved, A1 (same model through OpenRouter). The "not a whisky" note of 4.5 (M3a, off) is no longer needed, since v2.2 already sends no non-whisky line to matching; it can be removed.

#### Cost

| Item | Value |
|---|---|
| OpenRouter key before / after | $9.01 / $35.25 used (limit $100, expires 2026-12-20) |
| This work | $26.24 against a ceiling of $30 (extraction and classification $24.88, matching $1.36) |
| CLOVA OCR | 14 calls (2 web samples + 12 E2), ceiling 15 |
| MFDS imported-food API (dictionary) | 138 calls, no error |

The run scripts counted calls and the worst-case cost with `--check` before every run and stopped a run that would cross the ceiling. No stop condition was hit.

#### AI Usage and Human Verification

| Step | Done by AI | Checked or decided by a person |
|---|---|---|
| Design | Claude proposed the experiments, the label guide, the pass criteria and the cost ceiling | Jinwoo Park chose the scope (GPT 6.1 Terra added, E2 photos from the web, icon generation dropped) and the $30 ceiling, and approved the criteria before the runs |
| Labels | Two Claude labelers, independently, from the guide and the photos only; disagreements settled against the photo | Jinwoo Park reviews the category lines (19 left) and decided the lemon/lime-slice rule |
| Running and scoring | Claude Code on Jinwoo Park's PC; the matching baseline A0 was rescored from the 11/27 cache and checked line by line against the 11/27 result | Jinwoo Park read the result tables and the lines that went wrong |
| Product decisions | Result tables | Jinwoo Park: B1 × 3.8 Flash, no cocktail base in mockup 14, glass icons kept as decoration |

#### Remaining Issues

- **Labels are DRAFT**: 19 category lines of the review sample are not reviewed.
- **v2.2 on the server was checked by replay only:** 64 of 64 recorded answers accepted by the server's parser with no line dropped (PR #254). A photo uploaded after deployment is the first live check.
- **Small denominators.** Gin 3, rum 4, tequila 9, wine 14, sake 15 lines; no vodka line. One line is 2–3 points of the cocktail-base rate.
- **Preview only:** when a photo is uploaded again for a non-whisky item already on the menu and not linked to a product, the final check shows the newly read name and type, while publishing keeps the stored ones (follow-up from #260; the published menu is right).
- **Names keep the ABV** when it is printed next to the name ("피치크러쉬 10%"); the prompt has no rule for it yet.
- **E2 is mostly images the bars posted**, not camera photos, and has a single whisky line, so it cannot show whisky lines lost on mixed menus.
- **End to end with the new extraction** (I3 photos read by 3.8 Flash and then matched) is still not measured (4.5). See 4.7 for the run on 10 unseen menus.

### 4.7 Final Checks: the Last False Merge and 10 Unseen Menus

**The last false merge (PR [#276](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/276), 2026-12-05).** The "Ardbeg Anthology" line of 4.4 and 4.5 was confirmed as Anthology 14 because the catalog had only that edition. Instead of the age rule (which cost 24 correct confirmations, 4.5), we added Ardbeg Anthology 13 to the catalog (v2.8). With two editions, the rules no longer confirm a line that names neither.

| I3 `full`, rules + LLM | Before #276 | After #276 |
|---|---|---|
| False merges (NFR-4) | 1 of 675 | **0 of 675** |
| Top-1 (NFR-3) | 502 of 646 (0.777) | 502 of 646 (0.777) |
| Confirmed + correct one-tap | – | 613 of 646 (0.949); 2 one-tap lines wrong |

No other line changed, and no correct confirmation was lost. Both runs (r1, r2) gave the same counts. The catalog update was deployed and applied to production on 2026-12-05.

**10 unseen menus (2026-12-11).** Almost all earlier photos had been used during development, so we ran one last test on menus the pipeline had never seen. It covers both steps at once, so it is also the first end-to-end run with Gemini 3.8 Flash.

- **Set:** 10 menu photos from public blog posts about bars outside our area (3 in Busan, 7 in Seoul). Four are cocktail menus, two are handwritten and five have two or three columns.
- **Setup:** the server pipeline on Jinwoo Park's PC, `main` `613ea3d2` (same backend and matching code as the server during the beta), seed catalog v2.8, no production data. About $0.40.
- **Checking:** Jinwoo Park checked every confirmed and recommended line against the photo.

| Result | Count |
|---|---|
| Photos read | 10 of 10 |
| Non-whisky lines kept out of the whisky list | 51 of 51 |
| Whisky lines | 135 |
| Confirmed | 68: 66 right, **0 wrong**, 2 unclear (edition not printed); 0 wrong prices |
| Recommended (one tap) | 48: 41 right, 3 wrong, 4 unclear |
| Left for the owner to choose | 19 |
| No candidate | 0 |
| Time per whisky menu | 37 to 89 s (most of it the extraction call and the LLM lookups) |

The 3 wrong recommendations came from a photo cut off at the edge ("dour 워12년" → Dewar's 12), a basic bottle missing from the catalog ("커티삭" → Cutty Sark Prohibition) and one unclear cask. Lines with both an English and a Korean name ("Glenfiddich 15 y.o 글렌피딕 15년") are not confirmed by the rules, so one menu needed 25 taps, all with the right answer. The full write-up is in [Release Readiness Report 3.3–3.5](Release-Readiness-Report#33-test-on-10-menus-we-had-never-seen).

**Limits.** 10 photos is small, each was run once, and the checker is a team member.

## 5. Acceptance Testing (from Iteration 3)

### 5.1 Plan

User acceptance testing checks the five key user stories against their acceptance criteria on real devices with the deployed server. It runs in two class sessions. Cycle 1 (2026-11-16) used the 79-row UAT sheet submitted on 2026-11-13, and the TA also ran its customer stories (4.1, 4.3) on 2026-11-18. Cycle 2 (2026-11-23) uses a 42-row sheet: the course asked for a run of about 45 minutes per tester that follows the core features and user flows, and Cycle 1 took much longer. In Cycle 2 each story walks its main flow once, end to end, and includes the rows that did not pass or did not run in Cycle 1 and the screens changed since then (#188, #191). Boundary and duplicate rows that passed in Cycle 1 were removed; the tables below show which criteria rely on Cycle 1 alone. The criteria are those of [[Requirements and Specifications]] version 1.11 (2026-11-20). Each row of the Cycle 2 sheet (tab "UAT Document") has its test data, Given, When, and Then; this section records the setup and how the rows map to the criteria.

#### User Stories

| Story | Title | Role | User story | Acceptance criteria |
|---|---|---|---|---|
| 4.1 | Searching for a Specific Bottle | Guest | As a drinker looking for a specific bottle, I want to search for bars that currently serve that bottle without signing in, so that I can choose where to visit without checking each bar's menu individually. | [[Requirements and Specifications]] 4.1, AC1–AC10 |
| 4.3 | Viewing Bar Details | Guest | As a drinker considering a bar, I want to inspect its current menu, operating information, and location, so that I can decide whether to visit. | [[Requirements and Specifications]] 4.3, AC1–AC8 |
| 4.4 | Registering a Menu from a Photo | Approved owner | As an approved bar owner or authorized menu operator, I want to add menu items using menu photos, so that I can register products without typing every item manually. | [[Requirements and Specifications]] 4.4, AC1–AC5 |
| 4.5 | Reviewing and Publishing Extracted Menu Data | Approved owner | As an approved bar owner or authorized menu operator, I want to inspect and correct extracted menu information before publication, so that customers do not see incorrect products or prices. | [[Requirements and Specifications]] 4.5, AC1–AC8 |
| 4.9 | Applying to Manage a Bar | Signed-in user | As a bar owner, I want to apply to register my bar or claim an existing registered bar, so that I can manage its published menu after approval. | [[Requirements and Specifications]] 4.9, AC1–AC8 |

#### Test Environment and Preparation

- **Lanes:** two testers run at the same time, each in a lane with a customer phone, an owner phone, and a facilitator. The two lanes never use the same bar on the owner side, so one tester's changes do not change what the other sees.
- **Testers:** the tester teams assigned in class. 5.2 records who tested.
- **Facilitator:** a team member per lane. They guide the tester, turn airplane mode on and off where a row says so, mark the 4.3 item sold out and back on sale on the owner phone, and hold the notes the rows compare against (opening hours, menu update date, menu size). The tester operates the phones in every other row.
- **Customer phone:** starts signed out (Guest) for 4.1 and 4.3. For 4.9 it signs in with an account that has never started an application; an account with a started application would resume where it stopped. It also shows the customer view in 4.4 and 4.5.
- **Owner phones:** both stay signed in with the same approved owner account, which manages the four bars below.
- **Devices and build:** four Galaxy phones, S22 or later (NFR-9), with the deployed-server debug APK built by Android CI from `main` including #188 (2026-11-18). 5.2 records the devices, Android version, and build commit.
- **Server:** the deployed server `https://bottlemap.o-r.kr`, including #191 (business checks raised to 30 per account per day).
- **Network failures:** airplane mode.
- **Run order:** 4.1 → 4.3 → 4.9 → 4.4 → 4.5 in each lane.

Test data:

| Data | What it is | Lane | Used in |
|---|---|---|---|
| `아드벡 10`, `Ardbeg 10` | The Korean and English aliases of Ardbeg 10, which nine bars serve, including the shared bar | Both | 4.1, 4.3 |
| `아드벡` | A brand with several products on sale | Both | 4.1 |
| `발베니 40` | A name that is not in the catalog | Both | 4.1 |
| `히비키 21년` | A catalog whisky that no bar serves, checked again on the morning of the session | Both | 4.1 |
| Shared bar | A bar with a published menu and the same opening hours every day, managed by the owner account. Both lanes open it in 4.3. Lane 1 marks Talisker 10 sold out there in 4.3 and adds a menu photo to it in 4.4 | Both (owner side: lane 1) | 4.1, 4.3, 4.4 |
| Second owner bar | A bar with a published menu, managed by the owner account. It is the only bar serving Nikka Frontier, so when that item is sold out no bar serves it. Lane 2 marks it sold out in 4.3 and adds a menu photo to the bar in 4.4 | 2 | 4.3, 4.4 |
| Unmanaged bar | A registered bar with no managing account | Both | 4.9 |
| Review bars | One per lane, managed by the owner account, each with the same 11-item menu, including Glenfiddich 12 at 13,000 won for 30 ml and Monkey Shoulder with a running discount. The facilitator uploads the same menu photo to both in advance. It has 8 whisky lines: 3 confirmed automatically, including Laphroaig 10, which is not on the bar's menu, and 5 that need confirmation: Glenfiddich 12 at a new price, a guessed whisky (Talisker 10), Macallan 18 with several candidates, a house whisky that is not in the catalog, and Lagavulin 16, whose price was not read | 1 and 2 | 4.5 |
| Menu photos | On each owner phone, one menu photo of that lane's 4.4 bar. On each customer phone, one menu photo for 4.9 | Both | 4.4, 4.9 |
| Business registration certificate | A photo of a real certificate whose details match NTS, provided by the team for the session only. Its details are not written in this document, in the sheet, or in 5.2 | Both | 4.9 |
| Applicant accounts | One Google account per lane that has never started an application in the app | Both | 4.9 |

#### Acceptance Criteria & Test Procedures

The tables below map each criterion of [[Requirements and Specifications]] to the rows of the Cycle 2 sheet that check it. A criterion marked "Cycle 1 only" is not in Cycle 2 because its Cycle 1 steps passed; the Cycle 1 step numbers refer to the 79-row sheet. "Automated cases" lists the Section 3 cases that check the same criterion without a tester.

**Story 4.1: Searching for a Specific Bottle** (customer phone, signed out)

| Criterion | Cycle 2 rows | What the rows check | Automated cases (Section 3) |
|---|---|---|---|
| AC1, AC2 | 1 | `아드벡 10` lists the bars serving Ardbeg 10 right away, with no login prompt and no product choice | CS-11, CS-23, CS-13, CS-01, CS-17 |
| AC3 | 3, 4 | `아드벡` shows "어떤 아드벡인가요?" with the products listed by age and edition; choosing Ardbeg 10 lists only its bars, with no other Ardbeg product mixed in | CS-30, CS-31 |
| AC4 | 2 | `Ardbeg 10` gives the same product and bars as row 1 | CS-14, CS-02, CS-03, CS-04 |
| AC5 | — | Cycle 1 only: recent searches (steps 12, 13), passed | — |
| AC6 | — | Cycle 1 only: the popular whisky card (step 14), passed | CS-32 |
| AC7 | — | Cycle 1 only: empty, spaces-only, 100- and 101-character, and `!!!` queries (steps 15–17), passed | CS-15, CS-05 |
| AC8 | — | Cycle 1 only: airplane mode and retry (steps 10, 11), passed | CS-12, CS-06 |
| AC9 | 5 | `발베니 40` shows "어떤 위스키인지 알아보지 못했어요" with **검색어 고치기** and does not say that no bar serves it | CS-09, CS-16 |
| AC10 | 6 | `히비키 21년` shows "아직 파는 매장이 없어요", worded differently from row 5. This row did not run in Cycle 1 because its test data was left blank | CS-08, CS-07 |

**Story 4.3: Viewing Bar Details** (customer phone, signed out; the facilitator uses the owner phone in row 4)

| Criterion | Cycle 2 rows | What the rows check | Automated cases (Section 3) |
|---|---|---|---|
| AC1 | 1 | The shared bar opens from the Ardbeg 10 results without a login prompt, scrolled to Ardbeg 10 with the "찾은 메뉴" mark; every item has a name and a price | BD-01, BD-03, BD-05, BD-06, BD-09 |
| AC2 | 2 | The hours for every day and the "최근 갱신" date match the facilitator's note | BD-11, BD-12, BD-13, BD-14, BD-33 |
| AC3 | 3 | `ardbeg10`, typed without a space into "메뉴 검색", keeps only Ardbeg 10, and the bar name and open/closed status stay at the top. In Cycle 1 a query without a space found nothing (fixed in #188) | — |
| AC4 | 4 (three rows) | After the facilitator marks the lane's item sold out, it is gone from that bar's menu and the bar is not in the search results for it; after "재개" the bar and the item return. The third row did not run in Cycle 1 or in the TA's session | BD-31 |
| AC5 | — | Not in either cycle: the discount rows (Cycle 1 step 5) did not run on 2026-11-16 or 2026-11-18 (see 5.2) | BD-32 |
| AC6 | 5 | "지도" unfolds the map and the address with the menu still below. Address copy: Cycle 1 only (step 7), passed | BD-07, BD-09 |
| AC7 | — | Cycle 1 only: the bar with no menu (step 8), passed | BD-02, BD-10, BD-11, BD-18, BD-34 |
| AC8 | — | Cycle 1 only: airplane mode and retry (step 9), passed | BD-04, BD-08, BD-15, BD-16, BD-17, BD-30 |

**Story 4.9: Applying to Manage a Bar** (customer phone, the lane's applicant account)

| Criterion | Cycle 2 rows | What the rows check | Automated cases (Section 3) |
|---|---|---|---|
| AC1 | 5 | The unmanaged bar shows "BottleMap에 이미 등록된 매장이 있어요" with its name and address, and "우리 매장이에요" goes straight to the menu photo step. A bar that already has a managing account (Cycle 1 step 5, first row) passed in Cycle 1 | OW-23 |
| AC2 | 1 | The certificate photo fills the business number, the representative's name and the opening date, each with "수정", and nothing is submitted. The 9-digit number and tomorrow's date (Cycle 1 steps 2, 3) passed in Cycle 1 | OW-24 |
| AC3 | 2–4 | An opening date one day off shows "사업자 정보가 맞지 않아요"; leaving and resuming the application with that date still does not show "사업자 정보가 확인됐어요"; the corrected date shows it and **다음** leads to the bar-name step. Rows 3 and 4 follow the Cycle 1 failure (fixed in #188) | OW-25, OW-26 |
| AC4 | 6 | A menu photo is picked and previewed. A disabled **다음** with no photo (Cycle 1 step 7) passed in Cycle 1 | OW-27 |
| AC6 | 6–8 | "이렇게 신청할게요" lists the details; "신청하기" shows "신청을 마쳤어요"; **내 매장 관리** has one application card, "검토 중", and no bar to manage. Not completed in Cycle 1 (see 5.2) | OW-30 |
| AC7 | 9 | "신청 취소" and then "취소하기" turn the card into "취소됨" with "다른 매장 등록하기". Did not run in Cycle 1 | OW-31 |
| AC8 | 8 | The applicant has no bar to manage. The owner account listing only its own bars (Cycle 1 step 12) passed in Cycle 1 | OW-22, OW-32, OW-33 |

**Story 4.4: Registering a Menu from a Photo** (owner phone, the lane's 4.4 bar; row 7 on the customer phone)

| Criterion | Cycle 2 rows | What the rows check | Automated cases (Section 3) |
|---|---|---|---|
| AC1 | 1 | The photo screen says that up to 15 photos can be added. Picking 15 photos and refusing a 16th: Cycle 1 only (step 2), passed | — |
| AC2 | 1, 7 | The photo flow offers no full-menu replacement; before publishing, the bar's customer menu matches the facilitator's note | OW-09 |
| AC3 | 3 | A valid photo uploads and the processing screen opens. The disabled upload button and the size limits (Cycle 1 steps 3, 4) passed in Cycle 1 | OW-15, OW-01, OW-02, OW-03 |
| AC4 | 4–6, 8 | With an unfinished import, **메뉴 관리** shows "메뉴판 분석 중 · 작업 확인하기" or "메뉴 검수 이어서 하기" with "취소하기" and no entry for new photos; the entry opens the same import with no error starting with "다른 기기에서"; leaving the review and reopening it keeps a changed price; "작업 취소하기" brings back "메뉴판 사진으로 추가하기". Rows 4–6 follow the Cycle 1 failure (fixed in #188) | OW-04 |
| AC5 | 2 | In airplane mode the upload shows "인터넷 연결을 확인해 주세요." and keeps the photo; no English error text appears, and nothing says the menu was published | OW-17, OW-05 |

**Story 4.5: Reviewing and Publishing Extracted Menu Data** (owner phone, the lane's review bar; rows 11 and 12 on the customer phone)

| Criterion | Cycle 2 rows | What the rows check | Automated cases (Section 3) |
|---|---|---|---|
| AC1 | 1 | The review shows 게시 가능 3, 확인 필요 5 and 게시 제외 0; each card that needs confirmation shows its page and line, a photo crop, and the name and price that were read. Opening the original photo from the crop (Cycle 1 step 2) passed in Cycle 1 | OW-03, OW-06 |
| AC2 | 4–6, 8 | "맞아요" confirms the guessed whisky; with several candidates, one is chosen and confirmed with "확인"; "확인" confirms the house whisky as a new menu item; "이번 게시에서 제외" moves Laphroaig 10 to the excluded group | OW-06, OW-07, OW-13 |
| AC3 | 7 | Entering the missing price and saving makes the card ready. The message for saving with no price (Cycle 1 step 9, first row) passed in Cycle 1 | OW-07 |
| AC4 | 2, 9 | While cards need confirmation, the publish button is disabled and reads "검수 3/8 완료" (the 3 lines confirmed automatically count); when none remain, "이대로 게시할까요?" shows the counts before anything is published | OW-20, OW-09 |
| AC5 | 10, 11 | "메뉴에 N개를 더했어요." appears with "새로 더한 메뉴 N개 · 건너뛴 줄 1개"; the Macallan 18 product chosen in row 5 brings the review bar into the search results | OW-21, OW-08 |
| AC6 | — | Cycle 1 only: airplane mode while publishing and the retry (steps 13, 14), passed | OW-10 |
| AC7 | 12 | Monkey Shoulder, which is not in the photo, is still on the menu with its discount | OW-43, OW-44 |
| AC8 | 3, 9, 12 | The Glenfiddich 12 card shows the current price and the photo price marked "New"; choosing the photo price is counted as "기존 가격 변경 1건" and the bar's menu shows 15,000 won after publishing. In Cycle 1 that line was excluded instead (see 5.2) | OW-45 |

#### Pass Rule and Recording

- A row passes when everything in its Expected Result is seen. The sheet records Pass or Fail, the user satisfaction (1–5), the severity of a failure, and comments for every row.
- 5.2 records for each cycle and story: the rows passed, failed and not run, the date, the tester, the device and build, and every difference from the criteria.
- Two rows must not be skipped, because they reset shared data: the third row of 4.3 step 4 puts the sold-out item back on sale, and the last row of 4.4 cancels the unfinished upload (an unfinished upload blocks the sold-out button of that bar). A review bar cannot be reused once its menu is published, so a third tester needs another review bar.

### 5.2 Results (Iterations 4 and 5)

#### Cycle 1 (2026-11-16)

Class session. One tester per story. Build: Android `a14d0869` or later (`main`, #183) and backend `0d6133a9`, on the deployed server. The counts use the labels written in the sheet.

| Story | Tester and device | Rows | Accepted | Rejected | Not tested | Mean satisfaction (answers) |
|---|---|---|---|---|---|---|
| 4.1 | user 1, Galaxy S22 | 19 | 18 | 0 | 1 | 4.89 (18) |
| 4.3 | user 1, Galaxy S22 | 13 | 11 | 0 | 2 | 4.45 (11) |
| 4.9 | user 1, Galaxy S22 | 16 | 12 | 2 | 2 | 4.43 (14) |
| 4.4 | user 2, Galaxy S26 and S25 | 12 | 10 | 2 | 0 | 4.33 (12) |
| 4.5 | user 2, Galaxy S26 and S25 | 19 | 17 | 1 | 1 | 4.94 (18) |
| Total | | 79 | 68 | 5 | 6 | 4.66 (73) |

68 of the 73 rows that ran were accepted (93.2%). Two labels disagree with their comments: 4.5 step 3 is labelled Rejected but says it could not run because of a data setup problem, and 4.5 step 12 is labelled Not tested but has severity 2 and a comment about a mismatch. Reading the two rows by their comments leaves the totals unchanged.

Failures, with the causes found in the server logs, the production database and the code:

| Row | What the tester saw | Cause | Fix and Cycle 2 check |
|---|---|---|---|
| 4.9 step 4 | With an opening date one day off, "사업자 정보가 확인됐어요" appeared | The server never matched that date and later rejected the application with it (422). The app most likely showed a saved "verified" screen when the tester left the registration and came back | Navigation after a re-check fixed in #188; Cycle 2 rows 4.9-2 to 4.9-4 |
| 4.9 step 10 | "신청하기" did nothing, and no application was created | The server refused the application with 429: the session's earlier checks had used up the daily limit of 5 business checks per account. The refusal message was not in view | Limit raised to 30 per account per day (#191); Cycle 2 rows 4.9-6 to 4.9-9 |
| 4.4 steps 6, 7 | "다른 기기에서 검수 초안이…" appeared, and the tester could not leave the review screen until the app was restarted twice | A false conflict: one account saved the draft once, and the server accepted it; the app then reloaded its own draft and flagged it | Draft recovery fixed in #188; Cycle 2 rows 4.4-4 to 4.4-6 |
| 4.5 step 3 | Did not run because of a data setup problem (labelled Rejected) | — | Review bars set up again for Cycle 2; row 4.5-2 |

A mismatch in an accepted row: 4.5 step 12 showed "기존 가격 변경 0건", and step 16 was accepted, but the price change of Glenfiddich 12 was not published. The tester had excluded that line in step 10, whose target the sheet left blank, so the app counted correctly. Cycle 2 names the line to exclude (Laphroaig 10) in row 4.5-8.

Remarks on accepted rows:

| Row | Severity | Remark | Follow-up |
|---|---|---|---|
| 4.3 (comment on step 1) | 3 | `ardbeg10` written without a space found nothing | The menu search on the Android bar detail screen, fixed in #188; Cycle 2 row 4.3-3 |
| 4.4 step 2 | 4 | The 16th photo was refused by the system photo picker's own message, not the app's | Not changed; see the differences below |
| 4.4 step 5 | 4 | The airplane-mode error was in English ("Cannot reach the BottleMap backend…") | Changed to "인터넷 연결을 확인해 주세요." in #188; Cycle 2 row 4.4-2 |

Rows not tested: 4.1 step 9 (its test data was left blank), 4.3 step 4 third row and step 5 (no reason recorded), 4.9 step 11 (two rows; no application existed after step 10), and 4.5 step 12 (see the mismatch above).

Tester suggestions: search again from the results screen; show per-bar entries instead of "파는 매장 9곳"; show sold-out bars in the results marked as sold out; let the address be tapped from the map results.

#### TA Session (2026-11-18)

The TA ran the customer stories of the Cycle 1 sheet (32 rows) on a Galaxy S23 Ultra and skipped 4.9, 4.4 and 4.5.

| Story | Rows | Accepted | Rejected | Not tested | Mean satisfaction (answers) |
|---|---|---|---|---|---|
| 4.1 | 19 | 18 | 1 | 0 | 4.89 (18) |
| 4.3 | 13 | 8 | 3 | 2 | 4.80 (5) |
| Total | 32 | 26 | 4 | 2 | 4.87 (23) |

- **4.1 step 9 (Rejected):** the test data was blank, so the tester had to find a whisky that no bar serves; the TA suggested dropping the row. Cycle 2 fills it in (`히비키 21년`, row 4.1-6).
- **4.3 step 1 (Rejected):** the bar was missing from the Ardbeg 10 results (8 bars instead of 9). On 2026-11-20 Ardbeg 10 was found sold out at that bar and was put back on sale (9 bars again). The likely cause is Cycle 1 step 4, whose sold-out item was blank in the sheet and whose back-on-sale row did not run. Cycle 2 names the items and keeps that row.
- **4.3 step 4, first and second rows (Rejected):** not completed ("not complete"); the step needs the owner phone.
- **Not tested:** 4.3 step 4 third row and step 5, as on 2026-11-16.
- The TA, like the Cycle 1 tester, noted that the query cannot be edited on the results screen.

#### Criteria Parts Not Covered by UAT

| Criterion | Part not run | Reason |
|---|---|---|
| 4.3 AC5 | Active and expired discounts on the bar detail screen | Did not run in either Cycle 1 session and is not in Cycle 2. Cycle 2 row 4.5-12 shows one active discount |
| 4.3 AC7 | The message for a bar whose items are all sold out | Needs one more bar with every item sold out |
| 4.4 AC5 | Extraction failure ("메뉴판을 읽지 못했어요") | Needs the server's extraction key changed and a restart, which affects real users |
| 4.5 AC6 | A review changed on another device | Needs two phones to publish the same import one after the other |
| 4.9 AC1, AC4 | The new-bar path ("아니에요", then the bar photo, address and phone screens) | One application takes one path, and the sessions use the existing-bar path |
| 4.9 AC3 | The NTS "unavailable" result | Needs the server's NTS key removed and a restart, which affects real users |
| 4.9 AC5 | Upload interrupted and retried | The connection must be cut during the few seconds of the upload, which a tester cannot time |
| 4.9 AC7 | Rejected and approved status on the application card | Needs an account with a rejected application; approval is checked through AC8 |

#### Differences from the Criteria

- 4.1 AC7: a query over the limit is not refused with a message; the 101st character is simply not entered.
- 4.3 AC1: the address appears only after "지도" is tapped.
- 4.4 AC1: the 16th photo is refused by the system photo picker, with its own message.

#### Verdict by Story and Criterion

Three of the five stories are accepted after Cycle 1 and the TA's session; 4.4 and 4.9 are not, until their Cycle 2 rows pass on the fixed build. Of the 39 criteria in [[Requirements and Specifications]] v1.11, 24 were met in full, 3 were not met, and 12 were met only in part or not run: 3 because of blank test data, 3 because their rows did not run or were blocked, and 6 because a part cannot be staged in a class session without affecting real users (the table above).

| Story | Verdict | Met | Not met | Met in part or not run, and why |
|---|---|---|---|---|
| 4.1 | **Accepted** | AC1–AC9 | — | AC10 no serving bars: the test data was blank (Cycle 2 row 4.1-6) |
| 4.3 | **Accepted** | AC1–AC3, AC6, AC8 | — | AC4 back on sale: the row did not run (Cycle 2 keeps it) · AC5 discounts: did not run · AC7 a bar with every item sold out: needs another bar |
| 4.9 | **Not accepted** | AC2, AC8 | AC3 a mismatch shown as verified · AC6 the application was not created | AC7 cancel: blocked by AC6 · AC1, AC4 the new-bar path, AC3 NTS unavailable, AC5 upload cut and retried: cannot be staged in class |
| 4.4 | **Not accepted** | AC1–AC3 | AC4 resume (false draft conflict) | AC5 extraction failure: needs the server's key changed |
| 4.5 | **Accepted** | AC1–AC3, AC5, AC7 | — | AC4 and AC8 price-change count: the line to exclude was blank in the sheet (Cycle 2 rows 4.5-2, 4.5-8) · AC6 a review changed on another device |

4.5 is accepted because none of its failures came from the app; rows 4.5-2 and 4.5-8 still recheck its price-change count in Cycle 2.

#### Key Findings and Follow-up Actions

- **The defects are in the Android app's screen state and error display.** No UAT failure was traced to menu extraction or matching (see also 4.4).
- **The test sheet caused more rejected rows than the app (5 against 4).** Blank test data (4.1 step 9, 4.5 step 10) and shared data that was not reset (Ardbeg 10 left sold out) changed results in both sessions.

| Action | Status |
|---|---|
| Fix the opening-date state, the draft conflict and the English error text (Android, #188) | Done 2026-11-18 |
| Raise the daily business-check limit from 5 to 30 per account (backend, #191) | Done 2026-11-17 |
| Rerun every rejected row and the high-risk rows in Cycle 2, with every test item named and the reset rows kept (42 rows; plan in 5.1) | Done 2026-11-23 |

The release decision was made after Cycle 2 (below).

#### Cycle 2 (2026-11-23)

Cycle 2 reran every row rejected in Cycle 1 and the high-risk rows on the fixed build (#188, #191), with every test item named in the sheet and the reset rows kept (plan in 5.1).

| | Cycle 2 |
|---|---|
| Tester | A student of another team |
| Rows run | 42 of 42 |
| Devices | Galaxy S22 and S23 |
| Build | `main`: Android `c72d9c3f` and backend `a53e623b`, with the fixes #188 and #191 |
| Server | The deployed production server |
| Evidence | `team19-iter5-uat.xlsx` (tab "Tester 1") |

**Results by story**

| Story | Rows | Accepted | Rejected | Mean satisfaction (1–5) |
|---|---|---|---|---|
| 4.1 Searching for a Specific Bottle | 6 | 6 | 0 | 5.0 |
| 4.3 Viewing Bar Details | 7 | 7 | 0 | 5.0 |
| 4.9 Applying to Manage a Bar | 9 | 9 | 0 | 5.0 |
| 4.4 Registering a Menu from a Photo | 8 | 8 | 0 | 4.75 |
| 4.5 Reviewing and Publishing Extracted Menu Data | 12 | 12 | 0 | 5.0 |
| **Total** | **42** | **42** | **0** | 4.95 |

All 42 rows were accepted (100%); no row was rejected or skipped. Mean satisfaction 4.95 (41 rows at 5, one at 3).

**Changes since Cycle 1**

- **App:** the Android fixes in #188 (the opening-date state, the draft conflict on resume, the English network error, and menu search without a space) and the backend fix in #191 (the daily business-check limit raised from 5 to 30) are in the Cycle 2 build.
- **Sheet:** the 79 rows were cut to 42, so each story walks its main flow once in about 45 minutes; every test item is named (no blank test data), and the rows that reset shared data are kept (plan in 5.1).

The rows that failed in Cycle 1 all passed on the fixed build:

| Cycle 1 failure | Cycle 2 row | Result |
|---|---|---|
| A wrong opening date shown as verified (4.9) | 4.9-2, 4.9-3 | "사업자 정보가 맞지 않아요" shown; back never reached the verified screen |
| "신청하기" did nothing (daily check limit, 4.9) | 4.9-7, 4.9-8 | Application created, one card "검토 중" |
| False draft conflict on resume (4.4) | 4.4-5, 4.4-6 | Review reopened without the "다른 기기에서" error, with the changed price kept |
| English network error (4.4) | 4.4-2 | "인터넷 연결을 확인해 주세요." and the photo stayed selected |
| No-serving-bar row with blank data (4.1) | 4.1-6 | "아직 파는 매장이 없어요", worded differently from an unknown whisky |
| Back on sale did not run (4.3 AC4) | 4.3-4 (three rows) | Sold out hides the item and the bar; "재개" brings both back |
| Price-change count with a blank exclusion target (4.5) | 4.5-8, 4.5-9 | "기존 가격 변경 1건", "연결 없이 등록할 메뉴 1건" |

**Tester comments**

| Row | Satisfaction | Comment (summary) | Follow-up |
|---|---|---|---|
| 4.3-4 | 5 | Inside a bar, a sold-out item could be shown as sold out instead of hidden | Sold-out items are shown marked "품절" in the bar menu, and sold-out bars stay in whisky search after the bars selling it. Done in I5-P34, P45 (#228, #234, A3 #235) |
| 4.4-6 | 3 | Splitting cards into "확인이 필요해요" and "바로 등록할 수 있어요" is less convenient than one list where every line is confirmed or edited | The photo review no longer lists auto-matched whiskies, and the owner checks the whole menu on a final check board laid out like the menu board before publishing (mockup 12, #260, #264) |
| 4.4-7 | 5 | Bars can only be searched on the map; the whisky search box could find bars too | Done in I5-P46 (#234) |
| 4.5-9 | 5 | "게시하기" was shown directly, without "게시하기로 이동" | The link "게시하기로 이동" is next to "모두 확인했어요.", but with a short review list the publish button is already on screen. Sheet wording, not an app defect |
| 4.5-10 | 5 | "새로 등록한 위스키" reads as "newly added to this bar", while it means a whisky not in the catalog | Wording changed in I5-P33 (#234) |

#### Differences from the Criteria after Cycle 2

- 4.3 AC1 (the address appears only after "지도") still applies. The other Cycle 1 differences (4.1 AC7, 4.4 AC1) were not rerun.
- Since Cycle 2 the app differs on purpose from two v1.11 criteria, following the tester comments: in 4.3 AC4 a sold-out item is shown marked "품절" instead of being hidden (#228, #234, #235), and in 4.5 AC4 the "이대로 게시할까요?" sheet is replaced by the final check board (#260). Cycle 2 judged the v1.11 behavior; the criteria are revised in Requirements and Specifications.

#### Verdict after Cycle 2

| Story | After Cycle 1 | After Cycle 2 | Criteria still not covered |
|---|---|---|---|
| 4.1 | Accepted | **Accepted** | — (AC10 now run) |
| 4.3 | Accepted | **Accepted** | AC5 discounts (did not run in either cycle; covered by BD-32), AC7 a bar with every item sold out |
| 4.9 | Not accepted | **Accepted** | AC1, AC4 new-bar path; AC3 NTS unavailable; AC5 upload cut — cannot be staged in class |
| 4.4 | Not accepted | **Accepted** | AC5 extraction failure (needs the server key changed); covered by the kill-switch check of I5-P40 |
| 4.5 | Accepted | **Accepted** | AC6 a review changed on another device |

Of the 39 criteria, 31 are now met in full, none is unmet, and 8 are met only in part or not run. Cycle 2 resolved the three criteria not met in Cycle 1 (4.9 AC6 and 4.4 AC4 in full, 4.9 AC3 in part) and fully verified five that were only partly verified (4.1 AC10, 4.3 AC4, 4.9 AC7, 4.5 AC4 and AC8). All five stories are accepted for the release.

#### Key Findings after Cycle 2

- **The remaining feedback is about the UI, not about function.** Every row passed; the comments asked for a simpler owner review, clearer wording, and bar search in the main search box. UI was also the main feedback of the Alpha test (7.2), and Iteration 5 changed it (mockups 11–14).
- **What Cycle 2 changed in the process:** naming every test item and keeping the reset rows removed the rejections caused by the sheet itself (5 in Cycle 1, 0 in Cycle 2).
- **Limit:** one tester ran all 42 rows, so the satisfaction scores are one person's.

## 6. Usability Improvements (Iteration 4)

### 6.1 Iteration 3 Heuristic Evaluation

At the end of Iteration 3, five evaluators (R1-1 to R1-3 in round 1, R2-1 and R2-2 in round 2) used the app and rated it against Nielsen's ten heuristics, on a severity scale from 0 (no problem) to 4 (catastrophe). The team took the highest rating per heuristic and wrote a response and action plan for each. Six heuristics were rated **3 (major)**, three **2 (minor)** and one **1 (cosmetic)**.

| Heuristic | Severity | Main issues raised |
|---|---:|---|
| User control and freedom | 3 | An owner could not find how to stop managing a bar (R2-2); only one whisky can be searched at a time (R1-1) |
| Error prevention | 3 | The same business can apply several times (R1-3); an owner can change key bar information without another approval (R2-1) |
| Aesthetic and minimalist design | 3 | Menu text (name, price, volume) is too small (R2-2); a long menu is hard to take in at a glance (R2-1) |
| Help users recognize, diagnose, and recover from errors | 3 | A menu-photo error gave no way forward (R1-2); adding a missed menu item by hand was hard (R2-1); a missing phone number is only shown as missing (R1-1) |
| Help and documentation | 3 | No onboarding for first-time users (R1-3); "문의하기" says it is not available (R1-1) |
| Visibility of system status | 2 | The owner entry is hidden behind the profile icon (R1-1); text is small and the bar cards on the map are hard to read (R1-2) |
| Consistency and standards | 2 | No navigation bar; after a long result list the user must scroll back up to search again (R1-1) |
| Recognition rather than recall | 2 | Same owner-entry issue as above (R1-1) |
| Flexibility and efficiency of use | 2 | A long menu needs much scrolling (R2-2); no favorites (R1-2, R2-1); no guide to the order of steps (R1-3) |
| Match between system and the real world | 1 | Not every drink type on the home screen has an icon (R1-1) |

### 6.2 Changes and Results

Status at the end of Iteration 4 (`main` `d490865`), checked against the code and confirmed with the Android owner. "Done" means the change is in the app; the owner flows are also covered by the acceptance test in 5.2.

| Issue (heuristic) | Planned action | What was done in Iteration 4 | Status |
|---|---|---|---|
| Owner entry hidden behind the profile icon (Visibility, Recognition) | Keep one app for both roles; make My Page and "Register your bar" easy to find | The first launch shows a Welcome screen with "매장 등록하기" next to Google sign-in and guest browsing, and a "내 정보" bottom tab replaces the header account icon (#168) | Done |
| No navigation bar (Consistency) | Bottom navigation bar (Home, Map, My Page) | A bottom bar with two tabs, "검색" and "내 정보", each keeping its own screen history (#168); no separate Map tab | Done, with two tabs |
| Menu-photo errors and hard manual adding (Error recovery) | Error messages that say what to do; simpler manual adding | Solved by redesigning the review flow instead of rewording messages: the "메뉴 검수" screen groups lines into "확인이 필요해요", "바로 등록할 수 있어요", "그 외 메뉴도 등록돼요" and "게시에서 제외했어요", and each line that needs a decision shows its photo crop with one-tap choices (I4-P14/P32/P33, #168) | Done |
| Long menus need much scrolling (Flexibility) | Search inside the bar page | Search within a bar's menu (#188); the bar page also has a scroll-to-top button | Done |
| Small text (Visibility, Aesthetic) | Larger base text and menu text | Handled by the phone's font-size setting: the screens were checked to keep names, prices, volumes and buttons readable with a large system font and narrow screens (#163). The app's own sizes were not changed | Done, through the system font size |
| Same business applying several times (Error prevention) | Block duplicate business numbers across accounts | The same account cannot open a second pending new-bar application with the same business number, or a second pending claim for the same bar (`409 OWNER_APPLICATION_EXISTS`). Other applications with the same number, from any account, are not blocked: the operator dashboard shows a `BUSINESS_NUMBER_SHARED` warning listing them, and the operator decides. The plan changed because one number does not always mean one bar: a business registered for unit taxation (사업자 단위 과세) gives all its bars the head office's registration number, so blocking would turn away real owners of a second bar | Done, as decided |
| No onboarding (Help) | Short guide to searching, with basic whisky terms | The Welcome screen explains the three ways in; a guide to searching and whisky terms was not added | Partly done |
| Scrolling back up to search again (Consistency) | Pinned search bar or scroll-to-top on results | Scroll-to-top exists on the bar page; a pinned search bar on the results screen is planned | Planned |
| Missing drink-type icons (Match) | Add the remaining icons | The icons are drawn but not yet added to the app | In progress |

### 6.3 Unresolved Issues

**Deferred (to be considered in Iteration 5).** Iteration 4 put the five user stories of the acceptance test (UAT) first, so the items below were deferred; they will be considered in Iteration 5.

| Issue (heuristic) | Decision | Reason |
|---|---|---|
| Owner cannot ask to stop managing a bar (User control) | Deferred | An operator can remove an owner now (API 3.11.10) |
| Key bar information changes without approval (Error prevention) | Deferred | Needs a new review flow in both the app and the server |
| Missing shop phone number is not prompted (Error recovery) | Deferred | The owner can add it in bar management |
| "문의하기" is not available (Help) | Deferred | It shows a "coming soon" notice for now |
| Favorites (Flexibility) | Planned for Iteration 5 | Not in the Iteration 4 scope |

**Not planned.** The items below do not fit the product's direction, so they will not be done for now.

| Issue (heuristic) | Decision | Reason |
|---|---|---|
| Menu summary at the top of the bar page (Aesthetic) | Not planned | A bar has no signature item to show first, and BottleMap is built to find a specific whisky: arriving from a search highlights that whisky, and the in-menu search finds any item |
| Searching several whiskies at once (User control) | Not planned for now | Kept as an idea for group visits |

Of the 16 issues above, 6 are done (one with two tabs instead of three, one through the system font size, one with a warning instead of a block), 1 is partly done, 3 are planned or in progress (including favorites in Iteration 5), 4 are deferred and 2 are not planned. The four deferred items were put off so that the UAT stories came first, and will be considered in Iteration 5.

### 6.4 Iteration 5 Follow-up

Status of the deferred and planned items at the end of Iteration 5 (`main` `d7bc72d`). The tables in 6.2 and 6.3 are kept as they were at the end of Iteration 4.

| Issue (heuristic) | Status at the end of Iteration 4 | What was done in Iteration 5 | Status |
|---|---|---|---|
| Owner cannot ask to stop managing a bar (User control) | Deferred | The owner can end their own management of a bar in the app (API 3.11.10, case OW-66); their pending change requests are canceled (OW-67) | Done |
| Key bar information changes without approval (Error prevention) | Deferred | A change to the name, address or public phone is a change request that an operator approves or rejects, and the public details stay until then (API 3.20, I5-P51, cases OW-57 to OW-61) | Done |
| Missing shop phone is not prompted (Error recovery) | Deferred | Not prompted. When a bar has no shop phone, customers see the owner's contact phone if the owner consented (OW-63) | Partly done |
| "문의하기" is not available (Help) | Deferred | "내 정보" has "문제 신고하기", which opens the problem report form also used for the Beta (7.1) | Done, as a problem report |
| Favorites (Flexibility) | Planned for Iteration 5 | Not done; Iteration 5 went to the Alpha fixes and the Beta | Not done |
| Scrolling back up to search again (Consistency) | Planned | The results screen keeps its editable search field above the list while the list scrolls (`OwnerUxConsistencyComposeTest.selectedWhiskyResultsKeepEditableSearchAboveScrolledRows`); the bar page keeps its scroll-to-top button | Done |
| Missing drink-type icons (Match) | In progress | The remaining drink-type icons were added to the app | Done |

## 7. Alpha & Beta Testing (Iteration 5)

**In short**
- In the alpha (11/30), 4 students from other teams used the app on their own phones. They finished all 20 tasks without help, gave a SUS score of 84.4, and all four said the AI read the menu correctly.
- They found 9 issues (one of severity 2, none of severity 1). We fixed 8 before the beta and kept one as designed. The biggest change was the bar page, which now splits the menu into tabs by drink type.
- The beta ran from 12/7 to 12/11. Its results are in 7.2.

### 7.1 Plan

#### Alpha: Participants & Setting

- **Date:** 2026-11-30, in class (I5-P60).
- **Testers:** 4 students of other teams (T1–T4), assigned by the course. None had used an app of this kind before. Self-rated match with our target user (1–5): 4, 2, 3, 3.
- **Build:** ONE store release candidate `v1.0.0-rc1` (I5-P48) on the testers' own phones, production server.
- **Team roles:** Haeul Yang approved applications in the operator dashboard during class (I5-A5 notified the team on Discord), and the team answered in the class Slack channel. Test data (sample business certificate, bar photo, menu photo) was posted on Slack beforehand (I5-P57). Bar names followed "테스트 + name", and testers used the dummy phone 010-0000-0000.

#### Alpha: Scenarios

| ID | Scenario | Story | Target |
|---|---|---|---|
| S1 | Find where to drink a rare whisky (Springbank 10) and the price of a glass, without signing in | 4.1, 4.3 | 3 min |
| S2 | Knowing only the brand (Ardbeg), pick a bottle, open a bar, and check its price, hours and map | 4.1, 4.3 | 4 min |
| S3 | Register a bar: fill the business details from the certificate photo, add bar and menu photos, submit ("검토 중") | 4.9 | 8 min |
| S4 | After approval, check only the lines the AI is unsure about and publish the menu | 4.4, 4.5 | 6 min |
| S5 | As a customer, find a whisky just published and see the bar's price | 4.1, 4.3 | 3 min |

**What was recorded.** Each tester filled in their own worksheet in a shared sheet: a short profile (experience with this kind of app, how well they match the target user, whether setup finished before testing), and for each scenario the completion (success unaided, success with help, or failed), where they got stuck, and other comments. After the scenarios they filled in the SUS questionnaire, three questions (Q1: was the AI-read menu correct; Q2: would you upload a menu this way as an owner; Q3: the most confusing moment) and free comments. There was no separate free-exploration task.

#### Beta: Release

The full beta plan, with its objectives, success criteria and telemetry, is on its own page: [[Beta Testing Plan]]. The beta build is the alpha build with the alpha fixes and the added telemetry, uploaded to ONE store with a higher `versionCode`, after an upgrade install over the alpha build was checked on a real phone ([Beta Testing Plan 3.2](Beta-Testing-Plan#32-distribution-and-schedule)).

**The build sent to ONE store.** The beta build was sent to ONE store for review on 2026-12-04, a day after the planned date: versionName `0.1.0`, versionCode `218550946`, built on 2026-12-04 with `BOTTLEMAP_RELEASE_CHANNEL=beta` and Firebase enabled. ONE store approved it on 2026-12-07, the first day of the beta.

#### Beta: Participants & Schedule

The beta ran from December 7 to December 11, 2026. The plan was about 3 in-class testers assigned by the course plus invited customers and Gwanak-gu bar owners ([Beta Testing Plan 3](Beta-Testing-Plan#3-participants-and-distribution)). In the end the course assigned 4 testers (B1–B4), and we invited 1 bar owner and 2 customers. They installed the app from ONE store or from the APK posted in the team's testing channel, and used it on their own phones. How much they used it is in 7.2.

#### Feedback & Bug Handling

**Alpha.** Feedback came from the testers' worksheets and the class Slack channel. The PM turned each problem into a GitHub issue labelled `alpha` with a severity from 1 to 4 (I5-P61), and an issue was closed after its fix was checked on a real phone.

**Beta.** Problems could be reported in the app ("문제 신고하기", a form with the app version and device filled in) or the course Slack channel, and were also looked for in Crashlytics and the server request log. Each bug got a severity from 1 to 4. The deploy was frozen during the beta, so the bugs found were recorded, not fixed (7.2, Beta Bugs & Fixes) ([Beta Testing Plan 6](Beta-Testing-Plan#6-feedback-and-bug-handling)).

### 7.2 Results

#### Alpha Results

2026-11-30, in class, 4 testers from other teams (T1–T4).

**Task completion**

| Scenario | Success, unaided | With help | Failed |
|---|---|---|---|
| S1 | 4 / 4 | 0 | 0 |
| S2 | 4 / 4 | 0 | 0 |
| S3 | 4 / 4 | 0 | 0 |
| S4 | 4 / 4 | 0 | 0 |
| S5 | 4 / 4 | 0 | 0 |

- 20 of 20 scenario runs succeeded without help. One tester (T1) had not finished setup before testing started.

**SUS:** 85.0, 92.5, 75.0, 85.0 (mean **84.4**, n = 4). The lowest scores were on "use frequently" and "functions well integrated" (T3: 3 = neutral on "felt confident" and "cumbersome").

**The AI-read menu (S4).** All four testers said the menu was read correctly; T3 checked the 6 cards the app asked about and all six were right. T4 noted that "잭다니엘 싱글배럴" was linked to the right catalog product, and asked whether same-age releases (Glenfiddich 12 vs 12 Sherry) and old vs new bottlings are told apart. No AI extraction failure was reported in the sheet. Two web-sample menus a tester uploaded (a table with a 200 ml column) became new evaluation cases (I5-P64, 4.6 Result 3).

**Would owners upload a menu this way (Q2).** T2, T3 and T4 would; T4 would upload the steady sellers on the menu this way, and T2 would type the menu in by hand if a photo were not read well, since it is done once. T1 noted that an owner who does not trust the reading still has to check every line. T3 asked for whisky-specific information, such as flavor, that would draw both owners and customers.

**Most confusing moment (Q3).** Three testers named none. T3 found important information hard to spot because colors and text looked alike in the dark UI.

**What testers liked:** search that understands differently written whisky names (T1, T2), opening a bar straight at the searched whisky (T3), how fast the menu was read (T4), and that the app could be used without help (T3).

**Other comments, not filed as issues:** the owner's opening-hours form looks sparse (T1), and T2 wanted to search by bar name, which was already on `main` ([#234](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/234)) but not in the Alpha build.

**Issues found** (triaged by the PM into GitHub issues with severity 1–4, I5-P61)

| Issue | Severity | Area | Problem | Status |
|---|---|---|---|---|
| [#239](https://github.com/snuhcs-course/swpp-2026-project-team-19/issues/239) | 2 | Android | The adults-only notice on the first screen is easy to miss | Fixed in [#261](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/261): an age confirmation dialog on first launch |
| [#242](https://github.com/snuhcs-course/swpp-2026-project-team-19/issues/242) | 3 | Android | Confirming a whisky in manual add replaces the typed Korean name with the English catalog name | Fixed in [#258](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/258) |
| [#241](https://github.com/snuhcs-course/swpp-2026-project-team-19/issues/241) | 3 | Android | Too much scrolling to reach the bar info; the scroll-to-top button has the background color (2 testers) | Fixed in [#261](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/261) (outlined scroll-to-top button); the bar page of [#260](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/260) also moves bar info to its own tab |
| [#244](https://github.com/snuhcs-course/swpp-2026-project-team-19/issues/244) | 3 | Android, backend | Owners cannot add a missed item during menu review (2 testers) | Not changed, by design: right after publishing, the owner can add items in menu management |
| [#247](https://github.com/snuhcs-course/swpp-2026-project-team-19/issues/247) | 3 | Android | The owner menu shows "21" for "스카치블루 21" (brand removed); found by the team | Fixed in [#258](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/258) |
| [#240](https://github.com/snuhcs-course/swpp-2026-project-team-19/issues/240) | 4 | Android | A closed bar shows only "영업 종료", not the next opening time | Fixed in [#261](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/261): shows the next opening time |
| [#243](https://github.com/snuhcs-course/swpp-2026-project-team-19/issues/243) | 4 | Android | Scroll position resets after editing an item on the application review step | Fixed in [#253](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/253) |
| [#245](https://github.com/snuhcs-course/swpp-2026-project-team-19/issues/245) | 4 | Android | The opening-hours box on bar detail does not stand out | Closed with [#261](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/261): the existing weekly-hours expander is kept |
| [#246](https://github.com/snuhcs-course/swpp-2026-project-team-19/issues/246) | 4 | Android | Long names wrap in "요즘 많이 찾는 위스키"; general UI polish | Fixed in [#261](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/261); the light theme ([#259](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/259)) and the new bar page are part of the UI work |

All nine issues were closed before the Beta build: eight fixed and one (#244) kept as designed. Every fix was checked on a Galaxy S23. No severity 1 issue was found, and no crash was reported by the testers or appeared in Crashlytics.

**Alpha exit criteria** (Week 11-2, p.24)

| Criterion | Result |
|---|---|
| No open severity 1 or 2 defect | Met: no severity 1; the only severity 2 issue (#239) fixed in [#261](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/261) |
| Core stories pass on classmates' phones | Met: 20 of 20 scenario runs unaided |
| Every key event reaches the dashboard | Met: the search events and the `release_channel` user property checked in Firebase DebugView on a Galaxy S23, 2026-12-04 (I5-P70, [#267](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/267)) |
| Every crash classified with its exposure | Met: no crash reported by testers or shown in Crashlytics |
| The fix release installs cleanly over the previous version | Met: the Beta build installed over the Alpha build on a Galaxy S23, and sign-in, search and the owner flow worked (I5-P72) |

**Changes before the Beta.** UI was the main Alpha feedback, so the bar page was rebuilt: the menu is split into tabs by drink type with bar info in its own tab (mockup 14), the owner sees the whole menu as a board before publishing (mockup 12), and a light theme follows the phone's setting ([#260](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/260), [#259](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/259)). Every menu line now gets its type from extraction with prompt v2.2 ([#254](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/254), 4.6). Manual entry keeps the owner's wording and the owner menu shows full names ([#258](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/258)). The first launch asks for age confirmation in a dialog and the bar page shows the next opening time ([#261](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/261)), and text sizes and touch targets were enlarged after a UI review ([#263](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/263)).

#### Beta Results

2026-12-07 to 12-11, beta build `0.1.0`, on the testers' own phones.

**Who took part.** The 4 in-class testers of the alpha (B1–B4 below; not the same order as T1–T4), and people the team invited: 1 bar owner and 2 customers. Firebase counts installs, not people, so we count devices instead: 10 phone models, which includes the team's 3 phones.

**What the telemetry shows** (Firebase and Crashlytics, 12/7–12/11; full analysis in the [[Release Readiness Report]] section 2):
- 40 of 51 searches found a bar that serves the whisky (78%; plan O1: at least 70%). This count covers 11/13 to 12/10, so it includes the alpha.
- 7 of the 8 searches that led to a bar page got there within 60 seconds (88%; plan O2: at least 70%).
- No crash and no ANR in 15 user-days (installs with usage data turned on). No owner application failed.
- The owner tester published one menu, a beer menu, on 12/6, the evening before the beta. No menu was imported or published during the beta, so the AI could not be checked on real owner menus (see [[Release Readiness Report]] section 3).
- Most of the use came on 12/10.

**What testers said** (Slack #testing-team19, 4 testers):
- Two said the app got better since the alpha, and one of them named the alpha issues that were fixed: whisky names on two lines and opening hours that were hard to see.
- Three liked the backbar, the menu shown as bottles on a shelf. Two liked that the bottle shapes follow the real bottles, and one liked the split into menu and info tabs.
- What they asked for is in the next table. None of it blocked a task.

**What the owner tester said.** The bar owner the team invited used the app and gave us comments. The owner liked the backbar, the menu shown as bottles on a shelf, and called it cute and pretty. The owner reported no error, and every request was about showing more. They fall into three groups: information that presents the bar (the price visible on the backbar right away, a line that says what kind of bar it is, the info tab first), drink names and categories (grouping by whisky type or region, one Korean name per whisky on customer screens), and where the map starts (the user's own location). We summarized this feedback and put the next steps in [Release Readiness Report 5.2](Release-Readiness-Report#52-what-we-would-do-next).

#### Beta Bugs & Fixes

The deployment was frozen during the beta, so none of these was fixed in the beta build. After the beta, PRs [#279](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/279) and [#280](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/280) fixed five of them. The APK in the final submission is built from `main` [`dc4c138f`](https://github.com/snuhcs-course/swpp-2026-project-team-19/commit/dc4c138f) and includes these fixes. Severity follows [Beta Testing Plan 6.2](Beta-Testing-Plan#62-bug-handling).

| Problem | Reported by | Severity | Status |
|---|---|---|---|
| Bars tagged "cocktail" show no cocktails in the cocktail tab | B2 | 3 | Open: the seed data has whisky lines only. Owners can add other drinks from a photo |
| On the backbar, the price shows only after tapping a bottle | B1 | 4 | Open |
| The map loads bars slowly, and bars drop off while moving the map | B2 | 3 | Fixed after the beta (#279): every bar is pinned at once and stays while the map moves |
| Bar names overlap when the map is zoomed out | B4 | 4 | Fixed after the beta (#279, #280): dots when zoomed out, then pins, then names |
| Going back from the business-certificate step after a reinstall signs in with the previous Google account | B4 | 3 | Fixed after the beta (#280): going back clears the sign-in started during registration |
| The page dots of a long backbar overflow and slide off the screen | B4 | 4 | Fixed after the beta (#280): a current/total counter |
| No search on the backbar (only in list view) | B4 | 4 | Fixed after the beta (#280) |
| Other suggestions: remove extra scrolling, browse by whisky type, hint text in the search box, more content on the home screen, show what signing in changes | B3, B4 | – | Kept for after the course |

Two more fixes went in after the beta. [#281](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/281) fixed photos being dropped when the camera returned right after an in-app sign-in. [#282](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/282) fixed the preview quality of registration photos, a resumed draft that went back to the business-check step, and a pending application hidden on the dashboard. On 12/13, PRs #283 to #287 added the fixes from a code check of the app and the server; they are listed in [Release Readiness Report 4.1](Release-Readiness-Report#41-defects-by-severity-and-status).

## 8. Telemetry (Iteration 5)

This chapter summarizes the usage data BottleMap collects, the metrics computed from it, and the user stories each metric checks. The full definitions, thresholds and privacy rules are in [Beta Testing Plan 4](Beta-Testing-Plan#4-telemetry-and-instrumentation-plan), and the event implementation in `android/FIREBASE_TELEMETRY.md`. The measured values are in 7.2 and at the end of 8.3, and in [Release Readiness Report 2](Release-Readiness-Report#2-quantitative-telemetry-analysis).

### 8.1 What Is Collected

| Source | What it records |
|---|---|
| Google Analytics for Firebase | The app events in 8.2, and the automatic `first_open` and `session_start` |
| Firebase Crashlytics | Crashes and ANRs, with the screen route, app version and device |
| Server request log (journald) | One line per request: method, route template, status and duration in ms; no query, body or headers |
| Database, read-only queries | Owner applications, menu imports, review decisions and publishes, so the owner web is counted too |

- **Consent:** Analytics and Crashlytics send nothing until the user turns on "사용 기록 보내기" on the first screen or in My Info; the same switch turns both off. The [privacy policy](https://bottlemap.o-r.kr/privacy) lists what is collected.
- **No personal data:** every event parameter is an enum, a Boolean or a bucket, so no free text can be sent. Search text, coordinates, addresses, names, email addresses and account IDs are never sent, and the advertising ID is not collected.
- **Which data counts:** every event carries the user property `release_channel` (`dev`, `alpha` or `beta`, set per build). The plan was to analyze the `beta` channel on its own. The Firebase console view used for the beta results did not apply this filter, so the team's installs are included. Even with the filter, team members using the beta build would still be counted. Debug builds contain no Firebase code.
- **Exposure:** rates are given per user-day (the devices that opened the app, summed over days), because with a few testers one event moves a rate a lot.

### 8.2 Metrics by User Story

| Story ([[Requirements and Specifications]]) | Events and parameters | Metric | Beta objective |
|---|---|---|---|
| 4.1 Searching for a specific bottle | `search_completed {kind, result, starts_episode}` | Search success: product and brand searches with `result = found` ÷ all of them. Why a search failed: `no_product` (not in the catalog), `no_bar` (no bar serves it), `sold_out_only`. Abandoned searches: search episodes that end without a bar page | O1: at least 70% `found` |
| 4.1 and 4.3 Viewing bar details | `bar_detail_opened {source, seconds_since_search}` | Time to a bar: search episodes whose first bar page opens within 60 s of the episode's first search ÷ episodes that reach a bar page. Bar pages by source (search, popular, map, nearby) | O2: at least 70% within 60 s |
| 4.7 Discovering nearby bars | `nearby_opened {permission}`, `bar_detail_opened {source: nearby, map}` | Nearby and map use, and the share of nearby openings with location denied | Context for O2 |
| 4.9 Applying to manage a bar | `owner_application_started`, `owner_application_submitted`, `owner_application_failed {error_code}` | Application completion: submitted ÷ started, by type (claim or new bar) | O3 |
| 4.4 Registering a menu from a photo | `menu_import_started {source, photos}`, `menu_import_failed {stage, error_code}` | Menu import success: imports that reach review ÷ imports started; failures by stage and code | O3 |
| 4.5 Reviewing and publishing | `menu_review_opened`, `menu_published {minutes, needed_check}`, `menu_publish_failed {error_code}` | Review to publish: publishes ÷ reviews opened. Review time: publishes within 10 minutes of opening the review ÷ publishes | O3: at least 90% of reviews published, 70% of publishes under 10 min |
| 4.4 and 4.5, AI quality | Review records in the database and our check of every published line against the photo | Wrong auto-confirmed lines, price corrections, lines needing a check, work the AI saved ([Beta Testing Plan 5.2](Beta-Testing-Plan#52-during-the-beta-real-menus)) | O3 |
| All stories | `report_problem_opened`, and every event above counted per user-day | Feature usage and problem reports | Reported |

Stories 4.2 (comparing bars), 4.6 (different names for the same whisky), 4.8 (guest or member) and 4.10 (managing bar information and menus) have no metric of their own. A whisky name the app fails to resolve shows up in 4.1 as `result = no_product`.

### 8.3 Stability and Performance

These guardrails apply to every story ([Beta Testing Plan 4.4](Beta-Testing-Plan#44-stability-and-performance)):

| Signal | Source | Threshold |
|---|---|---|
| ANR rate (user-days with an ANR ÷ user-days) | Crashlytics | Below 1% |
| Crash-affected user-days ÷ user-days | Crashlytics | Below 1%; any crash in a core task is severity 2 or higher |
| Search and bar page p95 response time | Request log, `backend/scripts/request_stats.py` | At most 2 s |
| 5xx responses ÷ all responses | Request log | At most 1% |
| App cold start, 5 runs on a real phone | `adb shell am start -W` | Below 1.5 s |
| API errors seen by the app, by endpoint and code | `api_error {endpoint, http_status, code}` | Reported |
| Menu extraction p95 per photo | Extraction record | Reported; 60 s reference (4.5) |

**Load test before the Beta (I5-P49, [#265](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/265)).** On 2026-12-04, 01:47 to 01:53 KST, 30 virtual users ran for 5 minutes against the deployed server (`39b951a`, 17 active bars) with the public customer APIs. None of 5,644 requests failed and the server logged no `5xx`. The server p95 was 81 ms over all endpoints and 218 ms for the slowest, the bar menu; the client p95, including the network, was 164 ms. This is well under the 2 s p95 guardrail above and the 500 ms target of NFR-10. The script, the commands and the table per endpoint are in [`backend/loadtest/README.md`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/backend/loadtest/README.md).

**Measured during the beta (12/7–12/11).** Daily active installs were 3, 1, 3, 7 and 1, so 15 user-days (12/11 up to the time of reading). Crashlytics showed no crash and no ANR from users, so the observed crash-affected and ANR user-day rates are 0 of 15; this is too small a sample to prove the rates are under 1%. The one crash in the 30-day view is the deliberate test crash of `DebugCrashReceiver`. Only installs with usage data turned on are counted. The server request log for the same days (journald, `backend/scripts/request_stats.py`) shows no `5xx` in 11,136 requests (1,272 API requests), and the app recorded no `api_error` event. Server p95 was 96 ms for customer search (108 requests), 508 ms for the bar menu (97) and 48 ms for all bars (12), under the 2 s guardrail; search is also well under the 500 ms of NFR-10, though these server times leave out the network. One bar-menu request took 6.0 s (12/9, 03:36 KST) and the next slowest 1.8 s; it was not a cold start or one particular bar, and we did not find the cause. 788 of the API requests came on 12/10. Cold start on a real phone was not measured. The analysis is in [Release Readiness Report 2](Release-Readiness-Report#2-quantitative-telemetry-analysis).
