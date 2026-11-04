# BottleMap — Requirements & Specifications

## Table of Contents

- [Document Revision History](#document-revision-history)
- [1. Project Abstract](#1-project-abstract)
- [2. Customers](#2-customers)
  - [2.1 General Audience](#21-general-audience)
  - [2.2 Primary Customer Types](#22-primary-customer-types)
- [3. Competitive Landscape](#3-competitive-landscape)
- [4. Functional Requirements](#4-functional-requirements)
  - [4.1 Searching for a Specific Bottle](#41-searching-for-a-specific-bottle)
  - [4.2 Comparing Bars that Serve a Bottle](#42-comparing-bars-that-serve-a-bottle)
  - [4.3 Viewing Bar Details](#43-viewing-bar-details)
  - [4.4 Registering a Menu from a Photo](#44-registering-a-menu-from-a-photo)
  - [4.5 Reviewing and Publishing Extracted Menu Data](#45-reviewing-and-publishing-extracted-menu-data)
  - [4.6 Resolving Different Names for the Same Whisky](#46-resolving-different-names-for-the-same-whisky)
  - [4.7 Discovering Nearby Bars](#47-discovering-nearby-bars)
  - [4.8 Using BottleMap as a Guest or Member](#48-using-bottlemap-as-a-guest-or-member)
- [5. Non-Functional Requirements](#5-non-functional-requirements)
  - [5.1 AI Output Quality](#51-ai-output-quality)
  - [5.2 Reliability and Usability](#52-reliability-and-usability)
  - [5.3 Performance](#53-performance)
- [6. User Interface Requirements](#6-user-interface-requirements)
  - [6.1 Figma](#61-figma)
  - [6.2 Wireframe Overview](#62-wireframe-overview)
  - [6.3 Customer Flow](#63-customer-flow)
  - [6.4 Owner / Operator Flow](#64-owner--operator-flow)
  - [6.5 Edge and Error States](#65-edge-and-error-states)
  - [6.6 UI Transition Summary](#66-ui-transition-summary)
- [7. Scope of This Specification](#7-scope-of-this-specification)

---

## Document Revision History

| Version | Date | Major Changes |
|---|---|---|
| 1.0 | 2026-09-30 | Initial version. |
| 1.1 | 2026-10-09 | Refined accuracy expectations. |
| 1.2 | 2026-10-21 | Updated customer requirements and UI wireflows for Iteration 2; clarified deferred owner features. |
| 1.3 | 2026-11-03 | Added a customer search response-time target with its first measurement on the deployed server (NFR-10, 5.3). |
| 1.4 | 2026-11-04 | Added the Naver Map AI place agent to the competitive landscape with a measured comparison against BottleMap search (I3-P16, I3-P37) (3). |
| 1.5 | 2026-11-04 | Added the five rare-bottle questions to the Naver Map AI comparison (3). |

---

## 1. Project Abstract

BottleMap is an Android application for drinkers who want to find bars serving a specific whisky. Existing map services are bar-first: users can find nearby bars, but usually cannot search by a specific bottle, while bar menus are often available only as photos, blog posts, or social-media images. BottleMap reverses this process into drink-first discovery. A user searches for a whisky and sees bars that serve it together with price, pour size, distance, and the date the menu was last updated. To make menu registration practical, a bar owner or authorized menu operator uploads a menu photo, and AI extracts product names, prices, and pour sizes. Entity resolution links different spellings of the same bottle to one canonical product while keeping different ages or editions separate. Extracted results are reviewed before publication. The MVP focuses on whisky and approximately 20 pilot bar menus in Gwanak-gu, Seoul.

---

## 2. Customers

### 2.1 General Audience

People who visit bars and want to check what they can drink before deciding where to go.

### 2.2 Primary Customer Types

- **Drinkers looking for a specific bottle**  
  Users who want to know whether a bar serves a whisky they have in mind, and at what price, before visiting.

- **Bar owners or authorized menu operators**  
  People who manage a bar menu and want their bar to be discoverable by customers searching for bottles that the bar serves, without manually re-entering every menu item.

---

## 3. Competitive Landscape

BottleMap differs from existing alternatives by supporting drink-first bar discovery. Map services help users find bars first, blogs and social media require users to inspect scattered posts manually, and Dailyshot focuses on retail bottle purchase. The AI place agent in the Naver Map app can answer "bars near here that serve <whisky>", but from visitor reviews and blog posts, not from menus. BottleMap instead turns bar-menu photos into structured product-level data so that users can search by the bottle they want to drink.

| Capability | Naver Map / Google Maps (search) | Naver Map AI place agent | Blogs / Instagram | Dailyshot | BottleMap |
|---|:---:|:---:|:---:|:---:|:---:|
| Find nearby bars | O | O | X | X | O |
| Search bars by a specific bottle | X | △ (from reviews) | X | X | O |
| Searchable structured bar-menu data | X | X | X | X | O |
| Structured price and pour-size information | X | X | X | X | O |
| Bottle search for retail purchase | X | X | X | O | X |
| Register a bar menu from a photo | X | X | X | X | O |

### Measured Comparison with the Naver Map AI Place Agent (2026-11-03)

**Method.** Near Seoul National University Station, on the same evening: 13 questions to the AI place agent in the Naver Map app (Android, 19:40–20:03 KST, 58 screenshots), and 40 queries to BottleMap search on the deployed server (19:26 KST, commit `3b34239`): 10 whiskies, each written 4 ways (English, Korean, Korean without spaces or with a common misspelling). Plain Naver Map search (the search box) was not measured.

| Question | Naver Map AI place agent | BottleMap |
|---|---|---|
| Bars that serve a given whisky | Answered 10 of 11 with a list of 2–6 bars | Found the bottle for 39 of 40 queries |
| Price at each bar | No bar price in any answer; "how much is a glass of Lagavulin 16?" was declined, and the same question for Oban 14 got retail bottle prices | 461 of 465 result rows show that bar's price |
| One-letter misspelling ("아드백 10") | Declined | Ardbeg 10, 13 bars |
| Same whisky in Korean and in English | Ardbeg 10: 4 bars in Korean, 6 in English (4 shared) | 9 of 10 whiskies return the same bars for all 4 spellings |
| What the answer is based on | Visitor reviews, blogs and web documents | The bar's own menu, reviewed before publishing, with its update date |
| Bars covered | Every place registered on Naver | The 13 bars whose menus BottleMap has |

- **Where both could be checked, Naver was right.** Of the 34 bar recommendations, 14 were bars in BottleMap, and all 14 do serve the whisky on their menu. The other 20 could not be checked.
- **Limits of review-based answers.** For Woodford Reserve it cited a review of a different edition (Double Oaked); for Lagavulin 16 it recommended a hookah bar; a review does not show whether the bar still serves the bottle. For Ardbeg 10, which 13 BottleMap bars serve, it named 2–3.
- **Rare bottles (asked on 2026-11-04).** Five whiskies that one or two bars serve were asked in the same form ("서울대입구역 근처 ○○ 파는 바 알려줘"). The agent named a bar that sells the bottle for none of them; BottleMap returned the bar and its price for all five.

| Whisky | Naver Map AI place agent | BottleMap |
|---|---|---|
| Saburomaru (사부로마루) | A seller was hard to confirm; listed 13 bars by mood, one of them a beer and Korean-liquor bottle shop | 오드비, 535 m away: five editions, 40,000–57,000 KRW a glass |
| Springbank 10 (스프링뱅크 10) | No bar near the station was confirmed to sell it; advised calling the bars | 미라보: 25,000 KRW a glass |
| High Coast (하이코스트) | Read the name as a "high-class mood" and recommended stylish lounges without mentioning the whisky (수이 and 미라보 were in the list, but by mood) | 수이 (three editions) and 미라보 (one): 25,000–30,000 KRW |
| Yamazaki Smoky Batch (야마자키 스모키 배치) | Declined twice ("I can't help with that request") | 위스키복춘: 33,000 KRW a glass |
| Ki One Tiger (기원 호랑이) | Read it as "tiger makgeolli" and put a makgeolli pub first | 테일오브테일스: 15,000 KRW a glass |

Bottles sold in one or two bars rarely appear in reviews, so a review-based agent misses them or misreads their names; this is where a menu-based index matters most. (BottleMap answers checked on the deployed server, commit `e011adf`, 2026-11-04 14:33 KST; the English "Ki One Tiger" still finds nothing and goes into the next alias update.)
- **BottleMap's one miss** was "글렌모렌지 12 라산타": the catalog lists Lasanta without its age, so the age in the query matched nothing.
- **Conclusion.** The two are complementary: the place agent covers far more bars and their mood, while BottleMap answers which bar serves this bottle and at what price.
- **Limits.** One person, one evening, 13 questions; the agent's answers can change from one ask to the next. Menus are as of their update dates. Raw data: BottleMap query results in `p37_queries.csv` and the Naver screenshots, kept by the AI owner.

---

## 4. Functional Requirements

### 4.1 Searching for a Specific Bottle

**User Story:**

As a drinker looking for a specific bottle, I want to search for bars that currently serve that bottle without signing in, so that I can choose where to visit without checking each bar's menu individually.

**Acceptance Criteria:**

1. **Submitting a Search**
   - **Given** the product search page is displayed to a guest or signed-in user
   - **When** the user enters a valid whisky name of 1–100 characters after trimming surrounding spaces and taps the search action
   - **Then** BottleMap submits the query and shows a loading state while the search is processed, without requiring login.
2. **Displaying Matching Bars**
   - **Given** the searched whisky resolves to a canonical product and appears on one or more published bar menus
   - **When** the search completes successfully
   - **Then** BottleMap displays the bars whose published menus contain that whisky and retains the submitted query.
3. **Alias-aware Search**
   - **Given** two supported Korean or English names refer to the same canonical whisky
   - **When** the user searches using either supported name
   - **Then** BottleMap resolves the queries to the same canonical product.
4. **Invalid Search Input**
   - **Given** the product search page is displayed
   - **When** the user attempts to search with a blank query or a query exceeding 100 characters after trimming
   - **Then** BottleMap prevents the search and displays an input-validation state without discarding the entered text.
5. **Search Failure**
   - **Given** a valid search query has been submitted
   - **When** the network or search request fails
   - **Then** BottleMap preserves the query, displays a recoverable error state, and allows the user to retry.
6. **No Canonical Product Match**
   - **Given** a valid search query does not match any supported canonical product
   - **When** the search completes successfully
   - **Then** BottleMap explains that no matching whisky was found and allows another search.
7. **No Bars Serving a Matched Product**
   - **Given** the query matches a canonical product but no registered bar currently lists it on a published menu
   - **When** the search completes successfully
   - **Then** BottleMap shows a distinct no-serving-bars state instead of an empty list or a no-product-match message.

### 4.2 Comparing Bars that Serve a Bottle

**User Story:**

As a drinker comparing bars that serve a bottle, I want to see the price, pour size, distance, and menu update date for each bar, so that I can compare the available options before visiting.

**Acceptance Criteria:**

1. **Result Information**
   - **Given** one or more bars match the user's product search
   - **When** the search results are displayed
   - **Then** each result identifies the bar and matching whisky and shows its published price/pour-size options and menu update date.
2. **Distance Information**
   - **Given** the user has provided a valid device location for distance calculation
   - **When** the results are displayed
   - **Then** BottleMap shows the returned distance for matching bars; without that location, results remain usable without a distance value.
3. **Selecting a Result**
   - **Given** the search results page is displayed
   - **When** the user selects a bar result
   - **Then** BottleMap opens the selected bar's detail page.

### 4.3 Viewing Bar Details

**User Story:**

As a drinker considering a particular bar, I want to view the bar's registered menu and location, so that I can check the bar in more detail before visiting.

**Acceptance Criteria:**

1. **Opening Bar Details**
   - **Given** the user has selected a registered bar from search results or nearby/map discovery
   - **When** the bar-detail page opens
   - **Then** BottleMap displays the bar's name, address, and published menu, including available price and pour-size options.
2. **Menu Freshness**
   - **Given** the bar's menu information is displayed
   - **When** the user reviews the bar details
   - **Then** BottleMap provides the menu update date when a published menu exists.
3. **Viewing the Bar Location**
   - **Given** the selected bar has usable location coordinates
   - **When** the user opens its location
   - **Then** BottleMap displays that bar on a map; when usable coordinates are unavailable, it explains that the map location cannot be displayed while keeping other bar details accessible.
4. **Copying the Address**
   - **Given** the selected bar's location screen displays an address
   - **When** the user taps the address card
   - **Then** BottleMap copies the address and shows a visible confirmation.
5. **Missing Menu and Recovery**
   - **Given** the bar-detail page has been opened
   - **When** there is no published menu, no active menu items, or a recoverable menu-loading failure
   - **Then** BottleMap explains the relevant condition rather than showing misleading items; for a request failure, it offers a retry.

### 4.4 Registering a Menu from a Photo

**User Story:**

As a bar owner or authorized menu operator, I want to register a menu by uploading a photo, so that I do not have to type every menu item manually.

**Acceptance Criteria:**

1. **Selecting Menu Images**
   - **Given** the authorized menu-upload page is displayed
   - **When** the operator chooses existing photos or captures them with the supported system-camera flow
   - **Then** BottleMap shows the selected photos for confirmation before upload.
2. **Preventing an Invalid Upload**
   - **Given** no valid photo has been selected, or the selection exceeds the supported limit of five JPEG/PNG photos
   - **When** the operator attempts to proceed
   - **Then** the upload is prevented with an appropriate input-validation message.
3. **Uploading and Extracting**
   - **Given** the operator has selected a valid set of menu photos and the target bar
   - **When** the operator starts the upload
   - **Then** BottleMap uploads the photos and shows the extraction-processing state until review data or an error is available.
4. **Showing Extracted Items**
   - **Given** menu extraction completes successfully
   - **When** the review data becomes available
   - **Then** BottleMap displays recognized product names, price options, and pour sizes where provided.
5. **Upload or Extraction Failure**
   - **Given** the selected photos are being uploaded or processed
   - **When** upload or extraction fails
   - **Then** BottleMap displays a recoverable error state and allows the operator to retry or begin a new valid upload as appropriate.

### 4.5 Reviewing and Publishing Extracted Menu Data

**User Story:**

As a bar owner or authorized menu operator, I want to review and correct AI-extracted menu items before publishing, so that incorrect product names, prices, or pour sizes are not published as the bar's menu.

**Acceptance Criteria:**

1. **Reviewing Extracted Items**
   - **Given** AI extraction has produced menu items
   - **When** the extraction-review page is displayed
   - **Then** BottleMap shows the extracted product names, prices, and pour sizes for inspection.
2. **Highlighting Items that Need Review**
   - **Given** one or more extracted items are missing, ambiguous, or unresolved
   - **When** the review page is displayed
   - **Then** BottleMap distinguishes the items needing a decision rather than silently treating them as confirmed.
3. **Correcting Extracted Data**
   - **Given** an extracted product, price, or pour size is incorrect
   - **When** the editing functionality becomes available in the MVP
   - **Then** the authorized operator can correct it before publication.
4. **Explicit Publication Confirmation**
   - **Given** the operator has reviewed the extraction results
   - **When** the operator chooses to publish
   - **Then** BottleMap presents an explicit publication-confirmation step.
5. **Successful Publication**
   - **Given** the publication confirmation is displayed
   - **When** the operator confirms publication and the request succeeds
   - **Then** BottleMap shows that the menu was published and is available to customer searches.
6. **Preventing Automatic Publication**
   - **Given** AI extraction has completed
   - **When** the operator has not explicitly confirmed publication
   - **Then** BottleMap does not publish the extracted data automatically.

In Iteration 2, menu upload, read-only extraction review, and confirmation/publishing are available in the **developer build** for authorized team operators. Direct per-item correction and owner self-service onboarding remain MVP requirements scheduled for Iteration 3; they are not represented as completed Iteration 2 customer features.

### 4.6 Resolving Different Names for the Same Whisky

**User Story:**

As a drinker, I want to find the same bottle even when its name is written differently in Korean or English, so that spelling differences do not prevent me from finding bars that serve it.

**Acceptance Criteria:**

1. **Resolving Supported Aliases**
   - **Given** multiple supported aliases refer to the same canonical whisky
   - **When** the system processes those aliases during menu registration or product search
   - **Then** BottleMap associates them with the same canonical product.
2. **Keeping Different Products Separate**
   - **Given** two whisky names differ by an identity-defining attribute such as age or edition
   - **When** BottleMap performs product resolution
   - **Then** the products remain separate canonical entities rather than being merged.
3. **Unresolved Product**
   - **Given** a menu item cannot be reliably linked to an existing canonical product
   - **When** the item reaches the authorized review flow
   - **Then** BottleMap requests human review rather than silently publishing an uncertain product match.

### 4.7 Discovering Nearby Bars

**User Story:**

As a drinker exploring bars near me, I want to browse nearby registered bars on cards and a map, so that I can discover a bar even before deciding on a particular whisky.

**Acceptance Criteria:**

1. **Nearby Bar Cards**
   - **Given** the user allows access to a usable device location
   - **When** the search home loads nearby bars
   - **Then** BottleMap presents registered active bars within the supported 1 km radius in a browsable carousel, nearest first, and allows the user to open a selected bar.
2. **Map Discovery**
   - **Given** the user opens nearby map discovery
   - **When** the map's visible area is loaded successfully
   - **Then** BottleMap shows the registered active bars in that area as selectable markers, with a map/list option and access to each bar's detail page.
3. **Searching Within the Map**
   - **Given** the nearby map is displayed
   - **When** the user searches for a registered bar by name or address, or searches for a place
   - **Then** BottleMap moves the map toward the matched bar or resolved place, or reports that the search did not find a usable destination.
4. **Unavailable Location or Map Data**
   - **Given** device location is unavailable or permission is denied, or the map request fails
   - **When** the user attempts nearby discovery
   - **Then** BottleMap displays an appropriate explanation or retry path; it does not require Google sign-in to use public discovery features.

### 4.8 Using BottleMap as a Guest or Member

**User Story:**

As a BottleMap user, I want to explore bars without an account and optionally sign in with Google, so that I can search immediately while choosing whether to identify myself.

**Acceptance Criteria:**

1. **Guest Access**
   - **Given** the app starts without a signed-in session
   - **When** the user enters customer search, results, bar detail, or map discovery
   - **Then** BottleMap allows these public customer functions without requiring sign-in.
2. **Optional Google Sign-in**
   - **Given** the user is in the guest account area
   - **When** the user completes Google sign-in successfully
   - **Then** BottleMap changes the displayed account state to a signed-in member after confirming the BottleMap user profile.
3. **Cancelled or Failed Sign-in**
   - **Given** the user has started optional Google sign-in
   - **When** the sign-in is cancelled or fails
   - **Then** BottleMap keeps public customer functions accessible as a guest and offers another sign-in attempt.
4. **Session Restoration and Sign-out**
   - **Given** a valid signed-in session is available
   - **When** the user reopens the app
   - **Then** BottleMap restores the signed-in account state; after sign-out, it shows the guest state and preserves access to public customer features.

---

## 5. Non-Functional Requirements

### 5.1 AI Output Quality

| ID | Requirement | Target |
|---|---|---|
| NFR-1 | Line-level whisky-name extraction quality from menu images | F1 ≥ 0.90 by Iteration 3 |
| NFR-2 | Price extraction accuracy from menu images | ≥ 0.95 by Iteration 3 |
| NFR-3 | Entity-resolution Top-1 matching accuracy | ≥ 0.90 by Iteration 3 |
| NFR-4 | Entity-resolution false-merge rate | ≤ 2% by Iteration 3 |

The existing AI accuracy targets are baseline goals. In subsequent iterations, accuracy and prevention of incorrect user-facing results will receive stricter evaluation, with any higher numerical targets to be agreed upon by the team.

### 5.2 Reliability and Usability

| ID | Requirement |
|---|---|
| NFR-5 | AI-extracted menu data must be reviewed and explicitly confirmed by a human before publication. |
| NFR-6 | Menu upload, extraction, and product-search failures must be presented as recoverable user-facing states with an appropriate retry path. |
| NFR-7 | Search results must show the menu update date so that users can judge the freshness of the displayed menu information. |
| NFR-8 | Empty search results must be shown as an explicit empty state rather than as a blank list. |
| NFR-9 | The Android application must support Samsung Galaxy S22 and Galaxy S23 test devices. |

### 5.3 Performance

| ID | Requirement | Target |
|---|---|---|
| NFR-10 | Customer search response time on the deployed server (`GET /api/search/bars`), as seen by a client in Seoul | p95 < 500 ms |

**Measured on 2026-11-03** (01:44 KST, deployed commit `0efb4df`, AWS EC2 t3.micro): p95 26–61 ms over three query types (brand name, exact product name, and a query with no result), p50 22–36 ms. The map-area and bar-name searches measured in the same session had p95 59 ms and 56 ms. The first (cold) request took about 200 ms.

**Method.** A desktop browser on a home connection in Seoul called the public API with `fetch` and `cache: no-store`: one warm-up pass, then 30 sequential requests per query type, timed end to end (network + server, without the app's rendering). The server then held 5 bars with published menus, so the measurement is repeated after more bars are loaded. Details: [`docs/search_latency_i3.md`](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/main/docs/search_latency_i3.md).

The 500 ms target leaves room for mobile networks and a larger catalog.

---

## 6. User Interface Requirements

BottleMap's Iteration 2 wireflows cover customer search, nearby/map discovery, optional account sign-in, and the owner/operator menu-registration flow. The screens use Android-sized frames. The representative flows below illustrate the primary tasks; the linked Figma file documents additional input, loading, empty, failure, retry, and navigation cases.

### 6.1 Figma

**[Figma Link](https://www.figma.com/design/nGYPajzuOJbNpBInQlXP6b/BottleMap-Wireframe-I2?node-id=0-1)** — Iteration 2 customer and owner wireflows.

### 6.2 Wireframe Overview

![Iteration 2 wireflow overview](docs/images/requirements/overview.png)

*Figure 1. BottleMap navigation overview.* The customer app opens on Search and offers My Page through a header action rather than a bottom navigation bar. The developer build additionally provides an entry to the owner/operator menu-registration flow. Screen Back returns to the previously visited screen; entering and returning from a map or detail page preserves relevant search or map context.

### 6.3 Customer Flow

![Customer search to bar detail wireflow](docs/images/requirements/search.png)

*Figure 2. Customer search, matching bars, and bar detail.* A valid query leads through loading and results to the selected bar and its location.

The customer main flow is:

**Product Search → Search Loading → Matching Bar Results → Bar Detail → Single-Bar Map**

**Product Search**

The Search screen is the default customer entry point. A guest or signed-in user enters a Korean or English whisky name and taps the search action. Blank names and queries over 100 characters are not submitted. The entered query remains visible through loading, results, and recoverable errors.

**Search Results**

Matching bars appear as result cards with the whisky name, price/pour-size options, menu update date, and distance when device location is available. Selecting a card opens that bar's details. Unknown canonical products and recognized products with no serving bars show different empty messages.

**Bar Detail and Location**

Bar Detail shows the selected bar's name, address, current published menu, and freshness date. Tapping the location action opens a single-bar map; tapping its address card copies the address and shows feedback. Missing menu entries and unavailable map coordinates are explained rather than displayed as valid results.

![Nearby bar map discovery wireflow](docs/images/requirements/map.png)

*Figure 3. Nearby map exploration.* Users can move the map, search places, inspect markers, and open a bar.

**Nearby Bars and Map Discovery**

When location access is available, the Search home shows a 1 km nearby-bar carousel. Tapping a card opens Bar Detail. The map action opens a Kakao map of registered bars in the visible area; users can select a named marker, switch between map and list, search registered bars or other places, and open the selected bar. Map results depend on the visible area, whereas the home carousel uses the user's location and 1 km radius. Google sign-in is not required.

![Guest and Google login wireflow](docs/images/requirements/login.png)

*Figure 4. Optional account access.* A guest can sign in with Google or continue using public customer screens without an account.

**Guest / Member Account**

The My Page action opens an account screen. The user may continue browsing as a guest, initiate optional Google sign-in, or view the signed-in account. A cancelled or failed sign-in returns to guest access; sign-out returns the account to the guest state. Customer search and maps remain available regardless of login state.

### 6.4 Owner / Operator Flow

![Owner bar selection and upload wireflow](docs/images/requirements/ownerFlow.png)

*Figure 5. Owner menu registration entry.* An authorized operator selects a bar and prepares menu photos in the developer build.

The owner/operator main flow is:

**Bar Selection → Menu Photo Selection → Upload / Extraction Processing → Extraction Review → Publish Confirmation → Publish Success**

**Menu Capture / Upload**

In the Iteration 2 developer build, an authorized team operator selects a bar and chooses the upload mode. Up to five supported menu photos can be selected from the gallery or captured using the system camera. The user reviews the photo selection before upload; a missing or invalid selection cannot be submitted.

**Processing and Extraction Review**

The app displays upload/extraction progress before showing extracted menu items, options, and proposed changes. The Iteration 2 review screen is read-only. Items with unresolved or incomplete data require additional human judgment; individual correction and owner self-service are deferred to Iteration 3.

**Publish Confirmation / Success**

The operator must explicitly confirm the proposed menu before it becomes searchable. The app then displays publication success or an error/recovery state. No AI extraction output is published solely because processing finished.

### 6.5 Edge and Error States

![Customer search edge and error wireflow](docs/images/requirements/Error.png)

*Figure 6. Representative search failures.* Invalid input is blocked before a request. A successfully processed query may produce either no canonical match or no currently serving bars; these are separate empty states. Network/server errors preserve the query and offer Retry.

Additional states are covered in the [complete Figma wireflows](https://www.figma.com/design/nGYPajzuOJbNpBInQlXP6b/BottleMap-Wireframe-I2?node-id=0-1):

| Flow / State | Trigger or Input | UI Response / Recovery |
|---|---|---|
| Search validation | Blank query or more than 100 characters | Prevent submission; show validation and retain input. |
| Canonical no match | Supported product cannot be identified | Explain that no matching whisky was found; offer another search. |
| No serving bars | Product matches but no active bar currently offers it | Explain that no registered bar serves it; offer another search. |
| Search error | Network or API failure | Keep query; show Retry. |
| Bar Detail empty/error | No published menu, no active items, failed load, or bar removed | Explain the state; Retry recoverable errors or return to the list. |
| Location / map data | Permission denied, location unavailable, invalid coordinates, or map request error | Explain unavailable data, preserve other information, and provide Retry or manual navigation where applicable. |
| Map discovery | No bars in view, invalid/overly wide map area, or place not found | Show no-results or zoom-in guidance; allow map movement, a revised search, or Retry. |
| Optional Google login | User cancels or sign-in fails | Continue as guest; allow retry without blocking customer screens. |
| Owner photo selection | No photo, unsupported photo, or too many photos | Reject invalid selection; allow photo change. |
| Owner upload/extraction | Upload failure, processing failure, or existing unfinished import | Show status and an appropriate retry/new-upload or resume path. |
| Owner review/publish | Unresolved item, confirmation cancelled, or publication rejected | Do not publish automatically; show the review or error state and recovery action. |

### 6.6 UI Transition Summary

| Flow | From | User Action / Event | To / Result |
|---|---|---|---|
| Customer | Product Search | Enter valid whisky name; tap Search | Search Loading, then results or distinct empty state |
| Customer | Product Search | Submit invalid input | Remain on Search; show validation |
| Customer | Search Loading / Results | Network or API failure; tap Retry | Retry using the retained query |
| Customer | Search Results | Tap bar card | Bar Detail |
| Customer | Bar Detail | Tap location | Single-Bar Map, or location-unavailable message |
| Customer | Single-Bar Map | Tap address | Address copied with feedback |
| Customer | Search home | Swipe a nearby card; tap card | Next nearby bar / selected Bar Detail |
| Customer | Search home | Tap nearby map | Nearby Map |
| Customer | Nearby Map | Pan/zoom; select marker or list item | Updated visible-area bars / selected Bar Detail |
| Customer | Nearby Map | Search a bar or place | Map recenters or reports no match |
| Customer | Search header | Tap My Page | Guest or signed-in Account screen |
| Customer | Guest Account | Complete, cancel, or fail Google sign-in | Member Account on success; Guest on cancel/failure |
| Customer | Member Account | Sign out | Guest Account |
| Owner | Bar Selection | Select bar and upload mode | Menu Photo Selection |
| Owner | Menu Photo Selection | Choose/capture valid photos; tap Upload | Upload / Extraction Processing |
| Owner | Upload / Extraction Processing | Processing completes | Extraction Review (read-only in I2) |
| Owner | Extraction Review | Tap Publish | Publish Confirmation |
| Owner | Publish Confirmation | Confirm / Cancel | Publish Success / return to review |
| Owner | Upload / Publish | Operation fails | Error state and available recovery action |

---

## 7. Scope of This Specification

The functional requirements above describe the mandatory BottleMap MVP, not only the features delivered in Iteration 2. Customer search, nearby/map discovery, bar details, and optional Google sign-in are part of the Iteration 2 customer-facing beta. Owner/operator menu registration and read-only review/publish are available in the developer build; direct item editing and owner onboarding are deferred to Iteration 3. Features identified in the proposal as potential accessory features—such as natural-language search, reviews/community, taste-based recommendations, new-arrival feeds, additional drink categories, and advanced analytics—are not requirements of Version 1.2.
