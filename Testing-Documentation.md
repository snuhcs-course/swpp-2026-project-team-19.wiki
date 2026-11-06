# BottleMap — Testing Documentation

## Table of Contents

- [Document Revision History](#document-revision-history)
- [1. Test Responsibility & Schedule (Iteration 2)](#1-test-responsibility--schedule-iteration-2)
  - [1.1 Test Ownership by Component](#11-test-ownership-by-component)
  - [1.2 Policy for New Code](#12-policy-for-new-code)
  - [1.3 When Tests Run](#13-when-tests-run)
  - [1.4 Required Checks Before Merge](#14-required-checks-before-merge)
  - [1.5 Code Review (from Iteration 3)](#15-code-review-from-iteration-3)
- [2. Unit & Integration Testing (from Iteration 2)](#2-unit--integration-testing-from-iteration-2)
  - [2.1 Plan](#21-plan)
    - [2.1.1 Android](#211-android)
    - [2.1.2 Backend](#212-backend)
    - [2.1.3 AI](#213-ai)
  - [2.2 Results](#22-results)
    - [2.2.1 Android](#221-android)
    - [2.2.2 Backend](#222-backend)
    - [2.2.3 AI](#223-ai)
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
- [5. Acceptance Testing (from Iteration 3)](#5-acceptance-testing-from-iteration-3)
  - [5.1 Plan (Iteration 3)](#51-plan-iteration-3)
  - [5.2 Results (Iteration 4)](#52-results-iteration-4)
- [6. Alpha & Beta Testing (Iteration 5)](#6-alpha--beta-testing-iteration-5)
  - [6.1 Plan](#61-plan)
  - [6.2 Results](#62-results)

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

---

## 1. Test Responsibility & Schedule (Iteration 2)

### 1.1 Test Ownership by Component

Each component owner writes and maintains the tests for their component.

| Component | What is tested | Test types | Owner |
|---|---|---|---|
| Android app (`android/app/`) | ViewModels, mappers, repositories, and the loading, success, empty, error, and retry states of each screen | Local unit tests (JUnit 4); Compose UI tests on an API 35 emulator (from I3); manual tests on Galaxy S22 and S23 | Hojin Nam |
| Backend (`backend/`) | API routes, services, matching, authentication and permissions, database models, and migrations | Unit tests and API integration tests (pytest) against a PostgreSQL test database | Haeul Yang |
| AI pipeline (`ai/`) | Menu extraction (retries, timeouts, response parsing), CLOVA OCR line rebuilding and hybrid extraction, the LLM matching layer and its vetoes, the scoring scripts, and the AI CI check itself | Unit tests (pytest) with fake Gemini and CLOVA clients; evaluation runs on the held-out set (Section 4) | Jinwoo Park |

Test locations and naming:

- **Android JVM:** `android/app/src/test/java/com/zerotoone/bottlemap/`, mirroring the package of the code under test; files named `*Test.kt`
- **Android Compose UI (from I3):** `android/app/src/androidTest/java/com/zerotoone/bottlemap/`, run on the API 35 emulator
- **Backend:** `backend/tests/test_*.py`
- **AI pipeline:** `ai/<module>/test_*.py`, `ai/ci/test_*.py`

### 1.2 Policy for New Code

- The author of a feature or a fix writes or updates its tests and submits them in the same PR.
- A bug fix adds a regression test that fails without the fix.
- A change to the API contract updates the API spec and the backend tests in the same PR. The PR description states what the Android side must change, and the Android owner updates the Android tests.
- Tests never call external services: Gemini, CLOVA OCR, Supabase, Google, or S3. Backend tests use the mock menu extractor and never call the Gemini API. Tests of Supabase token verification sign their own tokens with an ES256 key generated in the test and verify them against a fake JWKS, never against Supabase.
- Android unit tests never call a real server, including the deployed one. They use fake data that follows the API spec (`docs/frontend_backend_api_spec.md`), so they also work before the backend side is built.
- New test cases are recorded in Section 3 in the format of Section 3.1, with the requirement they verify.

### 1.3 When Tests Run

| When | What runs | Where |
|---|---|---|
| Every PR that changes `backend/`, `ai/catalog/`, `eval/`, or the backend workflow | Backend tests with coverage on PostgreSQL 18 | GitHub Actions (`Backend CI/CD`) |
| Every push to `main` with the same paths | The same backend tests, then deployment to production only if they pass | GitHub Actions (`Backend CI/CD`) |
| After each deployment | `GET /health` must report the commit that was just deployed as its `version`; otherwise the deploy job fails | GitHub Actions (`Backend CI/CD`, `deploy` job) |
| Every PR open/update/reopen and `main` push (Android-relevant paths detected in-job); manual dispatch available | I2 configuration: lint, unit tests and debug builds of both app flavors (`customer`, `developer`). Superseded by the unified I3 build below | GitHub Actions (`Android CI`, `.github/workflows/android-ci.yml`) |
| Every Android-relevant PR and `main` push (I3 current build) | `lintDebug`, JVM unit tests with JaCoCo and inventory/skip checks; a unified debug APK on PRs, or a deployed-server debug APK on `main`. No production services are called by tests | GitHub Actions (`Android CI`, same workflow) |
| Every Android-relevant PR (I3; also manual dispatch) | Compose instrumentation on a Google APIs API 35 emulator, JaCoCo coverage and a separate test count/skip check | GitHub Actions (`Owner Compose UI CI`, `.github/workflows/owner-compose-ui-ci.yml`) |
| Every PR open/update/reopen and `main` push (AI-relevant paths detected in-job: `ai/**`, `backend/app/matching/**`, `backend/app/core/**`, the AI workflow); manual dispatch available | All `ai/` unit tests with coverage, then a check of the test count and skips (see 2.1). Offline: no API keys or network calls | GitHub Actions (`AI CI`) |
| Before each demo | End-to-end customer search and bar detail on Galaxy S22 and S23 with the build used in the demo | Manual |

### 1.4 Required Checks Before Merge

- Backend: for PRs that change the backend paths in 1.3, the `backend-tests` job must pass, including a total coverage of at least 98% for `backend/app`, with line and branch coverage combined into one number (`branch = true`, `fail_under = 98`). A failing run blocks deployment of `main`.
- Android: for Android-relevant PRs, `Android / changes`, `Android / lint`, `Android / unit tests`, and `Android / debug APK` must pass. From I3, `Owner Compose / changes` and `owner-compose-ui` must also pass when the UI workflow is applicable. JVM and instrumentation checks reject test counts below 396 and 94 respectively, or unapproved skips (`android/ci/test_policy.json`). The `main` push instead builds `Android / deployed-server APK`. These are team merge rules; GitHub Branch Protection is not available.
- AI: for AI-relevant PRs, `AI / changes` and `AI / unit tests` must pass. `AI / unit tests` fails when a test fails, when fewer tests run than `min_tests` in `ai/ci/test_policy.json`, or when a test is skipped or xfailed without being listed there. Coverage is reported against the targets in 2.1 but does not fail the run.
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

- **What it checks:** the PR description against the diff (the template is filled in, the "Contract and scope" block matches what the diff changes, and "After merge" lists any manual step); correctness and behavior that differs from the specs in `docs/`; the AGENTS.md rules (API conventions, Android and backend notes, files that must never be committed); and tests that are deleted, skipped, or weakened without a reason.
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

- **Android:** JUnit 4 (4.13.2) and `kotlinx-coroutines-test`, with in-memory fake sources and gateways. UI models and HTTP DTOs are checked with mapping assertions and Moshi deserialization tests; no MockK. I2 had no coverage collector. From I3, JaCoCo reports JVM and API 35 Compose instrumentation coverage separately, with inventory and skip checks (`android/ci/`).
- **Backend:** pytest 9.1.1 and pytest-cov 7.1.0, with API tests through FastAPI's `TestClient` against a PostgreSQL 18 test database. A mock menu extractor, local photo storage in a temporary directory, and Supabase tokens signed in the test replace the external services.
- **AI:** pytest 9.1.1 and pytest-cov 7.1.0, with a fake Gemini client, CLOVA OCR responses from fixture files, a fake LLM for matching, and `time.sleep` replaced so retry tests do not wait.

No test calls a real external service (Gemini, CLOVA OCR, Supabase, Google, Kakao, S3) or the deployed backend.

#### 2.1.1 Android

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

- **Included:** customer search state and mapping, published bar-menu detail, coordinate validation for map navigation, nearby-bar cards, map discovery and map place search, Google/Supabase authentication state, and DTO contract handling. Loading, Success, Empty, Error, and Retry are covered where they apply. All test doubles are local and deterministic.
- **Excluded from JVM tests:** generated `BuildConfig`, third-party SDK internals, UI rendering, real device permissions, and emulator end-to-end runs. A green debug APK build does not prove on-device login, map rendering, or end-to-end behavior.
- **Known contract discrepancy:** `SearchResultsViewModelTest.backendQueryValidationCodesReturnToInputWithoutRetry` treats `MISSING` as an editable invalid query, while API 3.10.5 treats a missing query parameter as an app bug (general error). No spec-aligned claim is made for that assertion; it is a follow-up frontend issue, not a reason to change the API contract.

##### Reproducible Commands

**Iteration 2 commands (historical).** Run at the repository root with Gradle Wrapper 9.5.1, JDK 17, AGP 9.3.1 and Android SDK 37. These commands refer to the two flavors used in I2 and are retained to reproduce the I2 results:

```bash
./gradlew :app:lintCustomerDebug :app:lintDeveloperDebug --no-daemon
./gradlew :app:testCustomerDebugUnitTest :app:testDeveloperDebugUnitTest --no-daemon
./gradlew :app:assembleCustomerDebug :app:assembleDeveloperDebug --no-daemon
```

The two flavors introduced in PR #53 were replaced by a **unified debug build** during I3. The former single-variant tasks of 2026-10-18 (`:app:testDebugUnitTest`, etc.) also predate the I2 flavor split. The original `Android CI` workflow and historical runs remain linked in 2.2.1.

**Iteration 3 commands (current as of I3-P47, merged at `42f5710`).** Use the repository root, Gradle Wrapper 9.5.1, JDK 17 and Android SDK 37. CI uses Ubuntu 24.04. The following commands are the actual steps from `.github/workflows/android-ci.yml` and `.github/workflows/owner-compose-ui-ci.yml`; the Python helpers require Python 3 and only standard-library dependencies.

```bash
./gradlew :app:lintDebug --no-daemon
./gradlew :app:createDebugUnitTestCoverageReport --no-daemon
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

JVM and instrumentation JaCoCo HTML reports are generated under `android/app/build/reports/coverage/test/debug/` and `android/app/build/reports/coverage/androidTest/debug/connected/`. CI uploads `android-jvm-coverage` and `android-compose-coverage`, plus the JUnit reports. Both inventory checks use `android/ci/test_policy.json` (I3-P47 minima: 396 JVM tests and 94 instrumentation tests; no approved skips). The coverage checks require valid, nonzero reports; **no team-approved numeric Android coverage gate** is enforced. Tests use local fakes, do not need live credentials, and do not verify the deployed server. The deployed-server APK job uses repository secrets only after merge; it is a build check, not a live integration test.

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

- **Included:** all of `backend/app`, and the scripts that have tests (`seed_catalog.py`, `reset_demo.py`, `reset_menu_imports.py`, `renormalize_aliases.py`).
- **Exercised on every run:** the Alembic migrations, because the test database is built from them.
- **Not covered by automated tests:** the real Gemini, CLOVA OCR, S3, and Supabase calls (behind interfaces; checked after deployment and in manual demos) and the deploy scripts.
- **Outside the per-layer goals:** `app/db` (engine settings used only in production).

##### Reproducible Commands

Run in `backend/`. Python 3.12 and `uv`; the database settings in `backend/.env` are described below.

```bash
uv sync
uv run --env-file .env pytest --cov
```

The `backend-tests` job of `Backend CI/CD` (`.github/workflows/backend-ci-cd.yml`) runs `uv sync --frozen` and `uv run --no-sync pytest --cov --cov-report=term --cov-report=xml` against a PostgreSQL 18 service container, and writes the coverage table to the job summary. The `deploy` job runs only on `main` and only after `backend-tests` passes (`needs: backend-tests`).

**Local test database**

Database tests run against a separate PostgreSQL test database named by `POSTGRES_TEST_DATABASE` in `backend/.env` (same host and credentials as the app).

- The name must end with `_test`; otherwise the run stops. Each run drops and rebuilds the whole schema of that database from the Alembic migrations, so never point it at a development or production database.
- Each test runs inside a transaction that is rolled back, so tests do not affect each other.
- If `POSTGRES_TEST_DATABASE` is not set, the database tests are skipped without failing and the coverage falls below 98%. A local run counts as passing only when no database test was skipped.

#### 2.1.3 AI

##### Coverage Goals by Architectural Layer

Coverage is measured per module directory. The targets were set on 2026-10-20, before the new extraction tests were added.

| Component | Line + branch coverage goal | Why |
|---|---:|---|
| `ai/match_llm` (LLM matching layer, vetoes) | ≥ 90% | Holds the matching decisions that can cause a false merge, so it is kept high. |
| `ai/ocr` (CLOVA calls, line rebuilding, hybrid extraction) | ≥ 55% | Core parsing is tested; the remaining code is the live API call path and command-line entry points. |
| `ai/eval` (scoring and labeling tools) | ≥ 55% | The scoring functions are tested; the labeling tools are mostly interactive scripts. |
| `ai/extract` (Gemini extraction) | ≥ 55% | Retry, timeout and parsing logic is tested with a fake client; the command-line entry point is not. |

The code that runs on the server (`backend/app/extraction`, `backend/app/matching`) is covered by the backend target (98%), not by these goals.

##### Scope & Exclusions

- **Included:** the four directories above and the CI check (`ai/ci`). Each directory is a coverage source root, so a new module that no test imports is reported at 0% instead of being left out.
- **Excluded on purpose** (listed in `ai/ci/coveragerc`): test files, and 13 one-off experiment runners and report scripts that are run by hand (for example `ai/eval/e2e_report.py`, `ai/extract/run_experiment.py`).
- **Covered elsewhere:** `ai/catalog` is seed data, checked by the backend seed tests.
- **Live test:** `test_live_clova_call` calls the real CLOVA OCR API and runs only when CLOVA keys are set; CI does not set them.

##### Reproducible Commands

Run at the repository root. Python 3.12 and `uv`; no environment variables or API keys are needed. These are the commands the `AI / unit tests` job runs (`.github/workflows/ai-ci.yml`):

```bash
uv venv .venv-ai --python 3.12
uv pip install --python .venv-ai -r ai/requirements.txt
.venv-ai/bin/python -m pytest ai -p no:cacheprovider -rs -o xfail_strict=true --cov --cov-config=ai/ci/coveragerc --cov-report=term --cov-report=json:ai-coverage.json --junitxml=ai-junit.xml
.venv-ai/bin/python ai/ci/check_test_report.py ai-junit.xml ai-coverage.json
```

The last command prints the test counts, skips, and coverage per component as Markdown, and exits with an error when tests were deleted or skipped. The output files are ignored by git.

### 2.2 Results

#### 2.2.1 Android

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

A failing `backend-tests` job marks the PR check as failed. On `main`, the same failure would also stop the deployment, because `deploy` needs `backend-tests`. The coverage check compares the total at two decimals (PR #57).

##### Coverage by Component

Measured on 2026-10-23 with the commands in 2.1 at `9f71adc`, the commit of run #62.

| Component | Frameworks | Target | Actual | Date | Command / Report |
|---|---|---|---|---|---|
| Routes (`app/api`) | pytest, pytest-cov | 100% | 100% | 2026-10-23 | `pytest --cov` |
| Schemas and core (`app/schemas`, `app/core`) | pytest, pytest-cov | 100% | 100% | 2026-10-23 | Same |
| Services (`app/services`) | pytest, pytest-cov | 98% | 99.25% | 2026-10-23 | Same |
| Matching (`app/matching`) | pytest, pytest-cov | 95% | 96.74% | 2026-10-23 | Same |
| Extraction (`app/extraction`) | pytest, pytest-cov | 95% | 99.30% | 2026-10-23 | Same |
| Adapters (`app/adapters`) | pytest, pytest-cov | 95% | 99.36% | 2026-10-23 | Same |
| **Whole backend (`backend/app`)** | pytest, pytest-cov | **98% (enforced)** | **98.95%** | 2026-10-23 | `pytest --cov`; CI enforces it in every `backend-tests` run |

All layers meet their goals. `app/matching` is the lowest: a few rare branches in the matching rules (`staged.py`) and the catalog lookups are not exercised.

##### Test Counts & Known Failures

918 tests in 50 files, all passing in run #62. Since version 1.3 (902 tests), PR #58 added 4 tests that check which matching rule decided each candidate, and PR #60 added 12 regression tests (cases CS-28, CS-29, LG-19) and extended the cross-API tests to the map-area and bar-name APIs (BD-13, BD-14, BD-30).

| Backend test area | Test files | Tests | CI result |
|---|---:|---:|---|
| Authentication and permissions (Supabase tokens, temporary login, `/api/me`, the permission table of every route) | 7 | 152 | Passed |
| Customer search and bars (product search, aliases, nearby bars, map area, bar names, bar menu) | 10 | 254 | Passed |
| Menu import, review, and publishing (upload, processing, review, apply, draft diff, operator bar list, catalog search) | 12 | 170 | Passed |
| Extraction and storage (Gemini, hybrid with CLOVA OCR, response parsing, photo storage) | 5 | 153 | Passed |
| Matching and normalization (exact alias, rules S1–S3, catalog lookups, alias renormalization) | 6 | 106 | Passed |
| Platform and scripts (errors, OpenAPI, access log, health, settings, seed and reset scripts, deploy files) | 10 | 83 | Passed |
| **Backend total** | **50** | **918** | **918 passed, 0 failed** |

No test is skipped when `POSTGRES_TEST_DATABASE` is set, as it is in CI.

Known slow runs: from PR #37 until PR #59, the test step sometimes took 5–14 minutes instead of about 1, stalling in `test_search_catalog_aliases.py`. Autovacuum could leave the catalog tables with a row estimate of 0, so PostgreSQL planned the alias searches as full scans. PR #59 runs `ANALYZE` after seeding the catalog in that test. No test failed because of it, but one PR run was cancelled and run again.

#### 2.2.3 AI

##### Test Run Information

| Date (KST) | Revision / event | Command or check | Result | Evidence |
|---|---|---|---|---|
| 2026-10-21 | `3690b8b` / push to `main` (PR #55, catalog seed change) | `AI / unit tests` (commands in 2.1) | 141 tests: 140 passed, 0 failed, 1 skipped (allowed); check passed | [AI CI run #52](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/39471856310) |
| 2026-11-05 | `54368b4` / `main` at the end of Iteration 3 | The CI commands in 2.1 (`pytest ai … --cov`, then `ai/ci/check_test_report.py`), run locally on Python 3.13 with no API keys | **253 tests: 252 passed, 0 failed, 1 skipped (allowed); check passed** | Local run (same commands and `min_tests` 141 as CI) |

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

## 3. Test Cases (from Iteration 2)

### 3.1 Test-Case Format

Every test case in Sections 3.3 to 3.6 uses the fields below. Each section lists its cases as one table with these fields as columns.

| Field | Meaning | Example |
|---|---|---|
| ID | `<Area>-<NN>`. Areas: `CS` customer search (3.3), `BD` bar detail and location (3.4), `LG` login (3.5), `OW` owner flows (3.6) | `CS-07` |
| Title | The behavior checked, in one line | Known product with no bars returns an empty result |
| Basis | The requirements and spec sections the case verifies. Functional requirements are written as `FR<section>-AC<n>` (acceptance criterion `n` of that section in [[Requirements and Specifications]]), non-functional ones as `NFR-<n>`, and API spec sections as `API <section>`, where the section number refers to [`docs/frontend_backend_api_spec.md`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/docs/frontend_backend_api_spec.md) in the repository | `FR4.1-AC6`, `NFR-8`, `API 3.10.4` |
| Level | `Unit` (runs without a device or a database: backend and AI pytest unit tests, and Android JVM local tests in `src/test`, including mappers and ViewModels), `Integration` (API with the test database), `UI` (Android Compose UI tests in `src/androidTest`, run on a device or an emulator), or `Device` (manual on Galaxy S22 and S23) | `Integration` |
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
| `CS-08` | Known product with no bars shows the no-bars empty state | `FR4.1-AC7`, `NFR-8`, `API 3.10.4` | `Unit` | The search response has one product in `matchedProducts` and an empty `items` | Map the response to the screen state | The no-bars empty state, not a blank list | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/CustomerSearchMapperTest.kt::knownProductWithoutBars_mapsToNoBarsEmptyState` | `Automated` |

### 3.2 Requirements-to-Test Matrix

Built from the Basis column of every case in 3.3–3.6. A requirement with no case is listed as a gap.

**Customer requirements (FR 4.1–4.3, 4.7, 4.8; NFR 6–9)**

| Requirement | Android cases | Backend cases | Gap |
|---|---|---|---|
| FR4.1-AC1 Submitting a search | CS-11, CS-25 | CS-23 |  |
| FR4.1-AC2 Displaying matching bars | CS-11, CS-13, CS-25 | CS-01, CS-17 |  |
| FR4.1-AC3 Alias-aware search | CS-14, CS-25 | CS-02, CS-03, CS-04 |  |
| FR4.1-AC4 Invalid search input | CS-15 | CS-05 |  |
| FR4.1-AC5 Search failure | CS-12, CS-27 | CS-06 |  |
| FR4.1-AC6 No canonical product match | CS-09, CS-26 | CS-16 |  |
| FR4.1-AC7 No bars serving a matched product | CS-08, CS-26 | CS-07 |  |
| FR4.2-AC1 Result information | CS-10, CS-25 | CS-18, CS-19, CS-22, CS-28 |  |
| FR4.2-AC2 Distance information | — | CS-20, CS-21 | No Android case for the screen |
| FR4.2-AC3 Selecting a result | CS-24 (Manual, S23) | — | S22 and customer-flavor device check remain open |
| FR4.3-AC1 Opening bar details | BD-01, BD-03, BD-05, BD-06, BD-23 | BD-09, BD-18 |  |
| FR4.3-AC2 Menu freshness | BD-23 | BD-11, BD-12, BD-13, BD-14 | S23 developer flavor only |
| FR4.3-AC3 Viewing the bar location | BD-07, BD-25, BD-27 | BD-09 |  |
| FR4.3-AC4 Copying the address | BD-24 | — | S23 manual device check |
| FR4.3-AC5 Missing menu and recovery | BD-02, BD-04, BD-08, BD-25 | BD-10, BD-11, BD-15, BD-16, BD-17, BD-30 |  |
| FR4.7-AC1 Nearby bar cards | BD-26 | BD-19 | S23 developer flavor only |
| FR4.7-AC2 Map discovery | BD-27 | BD-20 | S23 developer flavor only |
| FR4.7-AC3 Searching within the map | BD-28 | BD-21 | S23 developer flavor only |
| FR4.7-AC4 Unavailable location or map data | BD-25, BD-29 | — | S23 manual device check |
| FR4.8-AC1 Guest access | LG-01, LG-18 | CS-23 |  |
| FR4.8-AC2 Optional Google sign-in | LG-03, LG-08, LG-18 | LG-09, LG-10, LG-11, LG-12, LG-13, LG-14 |  |
| FR4.8-AC3 Cancelled or failed sign-in | LG-04, LG-05, LG-18 (cancel only) | — |  |
| FR4.8-AC4 Session restoration and sign-out | LG-01, LG-02, LG-06, LG-07, LG-18 | LG-19 |  |
| NFR-6 Recoverable failures | CS-12, CS-27, BD-04, BD-25, LG-06, OW-17 | CS-06, BD-17, OW-05 |  |
| NFR-7 Menu update date in results | CS-10, CS-25, BD-23 | CS-18, CS-22, BD-12, BD-14 |  |
| NFR-8 Explicit empty states | CS-08, CS-09, CS-26, BD-02 | CS-07, CS-16, BD-10, BD-11 |  |
| NFR-9 Galaxy S22 and S23 | BD-22 (Planned; S23 developer flavor checked separately) | — | S22 not tested; customer-flavor cross-device requirement remains unverified |

**Permissions and search cost (no FR; API spec and tasks I2-05B, I2-20B)**

| Requirement | Android cases | Backend cases |
|---|---|---|
| API 2.2 Permissions per route | — | LG-16, LG-17 |
| API 3.1.4 Roles come from the database | — | LG-15 |
| API 3.10 Search queries do not grow with the results | — | CS-29 |

**Owner requirements (FR 4.4–4.6, NFR-5)**

| Requirement | Android cases | Backend cases |
|---|---|---|
| FR4.4-AC1 Selecting menu images | OW-14 (Planned visual check) | — |
| FR4.4-AC2 Preventing an invalid upload | OW-15 | OW-02 |
| FR4.4-AC3 Uploading and extracting | OW-16 (Planned UI check) | OW-01, OW-03, OW-04 |
| FR4.4-AC4 Showing extracted items | — | OW-03, OW-06 |
| FR4.4-AC5 Upload or extraction failure | OW-17 | OW-05 |
| FR4.5-AC1 Reviewing extracted items | — | OW-06 |
| FR4.5-AC2 Highlighting items that need review | OW-18 (Planned visual check) | OW-13 |
| FR4.5-AC3 Correcting extracted data | OW-19 (Planned full UI check) | OW-07 |
| FR4.5-AC4 Explicit publication confirmation | OW-20 | OW-10 |
| FR4.5-AC5 Successful publication | OW-21 | OW-08 |
| FR4.5-AC6 Preventing automatic publication | OW-20 | OW-09 |
| FR4.6-AC1 Resolving supported aliases | — | OW-11 |
| FR4.6-AC2 Keeping different products separate | — | OW-12 |
| FR4.6-AC3 Unresolved product | — | OW-13 |
| NFR-5 Human confirmation before publication | OW-20 | OW-09 |
| Owner sign-up and approval (API 3.11) | — | OW-22 (Deferred I3) |

### 3.3 Customer Search Cases (FR 4.1, 4.2)

| ID | Title | Basis | Level | Preconditions | Steps | Expected Result | Owner | Test | Status |
|---|---|---|---|---|---|---|---|---|---|
| `CS-01` | Exact product alias returns the bars that sell it | `FR4.1-AC2`, `API 3.10.1` | `Integration` | A bar's published menu lists Glenfiddich 12 | `GET /api/search/bars?query=Glenfiddich 12` | `200`; `matchType` `alias_exact`; one matched product; one row per bar that sells it | Haeul Yang | `backend/tests/test_search_api.py::test_exact_alias_search_returns_bar_rows` | `Automated` |
| `CS-02` | Korean and English product names give the same result | `FR4.1-AC3`, `API 3.10.1` | `Integration` | The product has Korean and English aliases | Search with each spelling | The same `matchedProducts` and rows for every spelling | Haeul Yang | `backend/tests/test_search_aliases_api.py::test_korean_and_english_product_names_give_the_same_result` | `Automated` |
| `CS-03` | Korean and English brand names give the same products | `FR4.1-AC3`, `API 3.10.1` | `Integration` | The brand has Korean and English aliases | Search with each brand spelling | `matchType` `brand`; the same products for every spelling | Haeul Yang | `backend/tests/test_search_aliases_api.py::test_korean_and_english_brand_names_give_the_same_result` | `Automated` |
| `CS-04` | Every product alias in the service catalog finds its product | `FR4.1-AC3`, `API 3.10.1` | `Integration` | Service catalog v2.1 loaded | Search every searchable product alias | Each alias resolves to its own product | Haeul Yang | `backend/tests/test_search_catalog_aliases.py::test_every_product_alias_finds_its_product` | `Automated` |
| `CS-05` | Missing, blank, too long, or unsearchable query is rejected | `FR4.1-AC4`, `API 3.10.5` | `Integration` | None | `GET /api/search/bars` with no query, spaces, 101 characters, or only symbols | `422 VALIDATION_FAILED`; `fieldErrors` `MISSING`, `BLANK`, `STRING_TOO_LONG`, `NOT_SEARCHABLE` | Haeul Yang | `backend/tests/test_search_api.py::test_invalid_input_returns_validation_failed` | `Automated` |
| `CS-06` | A server failure in search is a retryable 500 | `FR4.1-AC5`, `NFR-6`, `API 9.6` | `Integration` | The database raises an error | `GET /api/search/bars?query=x` | `500 INTERNAL_ERROR` in the common format, with no internal details | Haeul Yang | `backend/tests/test_errors.py::test_public_route_failure_is_an_internal_error` | `Automated` |
| `CS-07` | Known product with no bars returns the product but no rows | `FR4.1-AC7`, `NFR-8`, `API 3.10.4` | `Integration` | An active product that no current menu lists | Search for it | `200`; the product in `matchedProducts` with `resultCount` 0; `items` empty | Haeul Yang | `backend/tests/test_search_api.py::test_known_product_without_bars_has_matched_products_but_no_items` | `Automated` |
| `CS-08` | Known product with no bars shows the no-bars empty state | `FR4.1-AC7`, `NFR-8`, `API 3.10.4` | `Unit` | One matched product has resultCount 0 and items is empty | Map the API response to search screen state | Empty(NO_BARS), distinct from unknown-product empty state | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/CustomerSearchMapperTest.kt::knownProductWithoutBars_mapsToNoBarsEmptyState` | `Automated` |
| `CS-09` | Unknown product shows the unknown-product empty state | `FR4.1-AC6`, `NFR-8`, `API 3.10.4` | `Unit` | matchType none; matchedProducts and items empty | Map the API response to search screen state | Empty(UNKNOWN_PRODUCT) | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/CustomerSearchMapperTest.kt::unknownProduct_mapsToUnknownEmptyState` | `Automated` |
| `CS-10` | Search result maps prices, nullable pour size, and timestamp | `FR4.2-AC1`, `NFR-7`, `API 3.10.3` | `Unit` | Response contains bar, product, nullable pourMl and RFC 3339 time | Map response to UI model | Success with correct bar/product IDs, nullable pourMl, options and nonblank freshness display | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/CustomerSearchMapperTest.kt::success_preservesNullablePourAndParsesFractionalTimestamp` | `Automated` |
| `CS-11` | Valid search transitions Loading to Success | `FR4.1-AC1`, `FR4.1-AC2`, `API 3.10.3` | `Unit` | Fake customer source returns one result | Search with surrounding whitespace; advance coroutine scheduler | Loading then Success; fake receives trimmed query once | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/SearchResultsViewModelTest.kt::requestUsesTrimmedQueryAndTransitionsLoadingToSuccess` | `Automated` |
| `CS-12` | Network failure preserves query for Retry | `FR4.1-AC5`, `NFR-6`, `API 3.10.5` | `Unit` | Fake customer source fails once then succeeds | Search, advance; call Retry; advance | Recoverable Error then Loading then Success; same query requested twice | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/SearchResultsViewModelTest.kt::networkErrorThenRetryKeepsQueryAndSucceeds` | `Automated` |
| `CS-13` | Stale response cannot overwrite latest search | `FR4.1-AC2`, `API 3.10.3` | `Unit` | First fake request suspended; second returns no bars | Start first query; start second; release first result | The latest query's Empty(NO_BARS) state remains | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/SearchResultsViewModelTest.kt::oldResponseCannotOverrideNewerSearch` | `Automated` |
| `CS-14` | Korean input reaches repository without client alias matching | `FR4.1-AC3`, `API 3.10.1` | `Unit` | Fake source accepts Korean whisky query | Search with spaces around a Korean name | Trimmed Korean name sent unchanged; response determines Empty(NO_BARS) | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/SearchResultsViewModelTest.kt::koreanQueryIsSentWithoutClientSideAliasMatching` | `Automated` |
| `CS-15` | Blank or too-long query rejected locally | `FR4.1-AC4`, `API 3.10.5` | `Unit` | Fake source configured without remote calls | Search blank input and then 101-character input | InvalidQuery(BLANK) and InvalidQuery(STRING_TOO_LONG) without a network request | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/SearchResultsViewModelTest.kt::inputValidationStillRunsLocally` | `Automated` |
| `CS-16` | Unknown name returns no products | `FR4.1-AC6`, `NFR-8`, `API 3.10.4` | `Integration` | No alias matches the query | Search for it | `200`; `matchType` `none`; `matchedProducts` and `items` empty | Haeul Yang | `backend/tests/test_search_api.py::test_unknown_product_has_no_matched_products` | `Automated` |
| `CS-17` | Inactive bars and items off the current menu are left out | `FR4.1-AC2`, `API 3.10.2` | `Integration` | An inactive bar and a removed menu item sell the product | Search for it | Only active bars with the product on their current menu | Haeul Yang | `backend/tests/test_search_api.py::test_inactive_bars_and_items_off_the_current_board_are_excluded` | `Automated` |
| `CS-18` | Each row carries its bar, prices, pour sizes, and menu update date | `FR4.2-AC1`, `NFR-7`, `API 3.10.3` | `Integration` | Two bars sell the product with different prices and dates | Search for it | Each row has its own bar name, address, coordinates, menu name, prices, and `menuUpdatedAt` | Haeul Yang | `backend/tests/test_search_api.py::test_each_row_carries_its_own_bar_and_menu` | `Automated` |
| `CS-19` | Options keep label, pour size, and price as written | `FR4.2-AC1`, `API 3.10.3` | `Integration` | Options with and without a label or pour size | Search for the product | `optionLabel`, `pourMl`, `priceKrw` as on the menu; missing values are `null` | Haeul Yang | `backend/tests/test_search_api.py::test_options_carry_label_pour_size_and_price_as_written` | `Automated` |
| `CS-20` | Distance is given in whole meters when the location is sent | `FR4.2-AC2`, `API 3.10.3` | `Integration` | A bar at a known distance | `GET /api/search/bars` with `lat` and `lng` | `distanceMeters` is the rounded straight-line distance | Haeul Yang | `backend/tests/test_search_api.py::test_distance_meters` | `Automated` |
| `CS-21` | Nearest bar comes first when the location is sent | `FR4.2-AC2`, `API 3.10.2` | `Integration` | Two bars at different distances | `GET /api/search/bars` with `lat` and `lng` | Rows ordered by distance | Haeul Yang | `backend/tests/test_search_api.py::test_with_location_nearest_bar_comes_first` | `Automated` |
| `CS-22` | Menu update date follows the latest publish | `FR4.2-AC1`, `NFR-7`, `API 3.10.3` | `Integration` | The menu is published again | `GET /api/search/bars` before and after | `menuUpdatedAt` moves to the new publish time, in UTC | Haeul Yang | `backend/tests/test_search_api.py::test_menu_updated_at_follows_the_latest_publish` | `Automated` |
| `CS-23` | Guest search ignores any token | `FR4.1-AC1`, `FR4.8-AC1`, `API 3.1.5`, `I2-05B` | `Integration` | Expired, invalid, and valid tokens; Supabase keys out of reach | `GET /api/search/bars` with and without `Authorization` | The same `200` result as a guest; signing keys are not looked up | Haeul Yang | `backend/tests/test_search_api.py::test_guest_search_ignores_any_token` | `Automated` |
| `CS-24` | Selecting a result opens that bar's detail | `FR4.2-AC3` | `Device` | Search results are shown | Tap a result card | The bar detail of the same bar opens; back returns to the results | Hojin Nam | Manual | `Manual` |
| `CS-25` | Guest search, Korean/English names and result fields on device | `FR4.1-AC1`, `FR4.1-AC2`, `FR4.1-AC3`, `FR4.2-AC1`, `NFR-7` | `Device` | S23 developer build connected to deployed backend, Guest mode | Search in Korean and English; inspect bar, whisky, price, pour size and menu date | Both queries work without login, and results display the corresponding fields | Hojin Nam | Manual | `Manual` |
| `CS-26` | Distinct canonical-no-match and no-serving-bars screens | `FR4.1-AC6`, `FR4.1-AC7`, `NFR-8` | `Device` | S23 developer build; test queries for both response states | Submit each query and inspect the empty state | Two distinct explanations rather than the same generic empty result | Hojin Nam | Manual | `Manual` |
| `CS-27` | Search network failure provides Retry | `FR4.1-AC5`, `NFR-6` | `Device` | S23 developer build; a recoverable search failure can be reproduced | Trigger/observe failure and tap Retry | Error appears and the search can be retried | Hojin Nam | Manual | `Manual` |
| `CS-28` | Every result field is sent, with missing values as null | `FR4.2-AC1`, `API 3.10.3`, `I2-20B` | `Integration` | A product with no age or edition, an option with no label or pour size, no location sent | `GET /api/search/bars?query=…` | Exactly the fields of the spec at each level (response, `matchedProducts`, `items`, `options`); `distanceMeters`, `ageYears`, `editionName`, `optionLabel`, and `pourMl` are `null`, not left out | Haeul Yang | `backend/tests/test_search_api.py::test_every_field_is_sent_even_when_its_value_is_missing` | `Automated` |
| `CS-29` | The number of database queries does not grow with the results | `API 3.10`, `I2-20B` | `Integration` | One bar row, then more than 10 rows, for a brand, an exact-alias (with location), and a partial query | Count the SQL statements of each search | The same number of statements for 1 and 10+ rows; every statement is a `SELECT` | Haeul Yang | `backend/tests/test_search_api.py::test_the_number_of_queries_does_not_grow_with_the_results` | `Automated` |

### 3.4 Bar Detail and Location Cases (FR 4.3, 4.7)

| ID | Title | Basis | Level | Preconditions | Steps | Expected Result | Owner | Test | Status |
|---|---|---|---|---|---|---|---|---|---|
| `BD-01` | Bar detail preserves menu entries, options and coordinates | `FR4.3-AC1`, `API 3.9` | `Unit` | Fake bar detail source returns published menu | Load selected bar ID; advance scheduler | Success with same bar ID, complete ordered menu options and actual latitude/longitude | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/BarDetailViewModelTest.kt::loadsGivenBarIdAndPreservesAllPublishedEntriesAndOptions` | `Automated` |
| `BD-02` | Unpublished menu differs from published empty menu | `FR4.3-AC5`, `NFR-8`, `API 3.9.1` | `Unit` | Response either has null menuBoardId or published board with no items | Map both responses | Empty(NO_PUBLISHED_MENU) versus Empty(NO_CURRENT_ITEMS) | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/BarDetailViewModelTest.kt::emptyMenuDistinguishesNoPublicationFromEmptyPublishedBoard` | `Automated` |
| `BD-03` | Nullable option data does not fabricate price units or labels | `FR4.3-AC1`, `API 3.9` | `Unit` | Menu contains nullable optionLabel and pourMl | Format representative menu options | Price preserved; no invented label or pour size | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/BarDetailViewModelTest.kt::nullableLabelsAndPourSizesDoNotInventValues` | `Automated` |
| `BD-04` | Network error allows retry for the same selected bar | `FR4.3-AC5`, `NFR-6`, `API 3.9.3` | `Unit` | Fake menu source fails once then succeeds | Load bar, advance; Retry; advance | Error(canRetry=true) followed by Success for the same bar ID | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/BarDetailViewModelTest.kt::networkFailureThenRetryPreservesBarIdAndSucceeds` | `Automated` |
| `BD-05` | Mismatched API bar ID cannot replace the selected bar | `FR4.3-AC1`, `API 3.9` | `Unit` | First fake response belongs to a different bar | Load bar, observe error, retry | Error then Success for original requested bar ID | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/BarDetailViewModelTest.kt::mismatchedResponseCannotReplaceSelectedBarAndRetryUsesOriginalId` | `Automated` |
| `BD-06` | Missing required bar name is rejected by DTO parser | `FR4.3-AC1`, `API 3.9` | `Unit` | JSON response lacks required name field | Deserialize response using Moshi | JsonDataException; no fabricated bar name | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/BarMenuDtoContractTest.kt::missingRequiredBarNameIsRejectedRatherThanFabricated` | `Automated` |
| `BD-07` | Invalid or missing coordinates do not create map target | `FR4.3-AC3`, `API 3.9` | `Unit` | Bar model has null, nonfinite, out-of-range or zero coordinates | Call validatedBarLocation for each value | Null map target; no default or fabricated location | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/BarMapTargetTest.kt::rejectsMissingOrInvalidCoordinatesWithoutDefaultLocation` | `Automated` |
| `BD-08` | BAR_NOT_FOUND disables Retry and returns to result refresh | `FR4.3-AC5`, `API 3.9.3` | `Unit` | Fake source throws BAR_NOT_FOUND | Load absent bar; inspect state and call Retry | Error(canRetry=false, refreshResultsOnBack=true); no repeated API call | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/BarDetailViewModelTest.kt::barNotFoundShowsBackActionAndDisablesRetry` | `Automated` |
| `BD-09` | Bar and published menu are returned with the location | `FR4.3-AC1`, `FR4.3-AC3`, `API 3.9` | `Integration` | A bar with a published menu | `GET /api/bars/{barId}/menu` | `200`; name, address, coordinates, `publishedAt`, items and options in display order | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_returns_bar_and_menu_in_display_order` | `Automated` |
| `BD-10` | A bar without a published menu returns an empty menu | `FR4.3-AC5`, `NFR-8`, `API 3.9.1` | `Integration` | A bar that never published a menu | `GET /api/bars/{barId}/menu` | `200`; `menuBoardId` and `publishedAt` `null`; `items` empty | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_bar_without_menu_board_returns_empty_menu` | `Automated` |
| `BD-11` | A menu with every item removed keeps its id and date | `FR4.3-AC2`, `FR4.3-AC5`, `NFR-8`, `API 3.9.1` | `Integration` | A published menu with no items | `GET /api/bars/{barId}/menu` | `200`; `menuBoardId` and `publishedAt` set; `items` empty | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_board_with_every_item_removed_keeps_its_id_and_date` | `Automated` |
| `BD-12` | Publishing again keeps the menu and moves its date | `FR4.3-AC2`, `NFR-7`, `API 3.9` | `Integration` | A published menu with an older date | Publish a review, then get the menu | Same `menuBoardId`; later `publishedAt` | Haeul Yang | `backend/tests/test_menu_publish.py::test_publishing_again_keeps_the_board_and_moves_its_date` | `Automated` |
| `BD-13` | An import not yet applied changes nothing customers see | `FR4.3-AC2`, `API 3.9.2` | `Integration` | An import that is `uploaded`, `processing`, `ready_for_review`, or `failed` | Get the menu, search, nearby bars, map area, and bar names | The published menu and its date are unchanged; search, nearby, and map show that date, and all five show the same bar | Haeul Yang | `backend/tests/test_bar_menu_across_apis.py::test_an_import_not_applied_changes_no_view` | `Automated` |
| `BD-14` | Every customer view agrees on the bar and the update date | `FR4.3-AC2`, `NFR-7`, `API 3.9.4` | `Integration` | An import is applied | Get the menu, search, nearby bars, map area, and bar names | Same name, address, and coordinates in all five; the same new update time in all but bar names, which has no time | Haeul Yang | `backend/tests/test_bar_menu_across_apis.py::test_applying_the_import_moves_the_time_in_every_view` | `Automated` |
| `BD-15` | Unknown or malformed bar id is not found | `FR4.3-AC5`, `API 3.9.3` | `Integration` | No bar with the id | `GET /api/bars/{barId}/menu` with a random or malformed id | `404 BAR_NOT_FOUND` with `details.barId` | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_unknown_bar_returns_bar_not_found` | `Automated` |
| `BD-16` | An inactive bar is hidden from guests and customers | `FR4.3-AC5`, `API 3.9` | `Integration` | An inactive bar | Get its menu as a guest and as a customer | `404 BAR_NOT_FOUND` for both | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_inactive_bar_is_hidden_from_anonymous_and_customer` | `Automated` |
| `BD-17` | After a 401, the same request without a token succeeds | `FR4.3-AC5`, `NFR-6`, `API 3.1.5` | `Integration` | An invalid token | Get the menu with the token, then without | `401`, then `200` as a guest | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_after_a_401_the_same_request_without_a_token_succeeds` | `Automated` |
| `BD-18` | Missing values are null and every field is present | `FR4.3-AC1`, `API 3.9` | `Integration` | A bar with no phone and no menu | `GET /api/bars/{barId}/menu` | Every field present; missing values are `null` | Haeul Yang | `backend/tests/test_bar_menu_api.py::test_a_bar_with_nothing_optional_still_sends_every_field` | `Automated` |
| `BD-19` | Nearby bars returns every active bar within the radius | `FR4.7-AC1`, `API 3.12`, `I2-A9` | `Integration` | Active and inactive bars inside and outside the radius | `GET /api/search/nearby-bars?lat=…&lng=…&radiusMeters=…` | Only active bars within the radius, nearest first, with `distanceMeters` and `menuUpdatedAt` | Haeul Yang | `backend/tests/test_nearby_bars_api.py::test_returns_every_active_bar_in_the_radius_with_its_fields` | `Automated` |
| `BD-20` | Map area returns every active bar inside it | `FR4.7-AC2`, `API 3.13`, `I2-A20` | `Integration` | Bars inside and outside the area | `GET /api/search/map-bars?south=…&west=…&north=…&east=…` | Every active bar inside the area, edges included, with coordinates and `menuUpdatedAt` | Haeul Yang | `backend/tests/test_map_bars_api.py::test_returns_every_active_bar_inside_the_area_with_its_fields` | `Automated` |
| `BD-21` | Bar-name search returns the bar with its coordinates | `FR4.7-AC3`, `API 3.11.11`, `I2-A20` | `Integration` | A bar whose name contains the query | `GET /api/search/bar-names?query=…` | The bar with `latitude` and `longitude` | Haeul Yang | `backend/tests/test_bar_names_api.py::test_finds_a_bar_by_part_of_its_name_with_every_field` | `Automated` |
| `BD-22` | Customer search and bar detail work end to end on Galaxy S22 and S23 | `NFR-9`, `I2-22A` | `Device` | The customer build installed on each device | Search a whisky, open a bar, open its map, go back | Each step works on both devices | Hojin Nam | Manual | `Planned` |
| `BD-23` | Bar detail presents whole menu, prices, options and update date | `FR4.3-AC1`, `FR4.3-AC2`, `NFR-7` | `Device` | S23 developer build and a bar with a published menu | Open bar detail and inspect the full menu, options and date | Entries, prices, pour sizes and update date are displayed as supplied | Hojin Nam | Manual | `Manual` |
| `BD-24` | Copy bar address with feedback | `FR4.3-AC4` | `Device` | S23 developer build; bar location screen has an address | Tap the address card | Address is copied to clipboard and a confirmation is displayed | Hojin Nam | Manual | `Manual` |
| `BD-25` | Missing coordinates and recoverable bar-detail failure | `FR4.3-AC3`, `FR4.3-AC5`, `FR4.7-AC4`, `NFR-6` | `Device` | S23 developer build; missing-coordinate and failing-load scenarios available | Open these states; use the recovery action | No fabricated map location; recoverable failure offers working recovery | Hojin Nam | Manual | `Manual` |
| `BD-26` | Nearby cards and swipe open the selected bar | `FR4.7-AC1` | `Device` | S23 developer build; location permission allowed | View nearby cards, swipe, open a card | Carousel advances and selected bar detail opens | Hojin Nam | Manual | `Manual` |
| `BD-27` | Nearby map markers open bar detail and support Back | `FR4.7-AC2`, `FR4.3-AC3` | `Device` | S23 developer build; map data available | Open nearby map, select marker, view detail, go Back | Map and marker work; Back returns to the prior screen | Hojin Nam | Manual | `Manual` |
| `BD-28` | Map search finds bars and places | `FR4.7-AC3` | `Device` | S23 developer build; map open | Search for a bar name and a place | Map responds to each supported search | Hojin Nam | Manual | `Manual` |
| `BD-29` | Location denial provides an alternative path | `FR4.7-AC4` | `Device` | S23 developer build; location permission denied | Open nearby/map discovery | App provides a usable state instead of blocking guest use | Hojin Nam | Manual | `Manual` |
| `BD-30` | A deactivated bar leaves every customer view | `FR4.3-AC5`, `API 3.9.3`, `I2-20B` | `Integration` | A bar with a published menu, listed in every view, is then made inactive | Get the menu, search, nearby bars, map area, and bar names | `404 BAR_NOT_FOUND` for the menu; the bar is in none of the four lists, so reloading the results after the 404 drops it | Haeul Yang | `backend/tests/test_bar_menu_across_apis.py::test_a_deactivated_bar_leaves_every_view` | `Automated` |

### 3.5 Login Cases (FR 4.8)

| ID | Title | Basis | Level | Preconditions | Steps | Expected Result | Owner | Test | Status |
|---|---|---|---|---|---|---|---|---|---|
| `LG-01` | Absent session restores Guest mode | `FR4.8-AC1`, `FR4.8-AC4`, `API 3.1`, `I2-10B` | `Unit` | Fake auth session emits Guest | Create ViewModel and advance scheduler | Guest state without Google login gate | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/auth/AuthViewModelTest.kt::noSessionRestoresGuestInsteadOfShowingLoginGate` | `Automated` |
| `LG-02` | Restored session synchronizes current user | `FR4.8-AC4`, `API 3.1`, `API 3.2`, `I2-10B` | `Unit` | Fake session emits Authenticated; /api/me fake returns customer | Create ViewModel and advance scheduler | SignedIn with expected user ID, userType and one profile request | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/auth/AuthViewModelTest.kt::restoredSessionSyncsBackendUserAndBecomesSignedIn` | `Automated` |
| `LG-03` | Google credential success guards duplicate sign-in | `FR4.8-AC2`, `API 3.1.1`, `I2-10A` | `Unit` | Fake gateway and Guest session | Start Google sign-in twice; pass fake credential; advance | One attempt accepted; SignedIn without external Google/Supabase calls | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/auth/AuthViewModelTest.kt::googleSuccessAndRepeatedClickGuard` | `Automated` |
| `LG-04` | Canceled credential selection returns Guest and allows retry | `FR4.8-AC3`, `API 3.1.1`, `I2-10A` | `Unit` | Guest session with fake auth gateway | Begin sign-in; cancel; begin again | Guest state and next sign-in can start | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/auth/AuthViewModelTest.kt::googleCancelKeepsGuestAndAllowsRetry` | `Automated` |
| `LG-05` | Login failure still permits Guest access | `FR4.8-AC3`, `API 3.1.5`, `I2-10A` | `Unit` | Fake Google sign-in fails | Begin sign-in; report failure; continue as guest | SignInError followed by Guest | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/auth/AuthViewModelTest.kt::googleErrorThenContinueGuestDoesNotBlockSearch` | `Automated` |
| `LG-06` | Transient profile API error allows session-preserving Retry | `FR4.8-AC4`, `NFR-6`, `API 3.1.5`, `API 3.2`, `I2-10B` | `Unit` | Authenticated fake gateway returns NETWORK_ERROR then profile | Observe initial error; retry profile | Retry-capable SignInError followed by SignedIn; no logout on transient error | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/auth/AuthViewModelTest.kt::transientNetworkErrorKeepsSessionAndAllowsProfileRetry` | `Automated` |
| `LG-07` | Logout ignores late profile response | `FR4.8-AC4`, `API 3.1`, `API 3.2`, `I2-10B` | `Unit` | Authenticated fake gateway with delayed profile response | Start profile request; logout; release delayed response | Guest remains; stale response cannot restore SignedIn | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/auth/AuthViewModelTest.kt::logoutImmediatelyHidesIdentityAndIgnoresLateUncancellableProfileResponse` | `Automated` |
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

### 3.6 Owner Flow Cases

The server-side cases OW-01 to OW-13 are retained from I2. From I3, the owner screens are in the unified Android build. I3-P47 mapped the existing Android JVM and Compose tests to OW-14 to OW-19 and added one Compose regression test for the review-to-publish transition (OW-20 and OW-21). The Android tests use local fakes and cannot establish a deployed-backend end-to-end result. Full UI assertions that are not present are marked Planned, rather than counted as automated merely because a lower-level state test exists. Owner sign-up and approval (OW-22) are outside P47 and remain unchanged here.

| ID | Title | Basis | Level | Preconditions | Steps | Expected Result | Owner | Test | Status |
|---|---|---|---|---|---|---|---|---|---|
| `OW-01` | Uploaded photos are stored and an import is created | `FR4.4-AC3`, `API 4.1` | `Integration` | An operator and an active bar | `POST /api/bars/{barId}/menu-imports` with photos and an `Idempotency-Key` | `202`; photos stored; import, image, and run rows created | Haeul Yang | `backend/tests/test_menu_import_upload_api.py::test_upload_stores_images_and_creates_rows` | `Automated` |
| `OW-02` | An upload without photos or required fields is rejected | `FR4.4-AC2`, `API 4.4` | `Integration` | An operator and an active bar | `POST /api/bars/{barId}/menu-imports` with no images, no key, or an unknown mode | `422 VALIDATION_FAILED`: `images` `MISSING`, `Idempotency-Key` `MISSING`, `mode` `ENUM` | Haeul Yang | `backend/tests/test_menu_import_upload_api.py::test_invalid_request_fields` | `Automated` |
| `OW-03` | An upload is extracted, matched, and ready for review | `FR4.4-AC3`, `FR4.4-AC4`, `API 5` | `Integration` | A sample menu photo and the mock extractor | Upload and let processing finish | Import `ready_for_review` with extracted items, options, candidates, and a draft diff | Haeul Yang | `backend/tests/test_menu_import_processing.py::test_sample_upload_is_extracted_matched_and_ready_for_review` | `Automated` |
| `OW-04` | Polling reports processing progress | `FR4.4-AC3`, `API 5.2` | `Integration` | An import in `processing` | `GET /api/menu-imports/{id}` | `status` `processing` with total, completed, and failed images, and `pollAfterMs` | Haeul Yang | `backend/tests/test_menu_import_review_api.py::test_processing_reports_progress` | `Automated` |
| `OW-05` | A failed extraction is reported so the owner can upload again | `FR4.4-AC5`, `NFR-6`, `API 5.3` | `Integration` | An import whose extraction failed | `GET /api/menu-imports/{id}` | `status` `failed` with `failure.code` `IMAGE_EXTRACTION_FAILED` | Haeul Yang | `backend/tests/test_menu_import_review_api.py::test_failed_extraction_is_reported` | `Automated` |
| `OW-06` | The review data shows each line's name, prices, pour sizes, and candidates | `FR4.4-AC4`, `FR4.5-AC1`, `API 5.4` | `Integration` | An import `ready_for_review` | `GET /api/menu-imports/{id}` | Items with extracted name and options, candidate products, and proposed changes | Haeul Yang | `backend/tests/test_menu_import_review_api.py::test_review_payload` | `Automated` |
| `OW-07` | Corrections and decisions are recorded | `FR4.5-AC3`, `API 8.1` | `Integration` | An import `ready_for_review` | Submit decisions that correct names, prices, and pour sizes | Each line and option stores the reviewer's decision and corrected values | Haeul Yang | `backend/tests/test_menu_review_apply_api.py::test_decisions_are_recorded_on_items_and_options` | `Automated` |
| `OW-08` | Applying the review publishes the menu and makes it searchable | `FR4.5-AC5`, `API 8.8` | `Integration` | An import `ready_for_review` | `POST /api/menu-imports/{id}/review-and-apply` | `200` `applied`; the bar menu and customer search show the new items | Haeul Yang | `backend/tests/test_menu_review_apply_api.py::test_review_to_customer_search` | `Automated` |
| `OW-09` | Nothing is published until the review is applied | `FR4.5-AC6`, `NFR-5`, `API 3.9.2` | `Integration` | An import `uploaded`, `processing`, `ready_for_review`, or `failed` | Get the bar menu, search, nearby bars, map area, and bar names | The published menu and its date are unchanged | Haeul Yang | `backend/tests/test_bar_menu_across_apis.py::test_an_import_not_applied_changes_no_view` | `Automated` |
| `OW-10` | A review based on outdated data is rejected | `FR4.5-AC4`, `API 9.4` | `Integration` | The review version changed after loading | Submit with the old `reviewVersion` | `409 REVIEW_OUTDATED`; nothing is applied | Haeul Yang | `backend/tests/test_menu_review_apply_api.py::test_an_old_review_version_is_outdated` | `Automated` |
| `OW-11` | Korean and English names of one product resolve to the same product | `FR4.6-AC1`, `API 3.10.1` | `Unit` | A line written as "Korean / English" for one product | Resolve it | `exact_match` to that product | Haeul Yang | `backend/tests/test_resolve.py::test_bilingual_both_parts_same_product` | `Automated` |
| `OW-12` | Different ages stay separate products | `FR4.6-AC2` | `Unit` | A line whose age differs from the matched product | Resolve it | `ambiguous`, never `exact_match` | Haeul Yang | `backend/tests/test_resolve_staged.py::test_age_conflict_is_never_exact` | `Automated` |
| `OW-13` | An unknown name is left for review instead of a guessed match | `FR4.6-AC3`, `FR4.5-AC2` | `Unit` | A name with no alias in the catalog | Resolve it | `unmatched`, so the reviewer decides | Haeul Yang | `backend/tests/test_resolve.py::test_no_alias_match_is_unmatched` | `Automated` |
| `OW-14` | The selected photo is shown for confirmation before upload | `FR4.4-AC1` | `UI` | A captured photo is waiting for owner confirmation | Open the captured-photo preview before accepting or uploading | The actual photo is visible for inspection before the owner explicitly accepts it | Hojin Nam | — | `Planned` |
| `OW-15` | The upload action is unavailable without a photo | `FR4.4-AC2` | `UI` | Registered mock bar; no selected photos | Open the Stage 7 selection screen | Submit remains disabled with zero photos; the photo-add control remains available | Hojin Nam | `android/app/src/androidTest/java/com/zerotoone/bottlemap/ui/owner/OwnerPhotoStage7ComposeTest.kt::emptySelectionDisablesAnalysisAndShowsFifteenImageCap` | `Automated` |
| `OW-16` | A processing state is shown after upload | `FR4.4-AC3` | `UI` | Mock photo import has status processing after a queued upload | Open the Stage 7 job screen for that import | Processing state is visible and distinct from a repository-loading state | Hojin Nam | — | `Planned` |
| `OW-17` | An upload or extraction failure offers retry or another photo | `FR4.4-AC5`, `NFR-6` | `UI` | Mock menu extraction has failed | Open the Stage 7 failed-job screen | Failure explanation and a fresh-photo action are shown; no fabricated review results | Hojin Nam | `android/app/src/androidTest/java/com/zerotoone/bottlemap/ui/owner/OwnerPhotoStage7ComposeTest.kt::failedImportMatchesActionFirstV4ErrorCopyWithoutExtraDiagnostics` | `Automated` |
| `OW-18` | Lines that need review are highlighted | `FR4.5-AC2` | `UI` | Mock extraction includes a line without a confirmed decision | Open the Stage 8 review summary | The undecided line is visibly distinguished from reviewed lines | Hojin Nam | — | `Planned` |
| `OW-19` | The owner can correct the name, price, or pour size of a line | `FR4.5-AC3` | `UI` | Mock review contains a product line with an editable name and serving option | Edit its name, price, and pour size; save and inspect the decision | Each edited value is retained in the review decision and the original product identity is not silently replaced | Hojin Nam | — | `Planned` |
| `OW-20` | Publishing needs an explicit confirmation step | `FR4.5-AC4`, `FR4.5-AC6`, `NFR-5` | `UI` | One extracted line has been explicitly reviewed; the mock published menu is empty | Finish review and inspect the publish page before tapping Publish | The publish CTA is available, but completing review alone does not write a customer-visible menu | Hojin Nam | `android/app/src/androidTest/java/com/zerotoone/bottlemap/ui/owner/OwnerPhotoStage8ComposeTest.kt::ownerFlowRequiresExplicitPublishBeforeShowingSavedSuccess` | `Automated` |
| `OW-21` | A success state shows that the menu is searchable | `FR4.5-AC5` | `UI` | The same reviewed import is ready to publish and has no published row | Tap the Publish CTA; inspect the done screen, persisted import and mock customer preview | The done screen reports one added item, the import records the added count, and the item is visible in the mock customer menu; real-server search is covered separately by OW-08 | Hojin Nam | `android/app/src/androidTest/java/com/zerotoone/bottlemap/ui/owner/OwnerPhotoStage8ComposeTest.kt::ownerFlowRequiresExplicitPublishBeforeShowingSavedSuccess` | `Automated` |
| `OW-22` | Owner application and operator approval | `API 3.11` | | | | | Haeul Yang | | `Deferred (I3)` |

**P47 evidence and remaining UI checks.** The added test is `ownerFlowRequiresExplicitPublishBeforeShowingSavedSuccess` in PR #145; its API 35 run executed 94 tests with no failures or skips ([run #42049735892](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/42049735892)). Existing tests cover the camera PreviewReady/acceptance state, empty selection (OW-15), and the Stage 7 failure screen (OW-17); however, `CameraCaptureSessionTest.successfulCaptureNeedsUserAcceptanceThenAddsToExistingGallery` does not assert the rendered image preview (OW-14). Processing is recorded as `PROCESSING` by `OwnerPhotoStage7Test.queuePersistsImageIdentityAndOrderWithoutTouchingPublishedRows`, and `OwnerPhotoStage7ComposeTest.processingJobStateIsDistinctFromRepositoryLoading` verifies that a repository-loading screen is not confused with processing; neither positively asserts a visible post-upload processing screen (OW-16). `OwnerPhotoReviewPolicyTest.alreadyUnmatchedOrUnpricedLinesRemainOwnerReview` checks review-needed data, but not visual highlighting (OW-18). `OwnerPhotoStage8ComposeTest.catalogSelectionAfterAbandonedNewProductDraftUsesSelectedProduct` and the `OwnerPhotoStage8Test` corrections check selected products and values, but not a single UI path that edits and saves all three name, price and pour-size fields (OW-19). These four remaining **UI assertions (OW-14, OW-16, OW-18, OW-19) are Planned**, not falsely marked Automated because related unit or partial UI tests exist. The owner-flow result is a deterministic mock UI and repository check, not a live Backend/AI integration or a Galaxy S22/S23 device result. Pass counts and coverage belong in 2.2.1, not in the case rows above.

## 4. AI Module Testing (from Iteration 3)

Task I3-P30 tests the two AI steps of menu import on bars the pipeline has never seen: **extraction** (menu photo → menu lines) and **matching** (menu line → catalog product). Everything below was fixed in [`ai/docs/i3_eval_freeze.md`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/ai/docs/i3_eval_freeze.md) before the first run on these bars (section 3 for extraction, 2026-10-28; sections 4.1–4.10 for matching, 2026-10-29), and the results were not used to pick runs or change code.

> **Status (2026-11-05).** Both halves are complete. Matching (P10, label input) and extraction (hybrid extraction r1–r3, NFR-1/NFR-2, run after the Heuristic Evaluation on 2026-11-04 with `ai/eval/p30_extract.py` (#79) and the commands in [`ai/docs/p30_run_commands.md`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/ai/docs/p30_run_commands.md)) are reported in 4.2. A first check of the whole pipeline on the deployed server (P50, five photos) is in 4.3. The end-to-end matching runs (extraction output as input instead of the labels, r1–r3) ran on 2026-11-05 and are reported in 4.2 under End-to-End Matching.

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

## 5. Acceptance Testing (from Iteration 3)

### 5.1 Plan (Iteration 3)

#### User Stories

#### Acceptance Criteria & Test Procedures

### 5.2 Results (Iteration 4)

## 6. Alpha & Beta Testing (Iteration 5)

### 6.1 Plan

#### Alpha: Participants & Setting

#### Alpha: Scenarios

#### Beta: Release

#### Beta: Participants & Schedule

#### Feedback & Bug Handling

### 6.2 Results

#### Alpha Results

#### Beta Results

#### Beta Bugs & Fixes