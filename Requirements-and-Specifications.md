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
| 1.11 | 2026-11-20 | Updated the customer and owner requirements to the current Android implementation: updated acceptance criteria while preserving the five selected UAT User Story statements; documented Welcome and bottom-tab navigation, four-group photo review and publication recovery; replaced Section 6 with five UAT wireflows and textual descriptions for other journeys. |

---

## 1. Project Abstract

BottleMap is an Android application that helps drinkers find bars serving a specific whisky before deciding where to visit. Conventional map services primarily organize discovery around places, while bar menus often remain scattered across photographs and posts. BottleMap supports bottle searches using catalog names and supported Korean or English aliases, lets customers choose among distinct products, and compares serving bars by displayed price, serving size, menu update date, and available distance. Customers can browse registered active bars on a map, inspect public menus and operating information, and use these features without signing in. Google authentication identifies applicants and approved owners. Owners apply to claim an existing bar or register a new one, and operators review their applications before granting management access. Approved owners maintain bar information, photos, operating settings, prices, discounts, and availability. They can also add menu photos for automated extraction, review product identities and serving prices, and explicitly publish the results. Unlinked whisky entries appear on the bar menu while awaiting operator catalog linking before bottle search eligibility. The pilot targets approximately twenty bar menus in Gwanak-gu, Seoul. Extraction accuracy and response latency remain evaluation targets; this document distinguishes implemented behavior from historical measurements and unresolved acceptance requirements.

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

Stories marked **[UAT]** (4.1, 4.3, 4.4, 4.5 and 4.9) are the five key user stories selected for user acceptance testing. The acceptance criteria cover current behavior, including validation, failure and recovery. Test procedures and recorded outcomes are maintained in [[Testing Documentation]].

### 4.1 Searching for a Specific Bottle [UAT]

**User Story:**

As a drinker looking for a specific bottle, I want to search for bars that currently serve that bottle without signing in, so that I can choose where to visit without checking each bar's menu individually.

**Acceptance Criteria:**

1. **Guest Search and Input Validation**
   - **Given** Search Home is open without a signed-in session
   - **When** the user submits a whisky name containing 1–100 characters after trimming and at least one letter or digit
   - **Then** the app searches without requesting login and shows loading when needed, followed by results or an explicit empty/error state. Blank, overlong, or punctuation-only input is rejected with input-specific feedback before a normal Home search is submitted; any input error returned by the server is also handled as validation rather than a serving-bar result.
2. **Single Exact Product**
   - **Given** the query resolves to exactly one product through an exact supported product alias
   - **When** its search response arrives
   - **Then** the app opens that product's serving-bar results without a second product choice, or shows its distinct no-serving-bars state if no available bar serves it.
3. **Choosing Among Products**
   - **Given** a brand or partial query returns several distinct matched products
   - **When** the user selects one product from the choice screen
   - **Then** the app displays bars for the selected product only and retains the original query/candidate context when returning from the results. A choice is also presented when the returned match type requires confirmation rather than an exact-product shortcut.
4. **Supported Korean and English Aliases**
   - **Given** the test catalog maps a Korean alias and an English alias to one canonical whisky and contains a different age or edition
   - **When** the user searches with each supported alias and selects the intended product when needed
   - **Then** both searches identify the same canonical product while the other age/edition remains separate.
5. **Recent Search Reuse**
   - **Given** a valid search has been submitted on the device
   - **When** the user returns to Search Home, restarts the app, or selects a stored recent term
   - **Then** up to eight distinct recent terms remain available locally and tapping one repeats its search. Returning to Home clears the current text input; the stored recent history is retained until explicitly cleared or evicted by newer terms.
6. **Popular Product Selection**
   - **Given** a popular-whisky card identifies an active catalog product
   - **When** the user taps that card
   - **Then** the app searches by product ID and shows that product's bars or no-serving-bars state. Popular-list loading, empty and failure states remain separate from manual search; failure in that section offers recovery without disabling the rest of Search Home.
7. **Network Failure and Retry**
   - **Given** a valid query has been submitted and its request fails temporarily
   - **When** the connection is restored and the user taps Retry
   - **Then** the app retries the same query without requiring re-entry or login and does not present the failed request as an empty successful search.
8. **Two Empty Outcomes**
   - **Given** one test query has no recognized catalog product and another recognizes a product with no available serving bars
   - **When** each response is displayed
   - **Then** the app distinguishes an unrecognized product from a recognized product with no serving bars and provides a path to another search.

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
   - **Then** it shows the 30 ml option if present, otherwise the serving size closest to 30 ml (preferring the larger size in a tie), and does not misleadingly label the displayed price as the minimum price. If no option has a numeric pour size, it uses the first option in the returned display order; it does not invent a volume.

### 4.3 Viewing Bar Details [UAT]

**User Story:**

As a drinker considering a bar, I want to inspect its current menu, operating information, and location, so that I can decide whether to visit.

**Acceptance Criteria:**

1. **Opening the Selected Public Bar**
   - **Given** a registered active bar appears in serving-bar results or map discovery
   - **When** a guest selects it and the detail request succeeds
   - **Then** the app shows that bar's name, address and public menu without login; menu items show their returned names and price/serving options. Available photos can be browsed and opened; absent photos use the default presentation.
2. **Hours and Menu Freshness**
   - **Given** a bar has published menu-update information, regular weekly hours or a current operating exception
   - **When** Bar Detail loads and the user opens its hours panel
   - **Then** the displayed publication date and hours/status reflect the returned values and current time; missing values are shown as unavailable rather than invented. Opening Hours, Map/Address or Phone switches the expanded inline panel on the same page.
3. **Searching the Bar Menu**
   - **Given** the public menu contains a known item and unrelated items
   - **When** the user searches by menu name or brand
   - **Then** local matching tolerates supported spacing/hyphen differences, filters the menu and preserves the bar header. If there is no local match, a public product search can resolve supported aliases for items sold by this bar. That lookup has its own loading, validation, no-result and Retry states; clearing the query restores the available menu.
4. **Sold-out Availability**
   - **Given** an authorized manager has marked a published item sold out and the public API reflects that change
   - **When** the guest reloads the bar menu and searches for the same product
   - **Then** the sold-out item is absent from the public menu and serving-bar results, while unrelated available items remain visible.
5. **Time-bound Discounts**
   - **Given** one option has a currently active discount and another has an expired discount
   - **When** the guest loads the detail page at the recorded test time
   - **Then** the first shows its effective discounted price and the expired option shows its regular price without an active discount. The UI reevaluates discount timing while displayed; neither future nor expired discounts are treated as currently active.
6. **Inline Location and Copy**
   - **Given** the selected bar has valid coordinates and a nonblank address
   - **When** the user opens the Map/Address panel and taps Copy
   - **Then** the map points to the selected bar and the exact displayed address is placed on the Android clipboard. Copying a phone number similarly uses the displayed nonblank value. Clipboard feedback is supplied by the Android platform where supported; the app does not promise an additional custom confirmation toast. Missing coordinates/address do not produce invented map points or blank copies.
7. **Missing Data and Empty Menus**
   - **Given** optional phone/description/photos/hours are missing, no menu has been published, or a published menu has no available items
   - **When** the detail request succeeds
   - **Then** missing optional information is not invented; no published menu and no currently available items have distinct explanations.
8. **Failure and Retry**
   - **Given** a detail request fails temporarily
   - **When** the failure is shown, the connection returns and the user taps Retry
   - **Then** the app retains the selected bar and reloads it, without presenting failed or stale data as a newly successful response.

### 4.4 Registering a Menu from a Photo [UAT]

**User Story:**

As an approved bar owner or authorized menu operator, I want to add menu items using menu photos, so that I can register products without typing every item manually.

**Acceptance Criteria:**

1. **Photo Selection and Formats**
   - **Given** an approved owner or authorized operator opens photo-add for a managed bar with no unfinished import
   - **When** they choose gallery images or use the system camera
   - **Then** selected photos appear in upload order with a count out of 15; no further photo can be added at 15. JPEG/PNG are supported, and decodable HEIC/HEIF inputs are converted to JPEG on supported devices; conversion failure explains how to reselect. The server receives JPEG/PNG files, at most 10 MiB each and 60 MiB combined (the UI labels these limits MB).
2. **Partial Addition Protects the Published Menu**
   - **Given** the bar already has published menu entries
   - **When** the owner starts the photo-add flow
   - **Then** the Android flow adds to the menu and offers no full-replacement choice; the existing public menu stays unchanged until reviewed data is successfully published.
3. **Validation Preserves Earlier Valid Photos**
   - **Given** no photo is selected, a retained photo is unreadable, or the user adds unsupported/invalid/oversized media
   - **When** the selection is validated
   - **Then** an empty or unusable retained selection cannot be uploaded. An invalid newly added batch is rejected with an explanation while the earlier valid selection is preserved; that valid earlier selection can remain uploadable. Removing photos updates the count and eligibility. A valid “사진 N장 올리기” action submits the selected photos and opens processing.
4. **Resume or Cancel One Import**
   - **Given** the bar has an uploaded/processing import or an import ready for review
   - **When** the owner leaves and returns to Menu Management
   - **Then** the photo section shows “메뉴판 분석 중 · 작업 확인하기” or “메뉴 검수 이어서 하기”, together with “취소하기”, instead of starting a second import. Opening it resumes the same job. Canceling asks for confirmation, changes the job only after server confirmation, and makes new photo-add available again.
5. **Upload and Extraction Failures**
   - **Given** upload fails or extraction cannot read the submitted photos
   - **When** the failure is received
   - **Then** upload failure keeps selected photos for retry and does not claim success. Extraction failure shows “메뉴판을 읽지 못했어요” and “사진 다시 올리기”; no failed job is shown as a published menu. Processing progress uses the job's completed-photo count.

### 4.5 Reviewing and Publishing Extracted Menu Data [UAT]

**User Story:**

As an approved bar owner or authorized menu operator, I want to inspect and correct extracted menu information before publication, so that customers do not see incorrect products or prices.

**Acceptance Criteria:**

1. **Review Groups and Source Evidence**
   - **Given** a photo import is ready for review
   - **When** the owner opens “메뉴 검수”
   - **Then** the top counters show 게시 가능, 확인 필요 and 게시 제외, and cards are organized into four expandable groups: “확인이 필요해요”, “바로 등록할 수 있어요”, “그 외 메뉴도 등록돼요” and “게시에서 제외했어요”. A pending card shows recognized menu information and available photo/page/line evidence; missing crop coordinates use a location-unavailable fallback. Tapping the crop opens the original photo, with loading/failure feedback if it cannot be read.
2. **Resolving Identity and Name Uncertainty**
   - **Given** a card has a suggested product, multiple candidates, or an unrecognized/new menu name
   - **When** the owner reviews it
   - **Then** “맞아요” confirms a suggested identity, selecting a candidate followed by “확인” confirms a choice, and the “새로운 메뉴예요” prompt offers “확인” or “수정”. Catalog search, name editing and category correction are available as applicable. Unresolved identity/name checks remain pending; a card can instead be explicitly excluded, and excluded cards can be restored.
3. **Prices, Serving Sizes and Readiness**
   - **Given** a card is missing a price, contains incorrect serving information, or has competing prices for the same serving
   - **When** the owner edits or selects its options
   - **Then** the review accepts at most three distinct options and requires a positive integer KRW price no greater than 99,999,999 for each. Numeric serving volumes must be valid integers from 1 to 32,767 ml, or use a supported Bottle option; default bar pour size is a separate 1–999 ml setting. Missing/invalid prices, invalid or duplicate servings and unresolved price conflicts keep the card pending. Saving valid prices alone does not clear other unresolved checks. A valid non-whisky card belongs to Other Menu rather than Ready Whisky.
4. **Grouping and Original Lines**
   - **Given** several photo lines were grouped as the same whisky
   - **When** the owner inspects the grouped card or finds that the lines describe different whiskies
   - **Then** the source lines remain inspectable and the owner can split an incorrect group. Different prices for the same serving require a choice rather than silently using the last photo's value.
5. **Default Pour and Publication Eligibility**
   - **Given** the owner reaches the publish section
   - **When** a required card check, default-pour value/save, draft problem or another publication gate remains unresolved
   - **Then** publication is blocked and the relevant guidance is shown. An empty pending group alone does not guarantee eligibility. When all required conditions are satisfied, the app shows the publish action; tapping it opens “이대로 게시할까요?” with whisky/other/excluded counts and applicable existing-price changes and unlinked items. The public menu changes only after explicit confirmation and server acceptance.
6. **Recoverable Review Drafts**
   - **Given** the owner edits review decisions and later leaves or reopens the import
   - **When** a compatible saved draft is available
   - **Then** recoverable edits resume automatically; the current UI does not ask the user to choose a server/device draft manually. Editing requires connectivity. Offline or recoverable save failure shows the review error/recovery path while protecting the last recoverable local checkpoint. Oversized draft input may remain on the device but cannot be treated as server-saved or ready to publish until reduced and synchronized. A newer conflicting server draft is not silently overwritten.
7. **Successful Publication and Search Eligibility**
   - **Given** the owner confirms publication and the server accepts the import
   - **When** the success result is displayed
   - **Then** the added/updated data appears on the bar menu. The success message uses the server-confirmed added count when available and positive; zero or unavailable added count uses a generic published message rather than inventing a positive count. Available items linked to active catalog products become eligible for product search. New unlinked whisky entries remain visible on the bar menu and appear in bottle search after an operator links them; no fixed next-day publication guarantee is made.
8. **Publication Failure and Uncertain Outcomes**
   - **Given** a publish request fails or its result is uncertain
   - **When** the app receives a network, validation, authentication, authorization, conflict, server or unknown outcome
   - **Then** it shows the corresponding recovery state without claiming publication success. Network failure offers Retry, which checks the server's import status before resending. Server/unknown outcomes offer “게시 상태 확인” and do not permit blind resubmission. Authentication offers re-login; validation returns to review; authorization returns to management; a menu conflict requires checking the latest state. A draft-version conflict found before publication reloads review rather than sending an unsafe request. Review decisions remain recoverable as supported by the saved draft.
9. **Preserving Unrelated Items**
   - **Given** a bar already has published items not covered by the new photos
   - **When** a reviewed partial import is published
   - **Then** unrelated entries/options remain and their discounts are preserved. A discount attached to a changed serving price is retained only when its original option identity and regular price still match; a changed price does not automatically carry an incompatible old discount.
10. **Existing-price Changes**
    - **Given** a reviewed line proposes a different price for an existing item/serving
    - **When** the owner chooses between the current and photo-derived price
    - **Then** the selected price is used for publication, the confirmation summary counts an applicable existing-price change, and the confirmed menu shows that choice. Updated items are not falsely counted as new additions.

### 4.6 Resolving Different Names for the Same Whisky

**User Story:**

As a drinker, I want the same bottle to be found despite supported spelling differences, so that different written names do not hide bars that serve it.

**Acceptance Criteria:**

1. **Resolving Supported Aliases**
   - **Given** supported aliases identify the same canonical whisky
   - **When** a menu line is reviewed or the user searches with an alias
   - **Then** customer search resolves the supported alias to that product, while menu extraction proposes a catalog identity that remains subject to the required review and explicit publication.
2. **Keeping Different Products Separate**
   - **Given** two products differ by age, edition, or another identity-defining attribute
   - **When** product matching is performed
   - **Then** the products are not silently merged, even when their names are similar.
3. **Uncertain Resolution**
   - **Given** a menu line cannot be reliably linked to one catalog product
   - **When** the line reaches owner review
   - **Then** BottleMap presents candidate choices or a manual-registration path rather than publishing an unverified identity.

### 4.7 Discovering Nearby Bars

**User Story:**

As a drinker exploring bars, I want to browse registered bars on a map and in a list, so that I can choose a place even without searching for a particular whisky.

**Acceptance Criteria:**

1. **Map Discovery**
   - **Given** the customer opens map discovery
   - **When** the visible map area loads successfully
   - **Then** BottleMap shows active registered bars in that area as selectable markers and provides a list view of those bars.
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
   - **Given** the user cancels Google sign-in, encounters a sign-in/account-loading failure, or chooses sign-out
   - **When** BottleMap handles the outcome
   - **Then** cancellation and completed sign-out permit guest browsing; a sign-in or account-loading failure can show its error/recovery screen with the supported Retry, reauthentication, or guest-continuation action. A failed account synchronization is not presented as successful member authentication.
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

1. **Business Information Before Bar Selection**
   - **Given** a signed-in applicant begins owner registration
   - **When** they choose certificate OCR or manual entry and complete the business-information check
   - **Then** Android proceeds to the bar-name stage, where the applicant selects an eligible existing registered bar or follows new-bar registration. The chosen existing-bar ID or new-bar identity is retained through review and submission, without silently switching application type.
2. **Editable Business Fields and Validation**
   - **Given** the applicant has entered or OCR-extracted a business-registration number, representative name and opening date
   - **When** they review and correct those fields
   - **Then** all three remain editable; missing values, an invalid 10-digit number/checksum or an invalid/future date block continuation with field guidance. OCR never submits the application automatically. Changing these fields invalidates the previous Android verification result.
3. **Business-verification Outcomes**
   - **Given** separate test runs return matched, not_matched, unavailable or rate-limited outcomes
   - **When** the applicant requests verification
   - **Then** matched permits Next; mismatch explains the problem and returns to editable business information; unavailable explicitly permits continuing without claiming verification/approval; and the daily-limit state follows its limit guidance. Pre-check and application verification share the applicant's daily allowance of 30 calls per KST day; a recent successful check for the same account and fields can be reused for 30 minutes. No pre-check outcome grants bar-management permission.
4. **Required Photos and Contact Details**
   - **Given** the applicant reaches the photo/contact stages
   - **When** required media or contact information is missing or removed
   - **Then** progression stays unavailable until at least one menu photo exists for either application type, a new-bar application additionally has a cover photo, and the required contact number is valid. Existing-bar claims do not require a cover. Selected photos can be previewed/removed; photo selection alone never publishes a menu.
5. **Retrying Required Uploads Without Duplicate Applications**
   - **Given** a pending application was created but a required menu-photo or new-bar cover upload failed
   - **When** the applicant restores the connection and retries the same registration
   - **Then** the app reuses the matching pending application ID and retries its required uploads without claiming completion for a failed upload or creating a duplicate application.
6. **Pending Is Distinct from Approval**
   - **Given** valid application fields and required photos are present and no conflicting pending request exists
   - **When** the application and required uploads complete successfully
   - **Then** a single pending application is shown and the applicant cannot edit published bar data until approval. Uploaded photos belong to the application. Operator approval of a new bar can move its cover into the bar gallery and initialize an import from menu photos when allowed; public menu publication still requires review and confirmation.
7. **Status and Next Actions**
   - **Given** test applications separately have pending, approved, rejected and canceled states
   - **When** the applicant opens the application area
   - **Then** the states are distinguishable: pending supports confirmed cancellation, approved leads to the managed bar, and rejected/canceled allow a new application rather than editing a finalized request. Cancellation changes the status only after server confirmation.
8. **Bar-specific Authorization**
   - **Given** the operator approved the applicant for one bar while another bar belongs to a different account
   - **When** the approved user opens Managed Bars or attempts management actions
   - **Then** only authorized bars are editable. Pending applications, Google sign-in, or an unavailable business check never grant another bar's management permission.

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
   - **Then** BottleMap displays the updated photo collection after successful confirmation. Android permits up to 15 gallery photos, supports choosing the cover and changing the order, and prevents deleting the final remaining photo. Gallery-image preparation is separate from menu-photo upload limits.
4. **Manually Editing Menu Items**
   - **Given** no conflicting menu import prevents manual editing
   - **When** the owner adds, edits, or removes a product and its price/pour-size options
   - **Then** BottleMap submits the change and updates the visible menu only after server confirmation; it explains input errors and conflicts without claiming a failed edit succeeded. The direct editor supports whisky, cocktail, snack, and other-alcohol categories. New or changed prices must be integer KRW from 1 to 99,999,999. Whisky may have one to three distinct serving options, with a numeric volume from 1 to 32,767 ml or a Bottle option; other categories use one price option in the direct editor. Existing imported entries with more options are protected from silent truncation. Duplicate serving sizes are rejected.
5. **Discounts and Sold-out Items**
   - **Given** the owner edits the sales information of a listed menu item
   - **When** they configure an allowed discount, mark it sold out, or restore its availability
   - **Then** BottleMap shows the effective price or availability and does not present sold-out products as currently offered in customer search. A saved discount must be positive and strictly lower than the regular price, start before it ends, and end in the future at validation time. The customer price is discounted only during its active period. Android blocks conflicting menu/stock edits during an unfinished photo import, although the server separately permits stock-state updates during an import.
6. **Confirming Sales Information**
   - **Given** the owner has reviewed the currently listed sales information
   - **When** they explicitly confirm its freshness
   - **Then** BottleMap records a successful confirmation and shows the resulting status without implying that the menu content itself was edited. The management dashboard provides “지금도 맞아요” only when a menu can be confirmed. Confirmation updates the confirmation time, not the publication time or menu content version; an absent or empty published menu cannot be confirmed.
7. **Destructive Actions and Conflicts**
   - **Given** the owner requests a destructive change or a modification that conflicts with a newer menu version or active import
   - **When** BottleMap detects the risk or receives the conflict
   - **Then** BottleMap asks for confirmation where appropriate or shows a conflict-recovery action, and does not silently discard unrelated menu data.

---

## 5. Non-Functional Requirements

### 5.1 AI Output Quality

| ID | Requirement | Target |
|---|---|---|
| NFR-1 | Line-level whisky-name extraction quality from menu images | F1 ≥ 0.90 by Iteration 3 |
| NFR-2 | Price extraction accuracy from menu images | ≥ 0.95 by Iteration 3 |
| NFR-3 | Entity-resolution Top-1 matching accuracy | ≥ 0.90 by Iteration 3 |
| NFR-4 | Entity-resolution false-merge rate | ≤ 2% by Iteration 3 |

AI quality must be evaluated against these targets using a documented extraction/matching configuration, catalog, labeled dataset, metric definition, sample size and evaluation date. Current production accuracy requires evaluation of the current configuration; historical reports alone do not establish compliance.

Any higher numerical accuracy targets require team agreement and a corresponding evaluation definition.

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

**Historical measurement (2026-11-03).**

**Measured on 2026-11-03** (01:44 KST, deployed commit `0efb4df`, AWS EC2 t3.micro): p95 26–61 ms over three query types (brand name, exact product name, and a query with no result), p50 22–36 ms. The map-area and bar-name searches measured in the same session had p95 59 ms and 56 ms. The first (cold) request took about 200 ms.

**Method.** A desktop browser on a home connection in Seoul called the public API with `fetch` and `cache: no-store`: one warm-up pass, then 30 sequential requests per query type, timed end to end (network + server, without the app's rendering). The server held 5 bars with published menus. Repeat this evaluation on the current deployment with representative catalog size, bar coverage and request load. The historical result does not establish the current deployment’s p95.

The 500 ms target leaves room for mobile networks and a larger catalog.

---

## 6. User Interface Requirements

### 6.1 Wireframes

**[BottleMap UI — I4 Wireframe](https://www.figma.com/design/mPljj66POY7a0Yhtzu1GDx/BottleMap-UI?node-id=0-1)**

The wireframes cover customer and owner journeys, including navigation, validation, publication and recovery. Arrows identify user actions or system outcomes. The following five figures summarize the selected UAT journeys; other journeys are specified in text. Each figure presents significant task states rather than every screen or scroll position. Sample bars, products and prices are illustrative. Section 4 defines the functional acceptance criteria.

### 6.2 Welcome and Shared Navigation

On first launch, Welcome displays the original whisky-glass map-pin artwork, “Find the bottle first, then the bar.”, “Google로 계속”, “로그인 없이 둘러보기”, and the “매장 등록하기” owner entry. Welcome has no bottom navigation. Guest continuation opens Search; Google authentication returns to the appropriate originating flow. Canceling or failing sign-in does not prevent public browsing; authentication/account failures expose their supported retry or guest-continuation action.

After entering the app, the bottom tabs are **검색** and **내 정보**. Each tab preserves its navigation state when switching. The Search Home header has no additional account shortcut. Full-screen sign-in/error screens and photo selection, processing and review hide the tabs. Returning to Search Home clears the current input while keeping locally saved recent terms.

### 6.3 UAT 4.1 — Searching for a Specific Bottle

![UAT 4.1 — Welcome, guest search, product choice and serving bars](docs/images/requirements/uat_4_1.png)

*Figure 1. First launch → guest Search Home → product choice for a multi-product query → serving-bar results. An unambiguous exact product skips product choice.*

Home supports a typed query, up to eight local recent terms, and independently loaded popular products. A popular card uses its product ID. Input validation distinguishes blank/overlong/punctuation-only input from network failures. Product choice keeps ages/editions separate and preserves the original query. An unrecognized product differs from a recognized product with no available bars. Retry retains the query. For a selected product, list/map and price/distance/update sorting preserve the current product; unavailable location does not invent a distance or offer unusable distance sorting. The representative serving is 30 ml when present, otherwise the closest numeric size (larger wins a tie), or the first display-ordered option when no numeric size exists.

### 6.4 UAT 4.3 — Viewing Bar Details

![UAT 4.3 — Select a bar, inspect its menu, search locally and view its location](docs/images/requirements/uat_4_3.png)

*Figure 2. Serving bar → public Bar Detail → in-menu search → location/address. Hours, Map/Address and Phone are expandable panels within the detail journey.*

Public details show the selected bar, available photos, description/tags, hours/current exception and published menu. Categories and whisky brands organize menu entries. Menu search first filters local displayed names/brands, then uses supported product aliases when there is no local match; the alias request has loading/no-result/validation/error recovery. Clearing the query restores the menu. Sold-out items are absent from public offers; discounts use active effective prices only. Missing information, no published menu, a published menu with no available items and request failures remain distinct. The address/phone copy controls use Android clipboard feedback and do not promise an extra app toast.

### 6.5 UAT 4.4 — Registering a Menu from Photos

![UAT 4.4 — Menu management, photo selection, AI processing and review entry](docs/images/requirements/uat_4_4.png)

*Figure 3. Approved-bar Menu Management → photo selection → upload/AI processing → card review. Photo-add preserves unrelated published items.*

The approved owner selects up to 15 photos, respecting 10 MiB per file and 60 MiB total. JPEG/PNG are supported; HEIC/HEIF conversion depends on device support. The photo strip preserves order and earlier valid selections when a newly chosen batch is rejected. Empty or unreadable retained photos block upload. Upload failure keeps the selection for Retry; extraction failure offers a new-photo path.

Menu Management reopens an existing processing job or resumes “메뉴 검수 이어서 하기”. An unfinished job blocks starting another import and conflicting manual edits. “취소하기” asks for confirmation, and the entry returns to new photo-add only after confirmed cancellation. Leaving processing or review does not publish anything.

### 6.6 UAT 4.5 — Reviewing and Publishing Extracted Data

![UAT 4.5 — Candidate review, completed checks, publication confirmation and outcome recovery](docs/images/requirements/uat_4_5.png)

*Figure 4. Resolve card decisions → all required checks satisfied → publication confirmation → success or an uncertain-outcome status check. The cross-row arrows connect the confirmed publication to its alternative outcomes.*

The four accordion groups are **확인이 필요해요**, **바로 등록할 수 있어요**, **그 외 메뉴도 등록돼요**, and **게시에서 제외했어요**. The three summary counters combine ready whisky and other-menu cards into 게시 가능. Pending cards expose recognized names/prices and available source evidence. The owner can confirm a guess, select/search a candidate, keep a new item unlinked, correct name/category, edit up to three distinct serving options, split an incorrect grouping, choose between conflicting prices, or exclude/restore an item. Missing source coordinates or inaccessible original images have explicit fallbacks.

A card becomes publishable only after every applicable name/product/price/serving check is satisfied. The review also protects default-pour saves and recoverable versioned drafts. Compatible edits resume automatically; offline edits or recoverable save failures use the existing recovery page while preserving the last safe checkpoint. Conflicting newer drafts are not blindly overwritten, and oversized local-only input is not treated as server-saved.

“게시하기” opens “이대로 게시할까요?” with counts and applicable price/unlinked summaries. Explicit confirmation precedes server publication. A successful response supplies the publication result; the added count is used only when actually confirmed. Unlinked whisky appears on the bar menu and becomes eligible for bottle search after operator linking. The implementation provides no guaranteed next-day linking schedule. Network Retry first checks import status; unknown/server outcomes require “게시 상태 확인”; validation, auth, authorization and conflict outcomes offer their specific recovery paths.

### 6.7 UAT 4.9 — Applying to Manage a Bar

![UAT 4.9 — Business verification, bar selection, required photos, application review and pending](docs/images/requirements/uat_4_9.png)

*Figure 5. Business information/check → existing-bar claim or new-bar information → required photos/contact → application review → pending. Pending is distinct from approved ownership.*

The applicant enters business data manually or reviews editable certificate-OCR results before verification. Matched proceeds, mismatch returns to correction, unavailable allows continuing with that outcome, and rate limiting follows its guidance. A changed business number/name/opening date invalidates the earlier check. After checking business information, the bar-name stage preserves the selected existing bar or new-bar path. Both require menu photos; a new bar additionally requires a cover photo. Required uploads must complete before success is shown, and retries reuse the matching pending application.

My Page distinguishes pending, approved, rejected and canceled requests. Pending can be canceled after confirmation; finalized rejected/canceled requests lead to reapplication. Approval grants management for the relevant bar only. The operator's approval may prepare a menu import from application photos but does not publish unreviewed menu data.

### 6.8 Other Journeys — Textual Requirements

| Journey | Inputs and transitions | Constraints and recovery |
|---|---|---|
| Map discovery | Search Home → visible-area map/list; pan/zoom; search a bar, address, station or place; select a marker/list entry → Bar Detail | Public use remains available without location permission. Active bars within valid bounds are shown. Overwide bounds request zoom-in; empty areas, unmatched places and request errors have distinct guidance/Retry. |
| Account and sign-in | My Page / 내 정보 → Google sign-in or owner entry; successful account sync → member; sign-out → guest | The account checks owned bars and applications before choosing registration/status/management. Authentication alone grants no bar-management right. Cancellation/failure keeps a guest-continuation path. |
| Managed-bar dashboard | Approved bar → information, hours/status, gallery, menu, freshness confirmation or customer preview | Server-confirmed saves; retain or explain unsaved changes. Address edits require matching location data. |
| Gallery | Add, select cover, reorder or delete supported bar photos | At most 15 gallery photos; Android prevents deleting the final photo. Gallery preparation is separate from menu-import limits. |
| Manual menu | Search own menu; add/edit/delete supported category entries; change serving prices, discounts or sold-out state; confirm/reset where offered | Integer price, distinct-serving and discount rules from 4.10 apply. Android blocks conflicting edits during unfinished photo imports. Destructive changes ask for confirmation and show only confirmed results. |
| Freshness confirmation | Dashboard → “지금도 맞아요” for a confirmable published menu | Updates the confirmation time rather than menu content/publication time; absent or empty published menu is not confirmable. |
| Operator support | Separate `/admin` dashboard → inspect/recheck/approve/reject ownership applications; resolve menu catalog checks | Operator-only actions. Catalog linking/creation requires valid current data; stale/unauthorized requests cannot claim success. |
| Owner web | Separate `/owner/` sign-in/session and account-based routing | At the specified commit, application/status/bar-management routes are Coming Soon placeholders; they do not establish Android feature parity. |

### 6.9 Failure and Recovery Summary

| State | Visible response / next action |
|---|---|
| Invalid search / multiple products / no matching product / no bars for known product | Correct the input, choose a product, or search again using distinct explanations. |
| Search/popular/detail/alias network error | Retry the affected request and retain the relevant query/bar context. A popular-list failure does not disable manual search. |
| Missing location or permission / map too wide / empty area | Keep manual browsing available; omit unavailable distance; zoom, recenter or revise the place search. |
| Invalid business fields / mismatch / unavailable / daily limit | Correct fields, retry verification, continue with the explicit unavailable status, or follow the limit message. |
| Missing application photo / ownership conflict / interrupted upload | Block invalid continuation, explain the conflict, and retry against the matching pending application. |
| Invalid new photo selection / upload failure / extraction failure | Reject the new batch while preserving earlier valid photos, retry retained photos, or choose new photos. |
| Uncertain review identity / missing or conflicting price / invalid serving | Keep the card pending until all applicable checks pass, or explicitly exclude it. |
| Review offline/save failure/oversize/conflict | Preserve the last recoverable device checkpoint; restore or retry compatible state; never assume local-only storage is server synchronization. |
| Publish network / server / unknown response | Check server status before any safe resend; unknown outcomes expose “게시 상태 확인” rather than blind publication. |
| Publish auth / forbidden / validation / conflict | Reauthenticate, return to management, correct review data, or inspect the latest menu state as appropriate. |

---

## 7. Scope of This Specification
An optional similar-name search stage remains disabled by default unless configured. Historical competitor comparisons and latency reports retain their original dates and are not current production measurements. AI quality, performance targets and Galaxy device compatibility require evaluation of the current build and deployment. Community/reviews, preference-based recommendations and conversational search remain outside this specification.
