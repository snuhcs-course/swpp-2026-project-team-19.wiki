# BottleMap — Requirements & Specifications

## 0. Overview

BottleMap is for people who know which whisky they want but not which bar to go to. Map apps cannot search bars by a drink's name, blogs and Instagram mean digging through scattered posts one by one, and Dailyshot only lists shops that sell whole bottles. All of this comes from one fact: a bar's whisky list usually exists only on the paper menu inside the bar. So the requirements here have two sides. A customer searches by whisky name and finds the bars that serve it, and an owner puts a menu online with one photo of the paper menu. Section 3 compares BottleMap with the existing services.

Section 4 lists the ten user stories and their acceptance criteria. In Iteration 3 we picked five of them for acceptance testing: searching for a bottle (4.1), viewing bar details (4.3), registering a menu from a photo (4.4), reviewing and publishing the result (4.5), and applying to manage a bar (4.9). All 42 rows we ran in UAT Cycle 2 were accepted. Counted by criterion, though, 31 of the 39 were fully verified. The other 8 were only partly checked or not run, because they need a situation we could not set up in class, such as the tax office lookup being down, an extraction failure, an upload cut off midway, or a review changed on another device ([[Testing Documentation]] 5.2).

Two of the non-functional targets in section 5 are about the AI. Reading whisky names and prices from a menu beat both targets in the Iteration 3 and 4 evaluations, but matching each line to a catalog product did not. Bars write the same whisky in different ways, so the rules alone confirmed 77.7% of lines correctly, short of the 90% target. At first we tried to push this number up to 90%. But adding more spellings to the catalog changed almost nothing, and looser rules or letting the LLM confirm brought in more confirmed lines with wrong products mixed in ([[Testing Documentation]] 4.2, [[Design Documentation]] 2.6). A line that is not confirmed just gets one more look from the owner. A line confirmed wrongly goes online without anyone noticing, and it sends the customers who search for that whisky to a bar that does not have it. So we chose to get rid of wrong confirmations over getting more of them confirmed. Automatic confirmation is left to the rules alone, and for every other line the owner looks at the piece of the menu photo it came from and confirms with one tap. Counting that tap, 94.9% of lines end up linked to the right whisky. Since PR #276, not one automatic confirmation among the 675 lines of our labeled set has been wrong (5.1). In the load test before the beta, customer search had a p95 of 147 ms, well under the 500 ms target (5.3).

## Table of Contents

- [0. Overview](#0-overview)
- [Document Revision History](#document-revision-history)
- [1. Project Abstract](#1-project-abstract)
- [2. Customers](#2-customers)
  - [2.1 General Audience](#21-general-audience)
  - [2.2 Primary Customer Types](#22-primary-customer-types)
- [3. Competitive Landscape](#3-competitive-landscape)
- [4. Functional Requirements](#4-functional-requirements)
  - [4.1 Searching for a Specific Bottle [UAT]](#41-searching-for-a-specific-bottle-uat)
  - [4.2 Comparing Bars that Serve a Bottle](#42-comparing-bars-that-serve-a-bottle)
  - [4.3 Viewing Bar Details [UAT]](#43-viewing-bar-details-uat)
  - [4.4 Registering a Menu from a Photo [UAT]](#44-registering-a-menu-from-a-photo-uat)
  - [4.5 Reviewing and Publishing Extracted Menu Data [UAT]](#45-reviewing-and-publishing-extracted-menu-data-uat)
  - [4.6 Resolving Different Names for the Same Whisky](#46-resolving-different-names-for-the-same-whisky)
  - [4.7 Discovering Nearby Bars](#47-discovering-nearby-bars)
  - [4.8 Using BottleMap as a Guest or Member](#48-using-bottlemap-as-a-guest-or-member)
  - [4.9 Applying to Manage a Bar [UAT]](#49-applying-to-manage-a-bar-uat)
  - [4.10 Managing Bar Information and Menus](#410-managing-bar-information-and-menus)
- [5. Non-Functional Requirements](#5-non-functional-requirements)
  - [5.1 AI Output Quality](#51-ai-output-quality)
  - [5.2 Reliability and Usability](#52-reliability-and-usability)
  - [5.3 Performance](#53-performance)
- [6. User Interface Requirements](#6-user-interface-requirements)
  - [6.1 Wireframes](#61-wireframes)
  - [6.2 Welcome and Shared Navigation](#62-welcome-and-shared-navigation)
  - [6.3 UAT 4.1 — Searching for a Specific Bottle](#63-uat-41--searching-for-a-specific-bottle)
  - [6.4 UAT 4.3 — Viewing Bar Details](#64-uat-43--viewing-bar-details)
  - [6.5 UAT 4.4 — Registering a Menu from Photos](#65-uat-44--registering-a-menu-from-photos)
  - [6.6 UAT 4.5 — Reviewing and Publishing Extracted Data](#66-uat-45--reviewing-and-publishing-extracted-data)
  - [6.7 UAT 4.9 — Applying to Manage a Bar](#67-uat-49--applying-to-manage-a-bar)
  - [6.8 Other Journeys — Textual Requirements](#68-other-journeys--textual-requirements)
  - [6.9 Failure and Recovery Summary](#69-failure-and-recovery-summary)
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
| 1.6 | 2026-11-04 | Updated Iteration 3 requirements and finalized five UAT user stories. |
| 1.7 | 2026-11-06 | Marked the five UAT user stories (4.1, 4.3, 4.4, 4.5, 4.9) in Section 4. |
| 1.8 | 2026-11-06 | Made the acceptance criteria of UAT stories 4.4 and 4.5 checkable as pass or fail: the photo limits, the button and screen states the app shows, and what each failure shows (I3-P29). |
| 1.9 | 2026-11-06 | Made the acceptance criteria of UAT stories 4.1, 4.3 and 4.9 checkable as pass or fail. |
| 1.10 | 2026-11-15 | Revised the acceptance criteria of UAT stories 4.4 (AC4) and 4.5 (AC1–AC5, AC8) for Iteration 4: the review screen changed from line-by-line steps to cards, an unfinished import is resumed or canceled from Menu Management, a menu item can be published without a catalog product and appears in whisky search only after an operator links it (PR #164), and a price chosen in the review replaces the existing price. |
| 1.11 | 2026-11-20 | Updated the app wording in the acceptance criteria of UAT stories 4.4 (AC4) and 4.5 (AC1, AC4) to the build used in UAT Cycle 2 (#188): the review entry reads "메뉴 검수 이어서 하기", and the progress on the publish button counts every product line, including the lines confirmed automatically. |
| 1.12 | 2026-11-20 | Added the Iteration 4 status of NFR-1 to NFR-4 with the evaluation they come from (5.1); 4.6 AC3 follows the Iteration 4 review (publish without a catalog product, an operator links it). |
| 1.13 | 2026-11-20 | Preserved the Iteration 4 AI evaluation results and operator-linking clarification from v1.12; clarified evaluation scope and limitations; integrated current navigation, review/publication recovery, owner-web registration and five UAT wireflows with repository image paths. |
| 1.14 | 2026-12-04 | Revised two UAT criteria after the Cycle 2 comments: 4.3 AC4, a sold-out item is shown marked "품절" on the bar menu and listed after the selling bars in search (#228, #234, #235); 4.5 AC4, the publish confirmation is the "최종 확인" menu board instead of the "이대로 게시할까요?" dialog (#260), with 4.5 AC5, AC8 and the wireflow notes 6.4 and 6.6 updated to match. |
| 1.15 | 2026-12-04 | Updated Android flows, owner and operator controls, and AI extraction and evaluation for Iteration 5. |
| 1.16 | 2026-12-04 | Replaced the five UAT figures with I5 Android wireframes and updated the supporting UI flows. |
| 1.17 | 2026-12-11 | Final status of NFR-1 to NFR-4 in 5.1: NFR-3 0.777 (I5), NFR-4 0/675 after PR #276, and the result on 10 unseen menus. Added a short summary at the top. |
| 1.18 | 2026-12-13 | Review fixes: the summary and 5.1 now say which evaluation each AI result comes from, UAT as 42 executed rows with 31 of 39 criteria fully verified, and the unseen-menu result as 66 correct, 0 shown wrong and 2 unclear. Replaced the short summary at the top with section 0, Overview. |

---

## 1. Project Abstract

BottleMap helps drinkers find bars serving a specific whisky before deciding where to visit. Customers can search by catalog name or supported Korean and English aliases, choose among distinct products, and compare serving bars by price, serving size, menu update date, and distance when location is available. Guests can browse the map and inspect published menus, current availability, opening hours, and bar locations. The Android app groups menus by category and offers shelf and list views. Customers can also see published items marked sold out. Bar owners sign in with Google on Android or the owner website to request access to an existing bar or register a new one. Operators review these applications before granting access. Approved owners can maintain menus, photos, prices, discounts, sales status, and operating information. Changes to public identity and location details go through operator review. Owners can enter menu items manually or upload photos. Automated extraction reads menu lines, prices, and categories, then proposes catalog matches for whisky. Owners resolve uncertain entries, check the resulting menu, and explicitly publish it. An unlinked whisky can appear on the bar menu while awaiting operator catalog linking for bottle search. The pilot targets twenty bar menus in Gwanak-gu, Seoul.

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

Stories marked **[UAT]** (4.1, 4.3, 4.4, 4.5 and 4.9) are the key user stories for user acceptance testing. They were chosen in Iteration 3 and stay fixed from then on; their test procedures are in [[Testing Documentation]] 5.1, and the results are in 5.2.

### 4.1 Searching for a Specific Bottle [UAT]

**User Story:**

As a drinker looking for a specific bottle, I want to search for bars that currently serve that bottle without signing in, so that I can choose where to visit without checking each bar's menu individually.

**Acceptance Criteria:**

1. **Guest Search Submission**
   - **Given** the customer Search page is open with no signed-in session
   - **When** the user submits a whisky query containing 1–100 characters after trimming leading and trailing spaces and at least one letter or digit
   - **Then** the search runs without a login prompt, a loading indicator appears if the response is deliberately delayed, and the app displays either a result or an explicit empty/error state rather than a blank screen.
2. **Single Exact Product Match**
   - **Given** a query has exactly one `alias_exact` matched product with at least one available serving bar
   - **When** the search response arrives
   - **Then** the app opens the serving-bar results for that product without requiring another product choice; the displayed results identify that product and its serving bars.
3. **Multiple Product Matches**
   - **Given** a supported brand or partial query returns at least two different `matchedProducts`
   - **When** the user views the search response and selects one product
   - **Then** the app first displays separate selectable product names (including distinguishing ages/editions), then displays serving bars for the selected product only; returning to the choice screen does not lose the original query.
4. **Supported Korean and English Aliases**
   - **Given** the test catalog maps a Korean alias and an English alias to the same canonical product, and also contains a different age or edition
   - **When** the user searches using each supported alias and chooses the intended product if a choice is displayed
   - **Then** both searches identify the same canonical product, and the other age/edition remains a separate selectable product rather than being silently merged.
5. **Recent Search Reuse**
   - **Given** the user has submitted a valid search on the test device
   - **When** the user returns to Search Home, restarts the app, and selects that term from Recent Searches
   - **Then** the term is still present and selecting it repeats that search without requiring the user to retype it. Up to eight distinct terms are retained locally; returning to Search Home clears the current text field while keeping this history until it is cleared or replaced by newer terms.
6. **Popular Product Selection**
   - **Given** Search Home displays a popular-whisky card linked to an active catalog product ID
   - **When** the user taps the card
   - **Then** BottleMap searches for the specified product ID, not all products sharing its brand name, and displays only that product's serving-bar results or its distinct no-serving-bars state. Popular-list loading, empty and failure states are independent of manual search; a failed popular-list request offers Retry without disabling the rest of Home.
7. **Invalid Search Input**
   - **Given** the Search input is available
   - **When** the user attempts to submit an empty/whitespace-only query, a query longer than 100 characters after trimming, or punctuation-only text such as `!!!`
   - **Then** Search Home rejects the invalid query before submitting a normal search, explains the required input or length limit, and keeps the text available for correction. A validation error returned by the server is also shown as an input-specific error rather than a serving-bar result.
8. **Network Error and Retry**
   - **Given** the user has submitted a valid query and the test network is disconnected before the response
   - **When** the request fails, the network is restored, and the user taps Retry
   - **Then** the app displays an error with a Retry action, retains the same search query, and loads the results for that query without requiring re-entry or login.
9. **No Matching Product**
   - **Given** the test query returns `matchedProducts=[]` and `items=[]`
   - **When** the response completes
   - **Then** the app displays an explicit unrecognized-product state and provides a way to change the query; it does not claim that a known whisky has no serving bars.
10. **Known Product with No Serving Bars**
    - **Given** the test query resolves to a registered product (`matchedProducts` is not empty) but returns `items=[]`
    - **When** the product is selected, if selection is required
    - **Then** the app displays an explicit no-serving-bars state for that product, distinct from the unrecognized-product state, and allows the user to search again.

### 4.2 Comparing Bars that Serve a Bottle

**User Story:**

As a drinker comparing bars that serve a whisky, I want to see each bar's prices, pour sizes, location, and menu freshness, so that I can choose where to visit.

**Acceptance Criteria:**

1. **Result Information**
   - **Given** a search produces serving-bar results
   - **When** the user opens the result list
   - **Then** each card identifies the bar and matching whisky and displays an available price/pour-size option, the menu update date, and distance when available.
2. **Viewing and Sorting Results**
   - **Given** serving bars are listed
   - **When** the user opens the sorting choices or selects an available order
   - **Then** BottleMap offers applicable price, distance, and most-recent-update ordering; the price comparison uses the price of the option actually displayed on each card, and distance ordering is omitted without usable location. Price is the initial order when price options are available; otherwise the first available order is used.
3. **List and Map**
   - **Given** matching serving bars are displayed
   - **When** the user switches between list and map presentation
   - **Then** BottleMap presents the current matching bars in the chosen view and allows a bar to be selected.
4. **Selecting a Result**
   - **Given** a matching bar is shown as a result card or selected map marker
   - **When** the user selects it
   - **Then** BottleMap opens that bar's details.
5. **Distance Unavailable**
   - **Given** usable device location is unavailable or not permitted
   - **When** the results appear
   - **Then** BottleMap keeps bar comparison usable without inventing a distance or offering unavailable distance sorting.
6. **Preserving User Selection**
   - **Given** the user has chosen a product, sorting method, or bar within a search
   - **When** the user switches between list and map, opens Bar Detail and returns, or the device location arrives later
   - **Then** BottleMap preserves the selected product and sort order rather than unexpectedly restarting the same search or replacing the user's choice.
7. **Representative Serving Option**
   - **Given** a bar offers several serving sizes for the same whisky
   - **When** BottleMap displays the result card
   - **Then** it shows the 30 ml option if present, otherwise the serving size closest to 30 ml (preferring the larger size in a tie), and does not misleadingly label the displayed price as the minimum price. If none of the returned options has a numeric serving size, the first display-ordered option is used.

### 4.3 Viewing Bar Details [UAT]

**User Story:**

As a drinker considering a bar, I want to inspect its current menu, operating information, and location, so that I can decide whether to visit.

**Acceptance Criteria:**

1. **Opening the Correct Bar**
   - **Given** a registered bar is visible in customer search results or map discovery
   - **When** the guest selects that bar and its detail request succeeds
   - **Then** the detail page shows the selected bar's name and address, and each publicly available menu item shows its menu name and returned price/serving-size options; no login is required.
2. **Operating Information and Menu Freshness**
   - **Given** the test bar has a known `publishedAt`, `weeklyHours`, and, if applicable, `operatingException`
   - **When** the detail page loads
   - **Then** the displayed menu-update information matches `publishedAt`, and displayed hours/temporary-closure information agrees with the stored operating data; absent values are not presented as confirmed hours or dates. The Store Information tab shows the available hours, location and public phone for the selected bar.
3. **Searching Within the Bar Menu**
   - **Given** the bar's public menu contains a known item and at least one unrelated item
   - **When** the user types the known item's menu name or brand into the detail-page menu search field
   - **Then** matching menu items remain visible and unrelated ones are hidden, the bar header and address remain accessible, and clearing the query restores the results for the selected category. Local name/brand matching tolerates supported spacing and hyphen differences. If no local item matches, an alias lookup can find supported product aliases sold by this bar and has distinct loading, no-result, validation and Retry states.
4. **Sold-out Items Are Shown as Sold Out**
   - **Given** an authorized owner/operator has marked a specific published item as sold out and the public API reflects that change
   - **When** the guest refreshes that bar's detail page and searches for the same product
   - **Then** the item stays on the bar's menu marked "품절", and in the search results the bar is listed after the bars selling the product, marked "품절"; unrelated available items remain visible. When the item is back on sale, the mark is gone and the bar is listed among the bars selling it.
5. **Active and Expired Discounts**
   - **Given** the test menu contains one option whose discount is currently within `startsAt <= now < endsAt` and another whose discount has expired
   - **When** the guest opens the detail page at the recorded test time
   - **Then** the active option displays its discounted effective price, while the expired option displays its regular price and is not marked as currently discounted; both prices agree with the published API data.
6. **Location and Address Copy**
   - **Given** the selected bar has a valid published address and WGS84 coordinates
   - **When** the guest opens the location section and taps Copy on the address
   - **Then** the map appears in the same bar detail, the device clipboard contains the exact displayed address, and the bar details remain available. Android provides clipboard feedback. Tapping the call action opens the device dialer with the public phone number when one is available.
7. **Missing Information and Empty Menus**
   - **Given** a test bar lacks optional phone/description/photos or has no publicly available menu
   - **When** its detail page loads successfully
   - **Then** no phone, description, hours, or menu values are invented; missing photos use the default image, a bar with no published menu shows a no-registered-menu message, and a published menu with no available items shows a distinct no-currently-available-items message.
8. **Bar Detail Failure and Retry**
   - **Given** the guest has opened a known bar and its detail request is made to fail temporarily
   - **When** the failure is displayed, the connection is restored, and the guest taps Retry
   - **Then** the app shows a failure state rather than stale data presented as newly loaded, retains the selected bar, and successfully reloads that bar's details.
9. **Browsing Menu Categories and Views**
   - **Given** the bar has published items in multiple categories
   - **When** the guest opens the menu, changes category, or switches to list view
   - **Then** the shelf opens by default and shows items in the selected category. A whisky bottle opens its serving prices. The list shows servings and prices in place, keeps the category and search controls above the scrolling results, and marks the product used to reach the bar when applicable.

### 4.4 Registering a Menu from a Photo [UAT]

**User Story:**

As an approved bar owner or authorized menu operator, I want to add menu items using menu photos, so that I can register products without typing every item manually.

**Acceptance Criteria:**

1. **Selecting Photos**
   - **Given** an approved owner or authorized operator has selected a bar they manage
   - **When** they choose "메뉴판 사진으로 추가" from the add menu, then choose photos from the gallery or system camera
   - **Then** BottleMap shows the selected photos in upload order with a count out of 15, and accepts up to 15 JPEG/PNG photos of at most 10 MiB each and 60 MiB in total; once 15 photos are selected, no more can be added. HEIC/HEIF images can be converted to JPEG when the device supports that conversion; an unreadable or unsupported image is rejected.
2. **Protecting Existing Menu Entries**
   - **Given** a registered bar already has published menu items
   - **When** the approved owner begins the photo-add flow
   - **Then** BottleMap does not offer a full-menu replacement in this flow, and nothing on the existing menu changes before the owner publishes the reviewed import (4.5).
3. **Validation and Upload**
   - **Given** no photo is selected, a retained photo is unreadable, or the owner adds a newly selected batch that exceeds the count, per-file or total size limit or contains unusable media
   - **When** the app validates the selection and the owner checks the upload action ("사진 N장 올리기")
   - **Then** an empty or unusable retained selection cannot be uploaded. A rejected new batch is not added, an explanation is shown, and previously selected valid photos remain available and can still be uploaded. Removing photos updates the count and eligibility. With a valid selection, tapping the action uploads it and opens processing.
4. **Processing and Resume**
   - **Given** an import for the bar is still being analysed or is waiting for review
   - **When** the owner leaves the flow and opens "메뉴 관리" again
   - **Then** a photo status card shows "메뉴판 분석 중" during processing and offers to resume when review is ready. Tapping the card opens the existing job. A second import is blocked while it is unfinished. After the owner confirms cancellation and it succeeds, the add menu can start a new photo import.
5. **Failure Handling**
   - **Given** the upload request fails, or the server could not read the photos
   - **When** the failure is received
   - **Then** for a failed upload, the photo screen shows an error and keeps the selected photos so the owner can tap the upload button again; for a failed reading, the status screen shows "메뉴판을 읽지 못했어요" with a "사진 다시 올리기" button. In neither case is the menu shown as published.
6. **Daily Quota and Extraction Availability**
   - **Given** the backend has a per-user menu-photo quota or photo extraction has been paused
   - **When** an authorized user submits a new photo batch
   - **Then** a batch over the remaining quota is rejected without a partial import. The default quota is 30 photos per user and resets at midnight in Seoul, separate from the per-upload limits. When extraction is paused, new imports are unavailable, while manual entry and access to existing imports remain available.

### 4.5 Reviewing and Publishing Extracted Menu Data [UAT]

**User Story:**

As an approved bar owner or authorized menu operator, I want to inspect and correct extracted menu information before publication, so that customers do not see incorrect products or prices.

**Acceptance Criteria:**

1. **Reviewing Extracted Lines**
   - **Given** a menu-photo import is ready for review
   - **When** the owner opens the review ("메뉴 검수 이어서 하기")
   - **Then** the "메뉴 검수" screen shows the counts 게시 가능, 확인 필요 and 게시 제외, and the review list shows the cards that require a decision under "확인이 필요해요". The publishable and excluded totals remain visible. Each card that needs confirmation shows the available page/line information, original-photo crop, and recognized name and price ("가격 미인식" when no price was read). Tapping an available source crop opens the original photo. Missing coordinates or unavailable original photos have an explicit fallback rather than a fabricated crop.
2. **Resolving Uncertain Products**
   - **Given** a line was not matched to exactly one product: BottleMap guessed one whisky, found several candidates, or found no whisky in its list
   - **When** the owner reviews that card
   - **Then** the owner confirms the guess ("맞아요"), picks one candidate and taps "확인", or confirms the name that was read as a new menu item ("새로운 메뉴예요"); the card stays under "확인이 필요해요" until one of these is done, and BottleMap never confirms such a line by itself. A card that is ready to publish can be left out with "이번 게시에서 제외". The owner can also search for a different catalog whisky, edit the recognized name/category, or explicitly keep the item unlinked when no suitable catalog product exists. When catalog search ends through "찾는 위스키가 없어요", the confirmation field keeps the extracted or explicitly edited menu name. Confirming that name links a unique exact catalog match while retaining the menu name. Missing or ambiguous matches go to operator review. Only cards with all applicable checks satisfied become publishable.
3. **Correcting Prices and Pour Sizes**
   - **Given** a line whose price was not read ("가격 미인식"), or whose price or pour-size options are wrong
   - **When** the owner edits the options of that card
   - **Then** the owner can correct prices and serving options. Prices must be whole KRW from 1 to 99,999,999; numeric serving sizes must be whole millilitres from 1 to 32,767, or the owner can choose Bottle. Duplicate serving sizes are rejected. Missing/invalid prices show "가격을 확인해 주세요." and unresolved checks keep the card under "확인이 필요해요". A whisky card moves to "바로 등록할 수 있어요" only when its name/product, price and serving checks all pass. The editor permits adding up to three options without silently discarding extra options already present in imported data.
4. **Publication Confirmation**
   - **Given** the owner is reviewing an import
   - **When** they go to the publish button at the bottom
   - **Then** while any card needs confirmation, the button is disabled, shows the progress as completed product lines out of all product lines, counting the lines confirmed automatically (for example "검수 3/8 완료"), and says how many items must be reviewed first. Explicitly excluded product cards count as completed; grouped secondary rows and non-product headings are not counted as additional product cards. When no required checks remain, "모두 확인했어요." is shown; "게시하기" is enabled only when at least one item can be published, the default serving size is valid and saved, and no draft error blocks submission. Tapping it opens the "최종 확인" screen, which shows the reviewed items as a menu board by photo and the applicable counts "기존 가격 변경 N건" and "연결 없이 등록할 메뉴 N건". Tapping a line returns to its card, and the menu changes only when the owner taps "메뉴 N개 게시하기" on that screen.
5. **Successful Publication**
   - **Given** the owner has tapped "메뉴 N개 게시하기" on the "최종 확인" screen
   - **When** the server accepts the import
   - **Then** BottleMap shows the server-confirmed publication result and the items appear on the bar’s menu. A confirmed positive added count produces "메뉴에 N개를 더했어요."; zero or unavailable added counts use the applicable generic success message without inventing a positive count. Available items linked to active catalog products become eligible for customer whisky search. An unlinked whisky remains on the bar menu until an operator links it ("BottleMap에 처음 등록되는 위스키가 있어요. 운영자가 확인한 후에 검색돼요."); no fixed next-day linking schedule is promised.
6. **Failed Publication**
   - **Given** a publish request fails or its outcome is uncertain
   - **When** BottleMap receives a network, server, unknown, validation, authentication, authorization or conflict outcome
   - **Then** it shows the corresponding failure/recovery state without claiming success and preserves recoverable review decisions. Network "다시 시도" checks the server’s import status before any safe resend. Server/unknown outcomes require "게시 상태 확인" and block blind resubmission. Authentication offers re-login; validation returns to review; authorization returns to management; a menu conflict requires checking the latest state. A conflicting draft detected before publication reloads review instead of sending an unsafe request.
7. **Preserving Existing Menu Items**
   - **Given** the bar already has a published menu
   - **When** a reviewed photo import is published
   - **Then** existing items that are not in the photos stay on the menu, and their pour-size options and discounts are unchanged. A discount on a changed serving is retained only when its option identity and original regular price still match; changing the regular price does not preserve an incompatible old discount.
8. **Different Price for an Existing Item**
   - **Given** a photo line matches an item already on the menu but shows a different price
   - **When** the owner reviews that card
   - **Then** the card shows "가격을 선택해 주세요" with the current price and the menu-photo price marked "New"; the price the owner chooses is the one that is published, the "최종 확인" screen counts it ("기존 가격 변경 N건"), and after publishing the bar's menu shows the chosen price.
9. **Default Serving Size and Recoverable Review Drafts**
   - **Given** the owner is editing a review or returns to an unfinished review
   - **When** they change the default serving size, leave and reopen review, or encounter a draft-save problem
   - **Then** the default serving size accepts whole values from 1 to 999 ml and its save must complete before publishing. Compatible saved edits restore automatically without a manual device-versus-server draft chooser. Offline/save failures preserve the last recoverable checkpoint and offer recovery. A newer conflicting draft is not overwritten silently, and oversized local-only edits are not presented as server-saved.
10. **Carrying Menu Categories into Publication**
   - **Given** an import includes whisky, other drinks or food with a recognized category
   - **When** the owner reviews and publishes those items
   - **Then** the published menu uses the reviewed category. A supported category from extraction carries through unless corrected. Whisky lines can receive catalog candidates, while other items can be published as menu entries without a whisky match.

### 4.6 Resolving Different Names for the Same Whisky

**User Story:**

As a drinker, I want the same bottle to be found despite supported spelling differences, so that different written names do not hide bars that serve it.

**Acceptance Criteria:**

1. **Resolving Supported Aliases**
   - **Given** supported aliases identify the same canonical whisky
   - **When** a menu line is reviewed or the user searches with an alias
   - **Then** BottleMap links the relevant name to that canonical product.
2. **Keeping Different Products Separate**
   - **Given** two products differ by age, edition, or another identity-defining attribute
   - **When** product matching is performed
   - **Then** the products are not silently merged, even when their names are similar.
3. **Uncertain Resolution**
   - **Given** a menu line cannot be reliably linked to one catalog product
   - **When** the line reaches owner review
   - **Then** BottleMap presents candidate choices, or lets the owner publish it without a catalog product for an operator to link later, rather than publishing an unverified identity.

### 4.7 Discovering Nearby Bars

**User Story:**

As a drinker exploring bars, I want to browse registered bars on a map and in a list, so that I can choose a place even without searching for a particular whisky.

**Acceptance Criteria:**

1. **Map Discovery**
   - **Given** the customer opens map discovery
   - **When** the visible map area loads successfully
   - **Then** BottleMap shows registered bars in that area as selectable markers and provides a list view of those bars.
2. **Place and Bar Search**
   - **Given** the map is displayed
   - **When** the user searches for a registered bar, an address, or a place
   - **Then** BottleMap navigates toward a usable match or explains that no destination was found.
3. **Nearby Information**
   - **Given** the user permits access to a usable device location
   - **When** the user requests distance-based browsing or sorting
   - **Then** BottleMap shows the available distances and nearby results; if permission is unavailable, map browsing remains possible without a false distance.
4. **Map Errors and Empty Areas**
   - **Given** the map area is too wide, has no registered bars, or cannot be loaded
   - **When** the user requests the map data
   - **Then** BottleMap offers zoom-in guidance, an empty-state explanation, or Retry as appropriate.
5. **Selecting a Map Result**
   - **Given** the map shows a registered bar marker or a corresponding list result
   - **When** the user selects the bar and chooses to view details
   - **Then** BottleMap opens the selected bar's public detail page without requiring a whisky search.

### 4.8 Using BottleMap as a Guest or Member

**User Story:**

As a BottleMap user, I want to explore bars as a guest and optionally sign in with Google, so that I can use public features immediately and identify myself when needed.

**Acceptance Criteria:**

1. **Guest Access**
   - **Given** there is no signed-in session
   - **When** the user searches, opens results or bar details, or explores the map
   - **Then** BottleMap permits those public actions without login.
2. **Optional Google Sign-in**
   - **Given** the user chooses Google sign-in from the account area
   - **When** authentication and BottleMap account synchronization succeed
   - **Then** BottleMap displays the signed-in account state.
3. **Cancel, Failure, and Sign-out**
   - **Given** sign-in is cancelled, fails, or an existing member signs out
   - **When** the operation completes
   - **Then** canceling sign-in returns to the applicable originating screen without an authentication-error claim; a failure offers its retry or guest-continuation path, and completed sign-out restores Guest presentation. Public search, map and details remain available.
4. **Session Restoration**
   - **Given** a valid authenticated session is available when the app restarts
   - **When** the account area is opened
   - **Then** BottleMap restores the authenticated account presentation.
5. **Owner Entry Point**
   - **Given** a signed-in user wants to register or manage a bar
   - **When** they choose the owner entry in My Page
   - **Then** BottleMap opens the relevant application or managed-bar flow according to the user's current relationship to registered bars.
6. **First Launch and Welcome**
   - **Given** Android is opened for the first time
   - **When** the user chooses Google sign-in, "로그인 없이 둘러보기", or "매장 등록하기" on Welcome
   - **Then** guest continuation opens Search without authentication; Google sign-in follows the originating customer/account/owner intent; an owner entry requires successful authentication before owner-specific actions. Welcome itself has no bottom tabs.
7. **Shared Bottom Navigation**
   - **Given** the user has entered Android beyond Welcome
   - **When** they switch between "검색" and "내 정보" and return
   - **Then** each tab restores its own navigation state. The Search Home header has no extra account shortcut. Full-screen sign-in/error and menu-photo selection, processing and review hide the tabs; ordinary browsing and owner-management pages retain them.
8. **Age Confirmation and Appearance**
   - **Given** a first-time Android user has yet to confirm their age
   - **When** they continue into BottleMap
   - **Then** the app asks them to confirm that they are at least 19. Android follows the system appearance by default and remembers an explicit light or dark selection.

### 4.9 Applying to Manage a Bar [UAT]

**User Story:**

As a bar owner, I want to apply to register my bar or claim an existing registered bar, so that I can manage its published menu after approval.

**Acceptance Criteria:**

1. **Choosing the Correct Application Path**
   - **Given** a signed-in applicant opens Owner Registration
   - **When** the applicant first enters or reviews business information, completes the business-information check, and then searches by bar name or continues as a new bar
   - **Then** the existing-bar path retains the selected bar’s identity and proceeds to its ownership application, while the new-bar path collects the proposed name, cover photo, address and optional shop phone before menu photos; the two choices do not silently switch. Business-information checking precedes the bar-name stage in Android and on the owner website.
2. **Business-Information Entry and Review**
   - **Given** the applicant is entering business details manually or has used business-certificate OCR
   - **When** the applicant reviews the business-registration number, representative's name and opening date
   - **Then** all three values can be inspected and corrected before verification or submission; missing values, an invalid 10-digit business number/checksum, or an invalid/future opening date prevent continuation and identify the relevant field. OCR does not submit an application automatically. Changing these business fields invalidates the earlier verification result; a late result for older field values must not replace the current input.
3. **Business-Verification Outcomes**
   - **Given** the pre-application verification service has been configured to return each result in a separate UAT run
   - **When** the applicant requests business verification
   - **Then** for `matched` the app shows a verified outcome and Next proceeds; for `not_matched` it shows a mismatch explanation and returns to editable business details on Retry/Check Again; and for `unavailable` it explicitly says verification could not be completed and Continue permits filling the application without claiming approval. No application or management permission is created by this pre-check alone. A daily-limit outcome gives its reset/retry guidance rather than claiming a match. Pre-check and submission verification share 30 checks per applicant per KST day; a successful check for the same account and fields can be reused for 30 minutes.
4. **Required Application Photos**
   - **Given** the applicant is completing an existing-bar or new-bar registration in the Android app
   - **When** the applicant reaches the menu-photo step with no photo selected, or (for a new bar) reaches the cover-photo step with no photo selected
   - **Then** **Next** remains disabled until at least one menu photo is selected for either application type and at least one cover photo is selected for a new-bar application. Selected photos are previewed, and removing the last required photo again prevents continuation. An existing-bar application does not require a cover photo. Photo selection alone does not publish a menu.
5. **Required Photo Upload Failure Without Duplicate Application**
   - **Given** the applicant has selected all required photos and the server has created a `pending` application, but uploading its menu photos or new-bar cover photo is deliberately interrupted
   - **When** the applicant restores the connection and retries the same registration
   - **Then** BottleMap does not show completed-registration success for the failed upload; it reuses the pending application ID, uploads the required photos to that application, and does not create a duplicate application.
6. **Completed Registration Creates Pending, Not Approval**
   - **Given** the applicant uses Android, all required business/contact fields and application photos are present and valid, and no conflicting pending request exists
   - **When** the applicant taps **Apply** and both the application creation and required photo uploads complete successfully
   - **Then** a single application is visible in My Page with status `pending`, the uploaded menu photos (and new-bar cover photo) belong to that application, and the applicant still cannot edit the bar's published data. A completed business pre-check or created application record alone does not constitute an approved owner. Operator approval may prepare a reviewable menu import from application photos; it does not publish unreviewed menu data.
7. **Application Status and Next Actions**
   - **Given** separate test applications are prepared with `pending`, `approved`, `rejected` and `canceled` statuses
   - **When** their applicants open the application list/details in Android My Page
   - **Then** each status is displayed distinctly: `pending` offers cancellation; `approved` leads to the managed bar; `rejected` and `canceled` permit a new application rather than editing the finalized application. Canceling a pending application changes its status to `canceled` after server confirmation.
8. **Approval and Bar-Specific Authorization**
   - **Given** one applicant's application has been approved by the operator and a second bar belongs to another account
   - **When** the approved applicant opens Managed Bars in Android
   - **Then** only bars they are authorized to manage appear and can be opened for editing; an applicant with only `pending` or an `unavailable` verification result cannot enter another bar's management flow. A successful business-information check alone never grants owner permissions.
9. **Applying from the Owner Website**
   - **Given** a signed-in applicant opens registration on the owner website
   - **When** they enter business details manually or confirm editable certificate-OCR results, complete the check, identify the bar and review the application
   - **Then** the website supports existing-bar claims and new-bar applications, requires at least one menu photo for either path and a cover for new bars, validates the contact number, and submits only after the required fields/checks pass. It prepares readable images as JPEG within the upload limits: up to 15 menu photos, 10 MiB each and 60 MiB total, and a cover up to 2 MiB. A missing shop phone can be skipped. The website searches bar names from one character; Android begins at two. For an exact-name bar with an owner, the website’s "우리 매장이에요" action shows an operator-contact notice while "아니에요" continues as a new bar; current Android blocks Next for that owned-bar match.
10. **Restoring Web Drafts and Editing from Review**
   - **Given** an applicant has entered text or selected photos in the browser
   - **When** they revisit/reload the form, edit a field from review, switch accounts or explicitly sign out
   - **Then** text and the last saved checkpoint resume for the same account when browser storage is available. Unsaved photo selections are held in memory and must be picked again after reload, with guidance on review. An edit opened from review returns to review, and Back remains within the form’s applicable path. Explicit sign-out clears the browser application drafts; another account does not receive the earlier account’s draft. Stale verification results and late OCR results after leaving or choosing another photo are discarded.
11. **Web Submission and Remaining-photo Recovery**
   - **Given** a web application has been created but one of its required photo uploads fails
   - **When** the applicant retries or returns to the unfinished application
   - **Then** the website reuses the saved application identity and retries the remaining uploads without recreating the application. Once the application exists, text details are locked and only supported photo corrections remain editable. A replaced cover is sent again. Completion appears only after all required uploads succeed; a pending application with unfinished photo uploads returns to the form. Business mismatch, verification limits, an already-owned/missing bar, duplicate pending applications and invalid fields receive their corresponding correction or status-check action.

### 4.10 Managing Bar Information and Menus

**User Story:**

As an approved bar owner, I want to update my bar information, operating status, photos, and menu directly, so that customers can rely on current information without submitting a new photo-import job for every change.

**Acceptance Criteria:**

1. **Editing Bar Information**
   - **Given** the user is an approved owner of the selected bar
   - **When** they update supported bar information such as description, tags, default serving size, or phone visibility
   - **Then** BottleMap shows the saved information after the server confirms the change.
2. **Managing Hours and Closures**
   - **Given** the owner opens operating settings
   - **When** they modify normal opening hours or set or clear a temporary closure/exception
   - **Then** BottleMap displays the current operating information and reflects successful changes to the customer-facing information.
3. **Managing Bar Photos**
   - **Given** the owner opens bar-photo management
   - **When** they add, remove, or reorder a supported photo
   - **Then** BottleMap displays the updated photo collection after successful confirmation. Android permits up to 15 gallery photos, supports changing the cover and order, and prevents deleting the final remaining photo. Gallery preparation is separate from menu-import limits.
4. **Manually Editing Menu Items**
   - **Given** no conflicting menu import prevents manual editing
   - **When** the owner adds, edits, or removes a product and its price/pour-size options
   - **Then** BottleMap submits the change and updates the visible menu only after server confirmation; it explains input errors and conflicts without claiming a failed edit succeeded. The Android editor supports whisky, cocktail, snack and other-alcohol categories; whole KRW prices from 1 to 99,999,999; and distinct numeric serving sizes from 1 to 32,767 ml or Bottle. Whisky allows one to three options in the direct editor, while other categories use one price option. Extra existing imported options are protected from silent truncation.
5. **Discounts and Sold-out Items**
   - **Given** the owner edits the sales information of a listed menu item
   - **When** they configure an allowed discount, mark it sold out, or restore its availability
   - **Then** BottleMap shows the effective price or availability and does not present sold-out products as currently offered in customer search. A discount is positive and strictly lower than its regular price, starts before it ends, and ends in the future when validated. Only its active period affects the customer price. Android currently blocks conflicting manual edits and stock changes during an unfinished import. The backend permits stock changes during that import (API specification §3.14.8).
6. **Confirming Sales Information**
   - **Given** the owner has reviewed the currently listed sales information
   - **When** they explicitly confirm its freshness
   - **Then** BottleMap records a successful confirmation and shows the resulting status without implying that the menu content itself was edited. "지금도 맞아요" updates the confirmation time, rather than publication time or menu content version; a missing or empty published menu cannot be confirmed.
7. **Destructive Actions and Conflicts**
   - **Given** the owner requests a destructive change or a modification that conflicts with a newer menu version or active import
   - **When** BottleMap detects the risk or receives the conflict
   - **Then** BottleMap asks for confirmation where appropriate or shows a conflict-recovery action, and does not silently discard unrelated menu data.
8. **Requesting Changes to Public Bar Information**
   - **Given** an approved owner manages a bar
   - **When** they request a change to its name, address/location or public shop phone number
   - **Then** the existing public details remain visible while the request is pending. An operator can approve or reject it, and the owner can cancel a pending request. The owner can hide the shop phone or withdraw consent for using their contact phone. Customers see a contact phone as a fallback only when no shop phone is available and the owner has consented.
9. **Changing Visibility or Ending Management**
   - **Given** an approved owner manages a bar
   - **When** they deactivate the bar, reactivate it or end their management
   - **Then** deactivation removes the bar from public discovery while preserving the owner's management access. Reactivation restores visibility. Ending management removes the owner's edit rights and cancels their pending change requests. Permanent closure removes the bar from public discovery and ends the ownership relationship. An operator can reopen a permanently closed bar without restoring its former owner automatically.
10. **Finding and Adding Items in Menu Management**
   - **Given** an approved owner opens Android Menu Management
   - **When** they search, select a category, filter by sale status or tap Add
   - **Then** the search field, category counts and sale status controls stay above the scrolling list. The filters show all, selling or sold-out items. Each serving option shows its own price and any applicable discount. Add offers direct entry and photo import.
11. **Managing a Bar from the Owner Website**
   - **Given** an applicant or approved owner signs in on the owner website
   - **When** they open their application or choose a bar they manage
   - **Then** they can check application status, cancel a pending application, or reapply where eligible. Approved owners can manage bar information, hours, photos and sales, and enter menu items manually or upload, review and publish a photo import for the selected bar. The backend checks access on each protected action.


---

## 5. Non-Functional Requirements

### 5.1 AI Output Quality

The status column gives the final values at the end of Iteration 5. NFR-1 and NFR-2 are the Iteration 4 values; NFR-3 and NFR-4 come from the Iteration 5 re-evaluation that follows the table.

| ID | Requirement | Target | Status (final) |
|---|---|---|---|
| NFR-1 | Line-level whisky-name extraction quality from menu images | F1 ≥ 0.90 by Iteration 3 | **Met** in the I3 and I4 evaluations: prompt v1 (server) 0.931 (I3-P30), prompt v2 0.935 (I4-P46); not rerun on the final build |
| NFR-2 | Price extraction accuracy from menu images | ≥ 0.95 by Iteration 3 | **Met** in the I3 and I4 evaluations: v1 0.966, v2 0.959; I5 regression 572/572 price cells |
| NFR-3 | Entity-resolution Top-1 matching accuracy | ≥ 0.90 by Iteration 3 | **Not met**: 0.777 (502/646 lines, `full` catalog, I5). With correct one-tap recommendations added: 0.949 (613/646) |
| NFR-4 | Entity-resolution false-merge rate | ≤ 2% by Iteration 3 | **Met** on the labeled set: 0 (0/675 lines) with catalog v2.8 after PR #276; 0.0015 (1/675) before it |

The status is measured on the frozen Iteration 3 set (8 bars, 33 photos). Iteration 4 reused this set after its earlier results had informed development. These results describe performance on previously seen menus and do not establish improvement on unseen menus. The methods, catalogs and limits are in [[Testing Documentation]] 4.2 and 4.4.

NFR-3 is not met because only deterministic rules may confirm a line, which reduces the false-merge risk. The LLM layer and the embedding step reduce the owner's work instead: the lines per photo the owner must choose or register fell to 1.68 on the `full` catalog (reference: fewer than 5). On 10 menus the pipeline had never seen (2026-12-11, whole pipeline from photo to review state), 68 of 135 whisky lines were confirmed automatically: 66 verified correct, none shown to be wrong and 2 unclear; 41 of 48 one-tap recommendations were right ([[Testing Documentation]] 4.7).

Extraction values are means of three runs; the v1 values are the historical baseline, while v2 was evaluated in Iteration 4. NFR-3 is judged on known-product label lines with the `full` catalog: only correct automatic confirmations count, not a correct candidate awaiting owner confirmation. NFR-4 divides incorrect automatic confirmations by all label lines and is assessed on both `full` and `asis`; 0.0015 is approximately 0.15%. The 1.68 hard lines per photo uses `full` label input with the LLM and server steps, rather than the end-to-end photo pipeline. These conditions bound the reported status.

Source: [Iteration 4 frozen-set evaluation report](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/d490865c648d5e9bed1d80e081c3ea1bbdbc3cd7/ai/runs/2026-11-17_p46/p46_metrics.md) and [evaluation method and limitations](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/d490865c648d5e9bed1d80e081c3ea1bbdbc3cd7/ai/docs/p46_run_commands.md).

**Iteration 5 matching re-evaluation (I5-P31/P59).** The updated rules recognize supported old and new bottle ages under one catalog product and preserve articles that are part of an edition name. On the frozen set with the `full` catalog and labelled input, 502 of 646 known-product lines were automatically confirmed correctly (77.7%, below NFR-3's 90% target), with one false merge. That false merge ("Ardbeg Anthology") was removed by catalog v2.8 in PR #276 (2026-12-05, in production): 0 of 675 lines, with no other line changed. Across three runs, owners had 1.55–1.58 lines per photo to choose or register. The set informed development, and these results measure matching with labelled input. [Iteration 5 matching report](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/d7bc72d4f6c9896a8bceab1830db7767a3243579/ai/runs/2026-11-27_i5_p31/report.md)

**Iteration 5 extraction and classification (I5-P19/P64/P69).** The configured OpenRouter route reads photos with OCR and uses Gemini fallback routes when needed. Its v2.2 prompt reads menu lines, prices and categories. In the 64-photo Gemini 3.8 Flash experiment, it found all 1,143 labelled whisky lines. Of 332 non-whisky labels, it recovered 328, with 326 category matches under the original labels and 328 after two labels were revised. Cocktail base-spirit results missed the experiment's acceptance thresholds, and the published classification uses glass information where supported. The experiment measures this sample and does not establish NFR-1 or NFR-2 on the final build. [Extraction and category experiment](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/d7bc72d4f6c9896a8bceab1830db7767a3243579/ai/runs/2026-12-02_i5_category_experiments/report.md)

### 5.2 Reliability and Usability

| ID | Requirement |
|---|---|
| NFR-5 | AI-extracted menu data must be reviewed and explicitly confirmed by a human before publication. |
| NFR-6 | Menu upload, extraction, and product-search failures must be presented as recoverable user-facing states with an appropriate retry path. |
| NFR-7 | Search results must show the menu update date so that users can judge the freshness of the displayed menu information. |
| NFR-8 | Empty search results must be shown as an explicit empty state rather than as a blank list. |
| NFR-9 | The Android application must support Samsung Galaxy S22 and Galaxy S23 test devices. |
| NFR-11 | Public menu and bar discovery must be usable without Google sign-in or location permission. Without a usable device location, the app omits distance. |
| NFR-12 | The backend must validate identity and current bar permissions for protected actions, keep private applicant contact details out of public responses except for the consented phone fallback, and log request timing without query strings or request bodies. |
| NFR-13 | A database-aware readiness check must support restart and deployment rollback. Operators must be able to pause new AI photo imports while keeping manual entry available. |

### 5.3 Performance

| ID | Requirement | Target |
|---|---|---|
| NFR-10 | Customer search response time on the deployed server (`GET /api/search/bars`), as seen by a client in Seoul | p95 < 500 ms |

**Historical measurement (2026-11-03).**

**Measured on 2026-11-03** (01:44 KST, deployed commit `0efb4df`, AWS EC2 t3.micro): p95 26–61 ms over three query types (brand name, exact product name, and a query with no result), p50 22–36 ms. The map-area and bar-name searches measured in the same session had p95 59 ms and 56 ms. The first (cold) request took about 200 ms.

**Method.** A desktop browser on a home connection in Seoul called the public API with `fetch` and `cache: no-store`: one warm-up pass, then 30 sequential requests per query type, timed end to end (network + server, without the app's rendering). The server held 5 bars with published menus. Repeat this evaluation on the current deployment with representative catalog size, bar coverage and request load. The historical result does not establish the current deployment’s p95.

**Iteration 5 load measurement (2026-12-04, I5-P49).** The deployed server at `39b951a` served 17 active bars during a five-minute steady run with 30 virtual users. Client-observed p95 for bottle search was 147 ms across 1,438 steady-phase requests, within the 500 ms target for this run. Across setup, ramps and the steady phase, 0 of 5,644 client requests failed. The run used one client location and excluded bar-photo files. [Load test conditions and results](https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/d7bc72d4f6c9896a8bceab1830db7767a3243579/backend/loadtest/README.md)

---

## 6. User Interface Requirements

### 6.1 Wireframes

**[BottleMap UI — I5 Wireframe — Android Light](https://www.figma.com/design/mPljj66POY7a0Yhtzu1GDx/BottleMap-UI?node-id=131-2762)**

The I5 wireframes show the Android app in light mode and cover customer and owner journeys, including navigation, validation, publication and recovery. Arrows identify user actions or system outcomes. The following five figures summarize the selected UAT journeys; other journeys are specified in text. Each figure presents significant task states rather than every screen or scroll position. Sample bars, products and prices are illustrative. Section 4 defines the functional acceptance criteria.

### 6.2 Welcome and Shared Navigation

On first launch, the user must confirm they are at least 19 to continue. After confirmation, Welcome offers Google sign-in, guest browsing and the owner registration entry. Welcome has no bottom navigation. Guest continuation opens Search; Google authentication returns to the appropriate originating flow. Canceling or failing sign-in does not prevent public browsing; authentication/account failures expose their supported retry or guest-continuation action.

After entering the app, the bottom tabs are **검색** and **내 정보**. Each tab preserves its navigation state when switching. The Search Home header has no additional account shortcut. Full-screen sign-in/error screens and photo selection, processing and review hide the tabs. Returning to Search Home clears the current input while keeping locally saved recent terms.

### 6.3 UAT 4.1 — Searching for a Specific Bottle

![UAT 4.1 — Welcome, guest search, product choice and serving bars](docs/images/requirements/uat_4_1.png)

*Figure 1. First launch → guest Search Home → product choice for a multi-product query → serving-bar results. An unambiguous exact product skips product choice.*

Home supports a typed query, up to eight local recent terms, and independently loaded popular products. A popular card uses its product ID. Input validation distinguishes blank/overlong/punctuation-only input from network failures. Product choice keeps ages/editions separate and preserves the original query. An unrecognized product differs from a recognized product with no available bars. Retry retains the query. For a selected product, list/map and price/distance/update sorting preserve the current product; unavailable location does not invent a distance or offer unusable distance sorting. The representative serving is 30 ml when present, otherwise the closest numeric size (larger wins a tie), or the first display-ordered option when no numeric size exists.

### 6.4 UAT 4.3 — Viewing Bar Details

![UAT 4.3 — Select a bar, inspect its menu, search locally and view its location](docs/images/requirements/uat_4_3.png)

*Figure 2. Select a serving bar → inspect the matched whisky → open the menu list → search within the menu → view bar information.*

Public details show the selected bar, available photos, description/tags, hours/current exception and published menu. Categories and whisky brands organize menu entries. Menu search first filters local displayed names/brands, then uses supported product aliases when there is no local match; the alias request has loading/no-result/validation/error recovery. Clearing the query restores the menu. Sold-out items stay on the menu marked “품절” and are listed after the selling bars in search; discounts use active effective prices only. Missing information, no published menu, a published menu with no available items and request failures remain distinct. The address/phone copy controls use Android clipboard feedback and do not promise an extra app toast.

### 6.5 UAT 4.4 — Registering a Menu from Photos

![UAT 4.4 — Menu management, photo selection, AI processing and review entry](docs/images/requirements/uat_4_4.png)

*Figure 3. Approved-bar Menu Management → photo selection → upload/AI processing → card review. Photo-add preserves unrelated published items.*

The approved owner selects up to 15 photos, respecting 10 MiB per file and 60 MiB total. JPEG/PNG are supported; HEIC/HEIF conversion depends on device support. The photo strip preserves order and earlier valid selections when a newly chosen batch is rejected. Empty or unreadable retained photos block upload. Upload failure keeps the selection for Retry; extraction failure offers a new-photo path.

Menu Management reopens an existing processing job or resumes “메뉴 검수 이어서 하기”. An unfinished job blocks starting another import and conflicting manual edits. “취소하기” asks for confirmation, and the entry returns to new photo-add only after confirmed cancellation. Leaving processing or review does not publish anything.

### 6.6 UAT 4.5 — Reviewing and Publishing Extracted Data

![UAT 4.5 — Candidate selection, completed checks, final menu, successful publication and return to management](docs/images/requirements/uat_4_5.png)

*Figure 4. Select a suggested match → complete the remaining checks → inspect the final menu → confirm publication → view the result → return to Menu Management.*

The publish-button progress includes automatically confirmed product cards, as well as product cards completed by explicit review or exclusion; grouped secondary rows and non-product headings do not add duplicate product cards. The four accordion groups are **확인이 필요해요**, **바로 등록할 수 있어요**, **그 외 메뉴도 등록돼요**, and **게시에서 제외했어요**. The three summary counters combine ready whisky and other-menu cards into 게시 가능. Pending cards expose recognized names/prices and available source evidence. The owner can confirm a guess, select/search a candidate, keep a new item unlinked, correct name/category, edit up to three distinct serving options, split an incorrect grouping, choose between conflicting prices, or exclude/restore an item. Missing source coordinates or inaccessible original images have explicit fallbacks.

A card becomes publishable only after every applicable name/product/price/serving check is satisfied. The review also protects default-pour saves and recoverable versioned drafts. Compatible edits resume automatically; offline edits or recoverable save failures use the existing recovery page while preserving the last safe checkpoint. Conflicting newer drafts are not blindly overwritten, and oversized local-only input is not treated as server-saved.

“게시하기” opens the “최종 확인” menu board with the applicable price/unlinked summaries; tapping a line returns to its card. Explicit confirmation (“메뉴 N개 게시하기”) precedes server publication. A successful response supplies the publication result; the added count is used only when actually confirmed. Unlinked whisky appears on the bar menu and becomes eligible for bottle search after operator linking. The implementation provides no guaranteed next-day linking schedule. Network Retry first checks import status; unknown/server outcomes require “게시 상태 확인”; validation, auth, authorization and conflict outcomes offer their specific recovery paths.

### 6.7 UAT 4.9 — Applying to Manage a Bar

![UAT 4.9 — Business verification, bar selection, required photos, application review and pending](docs/images/requirements/uat_4_9.png)

*Figure 5. Choose a business-information entry method → check the details → select or register a bar → attach menu photos → review and submit → see the pending application in My Page.*

The applicant enters business data manually or reviews editable certificate-OCR results before verification. Matched proceeds, mismatch returns to correction, unavailable allows continuing with that outcome, and rate limiting follows its guidance. A changed business number/name/opening date invalidates the earlier check. After checking business information, the bar-name stage preserves the selected existing bar or new-bar path. Both require menu photos; a new bar additionally requires a cover photo. Required uploads must complete before success is shown, and retries reuse the matching pending application.

Android My Page distinguishes pending, approved, rejected and canceled requests. Pending can be canceled after confirmation; finalized rejected/canceled requests lead to reapplication. Approval grants management for the relevant bar only. The operator's approval may prepare a menu import from application photos but does not publish unreviewed menu data.

### 6.8 Other Journeys — Textual Requirements

| Journey | Inputs and transitions | Constraints and recovery |
|---|---|---|
| Map discovery | Search Home → visible-area map/list; pan/zoom; search a bar, address, station or place; select a marker/list entry → Bar Detail | Public use remains available without location permission. Active bars within valid bounds are shown. Overwide bounds request zoom-in; empty areas, unmatched places and request errors have distinct guidance/Retry. |
| Account and sign-in | My Page / 내 정보 → Google sign-in or owner entry; successful account sync → member; sign-out → guest | The account checks owned bars and applications before choosing registration/status/management. Authentication alone grants no bar-management right. Cancellation/failure keeps a guest-continuation path. |
| Managed-bar dashboard and preview | Choose an approved bar → open information, photos, operating status or menu management. Open customer preview to inspect the public view. | Management actions apply to the selected bar. Preview displays its published menu. |
| Store information and hours | Open 매장 정보 관리 → scroll to regular hours → set weekly hours or closed days → choose up to five tags → save. Open basic information separately to request a name, address or phone change. | Review unsaved edits before leaving. Changes to public identity or location require operator approval. |
| Operating status | Open store settings → choose the operating status → confirm the change. | The owner can set a temporary exception without rewriting the weekly schedule. |
| Gallery | Add, select cover, reorder or delete supported bar photos | At most 15 gallery photos; Android prevents deleting the final photo. Gallery preparation is separate from menu-import limits. |
| Manual menu | Search own menu; add/edit/delete supported category entries; change serving prices, discounts or sold-out state; confirm/reset where offered | Integer price, distinct-serving and discount rules from 4.10 apply. Android blocks conflicting edits during unfinished photo imports. Destructive changes ask for confirmation and show only confirmed results. |
| Freshness confirmation | Dashboard → “지금도 맞아요” for a confirmable published menu | Updates the confirmation time rather than menu content/publication time; absent or empty published menu is not confirmable. |
| Operator support | Separate `/admin` dashboard → inspect/recheck/approve/reject ownership applications; approve or reject bar change requests; reopen closed bars; resolve menu catalog checks | Operator-only actions. Catalog linking/creation requires valid current data; stale/unauthorized requests cannot claim success. |
| Owner-web application | Google sign-in → business input or certificate OCR → check/result → bar name → existing-bar claim or new-bar cover/address/shop phone → menu photos → private contact → review → completion | Both paths require menu photos; new bars require a cover. Invalid or stale business data is corrected before submission. Shop phone may be skipped; the applicant contact number is required. |
| Owner-web name matching | Enter a bar name; confirm an exact-name match | Web lookup starts at one character, Android at two. Web keeps the confirmation card for an owned-bar match: “우리 매장이에요” shows the operator-contact notice and “아니에요” chooses a new bar. Current Android blocks Next for that owned-bar match. |
| Owner-web draft and upload recovery | Resume the same account’s text/checkpoint; pick missing photos again after a reload; retry remaining required uploads for the existing application | Browser photo selections are not persisted. Once created, application text is locked; supported photo correction remains available. Explicit sign-out clears drafts. Stale OCR/check results cannot overwrite newer input. |
| Owner-web status and management | Open an application to check its status, cancel a pending request or reapply when eligible. Choose an approved bar to edit its information, hours, photos and menu, or upload, review and publish menu photos. | Management requires approval for the selected bar. The owner must review a photo import and confirm publication before it changes the public menu. |

### 6.9 Failure and Recovery Summary

| State | Visible response / next action |
|---|---|
| Invalid search / multiple products / no matching product / no bars for known product | Correct the input, choose a product, or search again using distinct explanations. |
| Search/popular/detail/alias network error | Retry the affected request and retain the relevant query/bar context. A popular-list failure does not disable manual search. |
| Missing location or permission / map too wide / empty area | Keep manual browsing available; omit unavailable distance; zoom, recenter or revise the place search. |
| Invalid business fields / mismatch / unavailable / daily limit | Correct fields, retry verification, continue with the explicit unavailable status, or follow the limit message. |
| Missing application photo / ownership conflict / interrupted upload | Block invalid continuation, explain the conflict, and retry against the matching pending application. |
| Invalid new menu-import photo selection / upload failure / extraction failure | Reject the new batch while preserving earlier valid photos, retry retained photos, or choose new photos. |
| Uncertain review identity / missing or conflicting price / invalid serving | Keep the card pending until all applicable checks pass, or explicitly exclude it. |
| Review offline/save failure/oversize/conflict | Preserve the last recoverable device checkpoint; restore or retry compatible state; never assume local-only storage is server synchronization. |
| Publish network / server / unknown response | Check server status before any safe resend; unknown outcomes expose “게시 상태 확인” rather than blind publication. |
| Web reload / interrupted required-photo upload | Restore the account’s text/checkpoint, reselect photos that were not uploaded, and retry for the same application; keep text locked once created. |
| Publish auth / forbidden / validation / conflict | Reauthenticate, return to management, correct review data, or inspect the latest menu state as appropriate. |

---

## 7. Scope of This Specification
The Iteration 5 requirements describe [GitHub main at `d7bc72d`](https://github.com/snuhcs-course/swpp-2026-project-team-19/commit/d7bc72d4f6c9896a8bceab1830db7767a3243579). An optional similar-name search stage remains disabled by default unless configured. Historical competitor comparisons and latency reports retain their original dates. AI quality, performance targets and Galaxy device compatibility require evaluation of the current build and deployment. Community/reviews, preference-based recommendations and conversational search remain outside this specification.
