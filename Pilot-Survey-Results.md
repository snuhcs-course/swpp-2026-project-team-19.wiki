# Pilot Survey Results

## 1. Purpose

This pilot survey was conducted during Iteration 1 to collect initial evidence about how potential users currently search for bars and drink information, what difficulties they encounter, and whether BottleMap's current MVP direction addresses those difficulties.

The survey is intended as **descriptive pilot research**, not as representative market research.

## 2. Survey Overview

- **Number of responses:** 7
- **Sample:** Convenience / acquaintance sample
- **Scope:** Bar-visiting and drink-search behavior, menu-checking behavior, search difficulties, desired result information, and initial reaction to the BottleMap concept
- **Analysis:** Counts and descriptive averages only

### Data

- [Organized Pilot Survey Result](https://docs.google.com/spreadsheets/d/1rKw4FQJf5TmVdbVMV3vm2zH0U5uf5mbanVlyz7tLKKQ/edit?ouid=107890775876091285263)
- [Raw Google Form Responses](https://docs.google.com/spreadsheets/d/1L2AmMm5ps4g6W6UDHyyGa9Yz8KD6Nxj8x4dxtCqwQWw/edit)

The organized spreadsheet contains a survey summary, question-by-question summary, and key findings. The raw Google Form response sheet remains the source of truth for the original responses.

## 3. Response Summary

### 3.1 Bar-visiting and information-search behavior

- **7/7 respondents** had visited a bar during the previous year.
- Pre-visit information search scored an average of **4.43/5**.
- **7/7 respondents** had checked a bar menu before visiting:
  - 5 answered that they did so frequently.
  - 2 answered that they did so sometimes.
- Common reasons for checking a menu included:
  - checking the price: **4 responses**
  - checking whether a specific drink was available: **3 responses**
  - checking the cocktail menu: **3 responses**

### 3.2 Searching for a specific drink

- **5/7 respondents (71.4%)** had searched during the previous year for a bar serving a specific whisky or other alcoholic product.
- Among those 5 respondents:
  - **4/5** spent more than 5 minutes on their most recent search.
  - **1/5** spent more than 30 minutes.
  - **2/5** had previously failed to find a bar serving the desired product.
  - **4/5** had chosen another drink or another place after failing to find the desired product.

The most commonly used search method among these respondents was **Naver / Naver Map (5 responses)**, followed by Instagram (3) and Google / Google Maps (2).

### 3.3 Difficulties in the current search process

The following questions were answered by the 5 respondents who had experience searching for a specific drink.

| Difficulty | Mean / 5 |
| --- | ---: |
| Having to check menus one by one | **4.00** |
| Having to move between multiple apps/sites | **4.40** |
| Menu photos being outdated | **3.80** |
| Search not returning bars that serve the drink | **3.20** |
| Difficulty finding price information | **2.80** |
| Menu text being too small or difficult to read | **2.00** |
| The same drink being written under different names | **2.00** |

The strongest issues in this pilot sample were **cross-service searching** and **manually checking menus one by one**.

### 3.4 Information expected in search results

| Information | Mean importance / 5 |
| --- | ---: |
| Price | **4.57** |
| Whether the specific drink is served | **4.43** |
| Full bar menu | **4.43** |
| Menu last-updated date | **4.00** |
| Distance to the bar | **3.14** |
| Pour size | **3.00** |

The most highly rated result information was **price**, followed by **specific-drink availability** and **the full bar menu**. Menu freshness also received a relatively high score.

### 3.5 Reaction to the BottleMap concept

- The proposed service received an average usefulness score of **3.86/5**.
- When respondents were asked which functions seemed most useful, the two most frequently selected functions were:
  - searching for bars that serve a specific drink: **5 selections**
  - comparing the price of a specific drink across bars: **5 selections**
- **7/7 respondents** selected **whisky** as the most useful category if the service initially supported only one drink category.
- When asked what would be useful if a desired product could not be found, **7/7 respondents** selected a recommendation for products with a similar taste/style.

## 4. Key Findings

### Finding 1 — Pre-visit research and menu checking are established behaviors

All 7 respondents had checked a bar menu before visiting, and pre-visit information search received an average score of 4.43/5.

**Implication:** Providing structured menu information before a visit is relevant to the observed user behavior in this pilot sample.

### Finding 2 — Searching for a specific drink is an observed user behavior

Five of the seven respondents had searched for a bar serving a specific whisky or other alcoholic product during the previous year.

**Implication:** The product-centered search problem addressed by BottleMap is supported by initial user evidence.

### Finding 3 — Current search requires manual effort

Among respondents who had searched for a specific drink, 4/5 spent more than five minutes on their most recent search. Checking menus one by one scored 4.00/5 as a difficulty, while moving between multiple apps/sites scored 4.40/5.

**Implication:** BottleMap's structured, product-centered menu search is aligned with the strongest reported search difficulties.

### Finding 4 — Search failure can affect the user's final choice

Among the five relevant respondents, four had previously chosen another drink or another place after failing to find the desired product.

**Implication:** The search problem can change actual visit/drink decisions rather than only adding inconvenience.

### Finding 5 — Current result fields are supported, but not equally

Specific-drink availability, price, full-menu information, and menu freshness all received relatively high importance scores. Pour size and distance received lower scores in this small sample.

**Implication:** The current MVP result fields remain reasonable, while the pilot evidence is strongest for availability, price, menu content, and freshness.

### Finding 6 — Whisky-first is consistent with this pilot sample

All 7 respondents selected whisky when asked which single category would be most useful for an initial version of the service.

**Implication:** This supports the existing whisky-first MVP decision for the pilot, but should not be generalized beyond this sample.

### Finding 7 — Similar-product recommendation is a possible future feature

All 7 respondents selected similar taste/style recommendations as useful when the desired product is not found.

**Implication:** This is a useful candidate for later validation, but it does **not** change the current Iteration 1 MVP scope.

## 5. Implications for BottleMap

The pilot survey provides initial support for the following existing BottleMap decisions:

- **Product-centered search:** supported by 5/7 respondents having searched for a specific product.
- **Structured menu data:** supported by menu-checking behavior and the difficulty of manually checking menus.
- **Price information:** strongly supported as search-result information.
- **Menu freshness / update date:** supported by both the outdated-menu pain point and direct importance ratings.
- **Whisky-first MVP:** consistent with the 7/7 initial-category responses.

The survey does **not** justify expanding the current MVP with recommendation, community, or other accessory features. Those responses should be treated as future hypotheses for later validation.

## 6. Open Questions

The pilot leaves several questions for later validation:

- Do the same patterns appear in a larger and more diverse sample?
- How frequently do users actually choose a bar primarily because it serves one specific bottle?
- After using BottleMap, does product-centered search measurably reduce search time?
- How important are pour size and distance after users interact with an actual search-results UI?

## 7. Limitations

- The survey contains only **7 responses**.
- Respondents were recruited through a convenience / acquaintance sample.
- The results should not be treated as representative statistics for the overall bar market.
- Several detailed search-process questions were conditional on having searched for a specific drink; therefore those questions have **5 relevant respondents**, not 7.
- The usefulness rating evaluates a proposed concept before actual product use.
- Findings are descriptive and are used as initial evidence for iteration decisions, not as final market validation.
