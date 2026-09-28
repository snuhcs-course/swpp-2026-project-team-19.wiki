> **Status:** Iteration 1 draft. Sections marked *(draft)* need team review.

## Changes in this iteration
- Iteration 1: first version, based on the [[Proposal]].

## 1. Project Overview

### Abstract
Drinkers who want a specific whisky have no way to find which bar pours it. Map apps are bar-first, and bar menus are mostly photos that are rarely kept current online. BottleMap is an Android app that reverses this into drink-first discovery: a user searches for a bottle and sees the bars in Gwanak-gu that serve it, with price, pour size, distance, and when the menu was last updated. Bar menus are registered from a single photo. AI extracts each line (product name, price, pour size), and entity resolution links different spellings of the same bottle to one catalog product while keeping different ages and editions apart. The owner reviews every extracted result before it is published. The MVP covers whisky at about 20 pilot bars in Gwanak-gu.

### Target Users
- **Drinkers** looking for a specific bottle, who want to know before visiting whether a bar serves it and at what price.
- **Bar owners** with a large selection and no up-to-date online menu, who want to be found by customers searching for a bottle they stock.
- **Operator (our team)** who registers pilot menus on behalf of bars and curates the product catalog.

## 2. Competitive Landscape

| Solution | What it does | Gap BottleMap fills |
|---|---|---|
| Naver Map / Google Maps | Nearby bars, reviews, menu photos | Bar-first; cannot search by bottle; menu photos are not searchable text |
| Blogs / Instagram | Individual visit posts | Scattered, often outdated, no price per glass |
| Dailyshot | Bottle search at liquor shops | Retail bottles only; does not cover bars pouring by the glass |

## 3. Functional Requirements *(draft)*

### User Stories
| ID | As a... | I want to... | So that... |
|---|---|---|---|
| US-1 | bar owner | upload a photo of my menu and get the items extracted | I do not have to retype the menu |
| US-2 | bar owner | review and correct the extracted items before publishing | wrong information is never shown to customers |
| US-3 | bar owner | choose the right product when the app is unsure which bottle a line means | my menu links to the correct product |
| US-4 | drinker | search for a bottle by its Korean or English name | I find it regardless of how it is spelled |
| US-5 | drinker | see the bars that serve a bottle with price, pour size, distance, and update date | I can decide where to go |
| US-6 | drinker | open a bar's detail page with its full menu and location | I can check what else it serves and how to get there |

### Acceptance Criteria
| ID | Story | Criterion |
|---|---|---|
| AT-1 | US-1 | Given a clear menu photo, extracted lines include product name, price, and pour size for each item |
| AT-2 | US-2 | Extracted items are not visible to customers until the owner publishes them |
| AT-3 | US-2 | Low-confidence items are visibly flagged in the review screen |
| AT-4 | US-3 | When matching is ambiguous, the owner is shown candidate products to pick from |
| AT-5 | US-4 | Searching "딘스톤 12" and "Deanston 12YO" returns the same product |
| AT-6 | US-4 | Searching "Glenfiddich 12" does not return bars that only serve Glenfiddich 15 |
| AT-7 | US-5 | Each search result shows price, pour size, distance, and last-updated date |

## 4. Non-Functional Requirements *(draft)*

| Category | Requirement | Target |
|---|---|---|
| AI output quality | Menu extraction, line-level name F1 | ≥ 0.90 by Iteration 3 |
| AI output quality | Menu extraction, price accuracy | ≥ 0.95 by Iteration 3 |
| AI output quality | Entity resolution Top-1 accuracy | ≥ 0.90 by Iteration 3 |
| AI output quality | Entity resolution false-merge rate | ≤ 2% by Iteration 3 |
| Latency | Search results returned | TBD |
| Latency | Menu photo to extracted results | TBD |
| Data coverage | Pilot bars registered by launch | About 20 in Gwanak-gu |

## 5. UI Requirements *(draft)*

### Main Screens
- **Customer:** Search → Search results (bars for a product) → Bar detail (full menu, map)
- **Bar owner:** Take / upload menu photo → Review extracted items → Publish

### Mockups
(To be added)
