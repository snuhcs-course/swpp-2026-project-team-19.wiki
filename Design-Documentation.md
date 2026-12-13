# BottleMap — Design Documentation

## 0. Overview

BottleMap is one server with three clients. The clients are an Android application that serves both customers and owners, a web page for owners whose smartphone does not run Android, and the `/admin` page where operators approve owner applications. All three talk to one FastAPI server on a single AWS EC2 instance. The server keeps its data in PostgreSQL and its photos in AWS S3. Section 1 shows how the parts connect and why we made the bigger decisions the way we did.

Sections 2.5 and 2.6 describe menu import, which turns a photo of a paper menu into searchable data. When an owner uploads a menu photo, the server reads the text with CLOVA OCR and Gemini 3.8 Flash and then looks for the catalog product behind each whisky line. Rules decide first. For the lines they cannot settle, an LLM searches the catalog through tool calls and proposes candidates, and a text-similarity step adds similar spellings. After all that, only the lines that still need a decision are left on the owner's screen.

The AI only proposes candidates and never confirms a line. One wrong product online sends everyone looking for that whisky to the wrong bar, so only the deterministic rules can confirm without the owner. Every outside service the server calls (OCR, the LLM providers, photo storage, Discord) sits behind an interface we wrote. That lets us swap or switch off a model or a vendor without touching the rest of the code (3).

## Table of Contents

- [0. Overview](#0-overview)
- [Document Revision History](#document-revision-history)
- [1. System Architecture](#1-system-architecture)
  - [1.1 High-Level Architecture](#11-high-level-architecture)
  - [1.2 Component Overview](#12-component-overview)
  - [1.3 Key Data Flows](#13-key-data-flows)
  - [1.4 Technology Stack & External Libraries](#14-technology-stack--external-libraries)
  - [1.5 Architectural Decisions & Rationale](#15-architectural-decisions--rationale)
- [2. Design Details](#2-design-details)
  - [2.1 Android App Design](#21-android-app-design)
  - [2.2 Backend Design](#22-backend-design)
  - [2.3 Data Model](#23-data-model)
  - [2.4 API Specification](#24-api-specification)
  - [2.5 Menu Import Pipeline](#25-menu-import-pipeline)
  - [2.6 AI Components](#26-ai-components)
  - [2.7 Implementation-Level Decisions](#27-implementation-level-decisions)
- [3. Design Patterns](#3-design-patterns)
  - [3.1 Patterns in the Code](#31-patterns-in-the-code)
  - [3.2 Pipeline of Matching Stages (Chain of Responsibility)](#32-pipeline-of-matching-stages-chain-of-responsibility)
  - [3.3 Chain of Responsibility with a Circuit Breaker: the Extraction Route](#33-chain-of-responsibility-with-a-circuit-breaker-the-extraction-route)
  - [3.4 Adapter: External Systems Behind Interfaces of Our Own](#34-adapter-external-systems-behind-interfaces-of-our-own)
  - [3.5 Strategy: Choosing the Menu Extractor](#35-strategy-choosing-the-menu-extractor)
  - [3.6 Repository: Data Access in the Android App](#36-repository-data-access-in-the-android-app)
  - [3.7 Observer: Screen State Through StateFlow](#37-observer-screen-state-through-stateflow)

---

## Document Revision History

| Version | Date | Major Changes |
|---|---|---|
| 1.0 | 2026-10-04 | Initial document structure. |
| 1.1 | 2026-10-07 | Filled in Section 1 (architecture, components, data flows, technology stack, decisions) and the endpoint summary in 2.4 based on the Iteration 1 implementation. |
| 1.2 | 2026-10-07 | Marked the Iteration 1 implementation status in 2.2, 2.3, 2.5, and 2.6, and recorded the adopted extraction approach. |
| 1.3 | 2026-10-09 | Revised Section 1 against the deployed system: architecture diagram, component scope, technology stack, and three more architectural decisions. |
| 1.4 | 2026-10-09 | Revised Section 2 against the implementation: wrote the Android app design (2.1), updated the backend structure, class diagrams, and request handling (2.2), corrected the data model rules (2.3), filled the API common rules, examples, and errors (2.4), rewrote the menu import pipeline for in-process background processing (2.5), documented the prompt v1 extraction format and Iteration 1 matching behavior (2.6), and filled the implementation-level decisions (2.7). |
| 1.5 | 2026-10-20 | Updated the AI parts for Iteration 2: hybrid extraction (CLOVA OCR + Gemini) adopted over the vision LLM alone, the matching rules S1–S3 now used in menu import, the LLM matching layer and Naver Search results (evaluated, not on the server), and the AI tests in CI (1.2–1.5, 2.3, 2.5, 2.6). |
| 1.6 | 2026-10-21 | Revised Section 1 for Iteration 2: new architecture diagram (Supabase Auth, Kakao Maps, Caddy, CLOVA OCR, GitHub Actions, customer features), sign-in, public customer APIs, and hosting in 1.1; component table with links to Section 2 in 1.2; sign-in, map, and nearby-bar flows and the corrected search order in 1.3; sign-in, maps, and CI/CD rows in 1.4; four new decisions (alias-only search, Supabase sign-in, public customer features, CI-gated deployment) and a list layout in 1.5. |
| 1.7 | 2026-10-21 | Revised Section 2 for Iteration 2: rewrote the Android app design for the customer and developer builds, sign-in, the map, and the nearby carousel (2.1); updated the backend layers with a new diagram, the package layout, the class diagrams (split in three), and request handling for Supabase sign-in, public routes, `500` errors, and the access log (2.2); bar coordinate checks, user creation, and UUIDv5 seed ids (2.3); the new public search endpoints, examples, and errors (2.4); hybrid extraction and the matching rules in the pipeline (2.5); the corrected search order (2.6); and Supabase authentication, the temporary login still used by the developer build, location privacy, and CLOVA OCR in the security notes (2.7). |
| 1.8 | 2026-10-23 | Added `evidence.rule` (`alias`, `S1`, `S2`, `S2b`, `S3`), recorded since I2-A22, to the `resolution_candidates` table and its menu import example (2.3), the review API example (2.4), and the matching rules in menu import (2.6). |
| 1.9 | 2026-10-23 | Verified Android implementation details against the repository: added rationale for build variants, MVVM and location access (1.5), and clarified SDK settings, navigation state handling, location behavior, and request logging (1.4, 2.1). |
| 1.10 | 2026-10-23 | Redrew the Android layer diagram (2.1) and the matching-rules flowchart (2.6) in draw.io, in the style of the backend layer diagram; spaced the class-diagram annotations (`<< interface >>`) so the page also converts to PDF (2.2). |
| 1.11 | 2026-11-03 | Recorded the Iteration 3 matching decision (I3-P32): the LLM matching layer is on the server in tool-calling mode, with M3a as the alternative mode, followed by the embedding candidate step; its settings and the Iteration 3 test evidence (2.6). Updated the matching statements that said the LLM layer was not on the server (1.2, 1.4, 1.5, 2.2, 2.5). |
| 1.12 | 2026-11-04 | Added the business registration certificate reading for owner applications (I3-A3) and the similar-products stage of customer search (I3-P40 follow-up, built and switched off) to 2.6, with their rows in the Iteration 3 status table; recorded the catalog on the server (v2.3 with generated Korean spellings, plus the 61 products of the eight Iteration 3 bars). |
| 1.13 | 2026-11-04 | Recorded the Korean aliases added to the 61 Iteration 3 catalog products (#141) in Search-Time Resolution (2.6). |
| 1.14 | 2026-11-05 | Checked 2.6 against the implementation (`main` `54368b4`, I3-P57): added the Iteration 3 extraction test (I3-P30) to Menu Extraction and the status table, and recorded that the review screen now uses the OCR line boxes (`sourceBox`). |
| 1.15 | 2026-11-06 | Updated only the Android-owned parts for Iteration 3 against `main` `42f5710`: the unified Customer/Owner APK, navigation, current search and map experience, owner application and approved-bar management, live photo import and line review, design tokens, error handling, and Android CI/testing (1.2–1.5, 2.1). The backend, data, API, pipeline, and AI sections are unchanged. |
| 1.16 | 2026-11-06 | Updated the AI-owned parts outside 2.6 for Iteration 3 (I3-P57): the server's AI work in 1.1 (LLM matching layer, certificate OCR), the similar-products search step in decision 6, the provider interfaces in decision 11, the matching and adapter rows and package layout in 2.2, and AI data handling in 2.7. |
| 1.17 | 2026-11-06 | Updated the backend parts for Iteration 3 against `main`: the architecture diagram (operator web dashboard, NTS API, photos, matching steps) and the public APIs, background processing and photo storage in 1.1; the Backend API, operator web dashboard, pipeline, AI modules and data storage rows in 1.2; the search step and the owner application review in 1.3; the operator web, backend libraries and CI checks in 1.4; decisions 3 and 8 in 1.5; the introduction, Service row, layer diagram, package layout, class diagram (the five Iteration 3 interfaces) and request handling in 2.2; the eight new tables and new columns, enums and constraints in 2.3; the endpoints, common rules, examples and error codes in 2.4; canceling, restart recovery, imports created on approval and the upload limits in 2.5; and the temporary login, restart gap, upload limits, public routes and manual menu edits in 2.7. |
| 1.18 | 2026-11-20 | Updated the whole document for Iteration 4 against `main`: the owner web in the architecture text and diagram, components, data flows, technology stack and CI (1.1–1.4); decision 12 corrected and decisions 15 (whiskies the catalog lacks are published without a product; only operators change the catalog) and 16 (the owner web) added, with the upload key in decision 9 (1.5); the new photo review classes, server review drafts, publishing without a product and no edits after publishing, with the Android layer diagram redrawn in draw.io (2.1); the owner web, new routes, services and settings, the review request classes, and operator-only catalog changes (2.2); encrypted business registration numbers, items without a product, menu item checks and review drafts in the data model (2.3); the new endpoints, error codes and rate limits, and a review example that follows the current schema (2.4); review drafts, review states, rematching, line merging and menu item checks in the pipeline (2.5); the Iteration 4 AI status: prompt v2 (built, not the server default), PDF reading (not yet connected to upload), rule changes, linking guards, review states and the reviewer pick check (2.6); and review drafts, the owner web deploy and sign-in, number encryption, check limits and the pages' Content-Security-Policy (2.7). |
| 1.19 | 2026-11-20 | AI parts after the Iteration 4 re-evaluation (I4-P46): the re-evaluation and the known issues carried to Iteration 5 in the Iteration 4 status table, the stale plan to measure prompt v2 on a new set, the catalog behind the Iteration 3 Top-1, the `other` lines of prompt v2 in the common item format, operator-only alias changes in search, and exact alias lookup in decision 5 (1.5, 2.6). |
| 1.20 | 2026-12-03 | Iteration 5 AI parts (I5-P58): extraction through OpenRouter with the fallback route, prompt v2.2 with menu categories, the category fields in the API, the matching changes and an Iteration 5 status table in 2.6. Section 3 Design Patterns started with the AI patterns (the pipeline of matching stages, and the extraction route as a chain of responsibility with a circuit breaker); the patterns of Haeul Yang and Hojin Nam to be added. |
| 1.21 | 2026-12-04 | Updated the whole document for Iteration 5 against `main`: Firebase telemetry, the problem report form, the Discord notices, OpenRouter, server self-recovery and monitoring, the AI kill switch and ONE store in the architecture text and diagram, and the owner web kept outside the project scope with minimal features for owners on iOS (1.1, 1.2); the customer, change-request, closure and owner menu flows (1.3); Firebase, monitoring and the new test tools (1.4); decisions 4, 14 and 16 corrected, and decisions 17 (changes to name, address, location and phone need approval), 18 (sold-out items are shown) and 19 (AI can be switched off, with daily limits) added (1.5); the I5 Android screens, theme, telemetry and release channel, with the Android layer diagram redrawn (2.1); the new routes, adapters (OpenRouter, Discord) and settings, with the backend layer diagram redrawn (2.2); bar change requests, bar closure, phone visibility and menu categories in the data model (2.3); the new endpoints, error codes, the menu photo limit and the AI switch (2.4); the OpenRouter route, the photo limits and non-whisky lines in the pipeline (2.5); change requests, closure, Discord notices, AI cost limits, telemetry and three Android decisions (upload retries, review drafts, expired tokens) (2.7); and the Adapter, Strategy, Repository and Observer patterns (3.1, 3.4–3.7), with the section 3 entries in the table of contents. |
| 1.22 | 2026-12-11 | Added a short summary at the top of the page. Updated the Iteration 5 status in 2.6: catalog v2.8 (PR #276, the last false merge fixed) and the test on 10 unseen menus. |
| 1.23 | 2026-12-13 | Review fixes: the 10-menu result as 66 correct and 2 unclear (2.6), and the certificate-reading text now separates what the endpoint does not store from what an application stores. Replaced the short summary at the top with section 0, Overview. |

---

## 1. System Architecture

### 1.1 High-Level Architecture

BottleMap is a client-server system made of an Android app, an owner web app, a FastAPI backend, and a PostgreSQL database. The app calls the backend API over HTTPS for all data. The owner web, a browser app that the backend serves at `/owner/`, gives owners without an Android device the app's owner features through the same API and signs in with Supabase Auth in the same way. It is outside the project scope and is kept with minimal features for owners on iOS. Besides the backend, it talks only to Supabase Auth for Google sign-in and to the Kakao Maps SDK for map tiles. The app also sends usage events and crash reports to Firebase (Analytics and Crashlytics), only when the user turns on "사용 기록 보내기", and opens the problem report form (Google Forms) in the browser. The server does all AI work: it reads each menu photo with CLOVA OCR and sends the photo and the OCR lines to Gemini 3.8 Flash through OpenRouter (with a fallback route), asks Gemini (tool calling) for candidates on the lines the matching rules could not confirm, and reads business registration certificate photos with CLOVA OCR. The app never calls these services directly.

![High-level architecture](docs/images/design/architecture.svg)

- After an upload the app gets a response right away and checks the result by polling.
- Menu processing runs as a background task inside the API process, not on a separate worker. When an operator approves an owner application, its menu photos start processing automatically, and the server resumes unfinished imports after a restart.
- The server verifies Supabase access tokens with the project's public keys (JWKS). The token only proves who the user is; the role is read from the database.
- Customer search, nearby bars, map bars, all bars, bar-name search, popular whiskies, bar menus, and bar photos are public; guests use them without signing in. The app now finds nearby bars and the bars in the map area on the device, from the all-bars list. The privacy policy is a public page at `/privacy`.
- The database has no public access; only the EC2 server can connect to it.
- Menu photos and bar photos are kept in a private S3 bucket. The server hands out menu photos only as presigned URLs that expire after 15 minutes; bar photos are sent by the API itself.
- Caddy receives HTTPS requests, handles the certificate, and forwards them to the API on the same server.
- The server recovers on its own: systemd restarts the API when it stops, a watchdog restarts it after 3 failed readiness checks (`/health/ready`, which also queries the database), and a deployment that is not ready is rolled back. UptimeRobot checks `/health/ready` from outside, and a CloudWatch alarm moves the instance to other hardware when its host fails.
- When there is new work for operators (a new owner application or a new menu item check), the server posts a message to the team's Discord channel through a webhook.
- AI menu extraction can be switched off on the server (`MENU_EXTRACTOR=off`); owners can still enter menus by hand.
- GitHub Actions deploys `main` to EC2 after the tests pass, then builds the owner web and uploads it to the same server.
- The Android app is distributed on ONE store, with a build version that increases with every release.

### 1.2 Component Overview

| Component | Responsibility | Owner |
|---|---|---|
| [Android app](#21-android-app-design) | Customer: recent and popular whisky search, bar-name search, product selection, serving-bar results (list/map, sold-out bars after the selling ones), bar details (menu tabs by drink type, sold-out items marked), and map and nearby discovery computed on the device; guest use or Google sign-in <br>Owner (in the same APK, from My Page): new/existing bar application, approved-bar management (bar info change requests, contact phone consent, hiding the bar for a while, closing it), manual menu editing (sale switches), photo upload, line review, a final check of the whole menu, and publishing <br>All users: optional usage data and crash reports (Firebase), the problem report form, and light and dark themes <br>API calls and Android UI state | Hojin Nam |
| [Backend API](#22-backend-design) ([endpoints](#24-api-specification)) | Auth: token verification and permissions <br>Customer: search (with sold-out bars), popular whiskies, all bars, and bar APIs (menu categories, sold-out items) <br>Owner: bar applications (business check, cover photo), bar info, photos, and hours, bar info change requests, hiding the bar for a while, closing it (which ends their management), contact phone consent, manual menu editing (sold out, confirming the menu is current), menu upload/review/publish <br>Operator: application approval, bar info and contact phone change approval, catalog, menu item checks, and resetting the daily business-check counts <br>Public pages: the privacy policy (`/privacy`) and health checks (`/health`, `/health/ready`) | Haeul Yang |
| Owner web | Web app at `/owner/` served by the API, for owners without an Android device: the app's owner features through the same API. Built: Google sign-in, session recovery, access checks, the new/existing bar application (business check, certificate reading, photos), bar info, photos, opening status, change requests and closing, manual menu editing, photo import, review, and publishing. Outside the project scope: it is kept only so that owners on iOS can use the minimum features, and since 2026-12-03 new owner features are added to the Android app only | Haeul Yang |
| Operator web dashboard | Web page at `/admin` served by the API: list owner applications with their verification results and other applications with the same business number, approve or reject; resolve menu item checks; approve or reject owners' bar info and contact phone changes; deactivate or reactivate a bar, remove its owner, or close and reopen it; reset the daily NTS check and certificate OCR counts. New applications and menu item checks are announced on Discord | Haeul Yang |
| [Menu import pipeline](#25-menu-import-pipeline) | Background processing after upload or application approval: extraction (with a menu category for every line) → matching (rules S1–S3, LLM matching layer, embedding candidates) → draft menu diff; daily photo limits per account and for the server | Haeul Yang <br>(extraction and matching modules: Jinwoo Park) |
| [AI modules](#26-ai-components) | Menu extraction (CLOVA OCR + Gemini 3.8 Flash through OpenRouter with a fallback route, prompt v2.2 with menu categories; PDF reading built but not yet connected to upload), business registration certificate reading (CLOVA OCR), name normalization, matching rules, LLM matching layer and embedding candidates, similar-products search step, evaluation set, regression fixtures | Jinwoo Park |
| [Data storage](#23-data-model) | PostgreSQL: users, bars (with photos, hours, and operating exceptions), owner applications and bar owners, catalog (brands, products, aliases), published menus (with menu categories, sold-out marks and the last menu confirmation), bar change requests and closures, upload and extraction records, review drafts, and operator checks on menu items <br>S3: menu photos and bar photos | Haeul Yang <br>(catalog content: Jinwoo Park) |
| Deployment & CI | EC2 with Caddy (HTTPS); systemd and a watchdog restart the API; UptimeRobot and a CloudWatch recovery alarm <br>GitHub Actions: backend tests and deployment (rolled back when not ready), the owner web build and upload, the owner web browser E2E test, the catalog seed, Android checks (lint, JVM tests with coverage, Compose UI tests on an emulator), and AI unit tests and the regression check <br>ONE store: Android releases | Haeul Yang (backend, owner web) <br>Hojin Nam (Android) <br>Jinwoo Park (AI) |

### 1.3 Key Data Flows

This section summarizes the main flows. The full sequence for menu import is in [2.5 Menu Import Pipeline](#25-menu-import-pipeline).

**Sign-in (optional)**

1. The app signs in with Google through Supabase Auth and receives an access token. The owner web signs in the same way, with its own session in the browser. Without signing in, the app is used as a guest.
2. The app sends the token as `Authorization: Bearer <token>`. The server checks it with Supabase's public keys, and `GET /api/me` creates the user as a customer on the first call.

**Whisky search (customer)**

3. The app sends the search term to `GET /api/search/bars` with `includeSoldOut=true`. It does not send the user's location to the server.
4. The server normalizes the term and resolves it to catalog products (brand alias → product alias → partial match, stopping at the first step that finds a product). It returns the bars whose published menu includes those products, with price and pour-size options and the menu update date. Bars where the whisky is sold out come after the bars selling it, marked as sold out. A popular-whisky card searches by `productId` instead of a term, and each search adds to the daily counts behind the popular-whisky list. When no alias matches, an optional similar-products step (TF-IDF embeddings, off on the deployed server) can suggest products for the user to choose. Search does not use an LLM.

**Customer discovery (Android)**

5. The search home offers locally stored recent queries and products from the popular-products API. The same search box also finds registered bars by name (`GET /api/search/bar-names`), shown in their own section; a bar opens its detail page. An exact single product match can open its serving bars directly; other matched products are selected explicitly, keeping distinct ages and editions separate.
6. Serving-bar results show the representative price and pour size, menu update date, and distance when available; the app computes the distance on the device. The app offers price, distance (only with location), and latest-update sorting; the user's selection survives list/map switches and location changes. The selected bar opens its public detail and published menu: the menu in tabs by drink type, as a shelf of bottle illustrations (the default) or a list, with the searched whisky marked, and the bar info (hours with the next opening time, and the owner's contact phone if the owner agreed) in its own tab.
7. Home's **View Map** opens viewport-based discovery. The app loads every active bar once (`GET /api/search/all-bars`) and finds the bars in the map area and the nearby bars on the device. The map searches registered names and addresses (`GET /api/search/bar-names`) and uses the device geocoder for other places. Map and bar-detail browsing work without location permission; a selected detail can open the single-bar map and copy its address.

**Owner application and management (Android, owner web)**

8. A signed-in user enters Owner from My Page, selects a new or an existing bar, and enters the business-registration number, representative name, and opening date, optionally prefilling them from a certificate photo. The applicant checks the values and submits an application; business verification alone does not grant management access. The owner web offers the same application to owners without an Android device (outside the project scope, with minimal features for owners on iOS).

**Owner application review (server and operator web)**

The server checks the business details with the NTS API before the applicant submits (an optional pre-check) and again on submission; an unavailable check leaves the application pending instead of rejecting it. An operator approves or rejects the application on the web dashboard at `/admin`. Approving a new-bar application creates the bar (its cover photo becomes the first bar photo), every approval links the applicant to the bar as its owner, and the menu photos attached to the application start processing right away. A new application or menu item check is announced to the team on Discord. On the same dashboard, operators approve or reject owners' changes to the bar name, address, location, and contact phone.

9. The Owner account flow displays pending, approved, rejected, and canceled applications. Only approved bars appear in the management path, where the owner edits supported bar details, photos, operating hours and exceptions, and individual menu items including discounts and sold-out status (sale switches). A change to the bar name, address, or location is sent as a change request and applied after an operator approves it. The owner can also choose whether customers see the contact phone, hide the bar from customers for a while, close it (only an operator reopens a closed bar), and confirm that the menu is still current.
10. For photo-based menu additions, the Android picker validates up to 15 JPEG/PNG photos (10 MB each, 60 MB combined); the server accepts up to 30 menu photos per account per day (`429` after that). The live Owner adapter uses the existing import API in `partial_update` mode, preserves the current menu, and can return to an unfinished import rather than submitting a duplicate.
11. The app polls the import status; `ready_for_review` opens the line-review UI, which lists only the lines that need a check; lines the matching confirmed are not listed. The owner can select a catalog candidate, search the catalog, publish a whisky the catalog does not have without a product, mark a line as not a whisky, correct options, or exclude a line. The review in progress is saved on the server as a draft, so it can be resumed later. Before publishing, the app shows the whole menu once as a final check, laid out like the menu board; the owner can tap a line to fix it and then publishes.
12. Android sends the decisions with `reviewVersion` through `POST /api/menu-imports/{id}/review-and-apply` and shows success only after server confirmation. The full option lists go in the same request, so no menu edits follow the publish; unrelated published items are not replaced. A whisky published without a product stays out of customer search until an operator links it to a product on the dashboard (menu item checks, spec 3.18).

### 1.4 Technology Stack & External Libraries

| Area | Technologies |
|---|---|
| Android | Kotlin 2.4, Jetpack Compose, Material 3, Navigation Compose, ViewModel, Kotlin coroutines <br>Retrofit 2.11, OkHttp, Moshi <br>compileSdk 37, minSdk 26, targetSdk 36; one unified APK (no product flavors) <br>Firebase BoM 35.2.0 (Analytics, Crashlytics), in release builds only; debug builds contain no Firebase code <br>Distributed on ONE store |
| Backend | Python 3.12+, FastAPI, Uvicorn, SQLAlchemy 2, Alembic, psycopg 3, PyJWT, cryptography (business registration number encryption), boto3, Pillow, pypdfium2 (PDF menu pages, not yet connected to upload), python-multipart, httpx (CLOVA OCR and NTS calls), uv (package manager) |
| Owner web | React 19, TypeScript, Vite 8; React Router, TanStack Query, openapi-fetch with types generated from the backend's OpenAPI document (openapi-typescript); supabase-js 2.119 for Google sign-in; plain CSS and CSS Modules on design tokens copied from the Android theme. Built by GitHub Actions and served by the API at `/owner/` |
| Operator web | Static HTML, CSS, and JavaScript served by the API at `/admin`; supabase-js 2.45.4 (CDN) for Google sign-in; Kakao Maps JavaScript SDK for placing a new bar on approval |
| Database | PostgreSQL 18 (local development, CI, and AWS RDS) |
| AI | Naver CLOVA OCR (General, V2), then `google/gemini-3.8-flash` through the OpenRouter API for menu extraction; fallback route `anthropic/claude-sonnet-5.5` on OpenRouter, then Google Gemini `gemini-3.5-flash-lite` (thinking level medium) on the Gemini API, google-genai SDK <br>`gemini-3.1-flash-lite` (thinking level low) for the LLM matching layer (on the server since Iteration 3, tool calling) |
| Sign-in | Supabase Auth with the Google provider <br>Android: Credential Manager and Google ID for the Google token, Supabase Kotlin SDK 3.8 (`auth-kt`) for the session <br>Server: PyJWT verifies ES256 tokens with the project's public keys |
| Maps and location | Kakao Maps SDK 2.15.2 for in-app maps; Google Play Services Location for the user's location; the Android platform Geocoder for place search on the map |
| Infrastructure | AWS EC2 (Ubuntu 24.04), RDS, S3, Caddy (HTTPS), domain `bottlemap.o-r.kr` <br>systemd with a watchdog timer, a CloudWatch recovery alarm (SNS e-mail), and UptimeRobot (outside uptime check) <br>Discord webhook for operator alerts |
| Monitoring and analytics | Firebase Analytics and Crashlytics in the app (opt-in) <br>Server request log in journald (method, route template, status, duration), summarized by `backend/scripts/request_stats.py` |
| Testing | Android: JUnit 4 JVM unit tests (with Robolectric), Compose instrumentation on an API 35 emulator, and separate JaCoCo coverage reports for JVM and instrumented tests. <br>Backend: pytest, pytest-cov. <br>AI: pytest, pytest-cov. <br>Owner web: Vitest with Testing Library on jsdom, MSW for the API, and V8 coverage with committed thresholds. <br>End to end: Playwright 1.65 browser test of the owner flow (`e2e/`). <br>Load: a k6 script for the public search APIs (`backend/loadtest/`), run by hand. |
| CI/CD (GitHub Actions) | **Android CI:** lint, JVM tests and JaCoCo coverage, one debug APK build (on a merge to `main`, a debug APK for the deployed server signed with the registered debug keystore instead), and API 35 Compose instrumentation/coverage in a separate workflow on pull requests; inventory and skip checks. <br>**Backend CI/CD:** tests on pull requests and pushes to `main`, failing when tests are deleted or skipped without being listed in `backend/ci/test_policy.json` (a pull request's report lists the removed tests); a passing `main` is deployed to EC2 and checked against the commit reported by `/health`. <br>**Owner web CI/CD:** typecheck, tests with coverage thresholds, build, and a check that the generated API types match the backend's OpenAPI document on pull requests and pushes to `main`; on `main`, after the backend is deployed, the build is uploaded to EC2. <br>**Owner web E2E:** the Playwright test on pull requests that change `e2e/`, the owner web, or the backend; it runs the API, a local Supabase stub, and the mock extractor on the runner. <br>**AI CI:** the `ai/` tests, including the offline regression check on 15 labeled menu photos, on pull requests and pushes to `main`. <br>**Catalog seed:** a manual workflow that loads the catalog seed into the deployed database, with a dry run first. |

### 1.5 Architectural Decisions & Rationale

**1. AI results are never published directly; a person confirms them in a review step before the menu changes.**

Extraction and matching can be wrong, and a wrong product or price on a published menu misleads customers. The published menu changes only through `review-and-apply`, which accepts per-line corrections (product, name, prices, rejected lines, ignored changes). The Iteration 3 Android Owner flow collects and validates per-line product decisions, option corrections and exclusions before the final submission; it does not publish merely because extraction finished. In Iteration 5 the review lists only the lines that need a check, and before publishing the app shows the whole menu once as a final check, laid out like the menu board; this keeps a person's confirmation before every publish while cutting the owner's work. (See [2.5](#25-menu-import-pipeline).)

**2. Menu imports are processed asynchronously, and the app checks the result by polling.**

AI processing takes much longer than a normal HTTP request, so it cannot finish inside the upload request. Progress updates are one-way and infrequent, so polling was chosen over SSE or WebSocket. (See [2.5](#25-menu-import-pipeline).)

**3. Background processing runs inside the API process, without a separate queue or worker.**

At demo scale this avoids running queue infrastructure. The cost is a single Uvicorn worker. An import that a server restart interrupts is resumed when the server starts again. Because everything runs in one process, systemd restarts the API whenever it stops, and a watchdog restarts it after 3 failed readiness checks (`/health/ready`).

**4. Menu extraction sends the photo together with CLOVA OCR lines to Gemini 3.8 Flash through OpenRouter (hybrid), instead of the photo alone.**

In Iteration 1 the vision LLM alone was adopted (0.996 item accuracy on the Iteration 1 set). On the larger Iteration 2 test set it reached 0.842, while the hybrid reached 0.995: OCR gives exact spellings and line positions, and the photo gives the layout. It is about 11 s slower per photo. The OCR line boxes also let the review screen show the part of the photo a line came from. In Iteration 5 the model changed: the price errors on photos taken at an angle came from the model (`gemini-3.5-flash-lite` got between 9 and 24 of 26 cells right on the same photo from run to run), and Gemini 3.8 Flash, reached through OpenRouter, was the cheapest model with no wrong price in 15 runs of 5 hard photos. When it fails, the server tries Claude Sonnet 5.5 on OpenRouter and then `gemini-3.5-flash-lite` on the Gemini API. (See [2.6](#26-ai-components).)

**5. Only deterministic lookups (exact alias and rules S1–S3) confirm a match. The LLM matching layer and the embedding step only propose candidates.**

A wrong match (false merge) affects search for every bar, so only rules that can be tested and reproduced may confirm a line. In Iteration 2 the LLM layer did not confirm more lines; it turned lines the owner would register by hand into lines to confirm. In Iteration 3 it went on the server in tool-calling mode, followed by embedding candidates; neither can confirm a line, so Top-1 accuracy and false merges stay those of the rules. (See [2.6](#26-ai-components).)

**6. Customer search resolves the query with alias lookups only (brand alias → product alias → partial), with no LLM or embeddings.**

Search runs on every query, so it must be fast, free, and give the same result for the same query. Brand aliases are tried first so that a Korean and an English spelling of the same brand return the same products. A similar-products step (character TF-IDF over product names) was built in Iteration 3 but is off on the server until the app tells customers that its results are only similar bottles. (See [2.4](#24-api-specification) and [2.6](#26-ai-components).)

**7. Sign-in uses Supabase Auth with Google, and the backend only verifies Supabase access tokens with the project's public keys. Roles come from the database.**

The team does not run its own login or store passwords, and the backend never handles Google tokens. Reading the role from the database on every request means a token cannot grant a role, and a role change applies to the next request. (See [2.2](#22-backend-design).)

**8. Customer features are public; signing in is optional.**

Search, popular whiskies, the map, the list of all bars, bar menus and photos, and nearby bars need no account, so a first-time user can use the app right away.

**9. `main` is deployed automatically after CI passes. Data loads on the server run only from a manual GitHub Actions workflow, with a dry run first.**

Every deployment is tested and its commit is checked against `/health`; a deployment that does not become ready (`/health/ready`) is rolled back to the previous commit. The deploy, seed, and owner web upload SSH keys can each run only one fixed script on the server, so a leaked key cannot open a shell, and a dry run shows the changes before the real load.

**10. Review submission and publishing run in one `SERIALIZABLE` transaction.**

A review is applied completely or not at all, concurrent requests cannot publish a mixed menu, and a review based on outdated data is rejected with `REVIEW_OUTDATED`. (See [2.7](#27-implementation-level-decisions).)

**11. The backend reaches external AI services and photo storage only through small interfaces of its own (`MenuExtractor`, `MatchingLLM` and `ToolLLM`, `CertificateOcr`, `ImageStorage`). A setting picks the implementation.**

The upload and processing code never depends on a specific provider, so a provider can be swapped by adding an implementation. This let the team build the whole menu import flow with a mock extractor before Gemini was connected, move photos from local disk to S3 at deployment by changing a setting, and run tests with fakes that never call the real APIs. The LLM matching layer and the business certificate reading added in Iteration 3 follow the same pattern. In Iteration 5 the OpenRouter extractor was added as another `MenuExtractor`, and the Discord notice to operators sits behind an `AdminNotifier` interface. (See [2.2](#22-backend-design).)

**12. One Android APK contains both Customer and Owner, with Owner entered through My Page.**

Iteration 3 removed the `customer`/`developer` product flavors and the mode-selection start screen. `VariantNavigation.kt` registers Owner destinations in the shared graph; the start destination is always Customer. Production Owner requests use the signed-in Supabase session and the server's approved-bar permissions. The older temporary-operator upload and review screens are no longer reachable from navigation. (See [2.1](#21-android-app-design).)

**13. The Android app uses MVVM, StateFlow, and repositories with manually wired dependencies.**

Compose screens observe ViewModel state, while repositories isolate backend calls and device services. The production Owner adapter implements the existing `OwnerMockRepository` interface but obtains server data through `OwnerRepository`; its in-memory screen models are not persisted as production data. This supports tests with local fakes without adding a dependency-injection framework. Manual wiring is simpler now but requires explicit dependency maintenance as features grow. (See [2.1](#21-android-app-design).)

**14. Map discovery is viewport-based, while distance is optional and permission-dependent.**

The home screen opens the map rather than an automatic 1 km nearby-bar carousel. The Android location source requests a current fix only with permission and does not store location history. Result comparison and map exploration remain available without a usable fix; distance ordering is not offered without location. Since Iteration 5 the app loads every active bar once (`GET /api/search/all-bars`, kept for 60 seconds) and finds the bars in the map area, the nearby bars, and the distances on the device; search requests carry no location. So the customer's coordinates never reach the server, and moving the map sends no request. (See [2.1](#21-android-app-design).)

**15. Owners publish a whisky the catalog does not have without a product; only operators change the catalog.**

An owner cannot tell whether the catalog already has a product, and operators judge the brand, age, and duplicates more accurately. A whisky published without a product appears on the bar's menu but stays out of customer search until an operator links it on the dashboard's menu item checks, so a mistaken new product never reaches search. (See [2.4](#24-api-specification).)

**16. The owner web is a separate browser client of the same API, served by the backend at `/owner/`.**

Owners without an Android device need the owner features too. Using the same API means the web adds no backend behavior of its own, and serving it from the same origin needs no CORS and deploys as static files. The Android logic is ported to TypeScript by hand instead of sharing code, and the web keeps its own Supabase session, separate from the operator dashboard on the same origin. The owner web is outside the project scope: it is kept with minimal features for owners on iOS, and since 2026-12-03 new owner features are added to the Android app only.

**17. An owner's change to the bar name, address, location, or contact phone takes effect only after an operator approves it.**

These values go straight to customer search and the map, so a wrong or misused change would mislead customers at once. The owner sends a change request, and an operator approves or rejects it on the dashboard; one request per bar can be pending. Photos, opening hours, and the menu are still changed by the owner directly. (See [2.4](#24-api-specification).)

**18. Sold-out items are shown as sold out instead of being hidden.**

A UAT tester said hiding a sold-out item helps less than showing it (Testing Documentation 5.2, C1). Search returns bars where the whisky is sold out after the bars selling it, marked as sold out, and the bar menu shows sold-out items marked "품절" (`includeSoldOut`). The customer still learns which bars usually serve the whisky.

**19. AI on the server can be switched off, and its use has daily limits.**

AI menu extraction can be turned off with `MENU_EXTRACTOR=off` and LLM matching with `MATCHING_LLM_ENABLED=false`, each followed by a restart; owners can still enter menus by hand, so a failing or costly AI stops without stopping the service. Each account can upload up to 30 menu photos a day (`429` after that), and the server sends at most 300 photos a day through OpenRouter, reading the rest with the cheaper Gemini model. (See `backend/DEPLOY.md` section 7.)

---

## 2. Design Details

### 2.1 Android App Design

The app is a single-activity Kotlin app built with **Jetpack Compose** and Material 3. It follows MVVM: screens render state, ViewModels hold it, and repositories talk to the backend and device services. Iteration 3 uses **one APK** for customers and approved bar owners. All users start in Customer; the Owner entry is in My Page after Google sign-in. There is no `customer`/`developer` product-flavor split or production mode-selection screen. Since Iteration 5, release builds also include Firebase Analytics and Crashlytics, which send data only after the user agrees; debug builds contain no Firebase code.

#### Layered Structure

![Android layers](docs/images/design/android-layers.drawio.svg)

| Layer | Responsibility | Main classes |
|---|---|---|
| UI | Compose screens, navigation, input validation, and visible `Loading`, `Empty`, `Error`, `Retry`, and success states. | Customer: `CustomerP18Home`, `CustomerP18Results`, `CustomerP18Explore`, `BarDetailScreen`, `BarLocationMapScreen`; account: `AccountScreens`; Owner: `OwnerOnboardingScreen`, `OwnerManagementHomeScreen`, `OwnerInfoHtmlV4Screen`, `OwnerPhotoHtmlV4Screen`, `OwnerManualMenuScreen`, `OwnerMenuPhotoSelectionScreen`, `PhotoReviewScreen`; Iteration 5: `CustomerUnifiedSearch`, `CustomerP18MenuTabs`, `OwnerBarBasicInfoScreen`, `OwnerStoreSettingsScreen`, `OwnerMenuSwitchList`, `FinalCheckBoard`, `ProblemReport` |
| ViewModel and state | Retains screen state, launches and cancels requests, and maps repository results to UI. Saved state preserves selected products, sorting, review inputs, and navigation context as appropriate. | `P18PopularViewModel`, `P18SearchViewModel`, `P18ExploreViewModel`, `BarDetailViewModel`, `AuthViewModel`, `OwnerMockViewModel`, `PhotoReviewViewModel`; the Owner ViewModel name predates the production adapter. |
| Data | Encapsulates backend, login, local recent queries, owner approval and menu data, photo preparation, and device location. Real Owner data is adapted to the existing screen models in memory, not written to mock preferences. | `CustomerRepository`, `BackendMapBarsRepository`, `BackendBarNameSearchSource`, `AndroidMapPlaceSearchSource`, `AndroidNearbyLocationSource`, `AuthRepository`, `OwnerRepository`, `LiveOwnerScreenRepository`, `LivePhotoReviewRepository`, `PendingReviewDraftStore`, `ImageUploadPreparer`, `OwnerMenuPhotoStore`; Iteration 5: `AllBarsRepository` (all active bars, kept for 60 seconds), `OwnerBarChange`, `OwnerPhoneVisibility`, `UserPrivacySettings`, `ThemePreference` |
| Network | Retrofit interfaces and response DTOs; `ApiClient` converts backend and connectivity failures into UI-handled errors. | `BottleMapApi`, `OwnerApi`, `ApiClient`, `ApiModels`, `OwnerApiModels`, `OwnerLiveModels`, `OwnerBarChangeDtos` |
| Telemetry (Iteration 5) | Sends the app events and crash reports only with the user's consent; every parameter is an enum, a Boolean or a bucket, and API errors carry the endpoint template, never an ID or a query. | `Telemetry`, `TelemetryPayload`, `ConsentTelemetry`, `ApiEndpoint`, `PlatformTelemetry` (Firebase in release builds, a no-op otherwise) |

Dependencies are wired by hand. `Repositories` shares the Customer repository, and `OwnerRuntime` supplies the **`LiveOwnerScreenRepository`** to the Owner ViewModel and creates a new one when the signed-in account changes. `LocalOwnerMockRepository` remains a test/fixture implementation, not the production data source. The approved dark-first Cocoa Charcoal palette, spacing, sizes and typography roles are defined in `ui/theme/Tokens.kt`; `BottleMapTheme` supplies Material 3 colors. The current theme uses generic Android serif/sans-serif fallbacks rather than bundling the design-baseline Bookk Myungjo and Pretendard fonts. Iteration 5 added a light theme: `BottleMapColors` and `BottleMapTextSize` hold both palettes and the text sizes, the app follows the phone's dark-mode setting by default, and `ThemePreference` keeps a theme the user picks in My Page. `BrandBottles` maps each catalog brand to a bottle illustration for the customer menu shelves.

#### Navigation

```mermaid
flowchart LR
    HOME["customer/search<br/>CustomerP18Home"] -->|search / recent| RESULTS["customer/search-results<br/>product choice / serving bars"]
    HOME -->|popular productId| RESULTS
    RESULTS -->|barId| DETAIL["customer/bar-detail"]
    DETAIL -->|barId| LOCATION["customer/bar-map"]
    HOME --> MAP["customer/nearby<br/>map discovery"]
    MAP -->|barId| DETAIL
    HOME --> ACCOUNT["customer/account"]
    ACCOUNT --> LOGIN["customer/login<br/>Google"]
    ACCOUNT --> REPORT["problem report<br/>Google Forms in the browser"]
    ACCOUNT -->|signed in / Owner entry| OWNER["owner graph<br/>registration / status"]
    OWNER -->|approved bar| MGR["management home"]
    MGR --> INFO["information / hours / photos"]
    INFO --> CHANGE["change request<br/>name / address / location / phone"]
    MGR --> SETTINGS["store settings<br/>hide / close"]
    MGR --> MENU["manual menu / discounts / sold-out"]
    MGR --> PICK["photo selection"]
    PICK --> JOB["upload / AI processing"]
    JOB --> REVIEW["line review / candidates / options"]
    REVIEW --> FINAL["final check board"]
    FINAL --> PUBLISH["published or error"]
```

`BottleMapNavHost` owns the Customer graph and calls `registerVariantRoutes` for the Owner graph. Search results receive a query or a canonical `productId`; a popular-product card uses the latter directly. A unique exact alias match skips product choice, but an ambiguous or partial match requires an explicit product selection. `SavedStateHandle` carries refresh signals when a selected bar or product is no longer available. Back navigation retains the relevant query, selected product, explicit sorting, map/list mode and chosen bar. Bar Location can reuse the matching Bar Detail ViewModel. Owner routes are grouped by registration, management and photo review; stale navigation is guarded during rapid management/preview switches.

#### Key Behaviors

**Customer flow**
1. `CustomerP18Home` opens on a whisky search field. It checks the 1–100 character input, keeps up to eight recent search terms on the device, fetches popular products independently with loading/error handling, and provides **View Map**. The Iteration 2 automatic nearby-bar carousel is no longer part of Home. On first launch the app asks the user to confirm being an adult in a dialog and offers the optional usage-data choice.
2. `P18SearchViewModel` and `CustomerP18Results` query `GET /api/search/bars`. A unique exact alias result can lead directly to a bar list; other candidates require choosing the canonical whisky. The screen distinguishes an unrecognized product, a known product with no currently serving bars, and a request failure, and prevents stale replies from overwriting a newer search. Search sends `includeSoldOut=true` and no location. `CustomerUnifiedSearch` also shows the registered bars whose name matches (`GET /api/search/bar-names`) in their own section; a bar opens its detail.
3. Serving-bar cards show a representative option's **actual price and pour size** (30 ml if present, otherwise the option closest to 30 ml), bar information, update date, and available distance, which the app computes on the device. Bars where the whisky is sold out come after the bars selling it, marked as sold out. Sorting offers price, location-dependent distance, and latest menu update. The selected sort is retained when location arrives later, across list/map switches, and on return from Bar Detail. Map and list views refer to the same selected product and bar.
4. Bar Detail loads `GET /api/bars/{barId}/menu` and shows the available photos, description, tags, contact/address, operating hours or closure, and published menu. The UI supports a within-menu search, price/size options, current discounts, and availability rules. It distinguishes missing fields or unpublished menus from loading errors, supports retry, and opens a checked single-bar Kakao map or copies the address with feedback. Since Iteration 5 the page has two tabs, the menu and the bar info (`CustomerP18MenuTabs`, mockup 14). The menu is split by the drink type the server gives each line: whiskies and other spirits as shelves of bottle illustrations swiped left and right (the default) or a list, opened at the searched whisky; cocktails as blocks with a glass icon; and food as a list. Sold-out items are marked "품절". The bar info tab shows the hours with the next opening time, and the owner's contact phone when the bar has none and the owner agreed.
5. `CustomerP18Explore` shows the bars in the visible Kakao map bounds and synchronizes selectable markers with a list. Since Iteration 5 `AllBarsRepository` loads every active bar once (`GET /api/search/all-bars`, kept in memory for 60 seconds) and the app filters the map bounds and the nearby radius on the device, so no customer coordinates are sent. Search uses `GET /api/search/bar-names` before the device geocoder for other places. Too-wide, empty, no-place, location-denied and network-error states have separate guidance. Location is optional; the map keeps its camera and selected state when the user returns from details.

**Sign-in (optional)**
- `AuthViewModel` signs in with Google through Credential Manager and Supabase Auth, then synchronizes the account through `GET /api/me`. The session is restored or refreshed by the Supabase SDK. Guest search, map and public bar details do not require a login.
- My Page shows Guest or signed-in account state, handles sign-in cancellation and failure, and checks the signed-in user's Owner relationship before showing the Owner entry. Owner API calls use the Supabase access token; after a `401`, the Owner repository refreshes the session and retries once. It does not obtain a temporary operator token in the normal Owner flow.
- My Page also holds the usage-data switch (`UserPrivacySettings`, Analytics and Crashlytics together), the theme button, and "문제 신고하기", which opens the problem report form in the browser with only the app version and the device model filled in.

**Owner registration and approval**
1. From My Page, the signed-in user opens `OwnerOnboardingScreen` and selects an existing bar claim or a new-bar application. The form collects the business-registration number, representative name and opening date, with optional certificate-photo OCR for prefilling. The applicant reviews and corrects recognized values before verification and submission.
2. The application collects the supported bar information, contact details, and photos as required by the selected path. The applicant also chooses whether customers may see the contact phone when the bar has none (`OwnerPhoneVisibility`). For new bars, the Android adapter stages the chosen cover image privately and can reconnect it to the existing application after an interrupted upload. Retrying a photo upload does not create a second application.
3. Application status remains separate from business-information verification: pending, approved, rejected and canceled are displayed with their available next actions. A successful business check does **not** grant Owner privileges. The management path shows only server-authorized bars after approval.

**Owner bar and menu management**
1. `OwnerManagementHomeScreen` opens the selected approved bar. The Owner screens edit supported public information, tags, photos, normal hours and temporary operating exceptions. The gallery uses server-confirmed add/delete/reorder operations; failed writes must not appear as saved changes. Since Iteration 5 a change to the bar name, address, location, or contact phone is sent as a change request (`OwnerBarBasicInfoScreen`): the screen shows the pending request, which customers do not see until an operator approves it, and lets the owner cancel it or read the reason for a rejection. `OwnerStoreSettingsScreen` hides the bar from customers for a while and shows it again, or closes it, which ends the owner's management.
2. `OwnerManualMenuScreen` lists the menu with a sale switch on each item (`OwnerMenuSwitchList`, mockup 9), filtered by 전체, 판매 중 and 품절, with an undo snackbar after each change and an add button. It supports catalog search or a typed name added without a product, serving sizes and prices, sale discounts, sold-out/restored status, and deliberate destructive actions. The adapter carries the current menu version to the backend and reloads confirmed data after a write. Conflicts and an active import lead to correction, refresh or resume rather than silently discarding unrelated items.
3. The Owner can confirm the freshness of published menu information without changing individual menu items. The Customer preview remains distinct from the Owner editor.

**Photo import, line review, and publishing**
1. `OwnerMenuPhotoSelectionScreen` accepts up to **15 JPEG/PNG images** (10 MB each, 60 MB combined), from the gallery or camera, with order/selection preview and client validation. `ImageUploadPreparer` handles readable content, orientation and resizing. The normal Owner flow uses `partial_update`: it adds reviewed changes without offering full-menu replacement.
2. `LiveOwnerScreenRepository` uses `OwnerRepository` to upload and poll the server import. An active import is reopened instead of duplicated, while processing and failed extraction have separate screens and next actions. The existing input/review Compose models are reused through an in-memory adapter; production user or business data is not written to fixture preferences.
3. `PhotoReviewScreen` displays the extraction summary and, since Iteration 5, only the lines that need a check, with each line's proposed product and option information, using the OCR `sourceBox` when available for photo context. The owner can accept or change a candidate, search the catalog, publish a whisky the catalog does not have without a product, mark a line as not a whisky, correct price/size information, or exclude a line. Decisions are saved on the server as a review draft (spec 5.9); `PendingReviewDraftStore` keeps a private copy on the device until the server confirms each save. Missing or uncertain decisions block publication until resolved.
4. Before publishing, `FinalCheckBoard` shows the reviewed menu as it will be published, one menu board per photo (mockup 12); tapping a line returns to its review card. It replaces the earlier confirmation sheet. The app then sends `reviewVersion` and review decisions, and reports success only after the server applies them. An outdated review is reloaded. The full option lists go in the same request, so no menu edits follow the publish. When whiskies were published without a product, the app says they appear in search after an operator's check.

#### Configuration & Errors

- The backend URL is a build setting (`-PBOTTLEMAP_API_BASE_URL=...`). Debug builds default to the emulator's host address and release builds to an intentionally invalid placeholder unless configured. Kakao native key, Supabase URL/publishable key and Google web client ID are build settings, not committed credentials. `BOTTLEMAP_RELEASE_CHANNEL` (`dev`, `alpha`, `beta`, or `release`) becomes the `release_channel` user property, and `android/versioning.gradle.kts` gives every build a higher `versionCode`, so a release always installs over the previous one. Firebase is compiled in only for a release build with `google-services.json`; debug builds and CI use a no-op telemetry implementation.
- `ApiClient` maps HTTP failures to `BottleMapApiException` with backend error codes and maps connectivity failures to `NETWORK_ERROR`. Screens retain user input or the last confirmed data and show actionable recovery. Owner session changes clear stale Owner snapshots; failed writes do not update public data optimistically. Debug HTTP logging omits location-bearing nearby/map URLs.
- Android CI runs lint, local JUnit 4 tests with a JaCoCo report, and **one** debug APK build. A separate GitHub Actions workflow runs Compose UI instrumentation on an API 35 emulator on pull requests and produces instrumentation JaCoCo coverage; both test paths enforce the expected test inventory and skip policy. These checks do not by themselves prove live-server or physical-device integration.

### 2.2 Backend Design

The backend is a Python 3.12+ **FastAPI** service backed by PostgreSQL through SQLAlchemy 2. It runs as a single Uvicorn process that handles HTTP requests from the Android app, the owner web, and the operator web dashboard (whose static files it also serves at `/owner/` and `/admin`): it validates input, reads and writes the database, and stores menu and bar photos.

Menu import processing (extraction, matching, and the draft menu diff) is slow and calls external AI services (CLOVA OCR, OpenRouter, and Gemini), so it is kept out of the HTTP request path. The upload request schedules it as a FastAPI background task in the same process and returns right away (see [2.5 Menu Import Pipeline](#25-menu-import-pipeline)). Processing is one function that the API only schedules, so it can later move to a separate worker or a job queue without changing the pipeline.

#### Layered Structure

![Backend layers](docs/images/design/backend-layers.drawio.svg)

| Layer | Responsibility | Rule |
|---|---|---|
| API | HTTP routing, request/response validation, token verification (Supabase or temporary login) and permissions from the database, choosing adapters by configuration, one request-log line per request (route template, status, duration) | Contains no business rules: a route parses the request, calls a service, and returns a schema. Converts between camelCase JSON and internal objects. |
| Service | Business logic: menu upload and processing, draft diff, review validation, publishing, review drafts, operator menu item checks, search and popular whiskies, owner applications and approval with daily check limits, bar information, photos and hours, owner menu editing; Iteration 5: bar change requests and their approval, closing and reopening a bar, contact phone consent, menu categories, the daily menu photo limits, and notices to operators | Owns transaction boundaries. Takes plain arguments (session, storage, extractor) and raises `ApiError` instead of reading HTTP objects; only `start_processing` uses FastAPI, to schedule the background task. |
| Matching & extraction | Name normalization, product resolution against the catalog (exact alias, rules S1–S3, the LLM matching layer and embedding candidates, linking guards, and rematching of renamed lines), and the extraction module (Gemini alone or CLOVA OCR + Gemini, with prompt v1 or v2; since Iteration 5, CLOVA OCR + OpenRouter with a fallback route, prompt v2.2 with menu categories, and the facing-page guard) | No database writes. Matching reads the catalog through a small `CatalogLookup` interface (database or in-memory), so the same code runs in the API, scripts, and evaluations. |
| Data | ORM models and database sessions | Mirrors the logical schema in [2.3 Data Model](#23-data-model); schema changes go through Alembic. |
| Adapters | External providers: photo storage, AI extraction (Gemini, or OpenRouter since Iteration 5), the matching LLM, certificate OCR, embeddings, the NTS business check, Supabase signing keys, and the Discord notice to operators | Hidden behind small interfaces (`MenuExtractor`, `ImageStorage`, `MatchingLLM`, `ToolLLM`, `CertificateOcr`, `EmbeddingProvider`, `BusinessVerifier`, `AdminNotifier`) so providers can be replaced and faked in tests. The signing keys are cached for ten minutes, and refetches are at least 30 seconds apart. |

#### Package Layout

```text
backend/
├── alembic/                  # Migrations
├── ci/                       # test_policy.json and check_test_report.py: fail on deleted or skipped tests
├── app/
│   ├── main.py               # FastAPI app; checks extractor, storage, matching and Supabase settings at start-up;
│   │                         #   resumes interrupted imports; access-log filter and request log; mounts /admin, /owner and /privacy
│   ├── web_pages.py          # What /admin and /owner share: Content-Security-Policy and config.js with public settings
│   ├── admin/                # Operator web dashboard: static page served at /admin
│   ├── owner_web/            # Serves the owner web build (OWNER_WEB_DIR) at /owner
│   ├── privacy/              # The privacy policy, a static page at /privacy
│   ├── api/
│   │   ├── router.py         # Collects all route modules
│   │   ├── deps.py           # Picks the extractor, image storage, matching LLM, certificate OCR and NTS verifier from settings
│   │   └── routes/
│   │       ├── health.py         # GET /health (status and running commit), GET /health/ready (database check)
│   │       ├── auth.py           # POST /api/auth/temp-login (temporary login for development)
│   │       ├── users.py          # GET/PATCH /api/me, GET /api/me/bars
│   │       ├── bars.py           # Bar detail and update, owner removal, operating exception, owner menu edits,
│   │       │                     #   sold-out and confirm, bar photos; public bar menu; upload history;
│   │       │                     #   close (owner or operator) and reopen (operator)
│   │       ├── bar_change_requests.py  # Owner change requests (name, address, location, phone): create, list,
│   │       │                          #   cancel, dismiss; operator list, approve, reject
│   │       ├── bar_photos.py     # Public bar photo files and thumbnails
│   │       ├── owner_applications.py  # Apply, business pre-check, cover/menu photos, cancel; operator list,
│   │       │                          #   approve, reject, re-check
│   │       ├── business_certificate.py  # Certificate OCR prefill
│   │       ├── menu_imports.py   # Upload, status and review data, review draft, review-and-apply, cancel
│   │       ├── menu_checks.py    # Operator menu item checks: list and resolve
│   │       ├── request_limits.py # Operator reset of the daily NTS check and certificate OCR counts
│   │       ├── catalog.py        # Brand/product search for reviewers (operators and owners)
│   │       ├── search.py         # Public search: products, popular whiskies, nearby bars, map area, all bars, bar names
│   │       └── media.py          # Photo files for local development storage
│   ├── schemas/              # Pydantic request/response models (camelCase)
│   ├── core/
│   │   ├── config.py         # Database URL and SSL mode from environment variables
│   │   ├── errors.py         # Common error format and handlers
│   │   ├── security.py       # Token checks (Supabase or temporary), get_current_user, require_operator
│   │   ├── auth_config.py    # Supabase URL, audience and allowed algorithms
│   │   ├── tokens.py         # Temporary-login token issuer and lifetime
│   │   ├── access_log.py     # Removes location parameters from the access log
│   │   ├── request_log.py    # One line per request: method, route template, status, duration (no query or body)
│   │   ├── business_number.py  # Business registration number format and check digit
│   │   ├── business_number_crypto.py  # Encryption and lookup hash of stored business registration numbers
│   │   ├── normalize.py      # Name normalization shared by matching and search
│   │   ├── pagination.py     # Cursor encoding for list APIs
│   │   └── version.py        # Running commit reported by /health
│   ├── db/                   # DeclarativeBase, engine and sessions
│   ├── models/               # ORM models: user, bar, bar_change_request, catalog, menu, menu_check, menu_import, owner, search_count
│   ├── services/             # Business logic: upload, processing, draft diff, review, publish, search, popular whiskies,
│   │                         #   nearby and map bars, bars, owner applications and approval, business check,
│   │                         #   bar photos, hours and exceptions, owner menu edits, review drafts, menu item checks,
│   │                         #   request limits, users; bar change requests, bar closure, customer phone, menu types,
│   │                         #   the OpenRouter daily photo budget, notices to operators
│   ├── matching/             # Product resolution against the catalog: exact alias, rules S1–S3, LLM matching layer (M3a or tool calling), embedding candidates,
│   │                         #   linking guards, rematching of renamed lines, reviewer pick check
│   ├── extraction/           # Extraction with Gemini or CLOVA OCR + Gemini: prompts (v1, v2, v2.1, v2.2), output schema, validation;
│   │                         #   the OpenRouter route with fallbacks and a circuit breaker (routed, openrouter), facing-page guard;
│   │                         #   PDF pages (not yet connected to upload)
│   └── adapters/             # MenuExtractor (mock, Gemini, hybrid, OpenRouter), AdminNotifier (Discord), matching LLM (Gemini), certificate OCR (CLOVA), TF-IDF embeddings, NTS check, ImageStorage (local, S3), Supabase signing keys
├── scripts/                  # Catalog and menu seeding, alias maintenance and evaluation, demo reset, OpenAPI export,
│                             #   business number key rotation, UAT inputs, request log summary (request_stats.py)
├── loadtest/                 # k6 load test of the public search APIs
├── tests/                    # pytest suite (PostgreSQL test database)
└── deploy/                   # systemd service, watchdog service and timer, Caddyfile, deploy.sh, seed.sh, owner-web-upload.sh,
                              #   production env template
```

#### Class Diagram

Service logic is written as Python modules of functions, and the database tables are covered by the ER diagram in [2.3 Data Model](#23-data-model). The diagrams below therefore show the classes that matter outside the database: the interfaces that keep external providers replaceable, and the data structures passed between extraction, matching, and review.

**Interfaces and implementations.** Settings pick the implementation (`MENU_EXTRACTOR` (`mock`, `gemini`, `openrouter`, or `off`) and `EXTRACTION_MODE` for the extractor, `IMAGE_STORAGE` for photo storage); `CatalogLookup` is chosen by the caller (`DbCatalog` in the API, `InMemoryCatalog` in scripts and evaluation); tests replace the signing keys with keys held in memory. The matching LLM (`MATCHING_LLM_ENABLED`, `MATCHING_LLM_MODE`), the embedding provider (`EMBEDDING_ENABLED`), the certificate OCR (`CLOVA_OCR_*`) the NTS verifier (`NTS_SERVICE_KEY`) and the Discord notifier (`DISCORD_ADMIN_WEBHOOK_URL`) are used only when their settings are present.

```mermaid
classDiagram
    direction LR
    class MenuExtractor {
        << interface >>
        +approach
        +provider
        +model_name
        +pipeline_version
        +extract(image, content_type, filename) ExtractionResult
    }
    class MockMenuExtractor {
        fixed results by file name
    }
    class GeminiMenuExtractor {
        +settings: ExtractionSettings
    }
    class HybridMenuExtractor {
        +settings: ExtractionSettings
        CLOVA OCR, then Gemini
    }
    class OpenRouterMenuExtractor {
        +route: RouteSettings
        CLOVA OCR, then OpenRouter models, then Gemini
    }
    class AdminNotifier {
        << interface >>
        +send(text)
    }
    class DiscordAdminNotifier {
        +webhook_url: str
    }
    class ImageStorage {
        << interface >>
        +save(key, data, content_type)
        +read(key) bytes
        +delete(key)
        +url(key) tuple
    }
    class LocalImageStorage {
        +root: Path
    }
    class S3ImageStorage {
        +bucket: str
        +url_ttl: timedelta
    }
    class CatalogLookup {
        << interface >>
        +find_product_ids_by_alias(normalized_alias) list~UUID~
        +get_product(product_id) ProductInfo
        +get_normalized_aliases(product_id) list~str~
        +find_brand_ids_by_alias(normalized_alias) list~UUID~
        +get_brand_product_ids(brand_id) list~UUID~
        +list_normalized_aliases() list
        +list_normalized_brand_aliases() list
    }
    class DbCatalog {
        -session: Session
    }
    class InMemoryCatalog {
        +from_seed(path)$ InMemoryCatalog
    }
    class SigningKeyProvider {
        << interface >>
        +get_signing_key(kid) PyJWK
    }
    class JwksSigningKeyProvider {
        Supabase JWKS, cached 10 min
    }
    class CertificateOcr {
        << interface >>
        +prepare(image, content_type) PreparedImage
        +read_lines(image) list~OcrLine~
    }
    class ClovaCertificateOcr {
        CLOVA OCR
    }
    class BusinessVerifier {
        << interface >>
        +verify(business_registration_number, representative_name, opening_date) BusinessCheck
    }
    class NtsBusinessVerifier {
        NTS business status API
    }
    class MatchingLLM {
        << interface >>
        +generate_json(prompt, payload, response_schema) str
    }
    class GeminiMatchingLLM {
        M3a mode
    }
    class ToolLLM {
        << interface >>
        +step(system, history, tools) dict
    }
    class GeminiToolLLM {
        tool-calling mode
    }
    class EmbeddingProvider {
        << interface >>
        +build_index(texts) TextIndex
    }
    class CharTfidfProvider {
        character TF-IDF, no model call
    }
    MenuExtractor <|.. MockMenuExtractor
    MenuExtractor <|.. GeminiMenuExtractor
    MenuExtractor <|.. HybridMenuExtractor
    MenuExtractor <|.. OpenRouterMenuExtractor
    AdminNotifier <|.. DiscordAdminNotifier
    ImageStorage <|.. LocalImageStorage
    ImageStorage <|.. S3ImageStorage
    CatalogLookup <|.. DbCatalog
    CatalogLookup <|.. InMemoryCatalog
    SigningKeyProvider <|.. JwksSigningKeyProvider
    CertificateOcr <|.. ClovaCertificateOcr
    BusinessVerifier <|.. NtsBusinessVerifier
    MatchingLLM <|.. GeminiMatchingLLM
    ToolLLM <|.. GeminiToolLLM
    EmbeddingProvider <|.. CharTfidfProvider
```

The brand and alias-list methods of `CatalogLookup` serve the matching rules S1–S3 (brand + age, edit distance).

**Extraction and matching data.** An extractor returns an `ExtractionResult`, stored as `extracted_items` and `extracted_options`. Each product line is converted to an `ExtractedProduct` and resolved against the catalog with the matching rules; the `ResolutionResult` and its candidates are stored as `resolution_candidates`. A line naming two products of different brands comes back as `multi`, with one result per product in `parts`, and is stored as `ambiguous` with both products as candidates. `Candidate.method` is `alias` for the rules, `llm` for the LLM matching layer, and `embedding` for the embedding candidate step (2.6).

```mermaid
classDiagram
    direction LR
    class ExtractionResult {
        +items: list~ExtractedItemData~
        +raw_output: dict
    }
    class ExtractedItemData {
        +item_order: int
        +raw_text: str
        +line_type: LineType
        +product_name: str
        +brand_text: str
        +age_years: int
        +edition_name: str
        +abv: Decimal
        +confidence: Decimal
        +kind: whisky / other (prompt v2)
    }
    class ExtractedOptionData {
        +option_label: str
        +pour_ml: int
        +price_krw: int
    }
    class ExtractedProduct {
        +product_name: str
        +brand_name: str
        +age_years: int
        +edition_name: str
        +abv: Decimal
    }
    class ResolutionResult {
        +status: exact_match / ambiguous / unmatched / multi
        +proposed_product_id: UUID
        +parts: ResolutionResult list
    }
    class Candidate {
        +product_id: UUID
        +rank: int
        +score: float
        +method: alias / embedding / llm
        +evidence: dict
    }

    ExtractionResult *-- ExtractedItemData : items
    ExtractedItemData *-- ExtractedOptionData : options
    ExtractedItemData ..> ExtractedProduct : product fields
    ExtractedProduct ..> ResolutionResult : resolve_product_staged (rules S1–S3)
    ResolutionResult *-- Candidate : candidates
```

**Review request.** The owner's review comes back as one `ReviewAndApplyRequest` with exactly one decision per extracted line and per proposed menu change. A decision that publishes a line carries the line's final option list, not corrections. `create_product` and `aliasesToAdd` are for operators only; an owner publishes a whisky the catalog does not have with `publish_without_product`.

```mermaid
classDiagram
    direction LR
    class ReviewAndApplyRequest {
        +reviewVersion: int
    }
    class ItemDecision {
        << union by action >>
        +extractedItemId: UUID
        +finalLineType
    }
    class SelectExistingProduct {
        +productId: UUID
        +aliasesToAdd (operators)
    }
    class CreateProduct {
        << operators only >>
        +brand: existing or new
        +product: NewProduct
        +aliases
    }
    class PublishWithoutProduct {
        +kind: whisky / other
    }
    class ConfirmNonProduct
    class Reject
    class ReviewOption {
        +extractedOptionId: UUID or null
        +optionLabel
        +pourMl
        +priceKrw
    }
    class ChangeDecision {
        +changeId: UUID
        +decision: apply / ignore
    }

    ReviewAndApplyRequest *-- ItemDecision : one per extracted line
    ReviewAndApplyRequest *-- ChangeDecision : one per proposed change
    ItemDecision <|-- SelectExistingProduct
    ItemDecision <|-- CreateProduct
    ItemDecision <|-- PublishWithoutProduct
    ItemDecision <|-- ConfirmNonProduct
    ItemDecision <|-- Reject
    SelectExistingProduct *-- ReviewOption : final options
    CreateProduct *-- ReviewOption : final options
    PublishWithoutProduct *-- ReviewOption : final options
```

#### Request Handling

**Authentication** (`core/security.py`)
- `get_current_user` accepts two kinds of Bearer token:
  - Supabase access tokens from Google sign-in, verified with the project's public keys.
  - Temporary-login tokens, only while `TEMP_AUTH_ENABLED` is true.
- A bad or expired token is `401`. If the server cannot check tokens at all (no `SUPABASE_URL`, keys out of reach), protected routes answer `503`, so the app keeps the session and retries.

**Authorization**
- `require_operator` reads the role from `users.user_type` on every request. The token never grants a role.
- Bar management, menu import and review routes call `can_manage_bar` (`services/bar_access.py`): an operator manages every bar, an approved owner only the bar of their current `bar_owners` row, read on every request. Approving owner applications, approving or rejecting bar change requests, reopening a closed bar, menu item checks, resetting the daily check counts, and adding products or aliases to the catalog stay operator-only. Only the owner creates a change request; an operator changes the bar directly.
- Public routes need no token:
  - The search routes (products, popular whiskies, nearby bars, map area, all bars, bar names) and the bar photo files do not read the `Authorization` header.
  - `GET /health`, `GET /health/ready`, and the privacy policy page at `/privacy` are public too.
  - The bar menu accepts an optional token, so the bar's operator or owner also sees an inactive bar and its sold-out items. A token the server cannot check counts as none.

**Database**
- One session per request (`get_session`).
- Background processing opens its own sessions; review submission, owner menu edits, and resolving menu item checks use a `SERIALIZABLE` session.
- The engine is created on first use, so the server and `GET /health` start without a database.

**Adapters**
- Chosen in `api/deps.py` from settings (`MENU_EXTRACTOR`, `EXTRACTION_MODE`, `OPENROUTER_*`, `IMAGE_STORAGE`, `MATCHING_LLM_*`, `EMBEDDING_*`, `SEARCH_SIMILAR_*`, `DISCORD_ADMIN_WEBHOOK_URL`). With `MENU_EXTRACTOR=off` a new menu photo upload answers `503 MENU_IMPORT_DISABLED` and stores nothing.
- Checked at start-up with the Supabase settings, so a wrong setting stops the server instead of failing the first request. The certificate OCR and the NTS verifier are optional and read on each request: without their settings, the OCR answers `503 OCR_UNAVAILABLE` and applications are accepted with the check `unavailable`.
- Replaced with fakes in tests.

**Errors**
- One format: `{"error": {"code", "message", "details", "fieldErrors"}}`. Services raise `ApiError` with a status and a code such as `BAR_NOT_FOUND`.
- Invalid requests are `422 VALIDATION_FAILED`, with one `fieldErrors` entry per field (for example `itemDecisions[0].optionDecisions[1].correctedPriceKrw`).
- A body that is not valid JSON is `400 INVALID_REQUEST`.
- The NTS check and the certificate OCR have daily limits per account; beyond them the request is `429 RATE_LIMITED`. An operator can reset the counts. Menu photo uploads have a daily limit per account too (30 photos, `429 RATE_LIMITED`), and photos over the server's daily OpenRouter budget are read by the Gemini model instead.
- `401`, `403`, and `404` from authentication or routing become `UNAUTHENTICATED`, `FORBIDDEN`, and `NOT_FOUND`.
- Any unexpected exception is `500 INTERNAL_ERROR` with no internal details; the traceback goes only to the server log.

**Logging**
- The access log drops location parameters (`lat`, `lng`, and the map area) and keeps the rest of the query.
- The request log (`core/request_log.py`) writes one line per request with the method, the route template, the status, and the duration in ms, never the IDs, the query, or the body; `scripts/request_stats.py` summarizes p50, p95, and 5xx from journald.
- A failed Discord notice is logged and does not fail the request.

**Configuration**
- Environment variables: `POSTGRES_*`, `IMAGE_STORAGE` and `S3_*`, `MENU_EXTRACTOR` and `EXTRACTION_*`, the Gemini and CLOVA OCR settings, `SUPABASE_*`, `TEMP_AUTH_*`, `MATCHING_LLM_*`, `EMBEDDING_*`, `SEARCH_SIMILAR_*`, `NTS_SERVICE_KEY`, `BUSINESS_NUMBER_ENCRYPTION_KEYS` and `BUSINESS_NUMBER_HMAC_KEY`, `KAKAO_JAVASCRIPT_KEY` for the web pages, `OWNER_WEB_DIR` for the owner web build, and since Iteration 5 `OPENROUTER_*` and `DISCORD_ADMIN_WEBHOOK_URL`.
- Local values live in an ignored `backend/.env`; on the server, systemd loads the same file. Secrets are never committed.

### 2.3 Data Model

BottleMap stores all service data in a single **PostgreSQL 18** database (local development, CI, and AWS RDS). The schema is defined by the SQLAlchemy models in `app/models` and applied through Alembic migrations, which create the users, bar and catalog, menu board, and menu import tables, in Iteration 3 the owner application, bar profile (hours, operating exceptions, photos), and search count tables, in Iteration 4 the menu item check tables, and in Iteration 5 the bar change request table and the columns for bar closure, phone consent, and menu categories.

General conventions:

- Primary keys are `uuid`. In the current implementation, IDs are generated by the application (`uuid4`); seeded catalog and bar rows use UUIDv5 ids derived from fixed keys, so loading the seed again updates the same rows.
- Timestamps are `timestamptz` and stored in UTC.
- Enumerated values use native PostgreSQL `ENUM` types.
- Prices are stored as integer KRW (`price_krw`), and pour sizes as integer milliliters (`pour_ml`).
- Rows that carry history (bars, products, imports, images, AI results, owner applications, revoked ownerships) are deactivated or retained rather than physically deleted. The exceptions hold no history: a deleted bar photo, the photos of a rejected or canceled application, and a replaced operating exception are deleted, and search counts are deleted after 90 days (unmatched queries after 30).

The schema is divided into five table groups:

| Group | Tables | Purpose |
|---|---|---|
| Accounts and Bars | `users`, `bars`, `bar_weekly_hours`, `bar_operating_exceptions`, `bar_photos`, `bar_owner_applications`, `bar_owner_application_menu_images`, `bar_owners`, `bar_change_requests` | Who uses the service, which bars are registered with their hours and photos, who owns each bar, and the owners' changes waiting for an operator |
| Product Catalog | `brands`, `brand_aliases`, `products`, `product_aliases` | Canonical whisky products shared by all bars, and their Korean/English spellings |
| Published Menus | `bar_menu_items`, `menu_boards`, `menu_board_entries`, `menu_entry_options`, `menu_item_checks`, `menu_item_check_reasons` | The menu each bar currently shows to customers, and the operator checks on its items |
| AI Menu Import | `menu_imports`, `menu_images`, `extraction_runs`, `extracted_items`, `extracted_options`, `resolution_candidates`, `menu_import_changes` | A menu-photo upload, its AI extraction and matching results, and the review by an operator or the bar's owner |
| Search Counts | `product_search_counts`, `unmatched_search_queries` | Daily counts of customer searches, for the popular-whisky list and for finding products the catalog is missing |

Evaluation data for AI quality (hand-labeled menu photos and their expected items) is kept as files in the repository.

#### ER Diagram

**Overview.** The diagram below shows how the four groups depend on each other. Each arrow is labeled with the foreign key that crosses the group boundary.

```mermaid
flowchart LR
    AB["Accounts and Bars<br/>users, bars, hours, exceptions,<br/>photos, owner applications, owners,<br/>change requests"]
    PC["Product Catalog<br/>brands, products, aliases"]
    PM["Published Menus<br/>bar_menu_items, menu_boards,<br/>entries, options, menu item checks"]
    AI["AI Menu Import<br/>menu_imports, images, runs,<br/>extracted items/options,<br/>candidates, changes"]
    SC["Search Counts<br/>product_search_counts,<br/>unmatched_search_queries"]

    PM -->|"bar_menu_items.bar_id<br/>menu_boards.bar_id"| AB
    PM -->|"bar_menu_items.product_id<br/>menu_item_checks.resolved_product_id"| PC
    AI -->|"menu_imports.bar_id"| AB
    AI -->|"selected_product_id<br/>resolution_candidates.product_id"| PC
    PC -->|"products.created_from_extracted_item_id"| AI
    PM -->|"menu_boards.last_import_id<br/>source_extracted_option_id<br/>menu_item_check_reasons.source_*"| AI
    AI -->|"menu_import_changes.bar_menu_item_id"| PM
    PM -->|"menu_boards.confirmed_by_user_id<br/>menu_item_checks.resolved_by_user_id"| AB
```

`product_search_counts.product_id` has no foreign key, so the counts survive catalog changes; the Search Counts group links to no other table.

In the group diagrams below, a table from another group is drawn with its `id` only.

**Accounts and Bars**

```mermaid
erDiagram
    users ||--o{ bar_owner_applications : "applies"
    bars |o--o{ bar_owner_applications : "claimed or created by"
    bar_owner_applications ||--o{ bar_owner_application_menu_images : "attaches"
    bar_owner_applications ||--o| bar_owners : "approved as"
    users ||--o{ bar_owners : "owns"
    bars ||--o{ bar_owners : "owned by"
    bars ||--o{ bar_weekly_hours : "opens"
    bars ||--o| bar_operating_exceptions : "overridden by"
    bars ||--o{ bar_photos : "shows"
    bars ||--o{ bar_change_requests : "changed by"
    users ||--o{ bar_change_requests : "requests"

    users {
        uuid id PK
        varchar auth_subject UK "auth provider subject"
        varchar email UK
        varchar display_name
        user_type user_type "customer | operator"
        timestamptz created_at
        timestamptz updated_at
    }
    bars {
        uuid id PK
        varchar name
        varchar address
        decimal latitude
        decimal longitude
        varchar phone
        boolean phone_public "customers see phone"
        varchar description "one-line introduction"
        smallint default_pour_ml
        varchar_array tags "up to 5"
        bar_status status "active | inactive | closed"
        timestamptz closed_at "set while closed"
        uuid closed_by_user_id FK
        timestamptz created_at
        timestamptz updated_at
    }
    bar_owner_applications {
        uuid id PK
        uuid applicant_user_id FK
        owner_application_type application_type "existing_bar | new_bar"
        uuid bar_id FK "new_bar: set on approval"
        varchar proposed_bar_name "new_bar only"
        varchar proposed_address "new_bar only"
        boolean proposed_phone_public "new_bar only"
        bytea business_registration_number_ciphertext "encrypted"
        bytea business_registration_number_hmac "lookup hash"
        varchar representative_name
        date opening_date
        business_verification_result business_verification_result
        business_status business_status
        varchar contact_phone
        boolean contact_phone_public "shown when the bar has no phone"
        varchar cover_photo_storage_key "new_bar only"
        owner_application_status status
        uuid reviewed_by_user_id FK
        timestamptz created_at
    }
    bar_owner_application_menu_images {
        uuid id PK
        uuid application_id FK
        varchar storage_key
        smallint image_order
        char content_sha256
    }
    bar_owners {
        uuid id PK
        uuid bar_id FK
        uuid user_id FK
        uuid application_id FK,UK
        timestamptz created_at "approved at"
        timestamptz revoked_at
        uuid revoked_by_user_id FK
        boolean ended_by_closure
        timestamptz closure_card_hidden_at
    }
    bar_weekly_hours {
        uuid bar_id PK,FK
        smallint day_of_week PK "1 = Monday .. 7 = Sunday"
        boolean is_closed
        time open_time
        time close_time
    }
    bar_operating_exceptions {
        uuid id PK
        uuid bar_id FK,UK
        operating_exception_kind kind
        date start_date
        date end_date
        time open_time "custom_hours only"
        time close_time "custom_hours only"
        varchar note
    }
    bar_photos {
        uuid id PK
        uuid bar_id FK
        varchar storage_key
        varchar thumbnail_storage_key
        char content_sha256
        smallint sort_order "1 = cover"
        uuid uploaded_by_user_id FK
    }
    bar_change_requests {
        uuid id PK
        uuid bar_id FK
        uuid requested_by_user_id FK
        varchar name "null when not requested"
        varchar address
        decimal latitude
        decimal longitude
        boolean phone_requested
        varchar phone
        bar_change_request_status status "pending | approved | rejected | canceled"
        varchar rejection_reason
        uuid reviewed_by_user_id FK
        timestamptz dismissed_at
        timestamptz created_at
    }
```

Being a bar owner is not a user type: an operator's approval of a `bar_owner_applications` row creates a `bar_owners` row, and the row whose `revoked_at` is null is the bar's current owner. Approving a `new_bar` application also creates the `bars` row and moves the cover photo to it as the first `bar_photos` row.

**Product Catalog**

```mermaid
erDiagram
    brands ||--o{ brand_aliases : "has"
    brands ||--o{ products : "has"
    products ||--o{ product_aliases : "has"
    extracted_items |o--o{ products : "created from"

    brands {
        uuid id PK
        varchar canonical_name UK
        timestamptz created_at
        timestamptz updated_at
    }
    brand_aliases {
        uuid id PK
        uuid brand_id FK
        varchar alias_text
        varchar normalized_alias
        varchar language_code
        timestamptz created_at
    }
    products {
        uuid id PK
        varchar category "default whisky"
        varchar display_name
        uuid brand_id FK
        smallint age_years "null if no age statement"
        varchar edition_name
        decimal abv
        boolean is_active
        uuid created_from_extracted_item_id FK
        timestamptz created_at
        timestamptz updated_at
    }
    product_aliases {
        uuid id PK
        uuid product_id FK
        varchar alias_text
        varchar normalized_alias
        varchar language_code
        boolean is_searchable
        timestamptz created_at
    }
    extracted_items {
        uuid id PK
    }
```

**Published Menus**

```mermaid
erDiagram
    bars ||--o{ bar_menu_items : "has served"
    products ||--o{ bar_menu_items : "served as"
    bars ||--o| menu_boards : "shows"
    menu_boards ||--o{ menu_board_entries : "contains"
    bar_menu_items ||--o{ menu_board_entries : "listed as"
    menu_board_entries ||--|{ menu_entry_options : "sold as"
    menu_imports |o--o{ menu_boards : "last applied"
    extracted_options |o--o{ menu_entry_options : "source of"
    users |o--o{ menu_boards : "confirmed by"
    bar_menu_items ||--o{ menu_item_checks : "checked by"
    menu_item_checks ||--|{ menu_item_check_reasons : "has"
    products |o--o{ menu_item_checks : "linked to"
    users |o--o{ menu_item_checks : "resolved by"
    extracted_items |o--o{ menu_item_check_reasons : "source of"

    bar_menu_items {
        uuid id PK
        uuid bar_id FK
        uuid product_id FK "null without a product"
        menu_item_kind kind "whisky | other"
        text name_key "only without a product"
        varchar menu_category "spirit | beer | wine | sake | cocktail | food"
        varchar menu_subtype "spirit only"
        varchar glass "cocktail only"
        timestamptz sold_out_at "null when on sale"
        timestamptz created_at
    }
    menu_item_checks {
        uuid id PK
        uuid bar_id FK
        uuid bar_menu_item_id FK
        varchar display_name
        menu_item_check_status status "open | resolved | dismissed"
        jsonb discarded_options
        menu_item_check_resolution resolution
        uuid resolved_product_id FK
        uuid resolved_by_user_id FK
        timestamptz resolved_at
        timestamptz created_at
    }
    menu_item_check_reasons {
        uuid id PK
        uuid check_id FK
        menu_item_check_reason reason
        uuid source_menu_import_id FK
        uuid source_extracted_item_id FK
        timestamptz added_at
    }
    menu_boards {
        uuid id PK
        uuid bar_id FK "unique"
        uuid last_import_id FK
        int version "for edit conflicts"
        timestamptz published_at "menu update date"
        timestamptz confirmed_at "menu confirmed accurate"
        uuid confirmed_by_user_id FK
    }
    menu_board_entries {
        uuid id PK
        uuid menu_board_id FK
        uuid bar_menu_item_id FK
        varchar display_name "name as written on the menu"
        int sort_order
        timestamptz created_at
    }
    menu_entry_options {
        uuid id PK
        uuid menu_board_entry_id FK
        uuid source_extracted_option_id FK
        varchar option_label
        smallint pour_ml
        int price_krw "list price"
        int discount_price_krw
        timestamptz discount_starts_at
        timestamptz discount_ends_at
        smallint sort_order
        timestamptz created_at
    }
    bars {
        uuid id PK
    }
    users {
        uuid id PK
    }
    products {
        uuid id PK
    }
    menu_imports {
        uuid id PK
    }
    extracted_options {
        uuid id PK
    }
    extracted_items {
        uuid id PK
    }
```

**AI Menu Import**

```mermaid
erDiagram
    bars ||--o{ menu_imports : "has"
    menu_imports ||--|{ menu_images : "contains"
    menu_images ||--|| extraction_runs : "processed by"
    extraction_runs ||--o{ extracted_items : "produces"
    extracted_items ||--o{ extracted_options : "has"
    extracted_items ||--o{ resolution_candidates : "has"
    products ||--o{ resolution_candidates : "proposed as"
    products |o--o{ extracted_items : "selected for"
    menu_imports ||--o{ menu_import_changes : "has"
    extracted_items |o--o{ menu_import_changes : "adds/updates"
    bar_menu_items |o--o{ menu_import_changes : "updates/removes"

    menu_imports {
        uuid id PK
        varchar idempotency_key UK
        varchar request_fingerprint "SHA-256 of request"
        uuid bar_id FK
        import_mode mode "full_replace | partial_update"
        import_status status
        int review_version
        json review_draft "saved review in progress"
        int review_draft_version
        int review_draft_review_version
        timestamptz review_draft_saved_at
        uuid review_draft_saved_by_user_id FK
        text owner_note
        timestamptz review_confirmed_at
        smallint recovery_count "resumes after a restart"
        timestamptz created_at
        timestamptz completed_at
    }
    menu_images {
        uuid id PK
        uuid menu_import_id FK
        varchar storage_key "object-storage key"
        varchar original_filename
        smallint image_order
        timestamptz uploaded_at
    }
    extraction_runs {
        uuid id PK
        uuid menu_image_id FK "unique"
        extraction_approach approach "ocr_llm | vision_llm"
        varchar provider
        varchar model_name
        varchar pipeline_version
        pipeline_status status
        json raw_output
        timestamptz started_at
        timestamptz completed_at
        timestamptz created_at
    }
    extracted_items {
        uuid id PK
        uuid extraction_run_id FK
        smallint item_order
        text raw_text
        extracted_line_type extracted_line_type "AI's first classification"
        extracted_line_type corrected_line_type "reviewer's change"
        menu_item_kind extracted_kind "AI's kind of a product line"
        menu_item_kind corrected_kind "reviewer's change"
        varchar extracted_menu_category "non-whisky lines"
        varchar extracted_menu_subtype
        varchar extracted_glass
        varchar extracted_product_name
        varchar extracted_brand_name
        smallint extracted_age_years
        varchar extracted_edition_name
        decimal extracted_abv
        decimal extraction_confidence
        resolution_status initial_resolution_status
        uuid selected_product_id FK
        match_method selected_match_method
        decimal match_confidence
        review_status review_status
        varchar corrected_product_name
        timestamptz reviewed_at
    }
    extracted_options {
        uuid id PK
        uuid extracted_item_id FK
        smallint option_order
        varchar extracted_option_label
        int extracted_price_krw
        smallint extracted_pour_ml
        varchar corrected_option_label
        int corrected_price_krw
        smallint corrected_pour_ml
    }
    resolution_candidates {
        uuid id PK
        uuid extracted_item_id FK
        uuid product_id FK
        smallint candidate_rank
        decimal score
        match_method method
        json evidence
        timestamptz created_at
    }
    menu_import_changes {
        uuid id PK
        uuid menu_import_id FK
        menu_change_type change_type "add | update | remove"
        uuid bar_menu_item_id FK
        uuid extracted_item_id FK
        menu_change_decision decision "pending | apply | ignore"
        timestamptz reviewed_at
    }
    bars {
        uuid id PK
    }
    products {
        uuid id PK
    }
    bar_menu_items {
        uuid id PK
    }
```

#### Table Groups & Key Tables

**Accounts and Bars**

| Table | Role | Key design points |
|---|---|---|
| `users` | A logged-in account | Authentication is delegated to an external provider; `auth_subject` stores the provider's user ID, and no password is stored. `user_type` is `customer` or `operator`. Customers can search anonymously, so anonymous users have no row. The first `GET /api/me` creates the row (`customer` for a Supabase user); the role is read from this row on every request. |
| `bars` | A registered bar | `latitude`/`longitude` (WGS84, checked to -90..90 and -180..180) place the bar on the map and give the distance in search and nearby bars. Bars are never physically deleted; `status = inactive` hides them while keeping their import history. Since Iteration 5 `status = closed` marks a bar closed for good: `closed_at` and `closed_by_user_id` are set exactly while it is closed, the bar has no owner, and only an operator reopens it (as `inactive`). `phone_public` decides whether customers see `phone`. A bar is created by approving a `new_bar` application or by the seed scripts. `description`, `default_pour_ml` and up to five `tags` are set by the owner or an operator; tags are not used by search. |
| `bar_weekly_hours` | One weekday's regular hours | One shift per weekday in Seoul local time; a `close_time` earlier than `open_time` ends the next day. A weekday without a row has no information, which differs from `is_closed`. Saving replaces all rows of the bar. |
| `bar_operating_exceptions` | Closed today, today's hours changed, or a vacation | At most one per bar; a new one replaces it. It overrides the regular hours of the dates it covers. The API returns it through the day after `end_date` (for the early-morning status) and hides it after that; no job deletes it. |
| `bar_photos` | One gallery photo of a bar | At most 15 per bar, `sort_order = 1` is the cover. Stored as a re-encoded JPEG without metadata plus a 480 px thumbnail; `content_sha256` of the upload keeps the same photo from being added twice. |
| `bar_owner_applications` | A user's request to own an existing bar or register a new one | Holds the business registration number (encrypted, with a keyed hash to find other applications with the same number), representative name and opening date with the latest NTS result; a `not_matched` result creates no row. Only `pending` can be approved, rejected or canceled. Business details and the contact phone are visible only to the applicant and operators, except that customers see the contact phone of an approved bar without a phone when the applicant agreed (`contact_phone_public`, false for applications made before the consent existed). `proposed_phone_public` carries a `new_bar` applicant's choice for the bar phone to the bar on approval. Certificate photos read by OCR are not stored. |
| `bar_owner_application_menu_images` | A menu photo attached to an application | Each upload replaces the set. On approval a menu import is created from them and points to the same files. |
| `bar_owners` | The approved owner of a bar | Created on approval; at most one current owner (`revoked_at` null) per bar, while a user may own several bars. Revoking keeps the row. Ownership does not change `users.user_type`. When a bar is closed its ownership ends with `ended_by_closure`, and the former owner can hide the closed-bar card (`closure_card_hidden_at`). |
| `bar_change_requests` | An owner's request to change the bar name, address, location, or phone (Iteration 5) | Applied only when an operator approves it. Only the requested values are stored and the rest are null; a new address always comes with its coordinates, and `phone_requested` with a null `phone` asks to remove the phone. At most one `pending` request per bar. The owner can cancel a pending request and hide (`dismissed_at`) a rejected or canceled one. |

**Product Catalog**

| Table | Role | Key design points |
|---|---|---|
| `brands` | A brand shared by many products (e.g. Deanston) | `canonical_name` is unique and is also stored as an alias. |
| `brand_aliases` | Spellings of a brand (`Deanston`, `딘스톤`) | Used to narrow matching candidates to one brand, and to resolve brand-only search queries. |
| `products` | One canonical bottle shared by all bars (e.g. Deanston 12) | Identity is brand + `age_years` + `edition_name`, not `display_name`. Products with different ages or editions are never merged. `created_from_extracted_item_id` records the menu line that triggered a product an operator created during review. |
| `product_aliases` | Full-name spellings of a product (`딘스톤 12년`, `Deanston 12YO`) | The main lookup table for both entity resolution and customer search. `normalized_alias` is generated by the backend's normalization function, never by the client or AI. It is intentionally **not** globally unique, so an ambiguous spelling produces several candidates instead of an automatic merge. `is_searchable = false` keeps internal spellings out of customer search. |

**Published Menus**

| Table | Role | Key design points |
|---|---|---|
| `bar_menu_items` | "Bar X has served product Y" | Unique per `(bar_id, product_id)`. An item without a product (`product_id` null) is a whisky waiting for an operator's check or a non-whisky menu (`kind = other`); it is found by its `name_key` within the bar, and customer search does not show it. A row is kept even after the product disappears from the menu, and it is reused when the product returns. `sold_out_at` marks a sold-out item: it stays on the board, and since Iteration 5 customers see it marked as sold out, and search lists its bar after the bars selling it (`includeSoldOut`). `menu_category`, `menu_subtype` and `glass` hold the drink type of a non-whisky item (null for whisky items and when unknown); they are text columns with checks, not enums, so a value can be added without `ALTER TYPE`. |
| `menu_boards` | The bar's current menu | At most one per bar. `published_at` is the menu update date shown to customers. Previous boards are not kept; `version` only counts changes, is incremented by every publish and manual edit, and is checked by manual edits to reject a conflicting change. `confirmed_at` records the owner's "still accurate" confirmation. |
| `menu_board_entries` | One drink on the current menu | An item is on the menu only while an entry links it to the current board; customers see it only while it is also not sold out. `display_name` keeps the name as written on the bar's menu. |
| `menu_entry_options` | One pour size and price of a drink | A drink can have several options (15 ml / ₩8,000, 30 ml / ₩15,000). `pour_ml` is nullable for menus that omit sizes. `source_extracted_option_id` traces the option back to the AI extraction it came from, and is null for an option entered manually. An option may have one time-limited discount (`discount_price_krw` below `price_krw`, applied in `[discount_starts_at, discount_ends_at)`); an ended discount is omitted by the API. |
| `menu_item_checks` | An item an operator has to check | Opened when a whisky is published without a product, a renamed line is linked to another product or loses its link, a chosen product's age or edition differs from the photo, or prices of merged lines conflict. At most one open check per item; a new reason is added to it. The operator links the item, keeps it, or marks it as not a whisky (`resolution`); a check that no longer applies becomes `dismissed`. Options dropped by a merge are kept in `discarded_options`. |
| `menu_item_check_reasons` | One reason of a check | Records the reason and the review line that caused it (null for a manual edit). Reasons stay after the check is closed. |

**AI Menu Import**

| Table | Role | Key design points |
|---|---|---|
| `menu_imports` | One upload submitted by an operator or the bar's owner, or created when an application with menu photos is approved | Holds the mode (`full_replace` or `partial_update`), the processing `status`, and `review_version` for optimistic locking. `review_draft` holds a review in progress, saved with its own `review_draft_version`. `idempotency_key` and `request_fingerprint` prevent duplicate imports when a mobile request is retried. `recovery_count` counts resumes after a server restart; past 3 the import fails instead. |
| `menu_images` | One photo in an upload | Stores an object-storage key, not image bytes. Original images are retained for evaluation and reprocessing. |
| `extraction_runs` | The AI extraction of one image | Exactly one run per image. Retries happen inside one extraction call (up to `EXTRACTION_MAX_ATTEMPTS`, 6 by default); a run that still fails stays `failed`, and so does its import. `raw_output` keeps the full model response. |
| `extracted_items` | One block recognized on the menu | Stores products **and** non-product blocks (section headers, descriptions, unknown). `extracted_line_type`, `extracted_kind` and `initial_resolution_status` preserve the system's first decision and are never overwritten; the reviewer's decision is stored separately (`corrected_line_type`, `corrected_kind`, `selected_product_id`, `review_status`). Since Iteration 5 `extracted_menu_category`, `extracted_menu_subtype` and `extracted_glass` keep what the AI said a non-whisky line is. |
| `extracted_options` | One price/size option of an extracted item | Extracted values and the reviewer's corrections are stored side by side. |
| `resolution_candidates` | A candidate product for an extracted item | At most one row per product per item. Candidates come from the matching rules (exact alias, name variants, brand + age/edition, edit distance) and `method` is `alias`; each rule records what it found in `evidence`, and `evidence.rule` names the rule that found the candidate (`alias`, `S1`, `S2`, `S2b`, `S3`). |
| `menu_import_changes` | One proposed add/update/remove against the current menu | Only the latest draft is kept. Regenerating the draft replaces all rows and increments `menu_imports.review_version`. |

**Search Counts**

| Table | Role | Key design points |
|---|---|---|
| `product_search_counts` | Daily searches per product and source (`input`, `recent`, `popular`) | Counts only searches that resolved to exactly one product. No query text, time, location, user or device is stored. Ranks the popular-whisky list. |
| `unmatched_search_queries` | Daily count of a normalized query that matched no product | Used to find products the catalog is missing. Queries with `@` or 7 or more consecutive digits are not stored, at most 1,000 new rows per day, and there is no read API. |

**Enum types**

| Enum | Values |
|---|---|
| `user_type` | `customer`, `operator` |
| `bar_status` | `active`, `inactive`, `closed` |
| `import_status` | `uploaded`, `processing`, `ready_for_review`, `applied`, `failed`, `canceled` |
| `import_mode` | `full_replace`, `partial_update` |
| `pipeline_status` | `queued`, `running`, `succeeded`, `failed` |
| `extraction_approach` | `ocr_llm`, `vision_llm` |
| `extracted_line_type` | `product`, `section_header`, `description`, `unknown` |
| `resolution_status` | `exact_match`, `ambiguous`, `unmatched` |
| `review_status` | `pending`, `confirmed`, `corrected`, `rejected` |
| `match_method` | `alias`, `embedding`, `llm`, `manual` |
| `menu_change_type` | `add`, `update`, `remove` |
| `menu_change_decision` | `pending`, `apply`, `ignore` |
| `owner_application_type` | `existing_bar`, `new_bar` |
| `owner_application_status` | `pending`, `approved`, `rejected`, `canceled` |
| `business_verification_result` | `matched`, `not_matched`, `unavailable` |
| `business_status` | `active`, `suspended`, `closed` |
| `operating_exception_kind` | `closed_today`, `custom_hours`, `vacation` |
| `search_source` | `input`, `recent`, `popular` |
| `menu_item_kind` | `whisky`, `other` |
| `menu_item_check_reason` | `unlinked`, `relinked_by_name`, `unlinked_by_name`, `attribute_conflict`, `price_conflict` |
| `menu_item_check_status` | `open`, `resolved`, `dismissed` |
| `menu_item_check_resolution` | `link_existing`, `create_and_link`, `keep`, `mark_as_other` |
| `bar_change_request_status` | `pending`, `approved`, `rejected`, `canceled` |

#### Relationships & Constraints

**Key relationships**

| Parent | Child | Cardinality | Meaning |
|---|---|---|---|
| `brands` | `products` | 1 : N | A brand has products of different ages and editions. |
| `products` | `product_aliases` | 1 : N | A product has many full-name spellings. |
| `bars` + `products` | `bar_menu_items` | N : M | Many bars serve the same product; a bar serves many products. |
| `bars` | `menu_boards` | 1 : 0..1 | A bar has no current menu or exactly one. |
| `menu_boards` | `menu_board_entries` | 1 : N | The current menu lists many drinks. |
| `menu_board_entries` | `menu_entry_options` | 1 : 1..N | Each visible drink has at least one price option. |
| `bars` | `menu_imports` | 1 : N | Uploads accumulate per bar. |
| `menu_imports` | `menu_images` | 1 : N | One upload may contain several photos. |
| `menu_images` | `extraction_runs` | 1 : 1 | One extraction run per photo. |
| `extraction_runs` | `extracted_items` | 1 : N | One photo yields many recognized blocks. |
| `extracted_items` | `extracted_options` | 1 : N | A product line may list several pour sizes. |
| `extracted_items` | `resolution_candidates` | 1 : N | A product line may have several candidate products. |
| `extracted_options` | `menu_entry_options` | 1 : N | A published option traces back to the extracted option it came from. |
| `users` | `bar_owner_applications` | 1 : N | A user may apply for several bars, and again after a rejection. |
| `bar_owner_applications` | `bar_owner_application_menu_images` | 1 : N | An application may attach several menu photos. |
| `bar_owner_applications` | `bar_owners` | 1 : 0..1 | An approved application becomes one ownership. |
| `bars` | `bar_owners` | 1 : N | Ownership history; at most one row is current. |
| `bars` | `bar_weekly_hours` | 1 : 0..7 | One row per weekday with information. |
| `bars` | `bar_operating_exceptions` | 1 : 0..1 | At most one exception at a time. |
| `bars` | `bar_photos` | 1 : 0..15 | Gallery photos in display order. |
| `bar_menu_items` | `menu_item_checks` | 1 : N | Check history; at most one check is open. |
| `menu_item_checks` | `menu_item_check_reasons` | 1 : 1..N | A check has one or more reasons. |
| `bars` | `bar_change_requests` | 1 : N | Change request history; at most one is pending. |

**Unique constraints**

| Table | Unique key | Purpose |
|---|---|---|
| `users` | `auth_subject`, `email` | One BottleMap user per auth-provider account |
| `brands` | `canonical_name` | No duplicate brands |
| `brand_aliases` | `(brand_id, normalized_alias)` | No duplicate spelling within a brand |
| `product_aliases` | `(product_id, normalized_alias)` | No duplicate spelling within a product (not globally unique by design) |
| `bar_menu_items` | `(bar_id, product_id)` | One persistent item per bar and product |
| `menu_boards` | `bar_id` | At most one current menu per bar |
| `menu_board_entries` | `(menu_board_id, bar_menu_item_id)`, `(menu_board_id, sort_order)` | No duplicate drink or position on a menu |
| `menu_entry_options` | `(menu_board_entry_id, sort_order)` | Stable option order |
| `menu_imports` | `idempotency_key` | Retried uploads return the same import |
| `menu_images` | `(menu_import_id, image_order)` | Stable page order |
| `extraction_runs` | `menu_image_id` | One run per image |
| `extracted_items` | `(extraction_run_id, item_order)` | Stable item order |
| `extracted_options` | `(extracted_item_id, option_order)` | Stable option order |
| `resolution_candidates` | `(extracted_item_id, product_id)`, `(extracted_item_id, candidate_rank)` | Each product appears once per item, with a unique rank |
| `bar_owners` | `bar_id` where `revoked_at` is null; `application_id` | At most one current owner per bar; one ownership per application |
| `bar_owner_applications` | `(applicant_user_id, bar_id)` where pending `existing_bar`; `(applicant_user_id, business_registration_number_hmac)` where pending `new_bar` | No duplicate pending application |
| `bar_owner_application_menu_images` | `(application_id, image_order)` | Stable page order |
| `bar_weekly_hours` | `(bar_id, day_of_week)` (primary key) | One shift per weekday |
| `bar_operating_exceptions` | `bar_id` | One exception per bar |
| `bar_photos` | `(bar_id, content_sha256)`, `(bar_id, sort_order)` (deferrable) | No duplicate photo; a reorder can swap positions in one transaction |
| `product_search_counts` | `(search_date, product_id, source)` (primary key) | One counter per day, product and source |
| `unmatched_search_queries` | `(search_date, normalized_query)` (primary key) | One counter per day and query |
| `menu_item_checks` | `bar_menu_item_id` where `status = open` | At most one open check per item |
| `bar_change_requests` | `bar_id` where `status = pending` | At most one pending change request per bar |

**Rules enforced in the database**

- The unique constraints above, `NOT NULL` columns, native enum types, and foreign keys.
- **Bar coordinates:** `CHECK` constraints keep `latitude` within -90..90 and `longitude` within -180..180 (`ck_bars_latitude_range`, `ck_bars_longitude_range`).
- **Bar profile:** `default_pour_ml` is 1..999 and `tags` has at most 5 entries. A weekly-hours row has both times exactly when it is not closed, and the times differ. An operating exception ends on or after its start, and only `custom_hours` has times.
- **Discounts:** `discount_price_krw` is between 1 and `price_krw - 1`, set together with both discount times or all null, and the end is after the start.
- **Owner applications:** the lookup hash of the business registration number is 32 bytes; `new_bar` fields and the cover photo columns are set only for `new_bar`, and the cover photo columns all together; the reviewer and review time are set exactly when approved or rejected, and a rejection reason exactly when rejected.
- **Items without a product:** `name_key` is set exactly when `product_id` is null, and a `kind = other` item has no product.
- **Menu item checks:** a `resolution` is set exactly when the check is `resolved`, and `resolved_at` exactly when it is not `open`; a reason's source import and line are set together.
- **Bar closure and phone:** `closed_at` and `closed_by_user_id` are set exactly when `status = closed`; `proposed_phone_public` is set exactly for `new_bar` applications.
- **Change requests:** at least one value is requested, a new address comes with both coordinates (checked to -90..90 and -180..180), a `phone` is set only with `phone_requested`, and the review, cancel, and rejection columns match the status.
- **Menu types:** `menu_category`, `menu_subtype` and `glass` take only their listed values; a subtype only with `spirit`, a glass only with `cocktail`.
- **Counts:** `menu_boards.version` is at least 1, `menu_imports.recovery_count` and `review_draft_version` at least 0, and each search count at least 1.
- **Delete policy:** foreign keys have no cascade (PostgreSQL's default `NO ACTION`), so a row that history still refers to cannot be deleted.

**Rules enforced by the backend**

- **One unfinished import per bar:** creating an import locks the bar row and rejects the upload with `409 ACTIVE_IMPORT_EXISTS` while another import is `uploaded`, `processing`, or `ready_for_review`.
- **Value ranges** (`price_krw > 0`, positive `pour_ml` and `age_years`, confidence and score between 0 and 1) are checked by the API schemas and the extraction adapter.
- Every visible `menu_board_entries` row has at least one `menu_entry_options` row.
- **Manual menu edits** send the board `version` they were made on and are rejected with a conflict when it has changed, and they lock the bar row; an owner whose ownership was revoked meanwhile is refused.
- **Owner applications:** the business registration number is checked as ten digits with its check digit, then stored only encrypted. The NTS check runs before the row is created, and a `not_matched` result creates none. Approval locks the application and, for a `new_bar` application, creates the bar, the ownership and the cover photo row in one transaction; with menu photos and no unfinished import, it also creates the menu import.
- **Search counts:** old rows are deleted (90 days for product counts, 30 for unmatched queries).
- A `bar_menu_item` on a board belongs to the same bar as the board.
- `normalized_alias` is always produced by the single backend normalization function. When the rule changes, `scripts/renormalize_aliases.py` recomputes every alias row before the new backend is used.
- `initial_resolution_status` is set only for items first classified as `product`, and is never changed by review.
- **Menu item checks:** a whisky item without a product always has an open check. Checks are opened, merged, moved, and dismissed in the same transaction as the menu change that causes them (spec 3.18.1).
- **Review drafts:** a save sends the `review_draft_version` it was based on and is rejected with `409 REVIEW_DRAFT_OUTDATED` when it has changed, so two devices, or an owner and an operator, never overwrite each other's draft.
- Applying a review (catalog creation, extracted-result confirmation, diff recalculation, and menu update) runs in one `SERIALIZABLE` transaction, so customers never see a half-updated menu. Details are in [2.7 Implementation-Level Decisions](#27-implementation-level-decisions).

#### Data Flow Example

This example follows one menu line, **딘스톤 12년 15ml 8.0 / 30ml 15.0**, from upload to customer search. The bar *Gwanak Whisky Bar* does not serve Deanston 12 yet, and the catalog already contains the product.

```mermaid
flowchart LR
    A["1. Catalog<br/>(existing)"] --> B["2. Upload"] --> C["3. Extraction"] --> D["4. Matching"] --> E["5. Draft diff"] --> F["6. Review & apply"] --> G["7. Customer search"]
```

**1. Catalog (existing data)**

| Table | Row |
|---|---|
| `brands` | `Deanston` |
| `brand_aliases` | `Deanston` → `deanston`, `딘스톤` → `딘스톤` |
| `products` | `Deanston 12` (brand = Deanston, `age_years` = 12, `edition_name` = null) |
| `product_aliases` | `Deanston 12` → `deanston12`, `Deanston 12YO` → `deanston12`, `딘스톤 12년` → `딘스톤12` |

**2. Upload** — The operator uploads one photo in `full_replace` mode.

| Table | Row |
|---|---|
| `menu_imports` | `import-001`: `mode = full_replace`, `status = uploaded` → `processing` once queued |
| `menu_images` | `image-001`: `storage_key = menus/bar-001/import-001/page-1.jpg`, `image_order = 1` |
| `extraction_runs` | `run-001`: `status = queued` → `running` → `succeeded`, `raw_output` = full AI response |

**3. Extraction** — The AI returns every block on the page, including headers.

| Table | Row |
|---|---|
| `extracted_items` | `item-006`: `raw_text = 싱글 몰트`, `extracted_line_type = section_header` (no matching) |
| `extracted_items` | `item-007`: `raw_text = 딘스톤 12년 15ml 8.0 / 30ml 15.0`, `extracted_line_type = product`, `extracted_product_name = 딘스톤 12년`, `extracted_brand_name = 딘스톤`, `extracted_age_years = 12`, `review_status = pending` |
| `extracted_options` | `option-001`: 15 ml, ₩8,000 · `option-002`: 30 ml, ₩15,000 (both under `item-007`) |

The rows are shown in the full common item format, as the mock extractor returns it. With Gemini and prompt v1, `raw_text` is the name only, options carry the glass/bottle label, and the section header, brand, and age are not produced (see [2.6](#26-ai-components)).

**4. Matching** — `딘스톤 12년` is normalized to `딘스톤12`, which exactly matches one alias of Deanston 12 with no attribute conflict.

| Table | Row |
|---|---|
| `resolution_candidates` | `item-007` → Deanston 12: `candidate_rank = 1`, `score = 1.0`, `method = alias`, `evidence = {aliasExact: true, rule: alias}` |
| `extracted_items` | `item-007`: `initial_resolution_status = exact_match` |

**5. Draft diff** — The current menu has no Deanston 12, so the draft adds it. Nothing customer-visible changes yet.

| Table | Row |
|---|---|
| `menu_import_changes` | `change-001`: `change_type = add`, `extracted_item_id = item-007`, `decision = pending` |
| `menu_imports` | `review_version = 1`, `status = ready_for_review` |

**6. Review & apply** — The operator accepts the proposal and submits the review. Everything below is written in one transaction.

| Table | Row |
|---|---|
| `extracted_items` | `item-007`: `selected_product_id` = Deanston 12, `selected_match_method = alias`, `match_confidence = 1.0`, `review_status = confirmed` |
| `extracted_items` | `item-006`: `review_status = confirmed` (header kept as a non-product) |
| `menu_import_changes` | `change-001`: `decision = apply` |
| `bar_menu_items` | New row: Gwanak Whisky Bar + Deanston 12 |
| `menu_board_entries` | New row on the bar's current board: `display_name = 딘스톤 12년` |
| `menu_entry_options` | 15 ml / ₩8,000 (`source_extracted_option_id = option-001`), 30 ml / ₩15,000 (`option-002`) |
| `menu_boards` | `published_at` = now, `last_import_id = import-001` |
| `menu_imports` | `status = applied`, `review_confirmed_at` and `completed_at` set |

**7. Customer search** — A customer searches `Deanston 12YO`.

1. The query is normalized to `deanston12` and matches the alias of Deanston 12 in `product_aliases`.
2. `bar_menu_items` gives every bar that has served Deanston 12.
3. Only items linked to an active bar's current `menu_board_entries` are kept.
4. The result shows Gwanak Whisky Bar with both options from `menu_entry_options`, the distance, which the app computes on the device from `bars.latitude`/`longitude` (since Iteration 5 the search request carries no location), and `menu_boards.published_at` as the menu update date.

### 2.4 API Specification

#### Endpoint Summary & Common Rules

Full request and response schemas are in the Swagger UI at `https://bottlemap.o-r.kr/docs`.

| Method | Path | Purpose | Access |
|---|---|---|---|
| GET | `/health` | Server status and the deployed commit hash | Public |
| GET | `/health/ready` | Whether the server can reach the database (`503 DATABASE_UNAVAILABLE` if not); checked by the deploy script, the watchdog and UptimeRobot, not the app | Public |
| POST | `/api/auth/temp-login` | Temporary login for local development (off on the deployed server) | Public |
| GET, PATCH | `/api/me` | Current user (the first call creates the user); change the display name | Signed in |
| GET | `/api/me/bars` | Bars the user owns, and bars whose closure ended their management | Signed in |
| POST | `/api/me/closed-bars/{barId}/hide` | Hide a closed bar's card from the user's bar list | The former owner |
| GET | `/api/search/bars` | Find bars that serve a whisky, by query or `productId`; with `includeSoldOut=true`, bars where it is sold out follow the bars selling it | Public |
| GET | `/api/search/popular-products` | Popular whiskies for the home screen | Public |
| GET | `/api/search/nearby-bars` | Every active bar within a radius of the user | Public |
| GET | `/api/search/map-bars` | Every active bar inside the area shown on the map | Public |
| GET | `/api/search/bar-names` | Find bars by part of their name or address | Public |
| GET | `/api/search/all-bars` | Every active bar, without a location; the app computes nearby bars, distances and the map area on the device | Public |
| GET | `/api/bars/{barId}/menu` | Published menu of a bar; with `includeSoldOut=true`, sold-out items stay in place, marked | Public (inactive bars: operator or owner) |
| GET | `/api/bar-photos/{photoId}`, `.../thumbnail` | Bar photo and thumbnail files | Public |
| POST | `/api/owner-applications/business-certificate-ocr` | Read a business registration certificate photo to prefill the form | Signed in |
| POST | `/api/owner-applications/business-verification` | Check business details with NTS before applying | Signed in |
| POST | `/api/owner-applications` | Apply to own an existing bar or register a new one | Signed in |
| GET | `/api/me/owner-applications` | The user's applications | Signed in |
| GET | `/api/owner-applications/{applicationId}` | One application | Applicant or operator |
| POST | `/api/owner-applications/{applicationId}/cancel` | Cancel a pending application | Applicant |
| PUT | `/api/owner-applications/{applicationId}/menu-photos` | Attach menu photos to a pending application | Applicant |
| PUT, DELETE | `/api/owner-applications/{applicationId}/cover-photo` | Set or remove a new bar's cover photo | Applicant |
| GET | `/api/owner-applications` | Applications to review | Operator |
| POST | `/api/owner-applications/{applicationId}/approve`, `.../reject` | Approve or reject an application | Operator |
| POST | `/api/owner-applications/{applicationId}/verify-business` | Check the business details with NTS again | Operator |
| POST | `/api/request-limits/reset` | Reset today's NTS check, certificate OCR and menu photo counts | Operator |
| GET | `/api/menu-item-checks` | Menu items an operator has to check | Operator |
| POST | `/api/menu-item-checks/{checkId}/resolve` | Link the item to a product, keep it, or mark it as not a whisky | Operator |
| GET | `/api/catalog/brands`, `/api/catalog/products` | Catalog lookup | Operator or owner |
| GET | `/api/bars` | All bars | Operator |
| GET, PATCH | `/api/bars/{barId}` | Bar details with management state; edit name, contact, description, tags, default pour and weekly hours, phone visibility (`phonePublic`) and active or inactive status | Operator or owner (an owner cannot change the name, address, location or phone) |
| POST, GET | `/api/bars/{barId}/change-requests` | Ask to change the name, address, location or phone; list the bar's requests | Owner (an operator only if they own the bar); listing: operator or owner |
| POST | `/api/bar-change-requests/{changeRequestId}/cancel`, `.../dismiss` | Cancel a pending request; hide a rejected or canceled one from the owner's screen | Requester |
| GET | `/api/bar-change-requests` | Change requests to review | Operator |
| POST | `/api/bar-change-requests/{changeRequestId}/approve`, `.../reject` | Approve (applies the new values) or reject with a reason | Operator |
| DELETE | `/api/bars/{barId}/owner` | Revoke the bar's owner, or end one's own management | Operator or owner |
| POST | `/api/bars/{barId}/close` | Close the bar for good; ends the owner's management and hides the bar from customers | Operator or owner |
| POST | `/api/bars/{barId}/reopen` | Reopen a closed bar as inactive, without an owner | Operator |
| PUT, DELETE | `/api/bars/{barId}/operating-exception` | Set or cancel a temporary closure or today's hours | Operator or owner |
| POST, DELETE, PUT | `/api/bars/{barId}/photos`, `.../photos/{photoId}`, `.../photos/order` | Add, delete and reorder bar photos | Operator or owner |
| POST, PUT, DELETE | `/api/bars/{barId}/menu/items`, `.../menu/items/{barMenuItemId}` | Add, edit and delete a menu item by hand (a new catalog product: operator only) | Operator or owner |
| POST | `/api/bars/{barId}/menu/reset` | Empty the published menu | Operator or owner |
| PUT | `/api/bars/{barId}/menu/items/{barMenuItemId}/sold-out` | Mark an item sold out or back on sale | Operator or owner |
| POST | `/api/bars/{barId}/menu/confirm` | Confirm the menu is still accurate | Operator or owner |
| GET | `/api/bars/{barId}/menu-imports` | Import history of a bar; resume an unfinished import | Operator or owner |
| POST | `/api/bars/{barId}/menu-imports` | Upload menu photos | Operator or owner |
| GET | `/api/menu-imports/{menuImportId}` | Poll processing status; returns review data when ready | Operator or owner |
| PUT | `/api/menu-imports/{menuImportId}/review-draft` | Save the review in progress | Operator or owner |
| POST | `/api/menu-imports/{menuImportId}/review-and-apply` | Submit the review and publish | Operator or owner |
| POST | `/api/menu-imports/{menuImportId}/cancel` | Cancel an unfinished import | Operator or owner |

"Owner" means the bar's current approved owner; "Operator or owner" on the catalog means the owner of at least one bar. The operator web dashboard at `/admin`, the owner web at `/owner/` and the privacy policy at `/privacy` are pages, not APIs; the first two they call the endpoints above with the signed-in user's token.

**Common rules**

- **Base URL:** `https://bottlemap.o-r.kr`. API paths start with `/api`; `/health` is at the root.
- **Authentication:** `Authorization: Bearer <token>` with a Supabase access token from Google sign-in, or a temporary-login token while that is enabled. Endpoints return `403` to a caller without the permission in the table. The search endpoints and bar photo files need no token and ignore one that is sent; the public bar menu accepts an optional one. Creating or changing the shared catalog (`create_product`, `aliasesToAdd`, and `newProduct` in a manual add) is operator-only; an owner who sends them gets `422 VALIDATION_FAILED` with the field error code `OPERATOR_ONLY`.
- **JSON:** field names are camelCase. Review submissions reject unknown fields and trim surrounding spaces in strings. A body that is not valid JSON is `400 INVALID_REQUEST`.
- **IDs** are UUID strings. A malformed ID in a path is answered like a missing one (`404`).
- **Times** are ISO 8601 in UTC (`2026-10-09T11:47:58Z`), except opening hours and dates, which are Seoul local `HH:MM` and `YYYY-MM-DD`. **Prices** are integer KRW (`priceKrw`) and **pour sizes** integer milliliters (`pourMl`).
- **Lists** use cursor pagination: send `limit`, and pass the returned `nextCursor` back as `cursor` until it is `null`.
- **Uploads** are `multipart/form-data`. Menu photos for an import take an `Idempotency-Key` header: at most 15 JPEG or PNG photos, 10 MB each and 60 MB in total; retrying with the same key and the same content returns the same import. Bar photos and a new bar's cover photo are one JPEG or PNG of at most 2 MB and 2048 px on the long edge.
- **Rate limit:** each account may run 30 NTS business checks a day (the pre-check and the application together) and 5 certificate OCR readings; beyond them the request is `429 RATE_LIMITED`. The operator's re-check is not limited. Each account may also upload 30 menu photos a day (`MENU_PHOTO_DAILY_LIMIT`), counted when an import is accepted; an upload that does not fit in what is left is refused whole with `429 RATE_LIMITED` and the remaining count. An operator can reset all of these counts.
- **AI switch:** while the server runs with `MENU_EXTRACTOR=off`, a menu photo upload returns `503 MENU_IMPORT_DISABLED` and stores nothing; existing imports, reviews and manual menu edits keep working.

#### Key Request & Response Examples

IDs are shortened. Values come from a run with the mock extractor.

**Upload** — `POST /api/bars/{barId}/menu-imports` → `202`

```json
{ "menuImportId": "9a6759bf-…", "status": "processing", "imageCount": 1,
  "statusUrl": "/api/menu-imports/9a6759bf-…", "pollAfterMs": 3000 }
```

**Polling** — `GET /api/menu-imports/{menuImportId}` → `200`. While processing:

```json
{ "menuImportId": "9a6759bf-…", "status": "processing",
  "progress": { "totalImages": 1, "completedImages": 0, "failedImages": 0 }, "pollAfterMs": 3000 }
```

At `ready_for_review`, the same request returns the review data: every extracted line with its options and candidate products, and the proposed changes to the current menu (one line shown):

```json
{
  "menuImportId": "ad94c19a-…", "barId": "0294e9d1-…", "mode": "full_replace",
  "status": "ready_for_review", "reviewVersion": 1,
  "images": [{
    "imageId": "…", "imageOrder": 1,
    "imageUrl": "https://bottlemap-menu-photos.s3.ap-northeast-2.amazonaws.com/…", "imageUrlExpiresAt": "…",
    "items": [{
      "extractedItemId": "75c33a88-…", "itemOrder": 2,
      "rawText": "글렌피딕 12년 15ml 9.0 / 30ml 17.0",
      "effectiveLineType": "product", "initialResolutionStatus": "exact_match",
      "extractedProductName": "글렌피딕 12년", "extractedAgeYears": 12,
      "extractedMenuCategory": "whisky", "extractedMenuSubtype": null, "extractedGlass": null,
      "proposedProductId": "137a3098-…",
      "options": [
        { "extractedOptionId": "bdce533d-…", "extractedPourMl": 15, "extractedPriceKrw": 9000 },
        { "extractedOptionId": "369581a3-…", "extractedPourMl": 30, "extractedPriceKrw": 17000 }
      ],
      "candidates": [{
        "productId": "137a3098-…", "candidateRank": 1, "displayName": "Glenfiddich 12",
        "matchMethod": "alias", "score": 1.0,
        "evidence": { "aliasExact": true, "matchedAlias": "글렌피딕12", "ageExact": true, "rule": "alias" }
      }]
    }]
  }],
  "proposedChanges": [{
    "changeId": "052adaac-…", "changeType": "update", "extractedItemId": "75c33a88-…",
    "before": { "displayName": "Glenfiddich 12", "options": [{ "pourMl": 15, "priceKrw": 8000 }, { "pourMl": 30, "priceKrw": 17000 }] },
    "after":  { "displayName": "Glenfiddich 12", "options": [{ "pourMl": 15, "priceKrw": 9000 }, { "pourMl": 30, "priceKrw": 17000 }] }
  }]
}
```

**Review and publish** — `POST /api/menu-imports/{menuImportId}/review-and-apply`. The request has one decision per extracted line and one per proposed change. A line that is published carries its final option list:

```json
{
  "reviewVersion": 1,
  "itemDecisions": [
    { "action": "select_existing_product", "extractedItemId": "75c33a88-…", "finalLineType": "product", "productId": "137a3098-…",
      "options": [{ "extractedOptionId": "bdce533d-…", "pourMl": 15, "priceKrw": 9000 },
                  { "extractedOptionId": "369581a3-…", "pourMl": 30, "priceKrw": 17000 }] },
    { "action": "publish_without_product", "extractedItemId": "…", "finalLineType": "product", "kind": "whisky",
      "correctedProductName": "Unknown Distillery 25년", "options": [{ "extractedOptionId": "…", "pourMl": 30, "priceKrw": 45000 }] },
    { "action": "confirm_non_product", "extractedItemId": "…", "finalLineType": "section_header" },
    { "action": "reject", "extractedItemId": "…", "finalLineType": "product" }
  ],
  "changeDecisions": [{ "changeId": "052adaac-…", "decision": "apply" }]
}
```

→ `200`

```json
{ "menuImportId": "ad94c19a-…", "status": "applied", "reviewVersion": 1,
  "appliedAt": "2026-10-09T11:47:58.275650Z", "menuBoardId": "b7a21837-…",
  "result": { "added": 1, "updated": 1, "removed": 1, "ignored": 0, "createdBrands": 0, "createdProducts": 0, "unlinkedWhisky": 1 } }
```

`unlinkedWhisky` counts the whiskies published without a product; they appear in search once an operator links them. An operator may send `create_product` instead, which creates the brand and product in the same transaction.

**Customer search** — `GET /api/search/bars?query=글렌피딕 12년` → `200`

```json
{
  "query": "글렌피딕 12년", "matchType": "alias_exact",
  "matchedProducts": [{ "productId": "137a3098-…", "displayName": "Glenfiddich 12", "brandName": "Glenfiddich", "ageYears": 12, "resultCount": 1 }],
  "items": [{
    "barId": "0294e9d1-…", "barName": "Test Bar", "address": "Test Bar address",
    "latitude": 37.478, "longitude": 126.951, "distanceMeters": null,
    "productId": "137a3098-…", "productDisplayName": "Glenfiddich 12", "menuDisplayName": "글렌피딕 12년",
    "options": [{ "optionLabel": null, "pourMl": 15, "priceKrw": 9000, "sortOrder": 1 },
                { "optionLabel": null, "pourMl": 30, "priceKrw": 17000, "sortOrder": 2 }],
    "soldOut": false, "menuUpdatedAt": "2026-10-09T11:47:58.275650Z"
  }],
  "truncated": false
}
```

`matchType` tells how the query was read: `product` (a `productId` search), `brand`, `alias_exact`, `partial`, `similar` (only while the similar-products step is on), or `none` (spec 3.10.1). `distanceMeters` is filled when the app sends `lat` and `lng`; the I5 app sends no location and sorts by distance on the device. It sends `includeSoldOut=true`, so a row with `soldOut: true` (a bar where the whisky is sold out) can follow the selling rows.

**Map bars** — `GET /api/search/map-bars?south=37.47&west=126.94&north=37.49&east=126.97` → `200`. Nearby bars (`GET /api/search/nearby-bars?lat=…&lng=…&radiusMeters=1000`) return the same items plus `distanceMeters`, nearest first. All bars (`GET /api/search/all-bars`) return every active bar in the same item shape; the I5 app loads this list (cached for 60 seconds) instead of the two above.

```json
{ "items": [{ "barId": "0294e9d1-…", "name": "Test Bar", "address": "Test Bar address",
             "latitude": 37.478, "longitude": 126.951, "menuUpdatedAt": "2026-10-09T11:47:58.275650Z" }] }
```

**Popular whiskies** — `GET /api/search/popular-products?limit=10` → `200`. Ranked by the last 30 days of search counts, filled up by the number of bars when there are few searches. A card searches `GET /api/search/bars?productId=…&source=popular`.

```json
{ "items": [{ "productId": "44444444-…", "displayName": "Glenfiddich 12", "brandName": "Glenfiddich",
             "ageYears": 12, "editionName": null, "barCount": 7 }] }
```

**Owner application** — `POST /api/owner-applications` → `201` with the application (`status: "pending"`). The server checks the business details with NTS first: a mismatch is `422 BUSINESS_VERIFICATION_FAILED` and creates nothing, and an NTS failure stores `unavailable` and still creates the application.

```json
{ "applicationType": "new_bar",
  "proposedBar": { "name": "신림 몰트 하우스", "address": "서울특별시 관악구 신림로 2 3층", "phone": "02-1234-5678" },
  "businessRegistrationNumber": "123-45-67891", "representativeName": "김사장", "openingDate": "2020-03-02",
  "contactPhone": "010-1234-5678", "applicantNote": null }
```

#### Error Responses

Every error has the same shape. Clients branch on `code`; `message` is a default text that can be shown to users.

```json
{ "error": { "code": "ACTIVE_IMPORT_EXISTS", "message": "이 업장에 진행 중인 메뉴 등록 작업이 있습니다.",
  "details": { "menuImportId": "9a6759bf-…", "status": "ready_for_review" }, "fieldErrors": [] } }
```

| Status | Code | When | Client handling |
|---|---|---|---|
| 401 | `UNAUTHENTICATED` | Missing, invalid, or expired token | Refresh the session and retry once; on a public endpoint, retry as a guest |
| 400 | `INVALID_REQUEST` | The body is not valid JSON | Fix the request (a client bug) |
| 403 | `FORBIDDEN` | The caller lacks the permission (not an operator, or not the bar's owner) | Show that the action is not allowed |
| 404 | `BAR_NOT_FOUND`, `MENU_IMPORT_NOT_FOUND`, `OWNER_APPLICATION_NOT_FOUND`, `PHOTO_NOT_FOUND`, `MENU_ITEM_NOT_FOUND`, `BAR_OWNER_NOT_FOUND` | Unknown or malformed ID, or an inactive bar for a caller who does not manage it | Go back to the list |
| 404 | `MENU_ITEM_CHECK_NOT_FOUND` | The menu item check does not exist | Reload the check list |
| 404 | `BAR_CHANGE_REQUEST_NOT_FOUND`, `CLOSED_BAR_NOT_FOUND` | The change request does not exist or is not the caller's; the closed-bar card is not the caller's | Reload the request list or the bar list |
| 404 | `USER_NOT_FOUND` | The signed-in user has no `users` row yet | Call `GET /api/me` first |
| 409 | `ACTIVE_IMPORT_EXISTS` | The bar already has an unfinished import | Open `details.menuImportId` instead of uploading again |
| 409 | `IDEMPOTENCY_KEY_REUSED` | The same key was sent with different content | Retry with a new key |
| 409 | `INVALID_IMPORT_STATE` | The import is not `ready_for_review` | Reload the import |
| 409 | `REVIEW_OUTDATED` | The review data changed after it was loaded | Reload from `details.reviewUrl` and review again |
| 409 | `REVIEW_DRAFT_OUTDATED` | The saved review draft changed after it was loaded (another device or an operator) | Reload and choose which draft to keep |
| 409 | `INVALID_CHECK_STATE` | The menu item check is already resolved or dismissed | Reload the check list |
| 409 | `DUPLICATE_BRAND_FOUND`, `DUPLICATE_PRODUCT_FOUND` | A "new" brand or product already exists | Select the existing one |
| 409 | `OWNER_APPLICATION_EXISTS`, `BAR_OWNER_EXISTS` | A pending application for the same bar or business number exists, or the bar already has an owner | Show the existing application or that the bar is taken |
| 409 | `INVALID_APPLICATION_STATE`, `INVALID_APPLICATION_TYPE` | The application is no longer pending, or the action needs the other application type | Reload the application |
| 409 | `MENU_OUTDATED`, `MENU_ITEM_EXISTS`, `NO_PUBLISHED_MENU` | A manual edit was made on an old menu version, adds an item already on the menu, or needs a published menu | Reload the menu and edit again |
| 409 | `BAR_CHANGE_REQUEST_EXISTS`, `INVALID_CHANGE_REQUEST_STATE` | The bar already has a pending change request, or the request is no longer in a state that allows the action | Reload the request list |
| 409 | `BAR_CLOSED`, `BAR_NOT_CLOSED` | The action needs an open bar (a status change, approving an application for an existing bar), or a reopen was sent for a bar that is not closed | Reload the bar |
| 409 | `PHOTO_EXISTS`, `PHOTO_LIMIT_REACHED`, `PHOTOS_OUTDATED` | The same photo is already there, the bar has 15 photos, or a reorder used an old photo list | Reload the photos |
| 413 / 415 | `UPLOAD_TOO_LARGE`, `UNSUPPORTED_IMAGE_TYPE` | Too many or too large photos, or not JPEG/PNG | Choose other photos |
| 413 | `REVIEW_DRAFT_TOO_LARGE` | The review draft is over 256 KB | Keep the draft on the device only |
| 422 | `BUSINESS_VERIFICATION_FAILED` | NTS says the business details do not match | Correct the details |
| 422 | `IMAGE_DIMENSIONS_TOO_LARGE` | A bar photo is larger than 2048 px on the long edge | Choose a smaller photo |
| 422 | `VALIDATION_FAILED` | Invalid input; `fieldErrors` lists each field with a `path` and a `code` (for example `BOUNDS_TOO_LARGE` for a map area wider than 0.2°, `CHANGE_REQUIRES_APPROVAL` when an owner edits the name, address, location or phone directly, `NO_CHANGES` for a change request equal to the current values) | Show the message next to the field; for `CHANGE_REQUIRES_APPROVAL`, lead to a change request |
| 429 | `RATE_LIMITED` | The daily limit of NTS checks, certificate OCR readings or menu photos is used up; `details.retryAfter` gives the reset time | Try again tomorrow; for OCR, enter the details by hand; for menu photos, upload fewer or enter the menu by hand |
| 500 | `INTERNAL_ERROR` | An unexpected server error; no internal details are sent | Show an error with a retry button |
| 500 | `BUSINESS_NUMBER_UNREADABLE` | An operator's re-check could not decrypt the stored business registration number (a server key setting) | Do not retry; fix the server keys |
| 503 | `SERVICE_UNAVAILABLE` | The server cannot check tokens right now (protected endpoints only) | Keep the session and retry shortly |
| 503 | `TEMPORARY_WRITE_CONFLICT` | A review or menu edit kept conflicting with concurrent writes | Retry shortly |
| 503 | `BUSINESS_VERIFICATION_UNAVAILABLE` | An operator's NTS re-check could not reach NTS (the pre-check and the application answer `unavailable` instead) | Retry later |
| 503 | `OCR_UNAVAILABLE` | The certificate OCR is not set up or failed | Enter the details by hand |
| 503 | `MENU_IMPORT_DISABLED` | The server has switched AI menu extraction off (`MENU_EXTRACTOR=off`) | Enter the menu by hand |
| 503 | `DATABASE_UNAVAILABLE` | `GET /health/ready` could not reach the database | None in the app, which does not call it; the watchdog restarts the API after 3 failures, UptimeRobot raises an alert, and a deployment is rolled back |

A failed import is not an HTTP error: polling returns `200` with `status: "failed"` and `failure.code` (`IMAGE_EXTRACTION_FAILED` or `PROCESSING_FAILED`), and the owner starts a new upload. A canceled import likewise returns `status: "canceled"`.

### 2.5 Menu Import Pipeline

A menu import turns the menu photos of an operator or the bar's owner into a reviewed, published menu. AI processing takes much longer than a normal HTTP request, so the pipeline is **asynchronous**: the upload request returns as soon as the work is scheduled, a background task in the API process handles the images, and the app polls for the result.

Nothing an AI produces reaches customers directly. The pipeline stops at `ready_for_review`, and only the reviewer's single final submission changes the catalog and the published menu.

#### End-to-End Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Op as Operator or owner (Android)
    participant API as API server
    participant BG as Background task<br/>(same process)
    participant S3 as S3
    participant DB as PostgreSQL
    participant OCR as CLOVA OCR
    participant AI as OpenRouter<br/>(fallback: Gemini API)

    Op->>API: POST /api/bars/{barId}/menu-imports<br/>(photos, mode, Idempotency-Key)
    API->>API: Check the AI switch, validate request,<br/>check idempotency, active import<br/>and daily photo limit
    API->>S3: Store original images
    API->>DB: Create menu_imports, menu_images,<br/>extraction_runs (one transaction)
    API->>DB: status = processing
    API->>BG: Schedule processing (after commit)
    API-->>Op: 202 Accepted + menuImportId, pollAfterMs

    loop For each image, in order
        BG->>S3: Read image
        BG->>OCR: Read text lines
        OCR-->>BG: Lines + boxes
        BG->>AI: Photo + OCR lines (prompt v2.2)
        AI-->>BG: Items with category + options
        BG->>DB: Save raw_output (with the route), extracted_items, extracted_options
    end
    BG->>BG: Entity resolution on whisky lines:<br/>rules S1–S3, LLM layer, embedding (see 2.6)
    BG->>DB: Save resolution_candidates and draft menu_import_changes<br/>status = ready_for_review

    loop Every pollAfterMs until a final state
        Op->>API: GET /api/menu-imports/{id}
        API-->>Op: Progress, or the full review payload
    end

    opt While reviewing
        Op->>API: PUT /api/menu-imports/{id}/review-draft
        API->>DB: Save review_draft (draft version checked)
    end

    Op->>API: POST /api/menu-imports/{id}/review-and-apply
    API->>DB: SERIALIZABLE transaction:<br/>check version and board, validate,<br/>rematch renamed lines, create catalog rows (operators),<br/>update menu, open menu item checks
    API-->>Op: Applied result
    API--)API: After commit: Discord notice<br/>for new menu item checks
```

With `MENU_EXTRACTOR=openrouter` (the server setting since Iteration 5) each photo goes to CLOVA OCR first and then, with the OCR lines, through OpenRouter to Gemini 3.8 Flash. If OpenRouter does not answer, the same request falls back to Claude Sonnet 5.5, and then the photo goes to `gemini-3.5-flash-lite` on the Gemini API; `raw_output.route` records which stage read the photo. After 3 failed OpenRouter calls in a row OpenRouter is skipped for 10 minutes, and after 300 photos in a KST day the rest of the day's photos go to the Gemini API, so uploads keep working either way. When the OCR call fails, the photo is extracted by the Gemini lite model alone. With prompt v2.2 (the default) every line gets a category; only whisky lines go to matching, and the others are stored as `kind = other` with their category, subtype and glass. A whisky line with no price at the left or right edge of the photo (a facing page) is dropped. With `MENU_EXTRACTOR=off` uploads are refused before anything is stored. The Iteration 2–4 setup (`MENU_EXTRACTOR=gemini` with `EXTRACTION_MODE=hybrid`, Gemini only) still works.

#### State Machines

**Menu import (`menu_imports.status`)**

```mermaid
stateDiagram-v2
    [*] --> uploaded: images stored, rows created
    uploaded --> processing: processing scheduled
    processing --> ready_for_review: all images extracted,<br/>candidates and draft diff created
    processing --> failed: an image failed extraction,<br/>or processing raised an error
    ready_for_review --> ready_for_review: board changed before submission,<br/>draft regenerated (review_version + 1)
    ready_for_review --> applied: review submitted and applied
    processing --> processing: resumed after a restart<br/>(recovery_count + 1, at most 3)
    uploaded --> canceled: canceled
    processing --> canceled: canceled; the job stops<br/>at its next commit
    ready_for_review --> canceled: canceled
    applied --> [*]
    failed --> [*]
    canceled --> [*]
```

`uploaded` lasts only until the upload request commits; the same request moves the import to `processing`. There is no intermediate `approved` state: confirming the review and applying it to the menu happen in the same transaction, so the import moves directly from `ready_for_review` to `applied`. A `failed` or `canceled` import is not resumed; the operator or owner starts a new upload. An import that is `uploaded` or `processing` when the server restarts is resumed when the server starts again: a `running` run stored nothing and is queued again. After 3 resumes the import becomes `failed`, so a photo that crashes the process cannot make it restart forever. Canceling keeps the images and AI records and changes neither the menu nor the catalog. While an import is `ready_for_review`, the reviewer's input can be saved on it as a review draft; applying or canceling the import clears the draft.

**Extraction run (`extraction_runs.status`)**

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> running: processing reaches this image
    running --> succeeded: response validated and stored
    running --> failed: AI error, invalid response,<br/>or unreadable image
    succeeded --> [*]
    failed --> [*]
```

Each image has exactly one run. Retries happen inside one extraction call: connection errors and HTTP 429/5xx are retried with backoff (5, 10, 20, 40, 60 s), up to `EXTRACTION_MAX_ATTEMPTS` (6 by default). A run that still fails stays `failed`, and the error and any model output are kept in `raw_output`.

#### Stage Details

**Import created on approval.** When an operator approves an owner application that has menu photos and the bar has no unfinished import, the approval transaction creates the import from those photos (`partial_update` when the bar already has a menu, otherwise `full_replace`), and processing is scheduled after the commit as in step 3. The images point to the application's stored files.

**1. Upload request.** The app sends all photos and the import options in one `multipart/form-data` request. Before storing anything, the API checks:

- the caller is an operator or the bar's owner, and the bar exists and is active;
- AI extraction is on: with `MENU_EXTRACTOR=off` the request stops here with `503 MENU_IMPORT_DISABLED`, even a retry with the same key;
- `mode` is `full_replace` or `partial_update`;
- file count, size, and type: JPEG or PNG only, up to 15 images, 10 MB each and 60 MB in total. The type is detected from the file contents, and a declared MIME type that disagrees is rejected;
- the `Idempotency-Key` was not already used (a retry of the same request returns the existing import; reuse with different content is rejected with `409 IDEMPOTENCY_KEY_REUSED`);
- the bar has no other unfinished import (`uploaded`, `processing`, or `ready_for_review`); the bar row is locked for this check;
- the photos fit in what is left of the caller's daily limit (30 photos, `MENU_PHOTO_DAILY_LIMIT`); otherwise the whole upload is refused with `429 RATE_LIMITED` and the remaining count. The photos are counted only when the import is accepted, and the count is given back if storing fails.

**2. Storage and records.** The API generates the import ID first, stores the images under `menus/{barId}/{menuImportId}/page-{n}.{ext}`, and then creates the import, image, and run rows in one database transaction. Because object storage and the database cannot share a transaction, already-stored images are deleted if a later image or the database transaction fails.

**3. Scheduling.** Only **after** the rows are committed does the API set the import to `processing` and schedule the processing function as a FastAPI background task, so the task never reads rows that are not yet visible. The response (`202`) carries `statusUrl` and `pollAfterMs`.

**4. Extraction.** The background task processes images in order. For each one it reads the photo, calls the extractor, validates the response format, stores the full response in `raw_output`, and saves one `extracted_items` row per recognized block with its `extracted_options`. Non-product blocks (section headers, descriptions) are stored too, and so are product lines that are not whisky (cocktails, beer, food), with the category the AI gave them. No database transaction is held open during the model call. The first image that fails stops the import: the remaining runs stay `queued` and the import becomes `failed`. See [2.6 AI Components](#26-ai-components).

**5. Matching and draft diff.** When every image has been extracted, the backend runs entity resolution on the whisky lines (exact alias, then the matching rules S1–S3, then the LLM matching layer and the embedding candidate step when they are on; a line naming two products is stored as `ambiguous` with both as candidates, so the reviewer decides), takes each item's rank-1 candidate as its provisional product, and compares the result with the bar's current menu. Only a line the rules settled on one product, with no conflicting age or edition, counts as confirmed; every other line (an uncertain match, several candidates, or none) is stored as needing a person's decision (see [2.6](#26-ai-components)):

| Change | Meaning | `full_replace` | `partial_update` |
|---|---|---|---|
| `add` | Product is in the new result but not on the current menu | Yes | Yes |
| `update` | Product is on both, but options (price, size) differ | Yes | Yes |
| `remove` | Product is on the current menu but missing from the new result | Yes | No — products absent from the photos are kept |

Items without a product are compared by their name key instead of a product. Products whose options are unchanged produce no change row. The import then moves to `ready_for_review`. This diff is only a proposal; the published menu is not touched.

**6. Polling.** The app polls `GET /api/menu-imports/{id}` at the interval the server returns (`pollAfterMs`, 3 seconds). While processing, the response contains progress (total, completed, and failed images); at `ready_for_review` it contains the full review payload — all extracted items and options, candidate products with evidence, proposed new products, and the draft changes; at `failed` it contains the failure code. Polling was chosen over SSE or WebSocket because updates are one-way and infrequent.

**7. Review and apply.** The operator or owner submits all decisions in one request together with the `reviewVersion` they saw. The backend does **not** call AI again. In one `SERIALIZABLE` transaction it locks the import, then:

1. rejects the submission with `REVIEW_OUTDATED` if `reviewVersion` is not current, or if the bar's menu changed after the draft was built. In the second case it first regenerates the draft and increments `review_version`; the app reloads the review from `details.reviewUrl`;
2. validates the decisions against the stored items and the draft; catalog changes from an owner are rejected (`OPERATOR_ONLY`);
3. rematches the lines whose name the reviewer changed, and merges lines that end on the same product into one menu item with all their options;
4. creates any new brands, products, and aliases (operators only);
5. writes the published menu from the confirmed results and the applied changes, publishing whiskies the catalog does not have without a product;
6. opens menu item checks for those whiskies, for a renamed line whose link changed or was lost, for a chosen product whose age or edition differs from the photo, and for conflicting prices of merged lines (spec 3.18.1); clears the review draft and marks the import `applied`.

Non-whisky lines are published with the category, subtype and glass the reviewer kept or changed (`menuCategory`, `menuSubtype`, `glass`). After the commit, new menu item checks send one Discord notice to the team (see [2.2](#22-backend-design)); a failed notice does not affect the import.

Sending the same submission again after it was applied returns the same result without applying it twice. Concurrency details are in [2.7 Implementation-Level Decisions](#27-implementation-level-decisions).

#### Decisions

| Item | Decision |
|---|---|
| Object storage | AWS S3, private bucket; photos are served through presigned URLs |
| Job queue | None (Iterations 1–5): a FastAPI background task in the API process (see [1.5](#15-architectural-decisions--rationale)) |
| Server restart | Unfinished imports are resumed at start-up; after 3 resumes the import becomes `failed` |
| Cancel | An unfinished import can be canceled (`POST /api/menu-imports/{id}/cancel`); the menu and catalog stay unchanged |
| Retries for failed extraction | Inside one extraction call: backoff 5, 10, 20, 40, 60 s, up to 6 attempts |
| When an import becomes `failed` | When any image fails extraction; the remaining images are not processed |
| Extraction approach | Hybrid (CLOVA OCR lines + photo → Gemini) with `EXTRACTION_MODE=hybrid`, adopted in Iteration 2; Gemini alone when OCR fails (see [2.6](#26-ai-components)). Since Iteration 5 the model is reached through OpenRouter (`MENU_EXTRACTOR=openrouter`, Gemini 3.8 Flash) with a fallback route to the Gemini API |
| Extraction limits | 30 menu photos per account per day (`429`); 300 photos a day through OpenRouter for the whole server, after which photos go to the Gemini API; `MENU_EXTRACTOR=off` stops uploads (`503`) (see [1.5](#15-architectural-decisions--rationale), decision 19) |
| Non-whisky lines | Read and categorized with prompt v2.2 (Iteration 5) and published as other items with a category; they skip matching |
| Review drafts | One draft per import on the server, saved with a version check so two devices or an owner and an operator do not overwrite each other; cleared on apply or cancel |
| Whiskies the catalog lacks | Published on the bar's menu without a product and kept out of search until an operator links them (see [1.5](#15-architectural-decisions--rationale), decision 15) |

### 2.6 AI Components

BottleMap uses AI in two places, and both only **propose** data for a person to confirm:

1. **Menu extraction**: reading product names, prices, and pour sizes from a menu photo. On the server.
2. **Matching beyond the rules**: for the menu lines the matching rules could not confirm, an LLM matching layer and then an embedding candidate step propose catalog products. On the server since Iteration 3.

A third component reuses the OCR service without a model: **certificate reading** fills an owner application from a photo of the business registration certificate (see [Business Registration Certificate Reading](#business-registration-certificate-reading)). The applicant checks and can correct every value before applying.

AI components never read or write the database directly. The backend sends them only the input they need, validates every response, and stores the results. Everything deterministic (normalization, the matching rules, attribute checks, the menu diff, and the final apply) is ordinary backend code.

```mermaid
flowchart LR
    IMG["Menu photo"] --> OCR["CLOVA OCR<br/>(lines + boxes)"]
    IMG --> EXT
    OCR --> EXT["Extraction, prompt v2.2<br/>(OpenRouter: Gemini 3.8 Flash;<br/>fallback Sonnet 5.5, then Gemini lite)"]
    EXT --> VAL["Format validation<br/>+ facing-page guard (rules)"]
    VAL --> CAT{"category"}
    CAT -- "whisky" --> NORM["Normalization<br/>(rules)"]
    CAT -- "spirit, beer, wine, sake,<br/>cocktail, food, unknown" --> OTH["Stored as other items<br/>with category / subtype"]
    NORM --> RULES["Matching rules S1–S3<br/>(rules)"]
    RULES --> LLM["LLM matching layer<br/>(Gemini, tools mode)"]
    LLM --> EMB["Embedding candidates<br/>(TF-IDF, no model call)"]
    EMB --> GRD["Linking guards and<br/>review states (rules)"]
    GRD --> REV["Review<br/>(human)"]
    OTH --> REV
    REV --> PUB["Published menu"]
```

> **Iteration 3 status (2026-11-05)**
>
> | Part | Status |
> |---|---|
> | Hybrid extraction (CLOVA OCR + Gemini) | On the server (`EXTRACTION_MODE=hybrid`). Falls back to Gemini alone when OCR fails. Iteration 3 test (P30): name F1 0.931 and price accuracy 0.966, both targets met (see Menu Extraction). |
> | Normalization and exact alias lookup | On the server since Iteration 1. |
> | Matching rules S1–S3 | On the server: menu import uses them (I2-A18). Customer search still uses its own lookup (see below). |
> | LLM matching layer | On the server since Iteration 3 in tool-calling mode: `MATCHING_LLM_ENABLED=true`, `MATCHING_LLM_MODE=tools`, `MATCHING_LLM_MAX_CALLS=90`. M3a (`MATCHING_LLM_MODE=m3a`) is the alternative mode. |
> | Embedding candidates | On the server since Iteration 3 (`EMBEDDING_ENABLED=true`): character n-gram TF-IDF, after the LLM layer. |
> | Naver Search for candidate details | Tested and dropped (see below). |
> | Business registration certificate reading | On the server since 2026-10-28 (I3-A3): CLOVA OCR and fixed label rules, no LLM. |
> | Similar products in customer search | Built (I3-P40 follow-up, #112) and switched off on the server (`SEARCH_SIMILAR_ENABLED=false`); see Search-Time Resolution. |
> | Scoring weights | Not implemented; the matching rules, the LLM layer, and the embedding step took their place. |

> **Iteration 4 status (2026-11-20)**
>
> | Part | Status |
> |---|---|
> | Extraction prompt v2 (I4-P12) | Built, not the server default (`EXTRACTION_HYBRID_PROMPT=v1`). Tags each product line whisky or other and keeps `other` lines out of matching. Meets NFR-1/NFR-2 (name F1 0.935, price accuracy 0.959) and cuts the non-whisky lines read as whisky from 39 to 22 of 60, but assigns wrong prices on one handwritten menu and is slower (see Menu Extraction). |
> | PDF menus (I4-P13, P37) | Built: one image per page, text pages from the PDF's text layer, scanned pages through the hybrid; calls and time per PDF are bounded. Not yet connected to the upload API. |
> | Matching rule changes (#158, I4-P18, #177) | On the server: more spellings are read (see Entity Resolution). On the Iteration 3 set, Top-1 on `full` 0.771 → 0.774, false merges 1 of 675 unchanged (Testing Documentation 4.4). |
> | Linking guards (I4-P18, P38) | On the server, applied last: a product nobody has checked is never confirmed. |
> | Review states (I4-P24) | On the server: only a line the rules settled on one product may be accepted without a person. |
> | Reviewer pick check (I4-A7, #175) | On the server: at submission the owner's pick is compared with the line's age and brand; a conflict opens a menu item check. |
> | Rematching renamed lines (I4-A4) | On the server: a line whose name the reviewer changed is matched again on submission. |
> | CI regression (I4-P6, P19, P25, P30) | 15 labeled photos replayed offline through the server code, name cases with false-merge and false-split assertions, and six photo/PDF UAT inputs, in the AI CI on every PR. |
> | Re-evaluation (I4-P46) | On the reused Iteration 3 set (Testing Documentation 4.4): NFR-1, NFR-2 and NFR-4 met; NFR-3 not met (Top-1 0.774 on `full`). The LLM layer was measured in M3a mode. Tools mode, on the server, also only proposes candidates, so Top-1 and false merges do not depend on the mode. |
> | Known issues (to Iteration 5) | The "Ardbeg Anthology" false merge (no age on the menu, one aged product in the catalog; fixed by catalog v2.8 in PR #276, see Iteration 5 below), bare-age aliases such as `글렌모렌지 14년`, prompt v2 prices on one handwritten menu, and tables with 30 ml / 60 ml / bottle columns. |

> **Iteration 5 status (updated 2026-12-11)**
>
> | Part | Status |
> |---|---|
> | Extraction model (I5-P19, P18) | On the server since 2026-11-27 (`MENU_EXTRACTOR=openrouter`, PR #221): CLOVA OCR lines + photo → `google/gemini-3.8-flash` through OpenRouter. Fallback route: Claude Sonnet 5.5 on OpenRouter, then `gemini-3.5-flash-lite` on the Gemini API; a direct Gemini 3.8 Flash stage exists and is off. A circuit breaker skips OpenRouter after 3 failures in a row for 10 minutes. Every run records its stage and model (`raw_output.route`). On the 17 regression photos: 572/572 cells, no wrong price (Testing Documentation 4.5). |
> | Prompt v2.1 → v2.2 | v2.1 (bottler titles attached to their lines) on the server since 11/27. v2.2 (every line gets a category and subtype; size columns over 60 ml are bottles) is the default since PR #254 (merged 2026-12-03). Category and subtype 100% (328/328) on 64 photos, no whisky line lost (Testing Documentation 4.6). |
> | Limits (I5-A2) | 30 menu photos per account per day (`429`), 300 photos a day through OpenRouter for the whole server (over it, the lite model reads the photo). |
> | Kill switch (I5-P40) | `MENU_EXTRACTOR=off`: no photo reaches an AI service, uploads answer `503 MENU_IMPORT_DISABLED`, direct menu entry keeps working. |
> | Facing-page guard | On the server: a whisky line with no price whose OCR name box lies wholly in the left or right 10% of the photo is dropped and kept in `droppedEdgeRows`. |
> | Matching rules (I5-P31, P59) | On the server since 11/27 (PR #222): accepted older ages (Glenmorangie), the article rule ("더 / The"), The Nectar renamed; catalog v2.7 loaded. Top-1 on the I3 `full` set 0.777, false merges 1/675. |
> | Catalog v2.8 (PR #276) | On the server since 2026-12-05: Ardbeg Anthology 13 added, so the rules no longer confirm a menu line that names no edition. False merges on the I3 `full` set 1/675 → 0/675, no other line changed (Testing Documentation 4.7). |
> | Test on 10 unseen menus (2026-12-11) | Whole pipeline at `613ea3d2`, seed catalog v2.8: 68 of 135 whisky lines confirmed (66 verified correct, none shown wrong, 2 unclear), 3 of 48 one-tap recommendations wrong, 37–89 s per whisky menu (Testing Documentation 4.7). |
> | "Not a whisky" note (M3a flag) | Built and off. Not needed once v2.2 is on the server, since non-whisky lines no longer reach matching; to be removed. |
> | Matching LLM through OpenRouter | Measured, not moved: no false merge added on any model (Testing Documentation 4.6). The server keeps `gemini-3.1-flash-lite` on the Gemini API. |
> | Price guard | Counted on 2,085 gold rows and not built: it would only have blocked correct confirmations. |
> | Cocktail base spirit | Measured and not shown: written bases 93.6% (criterion 95%). Not in the API; only the glass is. |
> | Category in the API and app | On `main` since PR #260 (2026-12-03, migration `8d5f2b0c4e61`). `kind` stays whisky / other; menu items get `menuCategory` (spirit, beer, wine, sake, cocktail, food, unknown), `menuSubtype` (brandy, gin, rum, vodka, tequila, other; only for spirit) and `glass` (only for cocktail). Review items carry the AI's first guess as `extractedMenuCategory`, `extractedMenuSubtype`, `extractedGlass`; the owner can change them. The server keeps the three values consistent and drops a subtype or glass sent with another category. The customer bar page splits the menu into tabs (whisky, other spirits, cocktails, food; mockup 14) and the owner sees a final check board before publishing (mockup 12). Spec: `docs/frontend_backend_api_spec.md` 2.3, 3.14, 5.4, 8.10. |
>

#### Menu Extraction

Three approaches were compared on the same Iteration 2 test set (14 photos, 575 items, 3 runs each, `ai/runs/2026-10-14_e2e`):

| Approach | Item accuracy (3-run mean) | Price accuracy | Time per photo |
|---|---|---|---|
| Vision LLM alone (Gemini, the Iteration 1 approach) | 0.842 | 0.981 | 14.7 s |
| CLOVA OCR + LLM (OCR text only) | 0.883 | 0.997 | 20.9 s |
| **Hybrid: photo + CLOVA OCR lines → Gemini** (adopted) | **0.995** | 0.999 | 25.9 s |

The vision LLM alone and OCR text alone both lost lines, mostly lines under a bottler or brand title (independent bottlings). The hybrid keeps both sources: OCR gives the exact spelling and position of each line, and the photo shows which price belongs to which name and which section a line is in. Its remaining errors were mostly CLOVA misreadings copied into the name (`셰리` read as `세리`); such a line misses its alias and is left for the owner to confirm. Google Cloud Vision was not tested, since the hybrid with CLOVA already reached 0.995 on the test set.

**Final check (P47).** On two bars held out until the end (14 photos, 313 items, `ai/docs/p47_result.md`), the hybrid reached 0.945 item accuracy and 1.000 price accuracy. Most errors were 12 lines from a tequila and cognac section that the prompt should have skipped; the owner deletes them in review.

**Iteration 3 test (P30).** On the eight Iteration 3 bars, held out until the test (33 photos, 978 items, three runs; Testing Documentation 4.2), the same hybrid reached name F1 (strict) 0.931 [0.905–0.950] and price accuracy 0.966 [0.959–0.976], above the targets NFR-1 (≥ 0.90) and NFR-2 (≥ 0.95). Item accuracy was 0.868 (P47: 0.945): five bars were at 0.945 or above, and two bars account for most errors, one with a table of 30 ml, 60 ml and bottle columns (0.75; one of its photos went wrong as a whole in one run) and one with two-column printed lists where prices were taken from the neighbouring line (0.79). Cognac and tequila sections were again extracted on one photo. Gemini took 11.0 s per photo on average and CLOVA 3.3 s. Prompt v2, which tags non-whisky lines instead of skipping them, was measured in Iteration 4 (below); an instruction for multi-column tables is planned for Iteration 5.

**Iteration 4 (P46, prompt v2).** No new bars were left to collect, so prompt v2 was measured on the Iteration 3 set again (three runs; Testing Documentation 4.4). It met both targets (name F1 0.935, price accuracy 0.959) and cut the non-whisky lines read as whisky from 39 to 22 of 60, with no whisky line sent away as non-whisky. It stays off on the server because it assigned prices to the wrong lines on one handwritten menu and is slower (median 17.8 s → 22.4 s per photo on the 15 regression photos); the fix is planned for Iteration 5.

**Iteration 5 (model change, I5-P18, P19, P43).** Prompt v2's price errors on photos taken at an angle turned out to come from the model: on the same photo `gemini-3.5-flash-lite` got between 9 and 24 of 26 cells right from one run to the next. Models were compared through OpenRouter from the cheapest tier upward, with the photo and the OCR lines; Gemini 3.8 Flash was the first with no wrong price in 15 runs of 5 hard photos, and it now reads every photo (about $0.03 and 35 s per photo on the regression photos). The server tries the models in order and records which one answered (see the status block). OpenRouter is reached through its chat completions API with a JSON schema for the answer, so a prompt version comes with its own answer model (`routed.SCHEMAS`).

**Iteration 5 (categories, prompt v2.2).** Prompt v2.2 asks for every printed line, not only whisky, and gives each a `category` (whisky, spirit, beer, wine, sake, cocktail, food, unknown) and a `subtype` (whisky, brandy, gin, rum, vodka, tequila, cocktail, beer, wine, sake, food, other) in the same call. The order of evidence is the name, then the section title, then the neighbouring lines; when none decides, the line is `unknown`. The prompt states that a whisky line must never be put in another category, since such a line would skip matching and disappear from search. A second classification call and a brand dictionary over the answer were measured and not used (Testing Documentation 4.6). Size columns are read with one rule: up to 60 ml is a glass price, anything larger (e.g. 200 ml) a bottle with its `pour_ml`.

```json
{ "items": [
  { "raw_name": "네그로니", "price_krw": 15000, "unit": "glass", "pour_ml": null,
    "category": "cocktail", "subtype": "cocktail", "base": null, "base_source": null, "glass": "rock",
    "source_lines": { "name": ["L031"], "price": ["L031"] } }
] }
```

Whisky lines go to normalization and matching as before. Every other category is stored with `kind = other`, and its `category`, `subtype` and `glass` are kept in `raw_output.otherItems` and offered to the owner as `extractedMenuCategory`, `extractedMenuSubtype`, `extractedGlass`; what the owner publishes is stored as `menuCategory`, `menuSubtype` and `glass`. The cocktail base is asked for but not shown; it stays in the run record.

**PDF menus (I4-P13, P37, `backend/app/adapters/pdf_extraction.py`).** A PDF is turned into one image per page. A page with a text layer takes its lines from that layer instead of CLOVA OCR, and a scanned page goes through the hybrid like a photo. Encrypted, corrupt, empty, or too long files are rejected, and the calls and time of one PDF are bounded. The upload API does not accept PDFs yet.

**How it works** (`backend/app/extraction/clova.py`, `hybrid.py`; the `MENU_EXTRACTOR=gemini` path of Iterations 2–4. The server path since Iteration 5 runs the same OCR step and then the OpenRouter route of [3.3](#33-chain-of-responsibility-with-a-circuit-breaker-the-extraction-route) with prompt v2.2.)

1. CLOVA General OCR (table detection off) returns words with boxes. The backend joins them into lines, using the same rules as the experiments (`ai/ocr/lines.py`).
2. Gemini (`gemini-3.5-flash-lite`, thinking level medium) gets the photo and the numbered OCR lines. The prompt (`hybrid_prompt_v1.md`) asks it to copy spellings from the OCR lines and to cite, for each entry, the lines the name and the price came from:

```json
{ "items": [
  { "raw_name": "딘스톤 12년", "price_krw": 8000, "pour_ml": 15, "unit": "glass",
    "source_lines": { "name": ["L012"], "price": ["L013"] } }
] }
```

3. The other prompt rules are the same as in Iteration 1: copy names as printed, convert prices to won, one entry per drink and price unit, and skip sets, footnotes, headers, and non-whisky sections.
4. If OCR fails, the photo is extracted by Gemini alone and `raw_output.hybridFallback` records why. A Gemini failure after OCR fails the image, as before.

The OCR lines and their boxes are stored in `extraction_runs.raw_output` (`itemSources`). The review API returns each item's box as `sourceBox`, and the review screen uses it to show where the line is on the photo. There is no database column for them yet.

**Common item format.** An adapter converts the model output into the common item format that the rest of the pipeline uses, so a new prompt or approach does not change anything downstream. Adjacent glass and bottle entries with the same name become one item with two options (`잔`, `병`):

```json
{
  "itemOrder": 7, "rawText": "딘스톤 12년", "lineType": "product", "productName": "딘스톤 12년",
  "brandText": null, "ageYears": null, "editionName": null, "abv": null, "confidence": null,
  "options": [
    { "optionLabel": "잔", "pourMl": 15, "priceKrw": 8000 },
    { "optionLabel": "병", "pourMl": null, "priceKrw": 120000 }
  ]
}
```

The prompt fills only the name, prices, pour sizes, and units: every item is a `product`, and brand, age, edition, ABV, and confidence are `null`. The age stays inside the name and normalization makes it part of the lookup key. The backend validates the model output against its schema and then the converted items. This is a **format** check only; whether a line is the right product is decided in matching and review. The provider, model, approach (`ocr_llm`), and prompt version are recorded on each run. With prompt v2, the non-whisky lines are added in menu order as product items with `kind: "other"` (their category, cocktail, food or other, stays in `raw_output.otherItems`), and matching skips them.

#### Normalization

Before any lookup, names are converted to a canonical string by one deterministic backend function. The same function is used for extracted names, for stored brand and product aliases, and for customer search queries.

| Rule | Example |
|---|---|
| Unicode NFKC, trim and collapse spaces | `" 딘스톤  12年 "` → `"딘스톤 12年"` |
| Lowercase Latin letters | `Deanston` → `deanston` |
| Unify age expressions | `12년`, `12 Years Old`, `12YO` → `12` |
| Unify dashes, volume units (`㎖`, `ML`, `ml`), and price separators | — |
| Remove punctuation and spaces that do not affect identity | `딘스톤 12년` → `딘스톤12` |

Normalization is **not** translation: `Deanston` and `딘스톤` stay different strings and are linked by being aliases of the same brand.

AI is deliberately not used here. The same input must always produce the same key, or exact lookups between extracted text and stored aliases would break; deterministic rules are also testable, reproducible when debugging a wrong match, free, and fast. When the rules change, `scripts/renormalize_aliases.py` recomputes every stored `normalized_alias` before the new backend is used, so old and new rules never coexist.

#### Entity Resolution

Entity resolution links each extracted product line to an existing catalog product, or reports that none fits. Different spellings of the same bottle must link to one product (`딘스톤 12` = `Deanston 12YO`), while different ages or editions must stay separate (`Glenfiddich 12` ≠ `Glenfiddich 15`). A **false merge** (linking a line to the wrong product) corrupts search results for every bar, so it is treated as worse than a miss: when unsure, the line is left to the owner.

**Matching rules on the server** (`backend/app/matching/resolve.py`, `staged.py`). Each step runs only when the steps before it found nothing, and `normalize` and the alias tables are the same at every step.

![Matching rules on the server](docs/images/design/matching-rules.drawio.svg)

| Step | What it does | Example |
|---|---|---|
| Exact alias | The Iteration 1 lookup: the normalized name equals a product alias; "Korean / English" is also looked up part by part. An age or edition conflict makes the line `ambiguous`. | `딘스톤 12년` → Deanston 12 |
| S1 name variants | Looks up the name with and without a parenthesized part. A line with two products of different brands in one script (`Buffalo Trace / Maker's Mark`) is kept `ambiguous` with both products as candidates. | `글렌피딕(Glenfiddich) 12년` → `글렌피딕 12년` |
| S2 brand + attributes | Finds the brand at the start of the name, reads the age (`12년`, `12Y`, `12yo`, a bare `12`) and edition words from the rest, and narrows the brand's products. | `글렌피딕 12년 싱글몰트` → Glenfiddich 12, to confirm |
| S2b default product | With an age and no edition word, picks the brand's one product of that age without an edition. | `<brand> 12` → that brand's 12-year product without an edition |
| S3 edit distance | Allows 1 different character (2 for longer names) when the digits are identical and in the same order. | `글렌피닥 15년` → Glenfiddich 15 |

The first outcome is stored in `extracted_items.initial_resolution_status` (`exact_match`, `ambiguous`, `unmatched`) and is never overwritten, so matching can be measured against the owner's final choice. Candidates keep `method = alias`, and each step records what it found in `evidence` (`parenExpanded`, `brandMatch`, `ageMatch`, `editionUnmatched`, `fuzzyAlias`, `editDistance`, `multiProduct`, `confirmRecommended`). `evidence.rule` names the rule that found each candidate (`alias`, `S1`, `S2`, `S2b`, `S3`), so an `exact_match` decided by S1–S3 can be told apart from an exact alias match and false merges can be counted per rule.

Iteration 4 made the rules read more spellings (#158, I4-P18, #177): abbreviations such as `CS` for Cask Strength, edition words written apart from the brand and age, and brackets that hold the age or the edition as part of the name.

**LLM matching layer (on the server since Iteration 3).** The design in Iteration 1 was to rerank candidates with an LLM. What runs instead works on the lines the rules did not confirm, with `gemini-3.1-flash-lite` (thinking level low) and only the photo's menu line text (no photo). `MATCHING_LLM_MODE` picks one of two modes:

- **`tools` (on the server, I3-E10, `backend/app/matching/tool_layer.py`).** One conversation per photo in which the model searches the catalog through function calls (`search_catalog`, `get_product`) and submits one product, or none, per line (`submit_answers`). It may pick only products the tools showed it, and a conversation has at most 6 turns. Each turn is one request and counts toward `MATCHING_LLM_MAX_CALLS` (90 on the server: 15 photos × 6 turns). A turn without an answer after 75 s is dropped, and one photo's conversation gets 180 s in all.
- **`m3a` (the alternative mode, built and tested in Iteration 2, `backend/app/matching/llm_layer.py`).** One call per photo: for each unconfirmed line the LLM returns the bottler, distillery or brand, age, and edition words; an English name is built from that and the rules run again on it, and a product also counts when all core words of its English name and its age match. At most 30 calls per import.

In both modes the LLM never confirms a line. Every candidate passes checks or is dropped, with the reason recorded: an independent bottling without its bottler, an age mismatch, a name that is an alias of another product (in `tools` mode an edition word the product does not have only blocks the confirm recommendation; in `m3a` it drops the candidate). The remaining candidates come before the rule candidates with `method = llm` and `evidence.rule` `TOOLS` or `M3a`, and the line stays `ambiguous`. The top candidate is marked as a confirm recommendation only when exactly one candidate passes the checks (in `tools` mode, also only when the model says it is sure). A failed, timed-out, or over-the-cap call leaves the photo's lines with their rule results, and the import does not fail; the server does not switch to the other mode on its own.

**Embedding candidates (on the server since Iteration 3, I3-P40, `backend/app/matching/embedding.py`).** The last matching step. Lines still `unmatched` after the LLM layer get up to 5 products whose character 1–3-gram TF-IDF similarity to the line is at least 0.38, as `ambiguous` candidates with `method = embedding`; `ambiguous` lines without a confirm recommendation are only reordered by similarity. It never confirms a line or marks a confirm recommendation, and a failure keeps the earlier results. It sits after the LLM layer so that the confirm recommendations stay the LLM layer's. Offline on the five development bars (P24, `ai/docs/p24_embedding_decision.md`), it raised the share of known lines (in the catalog but not confirmed by the rules) whose right product is among the visible top 5 candidates from 0.71 to 0.95, and cut the lines the owner must search for and register from 71 to 0.

**Why tool-calling mode (Iteration 3 test, P10, `ai/docs/i3_eval_freeze.md` 4.4 and 4.10).** On the eight Iteration 3 bars, held out until the test (33 photos, 675 lines, labeled input, the catalog as owners see it, three runs), neither mode changed Top-1 accuracy (0.833 on `asis`, 0.771 on `full`) or false merges (1, made by a rule). M3a passed its pre-registered rule (highest acceptance error rate 0.012 ≤ 0.02). Tool-calling mode passed every adoption criterion set against M3a before the test (three-run means): known products the owner must register by hand 7 vs 13.7, wrong confirm recommendations 5.3 vs 6.3, wrong candidates for bottles missing from the catalog no more than M3a, false merges equal to the rules, and photo latency p95 58.4 s ≤ 60 s; lines per photo the owner must pick or register fell to 3.83 (M3a 4.17, rules 4.70). The cost is about three times the model calls, and in the test 10 of 93 photo conversations failed on Gemini 503/504 errors and kept their rule results. M3a stays as the alternative mode, switched by configuration alone. Details: [`ai/docs/p32_llm_layer_decision.md`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/ai/docs/p32_llm_layer_decision.md).

**Linking guards and review states (on the server since Iteration 4, I4-P18, P38, P24).** After every matching step, linking guards take a confirmation away when a product nobody has checked would be confirmed (`unverifiedProduct`). A second guard for brand-only spellings shared by sibling products (`incompleteName`) is measured but not used, since on the test sets it removed only correct confirmations. Each line is then stored with what the owner has to do: `confirmed` (nothing), `confirm_recommended`, `choose_candidate`, or `no_candidate`. Only `confirmed` may be accepted without a person, and only when the result is consistent with it (one rule candidate, no blocking evidence), so no later step can get a line published unseen.

**Iteration 2 results of M3a (P47, two held-out bars, end to end from the photo)**

| | Rules only (on the server) | Rules + LLM layer |
|---|---|---|
| Top-1 accuracy on known products | 0.604 | 0.604 |
| False merges (lines) | 1 / 308 | 1 / 308 |
| Lines per photo the owner must pick or register | 8.6 | 3.8 |
| Lines per photo to confirm | 1.0 | 5.9 |

The LLM layer does not raise Top-1; it turns lines the owner would register by hand into lines to confirm, and 75 of its 76 confirm recommendations were right. Top-1 is low mainly because one held-out bar writes names in Korean transliteration (`발베니12 더블우드`), which leaves most of its lines for the owner to confirm. The one false merge was a rule `exact_match` for `anCnoc Sherry`, whose exact bottling the menu does not say.

**Naver Search (dropped).** Naver Search was tested as live evidence for the LLM layer (M4, not adopted) and as a source of new aliases (P28, P36). Most raw results were text fragments or other products. An LLM judge filtered them (precision 0.922 on a blind human review of 68 rows) but still failed on names without their edition, so the results could not be registered automatically. Korean spellings generated directly per product covered half of the aliases people approved from Naver, with no wrong ones and far less review, so Iteration 3 generates aliases instead.

**Still planned.** Let the LLM layer compare prices of the same bottle at other bars to decide the bottling when a menu leaves out the bottler or the age (not done in Iterations 3 and 4).

**Owner decision.** On the review screen the owner can accept the top candidate, choose another candidate, search the catalog, or publish a whisky the catalog does not have without a product, which an operator later links (menu item checks). Only operators create a new product (choosing an existing brand or defining a new one). Accepting the top candidate keeps its `method`; any other choice is recorded as `manual`. On submission the backend compares the owner's pick with the line's age and brand (`check_pick`) and matches a renamed line again; a conflict or a changed link opens a menu item check instead of blocking the review. Right before creating a new brand or product, the backend checks again for an existing duplicate, because another review may have created it in the meantime.

**Iteration 5.** The rules accept both the old and the new age of a product whose bottle age changed (Glenmorangie The Original 10/12, Lasanta 12/15, Quinta Ruban 12/14), read "더 / the" as part of a name whose edition starts with "The", and list Nectar D'Or as The Nectar with the old name as an alias (PR #222). A guard against confirming a line with no age to the catalog's one aged product (the Ardbeg Anthology false merge) was built and left off, since it turned 24 correct confirmations per set into recommendations. Running the matching LLM through OpenRouter (same model, Gemini 3.8 Flash, or GPT 6.1 Terra) added no false merge, as expected from a layer that only proposes candidates; the server keeps the Gemini API for now.

#### Business Registration Certificate Reading

An owner applying to manage a bar may upload a photo of the business registration certificate to fill in the registration number, representative name, and opening date (spec 3.11.12, `backend/app/services/business_certificate.py`). The applicant sees the values in the form, can correct them, and the application is checked against the National Tax Service afterwards as before.

1. The photo is checked like a menu photo (one JPEG or PNG, at most 10 MB) and counted against the applicant's daily limit for external API calls (5 reads a day, spec 3.11.14) before anything is decoded or sent.
2. CLOVA General OCR returns the words with their boxes, joined into lines (`backend/app/adapters/clova_certificate_ocr.py`).
3. Fixed rules that follow the National Tax Service form find each value after its label (`등록번호`, `상호`/`법인명`, `대표자`/`성명`, `개업연월일`, `사업장소재지`), on the same line, on the line to its right, or just below when OCR breaks a row; letter-spaced labels (`성   명`) also match. Labels that are not wanted (`생년월일`, `주민등록번호`, `업태`, ...) stop a value so it never runs into the next field.
4. A registration number is kept only if its last digit is the National Tax Service check digit (`backend/app/core/business_number.py`); a date only if it is a real date not after today; a value longer than the application allows is treated as a misread and left empty.

**Why no LLM.** The certificate has one fixed layout, the three values sit after printed labels, and the check digit catches most misreadings, so rules are enough, cost nothing per call, and give the same answer every time. This reading endpoint stores nothing: neither the photo nor any value read from it is saved or logged, because the values are the applicant's personal data. The photo is sent to CLOVA OCR to be read. What the applicant then submits with the application is stored as described in 2.3 (`bar_owner_applications`, with the registration number encrypted). An OCR failure returns `503 OCR_UNAVAILABLE` and the applicant types the values in.

#### Search-Time Resolution

Customer search reuses the same normalization and alias tables but **does not call an LLM**. A query is resolved by an exact brand-alias match (all products of that brand, with exact product-alias matches first), then an exact product-alias match, then a partial alias match, stopping at the first step that returns products. The brand step comes first so that Korean and English spellings of a brand return the same products. Search runs on every query, so it must be fast, free, and deterministic, and it must not mix in similar but different products. Search does not use the matching rules S1–S3.

**Catalog on the server.** The service catalog v2.3 carries Korean and English aliases for its products, including generated Korean spellings (I3-P17) and names without their parenthesized part, and operators add new spellings in a review or when they resolve a menu item check; owners cannot change the catalog (decision 15). The 61 products of the eight Iteration 3 bars (`catalog_v2_service_i3_additions.json`, I3-D4) were first added with their standard English name only; Korean brand and product aliases for them (the menu spellings of those bars and usual transliterations, 42 brand and 103 product aliases) followed on 2026-11-04 (#141), so `휘슬피그` or `닛카 프론티어` now finds them as well.

**Similar products (built, switched off).** When every alias step finds nothing, a fifth step can return up to 5 products whose names are most similar to the query, with the character 1–3-gram TF-IDF index of the embedding candidate step and the same floor of 0.38 (`backend/app/services/search_similar.py`, `matchType = similar`). It is off on the server (`SEARCH_SIMILAR_ENABLED=false`) because the app does not yet tell customers that these results are only similar bottles, so they would look like exact answers. Similar results are not counted in the popular-whisky ranking.


### 2.7 Implementation-Level Decisions

#### Concurrency & Consistency

- **Idempotent uploads.** Every upload carries an `Idempotency-Key` (unique in `menu_imports`) and is stored with a request fingerprint: a SHA-256 of the bar, mode, note, and each image's hash, leaving out values that change between retries such as file names. A retry with the same key and fingerprint returns the existing import (`202` again); the same key with different content is `409 IDEMPOTENCY_KEY_REUSED`. If two identical requests race, the one that loses the unique-key insert returns the winner's import.
- **One unfinished import per bar.** Creating an import locks the bar row (`SELECT … FOR UPDATE`) and rejects the upload with `409 ACTIVE_IMPORT_EXISTS` while another import is `uploaded`, `processing`, or `ready_for_review`, so two uploads cannot build drafts against the same menu at once.
- **Optimistic locking for reviews.** `menu_imports.review_version` identifies the draft the reviewer (operator or owner) saw. It is incremented whenever the draft is regenerated, and a submission with another version is rejected with `REVIEW_OUTDATED`.
- **Review drafts.** A draft save sends the `review_draft_version` it was based on and is rejected with `409 REVIEW_DRAFT_OUTDATED` when another device or an operator saved in between. It locks only the import row, not the bar, because it does not change the menu, so it is ordered against a submission or a cancel of the same import. A draft is at most 256 KB, and applying or canceling the import clears it.
- **Serializable apply with retries.** Review submission runs in one `SERIALIZABLE` transaction that first locks the import row. On a serialization failure or deadlock (SQLSTATE `40001` / `40P01`) the whole submission is retried, up to three attempts, and then answered with `503 TEMPORARY_WRITE_CONFLICT`. Resolving a menu item check runs the same way, since linking an item can merge it with another item of the bar. A submission for an import that is already `applied` returns the stored result, so a repeated request never applies twice.
- **Manual menu edits.** Each edit sends the `menu_boards.version` it was made on and is rejected with `409 MENU_OUTDATED` when the menu has changed since. It locks the bar row and runs in a `SERIALIZABLE` transaction, retried on a write conflict like a review submission.
- **Shared creations within one review.** When two lines in one submission create the same new brand or product, they share one new row. Only operators may create them; an owner's request is rejected with `OPERATOR_ONLY`. A "new" brand or product that already exists in the catalog is rejected with `409 DUPLICATE_BRAND_FOUND` / `DUPLICATE_PRODUCT_FOUND`.
- **Short transactions during processing.** Each image's results are committed separately, and no transaction is open while the model is called, which can take minutes.
- **Bar change requests and closure.** A partial unique index on `bar_change_requests (bar_id) WHERE status = 'pending'` keeps one pending request per bar (`409 BAR_CHANGE_REQUEST_EXISTS`). Every write on a request (create, cancel, approve, reject) and every closure or reopen locks the bar row first and only then the request row, the same order as an owner removal, so an approval cannot apply values for an owner who was removed or whose bar was closed at the same moment; removal and closure cancel the pending request in their own transaction. An owner's bar edit compares the name, address, location and phone with the values read again under the same lock, so an owner's old screen cannot undo an operator's change.
- **Android: upload retries.** When an upload ends in an unclear failure (a timeout or a dropped connection), the app keeps the photo bytes and the `Idempotency-Key` and sends the same request again, so a retry returns the import the server may already have created instead of making a second one (`data/MenuUploadRetryCache.kt`). A `409` key conflict, a change of photos, mode or bar, or an explicit new import uses a new key.
- **Android: review drafts.** Before each server draft save the app writes a private copy of the draft on the device, keyed by the account and the import, and deletes it once the server accepts the same content (`PendingReviewDraftStore`). The copy is sent again only while the server's draft version and review version are still the ones it was based on, so a draft saved on another device or by an operator is never overwritten.

#### External Side Effects

Photo storage, CLOVA OCR, OpenRouter, the Gemini API, and Discord cannot take part in a database transaction, so the code orders their calls around commits:

- **Upload:** images are stored first, then the rows are created in one transaction. If a later image or the transaction fails, the already-stored images are deleted. A failure while deleting is logged and does not replace the original error.
- **Scheduling:** processing is scheduled only after the rows are committed, so the background task never reads rows that are not yet visible.
- **Processing:** the photo is read and OCR and the model are called outside any transaction; results are written afterwards. When OpenRouter fails, the next route is tried within the same image; after 3 failed OpenRouter calls in a row a circuit breaker skips OpenRouter for 10 minutes, so an outage does not make every photo wait for its retries.
- **Discord notices:** a new owner application, change request, or menu item check is noted inside the transaction and sent as a background task only after it commits, so a rolled-back request sends nothing. Sending failures are logged and never change the response.
- **Review apply:** the retried transaction touches only the database (no AI or storage calls), so retrying it has no outside effects.
- **Demo reset:** `scripts/reset_demo.py` deletes photo files only after its database transaction commits.
- **Owner web deploy:** each build is unpacked into a new release directory and `current` is switched to it in one step, so a page load sees either the old build or the new one. Oversized or slow uploads (for example a gzip bomb) are refused before they fill the disk.

No outbox table is used. A restart between the commit and the background task is covered at start-up: unfinished imports are resumed, at most 3 times (see [2.5](#25-menu-import-pipeline)).

#### Authentication

- **Supabase tokens (Google sign-in).** The server verifies Supabase access tokens with the project's public keys (ES256). The keys are cached for ten minutes; a token with an unknown `kid` triggers one refetch, and refetches are at least 30 seconds apart. Issuer, audience, expiry (with 30 seconds of clock skew), and subject are checked, and anonymous Supabase sessions are rejected. The token's subject maps to `users.auth_subject`, and the first `GET /api/me` creates the user as a customer.
- **Web pages.** The owner web and the operator dashboard sign in with Supabase in the browser and send the same access tokens. Each keeps its own session storage key, so signing in to one does not sign in to the other on the same origin.
- **Operator role.** There is no API for roles yet: the backend owner sets `users.user_type = operator` in the database by hand (`backend/DEPLOY.md`). The role is read on every request, so the change applies to the next request.
- **Android: expired tokens.** On a `401` the app refreshes the Supabase session once and repeats the request. The refresh runs under a lock, so several requests that fail at the same time refresh the token only once and reuse the new one (`AuthRepository.refreshAccessTokenAfter401`). A second `401` with the new token signs the user out; the public bar menu is then loaded again as a guest. A refresh that fails while offline is treated as a network error, not a sign-out.
- **Temporary login.** When `TEMP_AUTH_ENABLED=true`, `POST /api/auth/temp-login` issues an HS256 JWT signed with `TEMP_AUTH_JWT_SECRET` (at least 32 characters): issuer `bottlemap-local`, audience `bottlemap-api`, a 3-hour lifetime, and the user type from `TEMP_AUTH_USER_TYPE`. It is for local development only: the deployed server has it off since 2026-11-02, after owner sign-up and approval came in Iteration 3. Whenever it is on, the service logs a warning at start-up.

#### Security Considerations

- **Transport and access:** the API is served only over HTTPS (Caddy with a Let's Encrypt certificate). The database has no public access and is reached from the EC2 server over SSL.
- **Tokens and roles:** every protected route verifies the token's signature, issuer, audience, expiry, and required claims. Operator routes also require `user_type = operator`, and bar management routes an operator or the bar's current owner (`bar_owners`), both read from the database on every request. Public routes are limited to the search routes (products, popular whiskies, nearby bars, map area, all bars, bar names), the public bar menu, the bar photo files, temporary login, `/health`, `/health/ready`, and the privacy policy page.
- **Uploads:** at most 15 JPEG or PNG menu images, 10 MB each and 60 MB in total. The type is detected from the file contents, and a declared MIME type that disagrees is rejected. The reverse proxy also caps request bodies at 65 MB. Storage keys are generated by the server; local storage rejects keys that would leave its directory.
- **Photos:** kept in a private S3 bucket. Clients get presigned GET URLs that expire after 15 minutes.
- **Business registration numbers:** stored only encrypted (Fernet: AES-128-CBC with HMAC-SHA256), with a separate keyed hash (HMAC-SHA256) to find other applications with the same number. Several encryption keys can be configured, so a key is rotated by putting the new one first and re-encrypting rows with `scripts/rotate_business_number_keys.py`.
- **External checks:** each account may run 30 NTS checks and 5 certificate OCR readings a day. The pre-check and the application share one limit, so the pre-check cannot be used to try more numbers against someone else's details.
- **AI cost:** each account may upload 30 menu photos a day, and the whole server sends at most 300 photos a day to OpenRouter, because the course's one OpenRouter key has no spending limit of its own. `MENU_EXTRACTOR=off` stops all AI calls for menu uploads at once (decision 19).
- **Web pages:** `/admin` and `/owner/` send a Content-Security-Policy that allows scripts only from the server itself, the pinned supabase-js build, and Kakao, and forbids embedding the pages in frames (`frame-ancestors 'none'`). The privacy policy page at `/privacy` runs no script at all and has a stricter policy of its own.
- **Secrets:** the database password, temporary-login JWT secret, OpenRouter and Gemini API keys, CLOVA OCR secret, NTS service key, Discord webhook URL, and the business number encryption and hash keys live only in the server's `backend/.env` and are never committed. The server reaches S3 through its EC2 instance role, so no AWS keys are stored. The GitHub Actions deploy key can only run `deploy.sh`, the seed key only `seed.sh`, and the owner web upload key only `owner-web-upload.sh`, and tests never call the real OpenRouter, Gemini, CLOVA OCR, Discord, or Supabase. The Android release keystore and `google-services.json` stay on the developer's machine and are not committed.
- **Location:** the customer's location and the map area are used only to compute distances and select bars. They are not stored, and the access log drops them. Since Iteration 5 the app loads all bars once and computes nearby bars, distances, and the map area on the device, and whisky search sends no location, so the location no longer leaves the phone. The request log (`core/request_log.py`) records only the route template, status, and duration, never IDs, queries, bodies, or headers.
- **Telemetry:** Firebase Analytics and Crashlytics are in release builds only and send nothing until the user turns on "사용 기록 보내기" (off by default, and Firebase is not even initialized before that). Events carry only categories, buckets, and error codes: no name, e-mail, location, search text, or bar ID; the problem report form is prefilled only with the app version and device model.
- **AI data:** menu photos are sent to CLOVA OCR (Naver) and, since Iteration 5, through OpenRouter to Gemini (Google) or the fallback model; menu line text goes to Gemini for the LLM matching layer. Requests through OpenRouter are not used for training. The fallback to the Gemini API and the matching layer still use a free-tier Gemini key, on which Google may use the uploaded menu photos to improve its services; this was accepted because bar menus are usually public already (many are posted online), and the privacy policy (`/privacy`) lists each of these services. Business registration certificate photos go only to CLOVA OCR; the server stores neither the photo nor the values read from it and does not log them. Switching to a paid-tier key stops this use and needs only a configuration change.

---

## 3. Design Patterns

### 3.1 Patterns in the Code

| Pattern | Where | Role |
|---|---|---|
| **Pipeline of matching stages** (Chain of Responsibility) | `backend/app/services/menu_import_processing.py` `_resolve_and_draft()`, `backend/app/matching/` | Each menu line goes through rules S1–S3, the LLM layer, embedding candidates and the linking guards; a later stage acts only on what the earlier ones left open |
| **Chain of Responsibility** with a **Circuit Breaker** | `backend/app/extraction/routed.py` `extract_menu_routed()`, `CircuitBreaker` | The extraction route tries OpenRouter, its fallback model, then the Gemini API until one answers; repeated OpenRouter failures pause that link |
| **Adapter** | `backend/app/adapters/`: `ImageStorage` (`LocalImageStorage`, `S3ImageStorage`), `AdminNotifier` (`DiscordAdminNotifier`), `BusinessVerifier`, `CertificateOcr`, `SigningKeyProvider` | Each external system (S3 or the local disk, Discord, NTS, CLOVA OCR, Supabase keys) is wrapped in a small interface of our own, so services never call a vendor SDK directly |
| **Strategy** | `backend/app/adapters/extraction.py` `MenuExtractor`, chosen in `backend/app/api/deps.py` `get_menu_extractor()` | The menu import runs the same steps with any extractor: mock, Gemini, hybrid, or OpenRouter, picked by `MENU_EXTRACTOR`; the same is done for the matching LLM mode (`tools` or `m3a`) |
| **Repository** | `android/.../data/`: `CustomerRepository`, `AllBarsRepository`, `BackendNearbyBarsRepository`, `BackendMapBarsRepository`, `LiveOwnerScreenRepository`, `LivePhotoReviewRepository` | ViewModels ask for data through small interfaces (`NearbyBarsSource`, `MapBarsSource`, `CustomerSearchSource`, `PhotoReviewRepository`) and never see Retrofit, caching, or token refresh |
| **Observer** | Android ViewModels (`StateFlow`) and Compose screens (`collectAsStateWithLifecycle`), for example `NearbyBarsViewModel` and `NearbyBarsScreen` | A ViewModel publishes one state value; every screen that collects it redraws when it changes, while the screen is visible |

### 3.2 Pipeline of Matching Stages (Chain of Responsibility)

**Problem.** A menu line must be linked to one catalog product, and a false merge (linking to the wrong product) is worse than no link, because customers would find a bar that does not serve the bottle. Cheap deterministic rules settle most lines; a model is slower, costs money and can be wrong, and a person is the most expensive step. Each technique had to be addable, measurable and switchable on its own, without the others changing.

**Solution.** Every whisky line goes through a fixed sequence of stages. Each stage receives the line and the result so far and may only act on what is still open: a line confirmed by the rules is never sent to the model, and the last stage can only make a result weaker, never stronger.

```python
# app/services/menu_import_processing.py, _resolve_and_draft()
results = {item.id: resolve_product_staged(product_of(item), catalog, MATCHING_STAGES)  # rules S1, S2, S2b, S3
           for item in whisky_items}
if llm_layer is not None and any(r.status not in CONFIRMED for r in results.values()):
    results = _apply_llm_layer(session, menu_import.id, items, results, llm_layer)       # proposes, never confirms
if (embedding := get_embedding_step()) is not None:
    results = _apply_embedding(session, menu_import.id, items, results, embedding)       # TF-IDF candidates, no model
for item in items:
    result = apply_linking_guards(item.extracted_product_name, results[item.id], catalog, ...)  # can only weaken
    item.initial_resolution_status = ResolutionStatus(stored_status(result))            # what the review shows
```

| Stage | Component | Handles | Hands on |
|---|---|---|---|
| Rules S1–S3 | `matching/staged.py` `resolve_product_staged()` | Exact aliases, name variants ("제목(English)"), brand + age + edition, accepted older ages | Lines with no or several candidates |
| LLM layer | `matching/llm_layer.py`, `tool_layer.py` behind the `MatchingLLM` protocol | Proposes candidates for the open lines; capped by `MATCHING_LLM_MAX_CALLS` | Its candidates, never a confirmation |
| Embedding candidates | `matching/embedding.py` | Similar product names for lines still without a candidate | Candidates |
| Linking guards | `matching/linking_guards.py` | Turns a confirmation to an unchecked product into a recommendation (I4-P18); optional missing-age guard (I5-P59, off) | — |
| Review state | `matching/review_state.py` | Decides which lines a person must check | The review screen |

**Alternatives.** Scoring weights that combine rule, model and embedding signals into one number were planned in Iteration 1 and not implemented (Design Documentation 2.6): one score cannot guarantee that a model never confirms on its own, and every weight change would move every result at once. Sending every line to the model would spend calls on lines the rules already settle.

**Benefit.** Each stage is turned on or off by a setting (`MATCHING_LLM_ENABLED`, `EMBEDDING_ENABLED`, `MATCHING_MISSING_AGE_GUARD`) and measured alone. Because the LLM layer only proposes, moving it to OpenRouter or to another model in I5 changed no confirmation and added no false merge (Testing Documentation 4.6); false merges stayed at 1 of 675 on the I3 set while the rules improved Top-1 (4.5). A new rule is added to one stage with its own regression cases, without touching the model or the guards.

### 3.3 Chain of Responsibility with a Circuit Breaker: the Extraction Route

**Problem.** The course gives the team one OpenRouter key. If OpenRouter is down, slow or out of credit, owners must still be able to register a menu, and a run of failures must not make every upload wait for time-outs.

**Solution.** `extract_menu_routed()` passes the photo along a fixed chain of stages; each stage either answers or hands the photo on, and the run records which stage answered and why the others were skipped.

| Stage | Route | Taken when |
|---|---|---|
| 0 | OpenRouter, `google/gemini-3.8-flash` | Normally |
| 1 | OpenRouter, fallback model (Claude Sonnet 5.5) | Stage 0 failed |
| 2 | Gemini API, direct model | Stage 1 failed (off on the server) |
| 3 | Gemini API, `gemini-3.5-flash-lite` | Stage 2 failed or is off |
| 4 | none: `AllRoutesFailedError`, the import fails with its route record | Every stage failed |

```python
class CircuitBreaker:
    """Pauses a route after `threshold` failures in a row, for `cooldown_s` seconds."""
    def allows(self) -> bool: ...          # closed: yes; paused: no; after the cooldown: one probe
    def record_success(self) -> None: ...  # closes the breaker
    def record_failure(self) -> bool: ...  # True when the route is now paused

if not breaker.allows():           skipped.append({"stage": 0, "reason": "circuit_open"})
elif budget.try_reserve() is None: skipped.append({"stage": 0, "reason": "daily_paid_limit"})
else: ...                          # call OpenRouter; on ModelCallError fall through to stages 2, 3
```

**Alternatives.** Retrying OpenRouter alone would block uploads during an outage. OpenRouter's own `models` array can also fall back, but it does not document a way to force it, so the route could not be tested; the chain on our side can be tested stage by stage with fakes.

**Benefit.** Uploads keep working when OpenRouter does not answer, and the stage of each photo is in `raw_output.route`, so a menu read by a weaker model can be found afterwards (`extraction route stage=3` in the log). The same chain carries the server-wide daily limit (300 photos through OpenRouter): over it the photo starts at stage 2 instead of being refused.

### 3.4 Adapter: External Systems Behind Interfaces of Our Own

**Where.** `backend/app/adapters/storage.py` (`ImageStorage`, `LocalImageStorage`, `S3ImageStorage`), `admin_notifier.py` (`AdminNotifier`, `DiscordAdminNotifier`), and in the same way `business_verification.py` (`BusinessVerifier`, `NtsBusinessVerifier`), `certificate_ocr.py` (`CertificateOcr`, `ClovaCertificateOcr`) and `auth_keys.py` (`SigningKeyProvider`, `JwksSigningKeyProvider`). The concrete class is chosen once in `backend/app/api/deps.py`.

**Problem.** The backend stores menu and bar photos, sends notices to the team, checks businesses with NTS, reads certificates with CLOVA OCR and fetches Supabase's public keys. Each vendor has its own SDK or HTTP format, its own errors, and its own idea of a URL. Photos are kept in S3 on the server but on the local disk in development and tests, where no AWS account is available, and tests must never call a real outside service (AGENTS.md). If the services called boto3 or the Discord webhook directly, every test would need those services, and the upload code would have to know whether a photo is a file or an S3 object.

**Solution.** Each outside system gets a small interface (a Python `Protocol`) written in the terms the services need, and an adapter class translates it to the vendor's API. The services receive the interface through FastAPI dependencies and never import a vendor SDK.

```python
# app/adapters/storage.py
class ImageStorage(Protocol):
    def save(self, key: str, data: bytes, content_type: str) -> None: ...
    def read(self, key: str) -> bytes: ...        # FileNotFoundError when nothing is stored
    def delete(self, key: str) -> None: ...       # no error for a missing key
    def url(self, key: str) -> tuple[str, datetime | None]: ...   # URL and its expiry

class S3ImageStorage:                              # adapts boto3 to ImageStorage
    def read(self, key: str) -> bytes:
        try:
            response = self.client.get_object(Bucket=self.bucket, Key=key)
        except ClientError as error:
            if error.response.get("Error", {}).get("Code") in {"NoSuchKey", "404"}:
                raise FileNotFoundError(key) from error    # the same error as the local disk
            raise
        return response["Body"].read()

    def url(self, key: str) -> tuple[str, datetime | None]:
        expires_at = datetime.now(timezone.utc) + self.url_ttl
        return self.client.generate_presigned_url("get_object", Params={"Bucket": self.bucket, "Key": key},
                                                  ExpiresIn=int(self.url_ttl.total_seconds())), expires_at

# app/api/deps.py
def get_image_storage() -> ImageStorage:
    kind = os.getenv("IMAGE_STORAGE", "local")
    if kind == "local": return LocalImageStorage(Path(os.getenv("IMAGE_STORAGE_DIR", ...)))
    if kind == "s3":    return S3ImageStorage(s3_client(region), bucket, url_ttl=ttl)
```

| Role | Component |
|---|---|
| Target (the interface the services use) | `ImageStorage`, `AdminNotifier`, `BusinessVerifier`, `CertificateOcr`, `SigningKeyProvider` |
| Adapters | `S3ImageStorage` (boto3), `LocalImageStorage` (files under one directory), `DiscordAdminNotifier` (Discord webhook over `httpx`), `NtsBusinessVerifier` (NTS open API), `ClovaCertificateOcr` (CLOVA OCR), `JwksSigningKeyProvider` (Supabase JWKS) |
| Adaptees | boto3 S3 client, the file system, Discord, NTS, CLOVA OCR, Supabase |
| Clients | `services/menu_import_upload.py`, `menu_import_processing.py`, `bar_photos.py`, `owner_applications.py`, `core/security.py`, and the Discord notices bound in `api/deps.py` |
| Selection | `api/deps.py` (`get_image_storage()`, `load_admin_notifier()`, …) reads the settings once |

The adapters also hide the differences that would otherwise leak into the services: a missing S3 object raises the same `FileNotFoundError` as a missing file, a delete of a missing key is not an error on either side (so the clean-up after a failed upload never stops halfway, 2.7), and `url()` returns a presigned URL with its expiry on S3 but a relative `/media/...` path locally.

**Alternatives.** Calling the SDKs from the services would have been shorter at first but ties every service and test to the vendors. Mocking the SDKs in tests (for example patching boto3) tests our code against a guess of the SDK's behaviour and breaks when the SDK changes. A full abstraction library (such as a multi-cloud storage package) would bring many features we do not use; each of our interfaces has two to four methods.

**Benefit.** The whole backend test suite runs with `LocalImageStorage` on a temporary directory and fake verifiers, without AWS, Discord, NTS or Supabase, and still reaches the 98% coverage gate. Discord notices were added in Iteration 5 as one new interface and one adapter (`load_admin_notifier()` returns `None` when no webhook is set), without changing any service that creates work for operators. Moving photo storage from the local disk to S3 in Iteration 1 changed only `deps.py` and the server settings.

### 3.5 Strategy: Choosing the Menu Extractor

**Where.** `backend/app/adapters/extraction.py` (`MenuExtractor`, `MockMenuExtractor`), `gemini_extraction.py` (`GeminiMenuExtractor`), `hybrid_extraction.py` (`HybridMenuExtractor`), `openrouter_extraction.py` (`OpenRouterMenuExtractor`); chosen in `backend/app/api/deps.py` `get_menu_extractor()` and used by `backend/app/services/menu_import_processing.py`. The matching LLM mode follows the same pattern (`adapters/matching_llm_mode.py`: `tools` or `m3a`).

**Problem.** The way a menu photo is read changed in every iteration: a fixed mock result for development and tests (Iteration 1), Gemini on the photo alone (Iteration 1), CLOVA OCR lines plus Gemini (Iteration 2), and OpenRouter with a fallback route (Iteration 5). At any time the team also needed to keep the previous approach available to compare it, to fall back to it on the server, and to switch AI off entirely when costs or outages require it (decision 19). The import pipeline itself (storing, processing image by image, matching, the review) did not change with any of these.

**Solution.** All extractors implement one interface with one method, `extract()`, and record which approach and model produced a result. The pipeline is given an extractor and only calls `extract()`; which one it gets is decided by the `MENU_EXTRACTOR` setting when the server starts.

```python
# app/adapters/extraction.py
class MenuExtractor(Protocol):
    approach: ExtractionApproach        # stored on extraction_runs, so each result can be traced
    provider: str
    model_name: str
    pipeline_version: str
    def extract(self, image: bytes, content_type: str, filename: str | None) -> ExtractionResult: ...

# app/api/deps.py
def get_menu_extractor() -> MenuExtractor | None:
    kind = os.getenv("MENU_EXTRACTOR", "mock")
    if kind == "off":        return None                      # kill switch: uploads answer 503
    if kind == "mock":       return MockMenuExtractor()
    if kind == "gemini":     return HybridMenuExtractor() if mode == "hybrid" else GeminiMenuExtractor()
    if kind == "openrouter": return OpenRouterMenuExtractor(route, budget=...)   # see 3.3

# app/services/menu_import_processing.py
result = extractor.extract(data, content_type, filename)       # the same call for every strategy
```

| Role | Component |
|---|---|
| Strategy interface | `MenuExtractor` |
| Concrete strategies | `MockMenuExtractor` (fixture data), `GeminiMenuExtractor` (photo only), `HybridMenuExtractor` (CLOVA OCR + Gemini), `OpenRouterMenuExtractor` (CLOVA OCR + the route of 3.3) |
| Context | `menu_import_processing.py`, which runs every image of an import through the given extractor |
| Selection | `get_menu_extractor()` in `api/deps.py`, from `MENU_EXTRACTOR` (and `EXTRACTION_MODE`); `None` for `off`, which `require_menu_extractor` turns into `503 MENU_IMPORT_DISABLED` |

**Alternatives.** An `if provider == ...` branch inside the processing code would have grown with every iteration and mixed model details into the pipeline. Replacing the old extractor in place would have lost the comparison and the fallback: Iteration 5 kept `MENU_EXTRACTOR=gemini` working unchanged so the server could go back to it with one setting. Separate deployments per extractor would have been far heavier than one setting.

**Benefit.** Each new extraction approach was added as one class without touching the upload, processing, matching or review code, and the switch on the server was a setting and a restart. Tests always use `MockMenuExtractor`, so they never call a paid model. Because each run stores `approach`, `provider`, `model_name` and `pipeline_version`, results from different strategies can be compared later. The `off` value reuses the same selection point, so the kill switch needed no change in the pipeline.

### 3.6 Repository: Data Access in the Android App

**Where.** `android/app/src/main/java/com/zerotoone/bottlemap/data/`: `CustomerRepository` (`CustomerSearchSource`, `CustomerBarDetailSource`, `CustomerDiscoverySource`), `AllBarsRepository`, `BackendNearbyBarsRepository` (`NearbyBarsSource`), `BackendMapBarsRepository` (`MapBarsSource`), `AuthRepository`, and on the owner side `data/owner/LiveOwnerScreenRepository` and `data/owner/review/LivePhotoReviewRepository` (`PhotoReviewRepository`). Shared instances are held by `Repositories` and passed to ViewModels by hand (decision 13).

**Problem.** The screens need bars near the user, bars in the map area, search results, bar menus and owner data, but how each is obtained changed over the iterations. In Iteration 5, nearby bars and map bars stopped calling their own APIs and are computed on the device from one cached list of all bars (`GET /api/search/all-bars`, decision 14). Network calls also need error mapping, token refresh on `401` (2.7), and validation of the response. If the ViewModels called Retrofit directly, that change would have touched every map and nearby ViewModel, and their tests would need a server.

**Solution.** Each ViewModel depends on a small interface that describes the data it needs in app terms (`MapBar`, `NearbyBar`), not on Retrofit. A repository implements it and decides where the data comes from. In Iteration 5 the nearby and map repositories were reimplemented on top of `AllBarsRepository`, which caches the list of all bars for 60 seconds.

```kotlin
// data/NearbyBarsRepository.kt: what the ViewModel sees
interface NearbyBarsSource {
    suspend fun listNearbyBars(origin: NearbyCoordinate, radiusMeters: Int): List<NearbyBar>
}

// data/AllBarsRepository.kt: one shared, short-lived cache of GET /api/search/all-bars
class AllBarsRepository(private val fetch: suspend () -> MapBarsResponseDto = { ApiClient.call { ApiClient.api.getAllBars() } }) {
    suspend fun listBars(): List<MapBar> = mutex.withLock {
        cached?.let { if (clock() - loadedAt < CACHE_TTL_MS) return@withLock it }   // 60 s
        fetch().toMapBars().also { cached = it; loadedAt = clock() }           // only a validated success is cached
    }
}

// data/BackendNearbyBarsRepository.kt: distances are computed on the device; the location never leaves it
class BackendNearbyBarsRepository(private val allBars: AllBarsRepository = Repositories.allBars) : NearbyBarsSource {
    override suspend fun listNearbyBars(origin: NearbyCoordinate, radiusMeters: Int) =
        allBars.listBars().map { NearbyBar(it.barId, it.name, it.address, it.location,
                                           roundedDistanceMeters(origin, it.location).toDouble(), it.menuUpdatedAt) }
            .filter { it.distanceMeters <= radiusMeters }
            .sortedWith(compareBy<NearbyBar> { it.distanceMeters }.thenBy { it.barId })
}

// ui/customer/NearbyBarsViewModel.kt
class NearbyBarsViewModel(private val locationSource: NearbyLocationSource,
                          private val barsSource: NearbyBarsSource, ...) : ViewModel()
```

| Role | Component |
|---|---|
| Repository interfaces | `NearbyBarsSource`, `MapBarsSource`, `NearbyLocationSource`, `CustomerSearchSource`, `CustomerBarDetailSource`, `CustomerDiscoverySource`, `PhotoReviewRepository` |
| Concrete repositories | `BackendNearbyBarsRepository`, `BackendMapBarsRepository`, `CustomerRepository`, `AndroidNearbyLocationSource`, `LivePhotoReviewRepository`, `LiveOwnerScreenRepository` |
| Shared data source and cache | `AllBarsRepository` (60-second cache, one request at a time under a `Mutex`) |
| Network layer | `ApiClient` and `BottleMapApi` (Retrofit, Moshi), which map failures to `BottleMapApiException` |
| Clients | ViewModels such as `NearbyBarsViewModel`, `SearchResultsViewModel`, `BarDetailViewModel`, and the owner ViewModels |
| Test doubles | Small fakes of the same interfaces in the JVM tests (for example `NearbyBarsViewModelTest`, `MapDiscoveryViewModelTest`) |

**Alternatives.** Calling Retrofit from the ViewModels would have mixed HTTP errors, token handling and caching into UI logic, and every change of data source would have touched the screens. A database cache such as Room was not needed: the data is small (about 20 bars), changes on the server, and must stay fresh, so a 60-second memory cache is enough. A dependency injection framework (Hilt) was not used, so the interfaces are passed through constructors by hand (decision 13).

**Benefit.** Moving nearby and map discovery to on-device computation in Iteration 5 changed only the two repositories; `NearbyBarsViewModel` and its tests kept the same interface. The nearby carousel and the map share one cached list, so opening both costs one request, and the customer's location is never sent to the server (2.7). ViewModel tests run on the JVM with fakes, without a server or a device, which keeps the JVM coverage gate (Testing Documentation 2.1) reachable without network tests.

### 3.7 Observer: Screen State Through StateFlow

**Where.** Every Android ViewModel that loads data (for example `ui/customer/NearbyBarsViewModel.kt`, `SearchResultsViewModel.kt`, `BarDetailViewModel.kt`, `ui/auth/AuthViewModel.kt`, the owner ViewModels) and the Compose screens that collect their state (for example `ui/customer/NearbyBarsScreen.kt`, `SearchScreen.kt`).

**Problem.** A screen's data arrives later than the screen is drawn and can change at any time: the location fix arrives, the bars load, the request fails, the user retries, or the device rotates and the screen is created again. Several parts of the UI often show the same data (the nearby carousel and the map both read the selected bar). Each loading screen must show loading, success, empty, error and retry states (AGENTS.md). Pushing results into the views by hand from callbacks would update a screen that is no longer visible, lose state on rotation, and leave parts of the UI out of date.

**Solution.** Each ViewModel is the subject: it holds its screen state in a private `MutableStateFlow` and exposes it read-only as `StateFlow`. The state is one sealed type that lists every case. Compose screens are the observers: `collectAsStateWithLifecycle()` subscribes while the screen is at least started, and every new value redraws the parts of the screen that read it. Observers never change the state; they call ViewModel methods such as `refresh()`.

```kotlin
// ui/customer/NearbyBarsViewModel.kt: the subject
sealed interface NearbyUiState {
    data object LoadingLocation : NearbyUiState
    data object LoadingBars : NearbyUiState
    data class Success(val origin: NearbyCoordinate, val bars: List<NearbyBar>) : NearbyUiState
    data object Empty : NearbyUiState
    data class Error(val message: String, val canRetry: Boolean = true) : NearbyUiState
    // … permission and location-service states
}

private val _state = MutableStateFlow<NearbyUiState>(NearbyUiState.Initial)
val state: StateFlow<NearbyUiState> = _state.asStateFlow()

query = viewModelScope.launch {
    val point = locationSource.currentLocation()
    if (version != requestVersion) return@launch          // a newer refresh already started
    _state.value = NearbyUiState.LoadingBars
    val nearby = barsSource.listNearbyBars(point, NEARBY_CAROUSEL_RADIUS_METERS)
    _state.value = if (nearby.isEmpty()) NearbyUiState.Empty else NearbyUiState.Success(point, nearby)
}

// ui/customer/NearbyBarsScreen.kt: an observer
val state by viewModel.state.collectAsStateWithLifecycle()
when (state) { is NearbyUiState.Success -> …; NearbyUiState.Empty -> …; is NearbyUiState.Error -> … }
```

| Role | Component |
|---|---|
| Subject | ViewModels holding `MutableStateFlow` (for example `NearbyBarsViewModel.state`, `.map`, `.markers`; `selectedBarId` from `SavedStateHandle.getStateFlow`) |
| Observable state | Sealed state types such as `NearbyUiState` and `MapDiscoveryState`, one case per screen state |
| Observers | Compose screens collecting with `collectAsStateWithLifecycle()` (`NearbyBarsScreen`, `SearchScreen`, and the other screens; about 50 collection points) |
| Lifecycle | `viewModelScope` cancels the ViewModel's work when it is cleared; `collectAsStateWithLifecycle` stops observing while the screen is in the background |

**Alternatives.** `LiveData` does the same on Android but fits Kotlin coroutines and Compose less well and has no built-in initial value or equality check. Callbacks or event buses would let screens miss updates and keep references to destroyed screens. A single global app state (Redux style) would be heavier than needed for screens that rarely share data.

**Benefit.** A screen always draws from the latest state, including after a rotation, because a `StateFlow` always has a current value and the ViewModel survives configuration changes. The sealed state types make the compiler check that every screen handles every case, which is how the loading, empty, error and retry rule is kept. Every part of a screen that reads the same state is drawn from the same value: in `NearbyBarsScreen` the bar list, the map markers and the selected bar cannot disagree. ViewModel tests read `state.value` after each step without any UI, which is how most JVM tests check behaviour.
