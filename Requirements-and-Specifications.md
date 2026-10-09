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
- [5. Non-Functional Requirements](#5-non-functional-requirements)
  - [5.1 AI Output Quality](#51-ai-output-quality)
  - [5.2 Reliability and Usability](#52-reliability-and-usability)
- [6. User Interface Requirements](#6-user-interface-requirements)
  - [6.1 Figma](#61-figma)
  - [6.2 Wireframe Overview](#62-wireframe-overview)
  - [6.3 Customer Flow](#63-customer-flow)
  - [6.4 Owner / Operator Flow](#64-owner-operator-flow)
  - [6.5 Edge and Error States](#65-edge-and-error-states)
  - [6.6 UI Transition Summary](#66-ui-transition-summary)
- [7. Scope of This Specification](#7-scope-of-this-specification)

---

## Document Revision History

| Version | Date | Major Changes |
|---|---|---|
| 1.0 | 2026-09-30 | Initial version. |
| 1.1 | 2026-10-09 | Refined accuracy expectations. |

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

BottleMap differs from existing alternatives by supporting **drink-first bar discovery**. Map services help users find bars first, blogs and social media require users to inspect scattered posts manually, and Dailyshot focuses on retail bottle purchase. BottleMap instead turns bar-menu photos into structured product-level data so that users can search by the bottle they want to drink.

| Capability | Naver Map / Google Maps | Blogs / Instagram | Dailyshot | BottleMap |
|---|:---:|:---:|:---:|:---:|
| Find nearby bars | O | X | X | O |
| Search bars by a specific bottle | X | X | X | O |
| Searchable structured bar-menu data | X | X | X | O |
| Structured price and pour-size information | X | X | X | O |
| Bottle search for retail purchase | X | X | O | X |
| Register a bar menu from a photo | X | X | X | O |

---

## 4. Functional Requirements

### 4.1 Searching for a Specific Bottle

**User Story:**

As a drinker looking for a specific bottle, I want to search for bars that currently serve that bottle, so that I can choose where to visit without checking each bar's menu individually.

**Acceptance Criteria:**

1. **Submitting a Search**

   - Given the product search page is displayed

   - When the user enters a non-empty whisky name and taps the search action

   - Then BottleMap submits the query and shows a loading state while the search is processed

2. **Displaying Matching Bars**

   - Given the searched whisky resolves to a canonical product and appears on one or more published bar menus

   - When the search completes successfully

   - Then BottleMap displays the bars whose published menus contain that whisky

3. **Alias-aware Search**

   - Given two supported Korean or English names refer to the same canonical whisky

   - When the user searches using either supported name

   - Then BottleMap resolves both queries to the same canonical product

4. **Invalid Search Input**

   - Given the product search page is displayed

   - When the user attempts to search with an empty query

   - Then BottleMap prevents the search and displays an input-validation state

5. **Search Failure**

   - Given a valid search query has been submitted

   - When the network or search request fails

   - Then BottleMap displays a recoverable error state and allows the user to retry

6. **No Matching Bars**

   - Given the searched product is valid

   - When no registered bar currently serves that product

   - Then BottleMap displays an explicit empty-result state instead of a blank list

---

### 4.2 Comparing Bars that Serve a Bottle

**User Story:**

As a drinker comparing bars that serve a bottle, I want to see the price, pour size, distance, and menu update date for each bar, so that I can compare the available options before visiting.

**Acceptance Criteria:**

1. **Result Information**

   - Given one or more bars match the user's product search

   - When the search results are displayed

   - Then each result shows the bar name, price, pour size, and menu update date for the searched product

2. **Distance Information**

   - Given location information is available for a matching bar

   - When the result is displayed

   - Then BottleMap shows the distance to that bar

3. **Selecting a Result**

   - Given the search results page is displayed

   - When the user selects a bar result

   - Then BottleMap proceeds to the corresponding bar-detail flow

---

### 4.3 Viewing Bar Details

**User Story:**

As a drinker considering a particular bar, I want to view the bar's registered menu and location, so that I can check the bar in more detail before visiting.

**Acceptance Criteria:**

1. **Opening Bar Details**

   - Given the user has selected a bar from the search results

   - When the bar-detail page is opened

   - Then BottleMap displays the bar's registered menu and location information

2. **Menu Freshness**

   - Given the bar's menu information is displayed

   - When the user reviews the bar details

   - Then BottleMap provides the menu update date so that the user can judge how current the menu information is

> The detailed Bar Detail wireframe is outside the current Iteration 1 wireframe set. It remains part of the BottleMap MVP and will be refined in a later iteration.

---

### 4.4 Registering a Menu from a Photo

**User Story:**

As a bar owner or authorized menu operator, I want to register a menu by uploading a photo, so that I do not have to type every menu item manually.

**Acceptance Criteria:**

1. **Selecting a Menu Image**

   - Given the menu-upload page is displayed

   - When the operator chooses an existing image or captures a menu photo

   - Then BottleMap displays the selected image for confirmation before upload

2. **Preventing Empty Upload**

   - Given no image has been selected

   - When the operator attempts to proceed

   - Then the upload action remains unavailable or an input-validation state is shown

3. **Uploading and Extracting**

   - Given a menu image has been selected

   - When the operator taps the upload-and-extract action

   - Then BottleMap uploads the image and displays a visible processing state

4. **Showing Extracted Items**

   - Given menu extraction completes successfully

   - When the processing step finishes

   - Then BottleMap displays the extracted product name, price, and pour size for each recognized menu item

5. **Upload or Extraction Failure**

   - Given the selected image is being uploaded or processed

   - When upload or extraction fails

   - Then BottleMap displays a recoverable error state and allows the operator to retry or choose another image

---

### 4.5 Reviewing and Publishing Extracted Menu Data

**User Story:**

As a bar owner or authorized menu operator, I want to review and correct AI-extracted menu items before publishing, so that incorrect product names, prices, or pour sizes are not published as the bar's menu.

**Acceptance Criteria:**

1. **Reviewing Extracted Items**

   - Given AI extraction has produced one or more menu items

   - When the extraction-review page is displayed

   - Then BottleMap shows the extracted product name, price, and pour size for each item

2. **Highlighting Items that Need Review**

   - Given one or more extracted items are missing, ambiguous, or unresolved

   - When the review page is displayed

   - Then BottleMap visually distinguishes those items with a user-facing review state such as "Needs review"

3. **Correcting Extracted Data**

   - Given an extracted item contains an incorrect value

   - When editing is available in the corresponding MVP implementation

   - Then the operator can correct the product name, price, or pour size before publication

4. **Explicit Publication Confirmation**

   - Given the operator has reviewed the extracted menu

   - When the operator chooses to publish

   - Then BottleMap displays an explicit publication-confirmation step

5. **Successful Publication**

   - Given the publication confirmation is displayed

   - When the operator confirms publication

   - Then BottleMap publishes the reviewed menu and shows a success state indicating that the menu is now searchable

6. **Preventing Automatic Publication**

   - Given AI extraction has completed

   - When the operator has not explicitly confirmed publication

   - Then BottleMap does not publish the extracted menu

> In Iteration 1, the extraction-review implementation is read-only. Direct correction/editing is retained as an MVP requirement and is deferred to a later iteration.

---

### 4.6 Resolving Different Names for the Same Whisky

**User Story:**

As a drinker, I want to find the same bottle even when its name is written differently in Korean or English, so that spelling differences do not prevent me from finding bars that serve it.

**Acceptance Criteria:**

1. **Resolving Supported Aliases**

   - Given multiple supported aliases refer to the same canonical whisky

   - When any of those aliases is processed during menu registration or product search

   - Then BottleMap links them to the same canonical product

2. **Keeping Different Products Separate**

   - Given two whisky names differ by an identity-defining attribute such as age or edition

   - When BottleMap performs entity resolution

   - Then the products remain separate canonical entities rather than being merged

3. **Unresolved Product**

   - Given the system cannot confidently resolve a product name to one canonical product

   - When the item reaches the review flow

   - Then BottleMap marks the item as needing review rather than silently assigning an uncertain match

---

## 5. Non-Functional Requirements

### 5.1 AI Output Quality

| ID | Requirement | Target |
|---|---|---|
| **NFR-1** | Line-level whisky-name extraction quality from menu images | F1 ≥ 0.90 by Iteration 3 |
| **NFR-2** | Price extraction accuracy from menu images | ≥ 0.95 by Iteration 3 |
| **NFR-3** | Entity-resolution Top-1 matching accuracy | ≥ 0.90 by Iteration 3 |
| **NFR-4** | Entity-resolution false-merge rate | ≤ 2% by Iteration 3 |

The existing AI accuracy targets are baseline goals. In subsequent iterations, accuracy and prevention of incorrect user-facing results will receive stricter evaluation, with any higher numerical targets to be agreed upon by the team.

### 5.2 Reliability and Usability

| ID | Requirement |
|---|---|
| **NFR-5** | AI-extracted menu data must be reviewed and explicitly confirmed by a human before publication. |
| **NFR-6** | Menu upload, extraction, and product-search failures must be presented as recoverable user-facing states with an appropriate retry path. |
| **NFR-7** | Search results must show the menu update date so that users can judge the freshness of the displayed menu information. |
| **NFR-8** | Empty search results must be shown as an explicit empty state rather than as a blank list. |
| **NFR-9** | The Android application must support Samsung Galaxy S22 and Galaxy S23 test devices. |

---

## 6. User Interface Requirements

BottleMap has two primary user flows: a **customer flow** for drink-first discovery and an **owner/operator flow** for menu registration. The initial wireframe uses Android-sized mobile frames and includes the main success paths together with separate edge/error-state designs.

### 6.1 Figma

[Figma Link](https\://www.figma.com/design/IvR6zZcQB5dsp0TRtqmWHq/BottleMap-Wireframe?node-id=0-1&t=FQTAlq8sxfVcqJk7-1)

### 6.2 Wireframe Overview

![BottleMap Wireframe Overview](docs/images/requirements/overview.png)

---

### 6.3 Customer Flow

![Customer Flow Wireframe](docs/images/requirements/customer_flow.png)

The customer main flow is:

**Product Search — Initial → Product Search — Query Entered → Product Search — Loading → Search Results — Success**

#### Product Search

The Product Search screen provides a single search field for entering a whisky name. The search action is available only after a valid non-empty query is entered. While a search is being processed, the screen preserves the current query and displays a visible loading state.

#### Search Results

The Search Results screen presents matching bars as a list of result cards. Each result provides the bar name, price, pour size, and menu update date, with distance shown when location information is available. Selecting a result continues to the Bar Detail flow.

#### Bar Detail

Bar Detail is part of the BottleMap MVP, but its detailed mobile frame is deferred beyond the current Iteration 1 wireframe set. The page will show the selected bar's registered menu and location information.

---

### 6.4 Owner / Operator Flow

![Owner Operator Flow Wireframe](docs/images/requirements/owner_flow.png)

The owner/operator main flow is:

**Menu Upload — Initial → Menu Upload — Image Selected → Menu Upload — Processing → Extraction Review — Success → Publish Confirmation → Publish Success**

#### Menu Capture / Upload

The Menu Upload screen allows an operator to choose an existing menu image or use the supported system-camera flow. After image selection, BottleMap shows a preview of the selected image and enables the upload-and-extract action.

#### Processing

While the menu is being uploaded and processed, BottleMap keeps the selected image visible and shows a processing state. The extraction process produces product name, price, and pour size for recognized menu items.

#### Extraction Review

The Extraction Review screen displays the extracted menu items in a scrollable list. Each item shows the extracted product name, price, and pour size. The current Iteration 1 implementation is read-only, while direct correction/editing remains an MVP requirement for a later iteration.

#### Publish Confirmation

Before publication, BottleMap requires an explicit confirmation step. The confirmation informs the operator that the reviewed menu will become searchable after publication.

#### Publish Success

After confirmation, BottleMap displays a success state indicating that the menu has been published and is now searchable.

---

### 6.5 Edge and Error States

![Edge and Error States Wireframe](docs/images/requirements/error_states.png)

#### Customer Edge Cases

1. **Invalid Search Input**

   - Trigger: The user attempts to search without entering a valid whisky name.

   - UI Response: The search is prevented and the search field shows an input-validation state.

2. **Search Error**

   - Trigger: A network or API request fails after a valid query is submitted.

   - UI Response: The entered query is preserved, an error message is displayed, and the user can retry.

3. **Empty Results**

   - Trigger: The product is valid but no registered bar currently serves it.

   - UI Response: BottleMap displays an explicit empty-result message and provides a path to start another search.

#### Owner / Operator Edge Cases

1. **Upload or Extraction Error**

   - Trigger: Menu image upload or extraction fails.

   - UI Response: The selected image remains available where possible, an error message is shown, and the operator can retry or select another image.

2. **Needs Review**

   - Trigger: One or more extracted menu items contain missing, ambiguous, or unresolved data.

   - UI Response: The corresponding items are visually marked as requiring review instead of being silently treated as confirmed.

3. **Editing / Correction**

   - Trigger: An extracted value is incorrect and editing is available.

   - UI Response: The operator can edit the relevant extracted field before publication.

   - Iteration 1 Note: Direct editing is deferred because the current Iteration 1 review implementation is read-only.

---

### 6.6 UI Transition Summary

| Flow | From | User Action / Event | To / Result |
|---|---|---|---|
| Customer | Product Search — Initial | Enter a valid query | Product Search — Query Entered |
| Customer | Product Search — Query Entered | Tap Search | Product Search — Loading |
| Customer | Product Search — Loading | Matching bars returned | Search Results — Success |
| Customer | Product Search — Loading | Request fails | Search — Error |
| Customer | Product Search — Loading | No registered bar serves product | Results — Empty |
| Customer | Search Results — Success | Select a bar | Bar Detail |
| Owner | Menu Upload — Initial | Choose or capture photo | Menu Upload — Image Selected |
| Owner | Menu Upload — Image Selected | Tap Upload & Extract | Menu Upload — Processing |
| Owner | Menu Upload — Processing | Extraction succeeds | Extraction Review — Success |
| Owner | Menu Upload — Processing | Upload/extraction fails | Upload — Error |
| Owner | Extraction Review — Success | Review issue exists | Review — Needs Review |
| Owner | Extraction Review — Success | Tap Confirm & Publish | Publish Confirmation |
| Owner | Publish Confirmation | Tap Publish | Publish Success |
| Owner | Publish Confirmation | Tap Cancel | Extraction Review |

---

## 7. Scope of This Specification

The functional requirements above describe the mandatory BottleMap MVP. Features identified in the proposal as potential accessory features—such as natural-language search, reviews/community, taste-based recommendations, new-arrival feeds, additional drink categories, and advanced analytics—are not requirements of Version 1.0.