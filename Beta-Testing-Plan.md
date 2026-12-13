# Beta Testing Plan

- **App:** BottleMap (Android), ONE store
- **Beta period:** December 7 to December 11, 2026
- **Plan written:** November 29, 2026 (Iteration 5)
- **Status:** Prospective plan. Changes after this date are recorded in [Changes to This Plan](#7-changes-to-this-plan)
- **Related:** [[Testing Documentation]] (chapter 4 for the AI module, chapter 7 for alpha and beta results), [`backend/DEPLOY.md`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/backend/DEPLOY.md) (operations, kill switches, halt rules)

## 0. Overview

We wrote this plan on November 29, before the beta started, and fixed the success criteria at the same time. There were two things we wanted to check with users from outside the class: whether a customer quickly finds a bar that serves the whisky they want, and whether an owner can put a real menu online with one photo. We decided to measure the customer side by search success and the time it takes to reach a bar page, and the owner side by how many owners who open a review go on to publish (sections 2 and 4).

The beta ran from December 7 to 11, with the 4 testers the course assigned and 3 people the team invited (1 bar owner and 2 customers). On the customer side we got enough data to judge. From November 13 to December 10, 40 of 51 searches (78%) found a bar that serves the whisky, above the 70% target. On the owner side there was no data to measure, because the owner we invited published one beer menu on December 6, the day before the beta, and uploaded no new menu during it. That owner did try the app and gave us comments instead. They liked the shelf-style menu screen and asked us to show more about each bar and about how the drinks are categorized. Section 7 lists what changed from this plan, and the results are in the [[Release Readiness Report]] and [[Testing Documentation]] 7.2.

## Table of Contents

0. [Overview](#0-overview)
1. [What the Beta Is For](#1-what-the-beta-is-for)
2. [Beta Objectives](#2-beta-objectives)
3. [Participants and Distribution](#3-participants-and-distribution)
4. [Telemetry and Instrumentation Plan](#4-telemetry-and-instrumentation-plan)
5. [AI Quality Evaluation](#5-ai-quality-evaluation)
6. [Feedback and Bug Handling](#6-feedback-and-bug-handling)
7. [Changes to This Plan](#7-changes-to-this-plan)

## 1. What the Beta Is For

BottleMap promises two things:

- **To a customer:** "Find a bar that serves the whisky you want, quickly, and trust what you see enough to go there."
- **To a bar owner:** "Put your real menu online from a photo, with the AI doing most of the work."

The alpha (November 30) checks that the core tasks work when other students follow our scenarios in class. The beta checks whether these two promises hold when people outside our team use the app **on their own phones, at their own pace, without us next to them**. The objectives below are written as questions about these promises, and every metric in this plan exists to answer one of them.

On the customer side, knowing *that* a customer searched and opened a bar is not enough. We also measure *whether a bar serving the whisky was found*, *why not* when it was not, and *how long it took* (see [4.2](#42-customer-metrics)). On the owner side, we measure whether a real owner gets a menu online and how much of the AI's work they had to correct (see [4.3](#43-owner-metrics) and [5.2](#52-during-the-beta-real-menus)).

## 2. Beta Objectives

Each objective has a question, why it matters, the evidence, and a success criterion fixed before the beta.

| # | Question | Why it matters | Evidence | Success criterion |
|---|---|---|---|---|
| **O1** | **Can a customer find a bar that serves the whisky they look for?** | A search with no bar is the moment the app fails its promise. The cause decides the fix: a whisky missing from the catalog needs catalog work; a whisky in the catalog that no bar serves needs more bars and owners. | `search_completed.result` for product and brand searches (4.2) | At least **70%** of product and brand searches end with at least one serving bar (`found`). Searches with no bar are broken down by cause and reported |
| **O2** | **Does a customer find it quickly?** | The app is worth opening only if it is faster than the usual way of moving between map apps, blogs and Instagram. In our [[Pilot Survey Results]], 4 of the 5 respondents who had looked for a bar serving a specific drink took more than 5 minutes on their most recent search, and one of them more than 30 minutes. The survey times are what respondents remember, and ours are measured by the app, so the comparison is indicative only. | `bar_detail_opened.seconds_since_search`, per search episode (4.2) | In at least **70%** of the search episodes that reach a bar page, the bar page is opened within **60 seconds** of the episode's first search |
| **O3** | **Can a real owner put a menu online with the AI, with little correction?** | Customers find only bars whose menus are online, so the customer side depends on this. The AI is what makes it cheap enough for an owner to do. | Owner funnel events and review decisions (4.3, 5.2) | At least **90%** of menu reviews opened end in a publish, and at least **70%** of publishes take under **10 minutes** from opening the review. AI quality criteria are in [5.2](#52-during-the-beta-real-menus) |

## 3. Participants and Distribution

### 3.1 Testers

| Group | Target number | Who | How they are found |
|---|---|---|---|
| In-class testers | About 3 | Students assigned by the course | Assigned by the teaching team |
| Out-of-class customers | **2 or more** | People who drink whisky at bars and look for a specific bottle, not only people who already know the bars in Gwanak-gu | Personal invitation through the team members' own contacts |
| Out-of-class owners | **1 or more** | A person who runs a bar in Gwanak-gu that serves whisky | Direct contact with bars, starting with the bars whose owners helped us with menu photos before |

- The out-of-class testers are counted and reported separately from the in-class testers, and objectives are reported for both groups and for all testers together.
- An owner tester needs a real business registration certificate, because owner applications are checked against the National Tax Service and approved by an operator. Customers need no account.
- Team members use `dev` builds, which are excluded from every metric (4.1).

### 3.2 Distribution and Schedule

- **Why a closed beta:** an open beta is not useful for us. The app covers only bars in Gwanak-gu, and owner accounts need an operator's approval. The beta is invitation-based instead: the app is public on ONE store, and we send the install link and a short guide to invited testers only.
- **Install:** from ONE store, on Android 8.0 or later. Owners sign in with Google.
- **Build:** the beta build is the alpha build plus the alpha fixes and the telemetry additions of this plan, uploaded to ONE store with a higher `versionCode`. An upgrade install over the alpha build is checked on a real phone before it is sent.

| Date | Step |
|---|---|
| Dec 3 | Beta build on ONE store; upgrade install checked |
| Dec 4 to 6 | Invitations and install guide sent; owner testers' applications approved |
| Dec 7 to 11 | Beta: testers use the app on their own; daily triage (6.2) |
| Dec 12 to 13 | Results in [[Testing Documentation]] chapter 7.2 and the Release Readiness Report |

## 4. Telemetry and Instrumentation Plan

### 4.1 Sources

| Source | What it records | Used for |
|---|---|---|
| Google Analytics for Firebase | The app events in 4.2 and 4.3; automatic `first_open` and `session_start` | Customer and owner metrics, exposure |
| Firebase Crashlytics | Crashes and ANRs, with the screen route, app version and device | Stability |
| Server request log (journald) | One line per request: method, route template, status, duration in ms. No query, body or headers | Latency and error guardrails; summarized with `backend/scripts/request_stats.py` |
| Database, read-only queries | Owner applications, menu imports, review decisions, publishes | Owner funnel and AI quality on real menus (5.2), counted on the server so the owner web is included |

- Every app event will carry the user property `release_channel` (`dev`, `alpha`, `beta`), set per build. Only `beta` is counted, so team phones and alpha data are left out.
- **Exposure** is counted as user-days: the sum over days of the devices that opened the app that day. Crash, ANR and report counts are given with the user-days. With a few testers, one crash moves a rate a lot, so each rate in [4.4](#44-stability-and-performance) is reported with its counts (for example, 1 ANR in 40 user-days).

### 4.2 Customer Metrics

These answer O1 and O2. Events marked **new** or **changed** are added in the beta build; the rest are in the app since the alpha.

**Search episode.** A search episode starts at a search and ends when a bar page is opened from a search or when the app has been in the background for 30 minutes. For each episode, only the first bar page opened from a search is counted, and its time is measured from the first search of the episode. The next search starts a new episode. So searching again with other words does not restart the clock, a search left for hours does not count against a later one, and opening more bars to compare them does not count as slow. Episodes that end without a bar page are reported as abandoned searches.

| Metric | Definition and calculation | Event and parameters | Objective |
|---|---|---|---|
| Search success | Product and brand searches with `result = found` ÷ all product and brand searches | `search_completed {kind: product / brand / bar_name, result: found / sold_out_only / no_bar / no_product}` (**changed**: `has_results` becomes `result`) | O1 |
| Why a search failed | Share of each failing `result` among failed searches. `no_product`: the whisky is not in the catalog. `no_bar`: it is in the catalog but no bar serves it. `sold_out_only`: the only bars that serve it have it sold out | Same | O1 |
| Time to a bar | Search episodes whose first bar page opened within 60 s of the episode's first search ÷ search episodes that reach a bar page | `bar_detail_opened {source: search / nearby / map / popular, seconds_since_search: <30 / 30-60 / 60-180 / 180+}` (**changed**: `seconds_since_search` is measured per search episode as defined above and attached only to the first bar page of an episode; the event itself is still sent for every bar page. The alpha build measures from the latest search and attaches it to every bar page opened from a search) | O2 |
| Abandoned searches | Search episodes that end without a bar page ÷ search episodes. An episode is counted by the search that starts it. Read together with the search results of O1 | `search_completed {starts_episode: true / false}` (**new** parameter), `bar_detail_opened` | O2 |
| Nearby use | Share of nearby openings with location denied | `nearby_opened {permission: granted / denied}` | Context for O2 |
| Feature usage | Count of each feature's event, and the same count ÷ user-days: search by kind, nearby, map, bar page by source, owner application, menu import, review, publish, problem report | The events in 4.2 and 4.3 | All |

### 4.3 Owner Metrics

| Metric | Definition and calculation | Event or source | Objective |
|---|---|---|---|
| Application completion | Submitted ÷ started, by type (claim an existing bar, register a new one) | `owner_application_started`, `owner_application_submitted`, `owner_application_failed {error_code}` | O3 |
| Menu import success | Imports that reached review ÷ imports started; failures by stage and error code | `menu_import_started {source, photos}`, `menu_import_failed {stage, error_code}` | O3 |
| Review to publish | Publishes ÷ reviews opened | `menu_review_opened`, `menu_published`, `menu_publish_failed {error_code}` | O3 |
| Review time | Publishes within 10 minutes of opening the review ÷ publishes | `menu_published {minutes: <3 / 3-10 / 10-30 / 30+, needed_check: 0 / 1-5 / 6+}` | O3 |
| AI quality on real menus | See [5.2](#52-during-the-beta-real-menus) | Database and our check against the photos | O3 |

### 4.4 Stability and Performance

These are guardrails: a beta that breaks them is fixed, or the feature is turned off, before anything else.

| Signal | Definition and calculation | Source | Threshold |
|---|---|---|---|
| ANR rate | User-days with at least one ANR ÷ user-days, with the ANR count | Crashlytics | Below **1%** |
| Crashes | Crash count and crash-affected user-days ÷ user-days, with the screen and app version of each crash | Crashlytics | Below **1%** of user-days. Any crash in a core task is severity 2 or higher (6.2) |
| Response time, server | p50 and p95 duration per route, from the request log. Core routes: customer search (`/api/search/bars`, `/api/search/nearby-bars`, `/api/search/map-bars`), the bar page (`/api/bars/{barId}/menu`), and menu photo upload (`/api/bars/{barId}/menu-imports`) | Request log, `backend/scripts/request_stats.py` | Search and bar page p95 at most **2 s**; upload reported |
| Response time, menu extraction | p95 time to read one menu photo, after the upload has answered | Extraction record | Reported; 60 s is the reference from [[Testing Documentation]] 4.5 |
| App cold start | Time from tapping the icon to the first screen, measured 5 times on a real phone with `adb shell am start -W` | Measured by the team | Below **1.5 s** |
| Server errors | 5xx responses ÷ all responses, per day and in the busiest 10 minutes | Request log | At most **1%** |
| Traffic | Requests per minute, and the busiest 10 minutes of each day | Request log | Reported, to read the latency and errors above |
| API errors seen by the app | Count by endpoint and error code | `api_error {endpoint, http_status, code}` | Reported |

The server also recovers on its own when it fails, so that the beta and its data collection keep running: systemd restarts the API whenever it stops, and a watchdog restarts it after 3 failed readiness checks (`/health/ready`, which also checks the database). AI features can be turned off with server settings while owners keep entering menus by hand (`backend/DEPLOY.md` section 7).

### 4.5 Privacy and Consent

- **Consent and opt-out:** the first screen has a "사용 기록 보내기" check, and the same switch is in My Info. It turns Analytics and Crashlytics on and off together. The [privacy policy](https://bottlemap.o-r.kr/privacy) lists what is collected.
- **No personal data in events, by construction:** every event parameter is an enum, a Boolean or a bucket in the code (`TelemetryEvent`), so free text cannot be sent. We never send search text, coordinates or addresses, names, email addresses, account IDs, business numbers, photos or menu text. A nearby search is recorded only as `nearby`.
- The advertising ID is not collected, and `setUserId` is not used.
- The server request log keeps the route template only (`/api/bars/{barId}`), not IDs, queries or bodies. The server's separate access log keeps the query of each request, including the search text, but removes the customer's location (`lat`, `lng` and the map area) before writing. It stays on the server and is listed in the privacy policy.
- Firebase Analytics also collects an approximate region estimated from the IP address and the device model and OS version, on its own. These are listed in the privacy policy too.
- Owner menu photos are used only to extract the menu (5.3).

### 4.6 Operation During the Beta

- Every day, the PM checks new Crashlytics issues, the top API error codes, the 5xx count and the customer funnel, and moves problems to GitHub issues (6.2).
- **The alpha (November 30) is the rehearsal.** The alpha build already sends the events in 4.2 and 4.3 that are not marked **new** or **changed** and the Crashlytics reports, and the server already writes the request log. So the alpha checks that they arrive and that the daily routine above works on real use. The alpha results go to [[Testing Documentation]] 7.2.
- The events added in the beta build (marked **new** or **changed** in 4.2, and `release_channel`) are not in the alpha build. Each is triggered once on a `dev` build and checked in Firebase DebugView before the beta build is uploaded.
- After the beta, the results of every metric, with their denominators, go to [[Testing Documentation]] 7.2, including whether each event arrived as planned.

## 5. AI Quality Evaluation

### 5.1 AI Features and the Offline Evaluation

The AI does two things in BottleMap, both on the owner side:

- **Menu extraction:** reads a menu photo into lines of whisky name, pour size and price (Gemini 3.8 Flash through OpenRouter, with the CLOVA OCR lines).
- **Matching:** links each line to a whisky in our catalog. Rules first, an LLM for lines the rules leave open. A line the system is unsure about is shown to the owner under "확인이 필요해요".

Their quality is measured offline on our labeled menu photos, with thresholds committed before each run ([[Testing Documentation]] [4.1](Testing-Documentation#41-plan), results in 4.2 to 4.5):

| Dimension | Metric | Threshold |
|---|---|---|
| Name extraction | Line-level whisky-name F1 (NFR-1) | ≥ 0.90 |
| Price extraction | Price accuracy of paired items (NFR-2) | ≥ 0.95 |
| Correct automatic match | Top-1 among lines whose products are in the catalog (NFR-3) | ≥ 0.90 |
| Wrong automatic match | False merges ÷ all lines (NFR-4) | ≤ 0.02 |

The beta does not replace this evaluation. It checks whether the offline results hold on menus we have never seen.

### 5.2 During the Beta: Real Menus

Two sources are used for every menu published from a photo during the beta:

- **Owner review records:** every line the owner keeps, fixes or excludes before publishing is stored with the AI's first result (read-only queries on the review records in the database).
- **Our check against the photo:** the team checks **every** published line against the menu photo, including the lines the owner did not touch. An owner is not asked to check the lines the AI confirmed, so "the owner did not change it" does not mean "it is correct". With a few owner testers this is a few menus, so checking all of them is feasible, and it is the same kind of check as the offline evaluation in 5.1.

| Measure | Definition | Source | Criterion |
|---|---|---|---|
| Wrong auto-confirmed lines | Lines the AI confirmed without a mark (first match `exact_match`) that are wrong in product or price when checked against the photo ÷ lines confirmed without a mark. Reported in two parts: errors the owner fixed, and errors that were published | Our check, review records | At most **5%** |
| Price corrections | Lines whose price the owner changed ÷ lines with a price. A change is not always an AI error (an owner may change a price on purpose), so each one is checked against the photo | Review records, our check | At most **5%** |
| Lines needing a check | Whisky lines whose first match was not certain (`ambiguous` or `unmatched`) ÷ all whisky lines. This is close to, but not the same as, the "확인이 필요해요" group in the app, which also holds lines with a price or pour size to check | Review records | Reported; shows the owner's work |
| Work the AI saved | Lines the owner published without touching them, as the AI confirmed them ÷ lines published from photo imports, reported with how many of those lines our check found correct | Review records, our check | Reported. This is the measure of BottleMap's main strength for owners: how much of a menu goes online, correctly, without the owner typing or checking it |
| Fallback use | Photos read by the fallback model (`route.stage` 1 or higher) ÷ photos | Extraction record | Reported as context for the measures above; no criterion |

### 5.3 Failure Analysis and Data

- Every wrong line, whether the owner fixed it or our check found it, is classified: extraction (name, price, pour size) or matching (wrong product, a correct product left unconfirmed, a whisky missing from the catalog).
- Each failure type that repeats becomes a new case in the offline evaluation set. Cases are only appended, and thresholds are committed before the evaluation is run again (the same rules as [[Testing Documentation]] 4.4 and 4.5).
- Menu photos from the beta stay out of the public repository and are used only for this evaluation, as the owners agreed. No other user input is collected for AI evaluation.
- If wrong menus are published, the halt rule applies: turn off LLM matching, and extraction if the wrong lines came from it (`backend/DEPLOY.md` section 7). Owners can still enter menus by hand.

## 6. Feedback and Bug Handling

### 6.1 Feedback

- **In-app problem report:** "문제 신고하기" in My Info opens a Google Form with the app version and the device filled in. The form has no name, email or phone field.
- **End-of-beta questions (optional for testers):** a short form for out-of-class testers, about whether they found the whisky they looked for, whether they trusted the price and opening hours, and, for owners, whether they would keep their menu updated this way. Answers are summarized next to the related metrics.

### 6.2 Bug Handling

| Step | Rule |
|---|---|
| Channels | In-app problem report, Crashlytics, the request log, and the testers' messages to the team |
| Tracking | Every bug becomes a GitHub issue with the label `beta` and a severity label. A report or crash is linked from its issue |
| Triage | The PM triages every day of the beta, within one day of a report |
| Severity | **1**: the app cannot be used, data is lost, or a wrong menu is published. **2**: a core task (search, bar page, owner application, menu import, review, publish) fails with no workaround. **3**: a task fails but has a workaround. **4**: cosmetic |
| Priority | Severity 1 is fixed or turned off the same day. Severity 2 is fixed in the beta fix release. Severity 3 and 4 are fixed when time allows, before the final release |
| Fix and verify | Each fix comes with a test that fails before it. It is checked on a real phone with the build that contains it, and the issue is closed with the PR link. App fixes ship in a fix build with a higher `versionCode`; backend fixes deploy on merge |
| Stop and roll back | Kill switches, rollback and the halt rules are in `backend/DEPLOY.md` section 7: for example, a severity 1 defect is turned off with a server switch, or the backend is rolled back, before it is fixed |

## 7. Changes to This Plan

| Date | Change | Reason |
|---|---|---|
| 2026-11-29 | First version | |
| 2026-12-11 | Added a summary and links to the results | The beta is over |
| 2026-12-04 | The beta build was sent to ONE store on 12/4, a day later than planned (3.2). ONE store approved it on 12/7 | A day's delay in the release build |
| 2026-12-07 | The course assigned 4 in-class testers, not about 3 (3) | Course assignment |
| 2026-12-07 | The deploy was frozen for the whole beta. Bugs were recorded with a severity but not fixed (6) | The final release followed right after the beta |
| 2026-12-11 | Counts include the team's phones: the `release_channel = beta` filter of 4.1 was not applied, because the console view we could use does not split by it | Few events, and only the Firebase console was available |
| 2026-12-11 | The owner measures (O3 and 5.2) were not measured. No menu was imported or published during the beta; the owner tester's one beer menu was published on 12/6, the day before. A test on 10 unseen menus stands in for 5.2 ([[Testing Documentation]] 4.7) | No data from real owners |
| 2026-12-13 | Server p95 and errors were read from the request log after the beta (search p95 96 ms, bar menu p95 508 ms, no `5xx` in 11,136 requests). Cold start on a real phone was not measured | Cold start is the only guardrail without a number |
| 2026-12-13 | The owner measure (O3) has no number, but the owner tester we invited used the app and told us what to add. The requests fall into three groups: bar information, names and categories, and where the map starts ([[Testing Documentation]] 7.2) | The owner side was checked through comments, not numbers |
| 2026-12-13 | Five of the beta bugs were fixed after the beta (PRs #279, #280), and the submitted APK is built from `main` `0647f191` | The freeze ended with the beta |
