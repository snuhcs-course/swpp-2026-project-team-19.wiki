# BottleMap — Requirements & Specifications

## Table of Contents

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
| 1.6 | 2026-11-04 | Updated Iteration 3 requirements and finalized five UAT user stories. |
| 1.7 | 2026-11-06 | Marked the five UAT user stories (4.1, 4.3, 4.4, 4.5, 4.9) in Section 4. |
| 1.8 | 2026-11-06 | Made the acceptance criteria of UAT stories 4.4 and 4.5 checkable as pass or fail: the photo limits, the button and screen states the app shows, and what each failure shows (I3-P29). |
| 1.9 | 2026-11-06 | Made the acceptance criteria of UAT stories 4.1, 4.3 and 4.9 checkable as pass or fail. |
| 1.10 | 2026-11-15 | Revised the acceptance criteria of UAT stories 4.4 (AC4) and 4.5 (AC1–AC5, AC8) for Iteration 4: the review screen changed from line-by-line steps to cards, an unfinished import is resumed or canceled from Menu Management, a menu item can be published without a catalog product and appears in whisky search only after an operator links it (PR #164), and a price chosen in the review replaces the existing price. |
| 1.11 | 2026-11-20 | Updated the app wording in the acceptance criteria of UAT stories 4.4 (AC4) and 4.5 (AC1, AC4) to the build used in UAT Cycle 2 (#188): the review entry reads "메뉴 검수 이어서 하기", and the progress on the publish button counts every product line, including the lines confirmed automatically. |
| 1.12 | 2026-11-20 | Added the Iteration 4 status of NFR-1 to NFR-4 with the evaluation they come from (5.1); 4.6 AC3 follows the Iteration 4 review (publish without a catalog product, an operator links it). |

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

Stories marked **[UAT]** (4.1, 4.3, 4.4, 4.5 and 4.9) are the key user stories for user acceptance testing. They were chosen in Iteration 3 and stay fixed from then on; their test procedures are in [[Testing Documentation]] 5.1, and the results will be in 5.2 (Iteration 4).

### 4.1 Searching for a Specific Bottle [UAT]

**User Story:**

As a drinker looking for a specific bottle, I want to search for bars that currently serve that bottle without signing in, so that I can choose where to visit without checking each bar's menu individually.

**Acceptance Criteria:**

1. **Guest Search Submission**
   - **Given** the customer Search page is open with no signed-in session
   - **When** the user submits a whisky query containing 1-100 characters after trimming leading and trailing spaces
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
   - **Then** the term is still present and selecting it repeats that search without requiring the user to retype it.
6. **Popular Product Selection**
   - **Given** Search Home displays a popular-whisky card linked to an active catalog product ID
   - **When** the user taps the card
   - **Then** BottleMap searches for the specified product ID, not all products sharing its brand name, and displays only that product's serving-bar results or its distinct no-serving-bars state.
7. **Invalid Search Input**
   - **Given** the Search input is available
   - **When** the user attempts to submit an empty/whitespace-only query or a query longer than 100 characters after trimming
   - **Then** no valid search is submitted and the interface makes the required input or length limit clear; a query such as `!!!` that the server rejects as `NOT_SEARCHABLE` shows an input-specific error rather than a serving-bar result, and the typed text can be corrected.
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
   - **Then** BottleMap offers applicable price, distance, and most-recent-update ordering; the price comparison uses the price of the option actually displayed on each card, and distance ordering is omitted without usable location.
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
   - **Then** it shows the 30 ml option if present, otherwise the serving size closest to 30 ml (preferring the larger size in a tie), and does not misleadingly label the displayed price as the minimum price.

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
   - **Then** the displayed menu-update information matches `publishedAt`, and displayed hours/temporary-closure information agrees with the stored operating data; absent values are not presented as confirmed hours or dates.
3. **Searching Within the Bar Menu**
   - **Given** the bar's public menu contains a known item and at least one unrelated item
   - **When** the user types the known item's menu name or brand into the detail-page menu search field
   - **Then** matching menu items remain visible and unrelated ones are hidden, the bar header and address remain accessible, and clearing the search restores the full publicly available menu.
4. **Sold-out Items Are Not Publicly Offered**
   - **Given** an authorized owner/operator has marked a specific published item as sold out and the public API reflects that change
   - **When** the guest refreshes that bar's detail page and searches for the same product
   - **Then** the sold-out item is absent from both the public menu and serving-bar search results; unrelated available items remain visible.
5. **Active and Expired Discounts**
   - **Given** the test menu contains one option whose discount is currently within `startsAt <= now < endsAt` and another whose discount has expired
   - **When** the guest opens the detail page at the recorded test time
   - **Then** the active option displays its discounted effective price, while the expired option displays its regular price and is not marked as currently discounted; both prices agree with the published API data.
6. **Location and Address Copy**
   - **Given** the selected bar has a valid published address and WGS84 coordinates
   - **When** the guest opens the location section and taps Copy on the address
   - **Then** the map displays the selected bar's location, the device clipboard contains the exact displayed address, and the user receives visible confirmation of the copy action; other bar details remain accessible.
7. **Missing Information and Empty Menus**
   - **Given** a test bar lacks optional phone/description/photos or has no publicly available menu
   - **When** its detail page loads successfully
   - **Then** no phone, description, hours, or menu values are invented; missing photos use the default image, a bar with no published menu shows a no-registered-menu message, and a published menu with no available items shows a distinct no-currently-available-items message.
8. **Bar Detail Failure and Retry**
   - **Given** the guest has opened a known bar and its detail request is made to fail temporarily
   - **When** the failure is displayed, the connection is restored, and the guest taps Retry
   - **Then** the app shows a failure state rather than stale data presented as newly loaded, retains the selected bar, and successfully reloads that bar's details.

### 4.4 Registering a Menu from a Photo [UAT]

**User Story:**

As an approved bar owner or authorized menu operator, I want to add menu items using menu photos, so that I can register products without typing every item manually.

**Acceptance Criteria:**

1. **Selecting Photos**
   - **Given** an approved owner or authorized operator has selected a bar they manage
   - **When** they choose photos from the gallery or system camera
   - **Then** BottleMap shows the selected photos in upload order with a count out of 15, and accepts up to 15 JPEG/PNG photos of at most 10 MB each and 60 MB in total; once 15 photos are selected, no more can be added.
2. **Protecting Existing Menu Entries**
   - **Given** a registered bar already has published menu items
   - **When** the approved owner begins the photo-add flow
   - **Then** BottleMap does not offer a full-menu replacement in this flow, and nothing on the existing menu changes before the owner publishes the reviewed import (4.5).
3. **Validation and Upload**
   - **Given** no photo is selected, or a selected photo is unreadable, over 10 MB, or makes the total over 60 MB
   - **When** the owner looks at the upload button ("사진 N장 올리기")
   - **Then** the button is disabled and, for a selected photo that cannot be used, an error message is shown under the photos; with valid photos, tapping it uploads them and opens the processing screen.
4. **Processing and Resume**
   - **Given** an import for the bar is still being analysed or is waiting for review
   - **When** the owner leaves the flow and opens "메뉴 관리" again
   - **Then** the "사진으로 메뉴 추가" section shows "메뉴판 분석 중 · 작업 확인하기" or "메뉴 검수 이어서 하기" together with "취소하기", and no entry for uploading new photos; tapping the entry opens the existing import in its current state instead of starting a new one, and "취소하기" cancels the import after a confirmation, after which "메뉴판 사진으로 추가하기" is available again.
5. **Failure Handling**
   - **Given** the upload request fails, or the server could not read the photos
   - **When** the failure is received
   - **Then** for a failed upload, the photo screen shows an error and keeps the selected photos so the owner can tap the upload button again; for a failed reading, the status screen shows "메뉴판을 읽지 못했어요" with a "사진 다시 올리기" button. In neither case is the menu shown as published.

### 4.5 Reviewing and Publishing Extracted Menu Data [UAT]

**User Story:**

As an approved bar owner or authorized menu operator, I want to inspect and correct extracted menu information before publication, so that customers do not see incorrect products or prices.

**Acceptance Criteria:**

1. **Reviewing Extracted Lines**
   - **Given** a menu-photo import is ready for review
   - **When** the owner opens the review ("메뉴 검수 이어서 하기")
   - **Then** the "사진으로 메뉴 추가" screen shows the counts 게시 가능, 확인 필요 and 게시 제외, and each card that needs confirmation shows which page and line it came from, a crop of the menu photo, and the name and price that were read ("가격 미인식" when no price was read); tapping the crop opens the original photo.
2. **Resolving Uncertain Products**
   - **Given** a line was not matched to exactly one product: BottleMap guessed one whisky, found several candidates, or found no whisky in its list
   - **When** the owner reviews that card
   - **Then** the owner confirms the guess ("맞아요"), picks one candidate and taps "확인", or confirms the name that was read as a new menu item ("새로운 메뉴예요"); the card stays under "확인이 필요해요" until one of these is done, and BottleMap never confirms such a line by itself. A card that is ready to publish can be left out with "이번 게시에서 제외".
3. **Correcting Prices and Pour Sizes**
   - **Given** a line whose price was not read ("가격 미인식"), or whose price or pour-size options are wrong
   - **When** the owner edits the options of that card
   - **Then** the owner can enter a price for each pour-size option; saving while an option has no price shows "가격을 확인해 주세요." and the card stays under "확인이 필요해요", and once every option has a price the card moves to "바로 등록할 수 있어요" with those prices.
4. **Publication Confirmation**
   - **Given** the owner is reviewing an import
   - **When** they go to the publish button at the bottom
   - **Then** while any card needs confirmation, the button is disabled, shows the progress as the product lines that are ready out of all product lines, counting the lines confirmed automatically (for example "검수 3/8 완료"), and says how many items must be reviewed first; when none remain, "모두 확인했어요." is shown and the button becomes "게시하기". Tapping it opens the "이대로 게시할까요?" dialog with the counts of whiskies, other menu items and excluded items, and the menu changes only when the owner taps "게시하기" in that dialog.
5. **Successful Publication**
   - **Given** the owner has tapped "게시하기" in the dialog
   - **When** the server accepts the import
   - **Then** BottleMap shows "메뉴에 N개를 더했어요" with the numbers of added and excluded items, and the added items appear on the bar's menu. A whisky linked to a catalog product appears in customer search for that whisky right away; a new menu item with no catalog product appears only on the bar's menu until an operator links it ("새로 등록한 위스키는 운영자가 확인한 뒤부터 위스키 검색에 나와요").
6. **Failed Publication**
   - **Given** publication fails, for example because the device is offline
   - **When** BottleMap receives the failure
   - **Then** it shows "게시 실패" and no success screen, keeps the review decisions, and after the connection returns, "다시 시도" publishes them without reviewing again. A review that was changed from another device also ends in an error instead of a success.
7. **Preserving Existing Menu Items**
   - **Given** the bar already has a published menu
   - **When** a reviewed photo import is published
   - **Then** existing items that are not in the photos stay on the menu, and their pour-size options and discounts are unchanged.
8. **Different Price for an Existing Item**
   - **Given** a photo line matches an item already on the menu but shows a different price
   - **When** the owner reviews that card
   - **Then** the card shows "가격을 선택해 주세요" with the current price and the menu-photo price marked "New"; the price the owner chooses is the one that is published, the publish dialog counts it ("기존 가격 변경 N건"), and after publishing the bar's menu shows the chosen price.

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
   - **Then** BottleMap returns to Guest account presentation while preserving access to public screens.
4. **Session Restoration**
   - **Given** a valid authenticated session is available when the app restarts
   - **When** the account area is opened
   - **Then** BottleMap restores the authenticated account presentation.
5. **Owner Entry Point**
   - **Given** a signed-in user wants to register or manage a bar
   - **When** they choose the owner entry in My Page
   - **Then** BottleMap opens the relevant application or managed-bar flow according to the user's current relationship to registered bars.

### 4.9 Applying to Manage a Bar [UAT]

**User Story:**

As a bar owner, I want to apply to register my bar or claim an existing registered bar, so that I can manage its published menu after approval.

**Acceptance Criteria:**

1. **Choosing the Correct Application Path**
   - **Given** a signed-in applicant opens Owner Registration
   - **When** the applicant chooses an existing registered bar from bar-name search or chooses to register a new bar
   - **Then** the existing-bar path retains the selected bar's identity and proceeds to its ownership application, while the new-bar path requests the proposed bar's name and address; the two choices do not silently switch to each other.
2. **Business-Information Entry and Review**
   - **Given** the applicant is entering business details manually or has used business-certificate OCR
   - **When** the applicant reviews the business-registration number, representative's name and opening date
   - **Then** all three values can be inspected and corrected before verification or submission; missing values, an invalid 10-digit business number/checksum, or an invalid/future opening date prevent continuation and identify the relevant field. OCR does not submit an application automatically.
3. **Three Business-Verification Outcomes**
   - **Given** the pre-application verification service has been configured to return each result in a separate UAT run
   - **When** the applicant requests business verification
   - **Then** for `matched` the app shows a verified outcome and Next proceeds; for `not_matched` it shows a mismatch explanation and returns to editable business details on Retry/Check Again; and for `unavailable` it explicitly says verification could not be completed and Continue permits filling the application without claiming approval. No application or management permission is created by this pre-check alone.
4. **Required Application Photos**
   - **Given** the applicant is completing an existing-bar or new-bar registration in the Android app
   - **When** the applicant reaches the menu-photo step with no photo selected, or (for a new bar) reaches the cover-photo step with no photo selected
   - **Then** **Next** remains disabled until at least one menu photo is selected for either application type and at least one cover photo is selected for a new-bar application. Selected photos are previewed, and removing the last required photo again prevents continuation. An existing-bar application does not require a cover photo. Photo selection alone does not publish a menu.
5. **Required Photo Upload Failure Without Duplicate Application**
   - **Given** the applicant has selected all required photos and the server has created a `pending` application, but uploading its menu photos or new-bar cover photo is deliberately interrupted
   - **When** the applicant restores the connection and retries the same registration
   - **Then** BottleMap does not show completed-registration success for the failed upload; it reuses the pending application ID, uploads the required photos to that application, and does not create a duplicate application.
6. **Completed Registration Creates Pending, Not Approval**
   - **Given** all required business/contact fields and application photos are present and valid, and no conflicting pending request exists
   - **When** the applicant taps **Apply** and both the application creation and required photo uploads complete successfully
   - **Then** a single application is visible in My Page with status `pending`, the uploaded menu photos (and new-bar cover photo) belong to that application, and the applicant still cannot edit the bar's published data. A completed business pre-check or created application record alone does not constitute an approved owner.
7. **Application Status and Next Actions**
   - **Given** separate test applications are prepared with `pending`, `approved`, `rejected` and `canceled` statuses
   - **When** their applicants open the application list/details in My Page
   - **Then** each status is displayed distinctly: `pending` offers cancellation; `approved` leads to the managed bar; `rejected` and `canceled` permit a new application rather than editing the finalized application. Canceling a pending application changes its status to `canceled` after server confirmation.
8. **Approval and Bar-Specific Authorization**
   - **Given** one applicant's application has been approved by the operator and a second bar belongs to another account
   - **When** the approved applicant opens Managed Bars
   - **Then** only bars they are authorized to manage appear and can be opened for editing; an applicant with only `pending` or an `unavailable` verification result cannot enter another bar's management flow. A successful business-information check alone never grants owner permissions.

### 4.10 Managing Bar Information and Menus

**User Story:**

As an approved bar owner, I want to update my bar information, operating status, photos, and menu directly, so that customers can rely on current information without submitting a new photo-import job for every change.

**Acceptance Criteria:**

1. **Editing Bar Information**
   - **Given** the user is an approved owner of the selected bar
   - **When** they update supported bar information such as description, contact information, tags, or default serving size
   - **Then** BottleMap shows the saved information after the server confirms the change.
2. **Managing Hours and Closures**
   - **Given** the owner opens operating settings
   - **When** they modify normal opening hours or set or clear a temporary closure/exception
   - **Then** BottleMap displays the current operating information and reflects successful changes to the customer-facing information.
3. **Managing Bar Photos**
   - **Given** the owner opens bar-photo management
   - **When** they add, remove, or reorder a supported photo
   - **Then** BottleMap displays the updated photo collection after successful confirmation.
4. **Manually Editing Menu Items**
   - **Given** no conflicting menu import prevents manual editing
   - **When** the owner adds, edits, or removes a product and its price/pour-size options
   - **Then** BottleMap submits the change and updates the visible menu only after server confirmation; it explains input errors and conflicts without claiming a failed edit succeeded.
5. **Discounts and Sold-out Items**
   - **Given** the owner edits the sales information of a listed menu item
   - **When** they configure an allowed discount, mark it sold out, or restore its availability
   - **Then** BottleMap shows the effective price or availability and does not present sold-out products as currently offered in customer search.
6. **Confirming Sales Information**
   - **Given** the owner has reviewed the currently listed sales information
   - **When** they explicitly confirm its freshness
   - **Then** BottleMap records a successful confirmation and shows the resulting status without implying that the menu content itself was edited.
7. **Destructive Actions and Conflicts**
   - **Given** the owner requests a destructive change or a modification that conflicts with a newer menu version or active import
   - **When** BottleMap detects the risk or receives the conflict
   - **Then** BottleMap asks for confirmation where appropriate or shows a conflict-recovery action, and does not silently discard unrelated menu data.

---

## 5. Non-Functional Requirements

### 5.1 AI Output Quality

| ID | Requirement | Target | Status (Iteration 4) |
|---|---|---|---|
| NFR-1 | Line-level whisky-name extraction quality from menu images | F1 ≥ 0.90 by Iteration 3 | **Met**: prompt v1 (server) 0.931 (I3-P30), prompt v2 0.935 (I4-P46) |
| NFR-2 | Price extraction accuracy from menu images | ≥ 0.95 by Iteration 3 | **Met**: v1 0.966, v2 0.959 |
| NFR-3 | Entity-resolution Top-1 matching accuracy | ≥ 0.90 by Iteration 3 | **Not met**: 0.774 (500/646 lines, `full` catalog, I4-P46) |
| NFR-4 | Entity-resolution false-merge rate | ≤ 2% by Iteration 3 | **Met**: 0.0015 (1/675 lines) |

The status is measured on the frozen Iteration 3 set (8 bars, 33 photos). Iteration 4 reused it because no bar in Gwanak-gu was left to collect, so the Iteration 4 numbers show which spellings are now handled rather than a gain on new menus. The methods, catalogs and limits are in [[Testing Documentation]] 4.2 and 4.4.

NFR-3 is not met because only deterministic rules may confirm a line, which keeps NFR-4 safe. The LLM layer and the embedding step reduce the owner's work instead: the lines per photo the owner must choose or register fell to 1.68 on the `full` catalog (reference: fewer than 5). Raising NFR-3 is carried to Iteration 5 and has to be measured on menus that no rule has seen, such as the menus owners upload during the alpha and beta tests.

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

### 6.1 Figma

**[BottleMap UI — Iteration 3 Figma](https://www.figma.com/design/mPljj66POY7a0Yhtzu1GDx/BottleMap-UI?node-id=0-1)**

### 6.2 Wireframe Overview

![Customer search and serving-bar navigation](docs/images/requirements/customer_overview.png)

*Figure 01A. Customer navigation from whisky search through product choice, serving bars, details, and bar location.*

![Owner application and bar-management navigation](docs/images/requirements/owner_overview.png)

*Figure 01D. Owner navigation from business registration and approval to the managed-bar dashboard.*

These overview rows summarize the primary journeys. Map discovery and sign-in are illustrated separately in Figures 04A and 05A. Public customer features remain usable as a guest; owner management requires approved ownership. Android Back returns to the previous screen.

### 6.3 Customer Flow

The customer main flow is:

**Search Home (Search / Recent / Popular) -> Product Results -> Serving Bars (List or Map) -> Bar Detail -> Bar Location**

**Search Home and Product Discovery**

The Search screen is available without login. A user can type a Korean or English whisky name, select a locally stored recent query, or choose a popular-whisky card. Blank queries and text over the supported length are invalid. A popular card goes directly to that product's results. A brand name or partial query may resolve to multiple distinct products; the user can choose one to see its serving bars. When the optional similar-product stage is enabled, suggested names are explicitly distinguished from exact matches. Search loading, no-match, no-serving-bars, and network-error states remain separate.

![Guest whisky search to bars flow](docs/images/requirements/search_bottle.png)

*Figure 02A. Guest search, input, loading, product disambiguation, and serving-bar results (UAT 4.1).*

**Serving Bars and Comparison**

The selected product's serving bars appear with bar name, the representative serving size and its displayed price, menu freshness, and distance when location is available. The representative size is 30 ml when sold; otherwise it is the offered size closest to 30 ml, preferring the larger one in a tie. The sorting sheet supports price, distance, and recent menu updates as available, with price as the initial choice when price options are present. A user-chosen sort persists across location updates and list/map navigation. List and map share the selected whisky and selected bar. Distance sorting is unavailable without location; the user may still browse without granting permission.

![Search-result sorting and map transition](docs/images/requirements/result.png)

*Figure 03A. Price and freshness sorting, list-to-map transition, and selection of a serving bar.*

**Bar Detail**

Bar Detail includes available photos, description, tags, operating-hour or closure information, contact/address, and the currently published menu. Users can search within the displayed menu. Items marked sold out are omitted from the public menu/search; active discount prices are distinguished from expired discounts, while missing data or an unpublished menu receives an explicit explanation. A map/location action opens the selected bar's location; an address-copy action provides confirmation. Failed requests display a recovery option.

![Bar detail and published menu wireflow](docs/images/requirements/bar_detail.png)

*Figure 03B. Bar detail, in-menu search, sale/discount information, hours, and location (UAT 4.3).*

**Map Discovery**

The customer home provides a dedicated **View Map** entry rather than the former 1 km nearby-bar carousel. The map shows registered bars inside its visible bounds with selectable markers and a synchronized list. Its search field accepts registered-bar names, addresses, stations, and place names; a matching location recenters the map, while a matching registered bar can also be opened in Bar Detail. The map gives guidance for a view that is too wide, an empty region, an unknown destination, missing permission, or an API error. Device location enables distances but is not required to browse the map.

![Map markers and list to bar-detail flow](docs/images/requirements/discovery.png)

*Figure 04A. Entering map discovery, viewing markers and a synchronized list, and opening a bar.*

**My Page / Optional Sign-in**

My Page distinguishes Guest and signed-in account states. Google sign-in can be canceled or retried without blocking public browsing. A signed-in user can enter owner registration or access their approved bars, while an applicant can inspect pending, rejected, approved, or canceled applications. Approval is distinct from ordinary Google login.

![Guest Google login and owner entry](docs/images/requirements/sign_in.png)

*Figure 05A. Optional Google sign-in, signed-in My Page, and the owner-application or managed-bar entry.*

### 6.4 Owner / Operator Flow

The owner/operator main flows are:

**My Page -> Owner Application -> Business Details and Verification -> Submit -> Pending / Approved / Rejected**

**Approved Bar -> Management Home -> Bar Information / Photos / Hours / Manual Menu / Photo Menu Import**

**Photo Menu Import -> Processing -> Line-by-line Review -> Publication Confirmation -> Publish Success**

**Owner Registration and Application**

A signed-in applicant chooses an existing bar or a new bar, enters business registration details, and may use certificate photo recognition to prefill fields. The screen checks required inputs, provides business-verification feedback, and allows supported photo uploads. The application becomes pending until reviewed by an operator; it does not grant owner rights immediately. The account area shows pending, approved, rejected, and canceled states and the permitted retry, cancel, or reapply actions. Private business data is not shown in public bar pages.

![Existing bar ownership application flow](docs/images/requirements/application.png)

*Figure 06A. Existing-bar selection and ownership application with business-information review (UAT 4.9).*

![New bar application and business verification](docs/images/requirements/registeration.png)

*Figure 06B. New-bar application, certificate/photo input, business verification, and bar-information preparation (UAT 4.9).*

**Bar Management**

After approval, the owner selects a managed bar and may edit supported bar information, gallery photos, hours, temporary closures, and manual menu items. Menu changes include price/pour-size options, permitted discounts, sold-out status, and sales-information confirmation. Destructive actions require deliberate confirmation where appropriate. A failed or conflicting update must not be shown as successful; version conflicts or unfinished imports lead to a refresh or resume path.

![Owner bar dashboard and settings](docs/images/requirements/bar_dashboard.png)

*Figure 07A. Approved-bar dashboard, bar details, operating hours, and gallery/cover-photo management.*

**Menu Capture / Upload and Review**

The owner selects or captures up to 15 JPEG/PNG menu images (up to 10 MB each and 60 MB combined). The production Owner flow submits a partial-update import; it does not offer full replacement in this screen. The app shows upload and AI-processing status, supports leaving and returning to a pending task, and handles a failed import separately from an import ready for review. Extracted lines, product matches, suggested candidates, missing price/serving data, and original-photo context vary with the actual upload; the prototype's example names and counts are not fixed application data. Each line needs an explicit review decision. The owner may select/search a catalog product, create a supported new product, supply missing prices, or exclude a line before the summary and confirmation steps. Existing items are not removed by this Owner flow. Reviewed price changes for a previously listed item may be applied through the regular menu-edit action after publication; unaffected options and discounts are preserved and a failure produces a warning rather than a silent success.

![Owner photo import and extraction](docs/images/requirements/menu_photo.png)

*Figure 08A. Preserving existing menus, choosing up to 15 menu photos, uploading, AI processing, and entering review (UAT 4.4).*

**Publish Confirmation / Success**

Publishing requires an explicit owner decision. The screen shows successful publication only after the server confirms the applied review. Failed uploads, incomplete reviews, outdated data, and rejected publications have separate explanations and recovery actions.

![Owner line-by-line menu review and publish](docs/images/requirements/review.png)

*Figure 08B. Product creation/selection, price and pour-size review, explicit publication confirmation, and success (UAT 4.5).*

**Iteration 3 verification note:** The live Owner API integration was merged into `main` on November 3, 2026 (PR #119). The PR description still says device testing was pending at merge time, but the Android frontend owner reports completing real-device verification afterward. This report supersedes the outdated verification status in the merge description; it does not establish that every possible error and concurrency scenario was tested.

### 6.5 Edge and Error States

![Customer search and map error states](docs/images/requirements/customer_error.png)

*Figure 09A. Invalid search, unknown product, no serving bars, map failures, and sign-in failure states.*

![Owner validation import and publish errors](docs/images/requirements/owner_error.png)

*Figure 09B. Business mismatch, photo-limit validation,extraction failure, unfinished review, and publication error recovery.*

The figures show representative states; the table below defines the remaining documented paths and recovery expectations.

| Flow / State | Trigger or Input | UI Response / Recovery |
|---|---|---|
| Search validation | Blank or overlength input | Prevent request; explain limits and retain valid input. |
| Multiple products | Brand or partial name resolves to distinct products | Show product choices; selecting one opens only that product's serving bars. |
| Similar suggestions | No alias match; optional similar-product service enabled | Label suggestions as similar rather than exact; allow selection or a new query. |
| No canonical product / no serving bars | No product match / known product without available serving bars | Show separate states and relevant next action. |
| Search or popular-list error | Request failure | Keep search context; Retry where relevant without blocking the rest of Home. |
| Result sorting / location | Permission denied or location unavailable | Continue without distance or distance-based sorting; preserve the user-selected sort when location later arrives. |
| Map discovery | Empty area, too-wide view, place not found, or network error | Offer move/zoom, a revised query, or Retry. |
| Bar detail | Missing published menu, absent fields, sold-out items, or failed load | Explain missing or unavailable data and offer Retry as appropriate. |
| Google sign-in | Cancelled, failed, or expired account state | Return to Guest for public features; allow reauthentication for owner actions. |
| Business verification | Missing/mismatched fiel ds, service unavailable, or rate limit | Explain the outcome; correct inputs or retry when permitted. |
| Owner application | Existing bar or new bar, duplicate request, rejected or canceled application | Preserve the current status and show eligible correction or reapplication. |
| Photo selection/import | More than 15 photos, a photo over 10 MB, total over 60 MB, invalid media, upload failure, or an active import | Validate/prepare media before submission; prevent invalid uploads, retry with the original idempotency context when appropriate, or resume the existing import. |
| Review and publication | Missing price, uncertain candidate, stale review, failed apply, or post-apply price-edit warning | Require explicit decisions or refresh; show partial price-update warnings rather than claiming all changes succeeded. |
| Manual menu editing | Invalid price/discount, outdated version, or active import | Reject invalid changes; refresh the menu or finish the active import. |
| Operating-hours / photo edit | Unsupported values, missing permission, or failed request | Preserve the last confirmed data; show an error or retry path. |

### 6.6 UI Transition Summary

| Flow | From | User Action / Event | To / Result |
|---|---|---|---|
| Customer | Search Home | Enter valid name / select recent term | Product Search / Loading |
| Customer | Search Home | Tap popular product | That product's serving-bar results |
| Customer | Product Search | Multiple products recognized (or optional similar candidates) | Explicit product choice, then that product's serving bars |
| Customer | Product Search | No match / no serving bars / API failure | Distinct empty or error state with next action |
| Customer | Serving Bars | Change sort or switch List / Map | Same product and user-selected sorting in the chosen presentation |
| Customer | Serving Bars / Map | Select a bar | Bar Detail |
| Customer | Bar Detail | Search within menu / expand details | Filtered menu or additional bar information |
| Customer | Bar Detail | Tap bar location / address copy | Map or copied address with feedback |
| Customer | Map | Search place or move map | Updated map results or a recoverable empty/error state |
| Customer | Search Home | Tap My Page | Guest or Member account screen |
| Customer | My Page | Sign in / sign out | Member or Guest state as appropriate |
| Owner | My Page | Tap owner registration | New-bar or existing-bar application |
| Owner | Registration | Complete verification and submit | Application Pending or error/correction state |
| Owner | My Page | Open application status | Pending / Approved / Rejected / Canceled actions |
| Owner | Approved Bar | Select manage | Bar Management Home |
| Owner | Bar Management | Open details / hours / photos | Corresponding editor, then confirmed saved data |
| Owner | Bar Management | Add/edit/remove menu item or change sales status | Confirmed menu update or validation/conflict state |
| Owner | Bar Management | Choose photo menu import (up to 15 photos; no full replacement) | Photo Selection / Upload / Processing |
| Owner | Extraction Review | Resolve candidates, correct options, reject lines | Updated review decisions |
| Owner | Review Summary | Confirm publish | Published success, failure/reload state, or warning if an existing price adjustment needs manual follow-up |

---

## 7. Scope of This Specification

The functional requirements above describe BottleMap's mandatory MVP rather than only the features developed in Iteration 3. Merged customer functionality includes whisky search, recent and popular products, product choice, result comparison, map/list discovery, richer bar details, and optional Google sign-in. Iteration 3 also adds the approved-owner application and bar-management flow, direct menu editing, and photo-based line-by-line review/publication. The owner live-backend PR was merged on November 3, and the Android frontend owner reports that subsequent real-device verification has been completed. The server's optional similar-name search stage remains disabled by default unless explicitly configured. The photo-add flow preserves existing menu rows, but follow-up existing-price edits can produce separate warnings; it is not represented as an atomic server-side add-only operation. Reviews/community, preference-based recommendations, natural-language conversational search, and expansion beyond the current whisky focus are not requirements here.