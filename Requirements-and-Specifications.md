> **Status:** Iteration 1 draft.

## Changes in this iteration
- Iteration 1: first version, based on the [[Proposal]].

## 1. Project Overview

### Abstract
Drinkers who want a specific whisky have no way to find which bar pours it. Map apps are bar-first, and bar menus are mostly photos that are rarely kept current online. BottleMap is an Android app that reverses this into drink-first discovery: a user searches for a bottle and sees the bars in Gwanak-gu that serve it, with price, pour size, distance, and when the menu was last updated. Bar menus are registered from a single photo. AI extracts each line (product name, price, pour size), and entity resolution links different spellings of the same bottle to one catalog product while keeping different ages and editions apart. The owner reviews every extracted result before it is published. The MVP covers whisky at about 20 pilot bars in Gwanak-gu.

### Target Users
- **Drinkers** looking for a specific bottle, who want to know before visiting whether a bar serves it and at what price.
- **Bar owners** with a large selection and no up-to-date online menu, who want to be found by customers searching for a bottle they stock.

## 2. Competitive Landscape

| Solution | What it does | Gap BottleMap fills |
|---|---|---|
| Naver Map / Google Maps | Nearby bars, reviews, menu photos | Bar-first; cannot search by bottle; menu photos are not searchable text |
| Blogs / Instagram | Individual visit posts | Scattered, often outdated, no price per glass |
| Dailyshot | Bottle search at liquor shops | Retail bottles only; does not cover bars pouring by the glass |

## 3. Functional Requirements

> User stories and acceptance criteria below are as submitted in the Week 4 Team Exercise. Further stories and acceptance tests are to be decided by the team.

### User Stories
| ID | User Story |
|---|---|
| US-1 | **As a** drinker looking for a specific bottle, **I want to** search for bars that currently serve that bottle, **so that** I can choose where to visit without checking each bar's menu individually. |
| US-2 | **As a** person planning a night out, **I want to** receive bar recommendations based on my preferred drink types, **so that** I can discover places I am likely to enjoy. |
| US-3 | **As a** bar owner, **I want to** register my menu by uploading a photo of the menu board, **so that** customers searching for a specific bottle can find my bar. |

### Acceptance Criteria
| ID | Story | Criterion |
|---|---|---|
| AC-1 | US-1 | **Given** a drink is registered in BottleMap and is available on one or more bar menus, **When** the user searches for that drink by name, **Then** BottleMap displays the bars that serve it along with the price, pour size, location, and menu update date. |
| AC-2 | US-2 | **Given** a person planning a night out has selected their preferred drink types, **When** they request bar recommendations, **Then** the system displays nearby bars that serve drinks matching their preferences. |
| AC-3 | US-3 | **Given** a logged-in bar owner with a registered bar, **When** they upload a clear photo of their whisky menu, **Then** the system shows a list of extracted items (name, price, volume) for review before publishing. |

## 4. Non-Functional Requirements

| Category | Requirement | Target |
|---|---|---|
| AI output quality | Menu extraction, line-level name F1 | ≥ 0.90 by Iteration 3 |
| AI output quality | Menu extraction, price accuracy | ≥ 0.95 by Iteration 3 |
| AI output quality | Entity resolution Top-1 accuracy | ≥ 0.90 by Iteration 3 |
| AI output quality | Entity resolution false-merge rate | ≤ 2% by Iteration 3 |

## 5. UI Requirements

### Main Screens
To be added

### User Flows
To be added

### Mockups
To be added
