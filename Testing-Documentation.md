# BottleMap — Testing Documentation

## Table of Contents

- [Document Revision History](#document-revision-history)
- [1. Test Responsibility & Schedule (Iteration 2)](#1-test-responsibility--schedule-iteration-2)
  - [1.1 Test Ownership by Component](#11-test-ownership-by-component)
  - [1.2 Policy for New Code](#12-policy-for-new-code)
  - [1.3 When Tests Run](#13-when-tests-run)
  - [1.4 Required Checks Before Merge](#14-required-checks-before-merge)
- [2. Unit & Integration Testing (from Iteration 2)](#2-unit--integration-testing-from-iteration-2)
  - [2.1 Plan](#21-plan)
  - [2.2 Results](#22-results)
- [3. Test Cases (from Iteration 2)](#3-test-cases-from-iteration-2)
  - [3.1 Test-Case Format](#31-test-case-format)
  - [3.2 Requirements-to-Test Matrix](#32-requirements-to-test-matrix)
  - [3.3 Customer Search Cases (FR 4.1, 4.2)](#33-customer-search-cases-fr-41-42)
  - [3.4 Bar Detail Cases (FR 4.3)](#34-bar-detail-cases-fr-43)
  - [3.5 Login Cases](#35-login-cases)
  - [3.6 Owner Flow Cases](#36-owner-flow-cases)
- [4. AI Module Testing (from Iteration 3)](#4-ai-module-testing-from-iteration-3)
  - [4.1 Plan](#41-plan)
  - [4.2 Results](#42-results)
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

---

## 1. Test Responsibility & Schedule (Iteration 2)

### 1.1 Test Ownership by Component

Each component owner writes and maintains the tests for their component.

| Component | What is tested | Test types | Test location and naming | Owner |
|---|---|---|---|---|
| Android app (`android/app/`) | ViewModels, mappers, repositories, and the loading, success, empty, error, and retry states of each screen | Local unit tests (JUnit 4); manual tests on Galaxy S22 and S23 | `android/app/src/test/java/com/zerotoone/bottlemap/`, mirroring the package of the code under test; files named `*Test.kt` | Hojin Nam |
| Backend (`backend/`) | API routes, services, matching, database models, and migrations | Unit tests and API integration tests (pytest) against a PostgreSQL test database | `backend/tests/test_*.py` | Haeul Yang |
| AI pipeline (`ai/`) | Menu extraction, scoring scripts, and the evaluation set | Unit tests for the scoring scripts (pytest); evaluation runs on the held-out set (Section 4) | `ai/eval/test_*.py` | Jinwoo Park |

### 1.2 Policy for New Code

- The author of a feature or a fix writes or updates its tests and submits them in the same PR.
- A bug fix adds a regression test that fails without the fix.
- A change to the API contract updates the API spec and the backend tests in the same PR. The PR description states what the Android side must change, and the Android owner updates the Android tests.
- Tests never call external services: Gemini, Supabase, Google, or S3. Backend tests use the mock menu extractor and never call the Gemini API. Tests of Supabase token verification sign their own tokens with an ES256 key generated in the test and verify them against a fake JWKS, never against Supabase.
- Android unit tests never call a real server, including the deployed one. They use fake data that follows the API spec (`docs/frontend_backend_api_spec.md`), so they also work before the backend side is built.
- New test cases are recorded in Section 3 in the format of Section 3.1, with the requirement they verify.

### 1.3 When Tests Run

| When | What runs | Where |
|---|---|---|
| Every PR that changes `backend/`, `ai/catalog/`, `eval/`, or the backend workflow | Backend tests with coverage on PostgreSQL 18 | GitHub Actions (`Backend CI/CD`) |
| Every push to `main` with the same paths | The same backend tests, then deployment to production only if they pass | GitHub Actions (`Backend CI/CD`) |
| After each deployment | `GET /health` must report the commit that was just deployed as its `version`; otherwise the deploy job fails | GitHub Actions (`Backend CI/CD`, `deploy` job) |
| Every Android PR and push **(TBD: path filters)** | Android lint, unit tests, and debug APK build | GitHub Actions **(TBD: workflow name)** |
| When `ai/eval/` changes | Scoring script tests, run locally by the AI owner | Local **(TBD: whether to run them in CI)** |
| Before each demo | End-to-end customer search and bar detail on Galaxy S22 and S23 with the build used in the demo | Manual |

### 1.4 Required Checks Before Merge

- Backend: the `backend-tests` job must pass, including a total coverage of at least 98% for `backend/app`, with line and branch coverage combined into one number (`branch = true`, `fail_under = 98`). A failing run blocks deployment of `main`.
- Android: the lint, unit test, and debug APK build checks must pass. **(TBD: check names)**
- These checks are a team rule: a PR is merged only after its checks pass.

## 2. Unit & Integration Testing (from Iteration 2)

### 2.1 Plan

#### Frameworks

#### Coverage Goals by Architectural Layer

#### Scope & Exclusions

#### Reproducible Commands

##### Backend Local Environment

Database tests run against a separate PostgreSQL test database named by `POSTGRES_TEST_DATABASE` in `backend/.env` (same host and credentials as the app).

- The name must end with `_test`; otherwise the run stops. Each run drops and rebuilds the whole schema of that database from the Alembic migrations, so never point it at a development or production database.
- Each test runs inside a transaction that is rolled back, so tests do not affect each other.
- If `POSTGRES_TEST_DATABASE` is not set, the database tests are skipped without failing and the coverage falls below 98%. A local run counts as passing only when no database test was skipped.

### 2.2 Results

#### Test Run Information

#### Coverage by Component

#### Test Counts & Known Failures

## 3. Test Cases (from Iteration 2)

### 3.1 Test-Case Format

Every test case in Sections 3.3 to 3.6 uses the fields below. Each section lists its cases as one table with these fields as columns.

| Field | Meaning | Example |
|---|---|---|
| ID | `<Area>-<NN>`. Areas: `CS` customer search (3.3), `BD` bar detail (3.4), `LG` login (3.5), `OW` owner flows (3.6) | `CS-07` |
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
| `CS-08` | Known product with no bars shows the no-bars empty state | `FR4.1-AC6`, `NFR-8`, `API 3.10.4` | `Unit` | The search response has one product in `matchedProducts` and an empty `items` | Map the response to the screen state | The no-bars empty state, not a blank list | Hojin Nam | `android/app/src/test/java/com/zerotoone/bottlemap/ui/customer/CustomerSearchMapperTest.kt::knownProductWithoutBars_mapsToNoBarsEmptyState` | `Automated` |

### 3.2 Requirements-to-Test Matrix

### 3.3 Customer Search Cases (FR 4.1, 4.2)

### 3.4 Bar Detail Cases (FR 4.3)

### 3.5 Login Cases

### 3.6 Owner Flow Cases

## 4. AI Module Testing (from Iteration 3)

### 4.1 Plan

#### Evaluation Set

#### Ground Truth & Evaluation Design

#### Assertion Method per Case

#### Thresholds

#### Test Settings & Command

### 4.2 Results

#### Metrics Against Thresholds

#### Failure Analysis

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
