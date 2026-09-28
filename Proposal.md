> Refined proposal submitted on 2026-09-25. Kept as submitted; current specs live in [[Requirements and Specifications]].

## 0. Team Information

**Team Name:** Zero to One (Team 19)

| Name | Student ID |
|:-:|:-:|
| Nam Hojin | 2020-13244 |
| Yang Haeul | 2021-14487 |
| Park Jinwoo | 2022-16616 |

## 1. Project Name

BottleMap

## 2. Target Customers

1. Drinkers looking for a specific bottle. Before visiting a bar, they want to know whether it serves the whisky they have in mind, and at what price.
2. Bar owners with a large selection and no up-to-date online menu, who want to be found by customers searching for a bottle they stock.

## 3. Motivation

**Problem.** Naver Map and Google Maps are bar-first: they show nearby bars, not which bar serves a particular bottle. Users must inspect blog posts, Instagram, and menu photos bar by bar, and those rarely show whether the menu is current or what a glass costs. BottleMap reverses this into drink-first discovery: choose a bottle, then find bars that serve it. This is hard today because menus are mostly images, and owners have little reason to retype them.

**Why bars, and why whisky.** Bottle-level search already exists (Dailyshot finds bottles at liquor shops); no service tells you which bar pours a given bottle by the glass. Among people who drank at a restaurant or bar in the past month, 50.2% had ordered by the glass, and whisky was the category most often ordered that way (20.3%), with total demand including those who want to try it at 48.7%, far ahead of wine (27.0%).¹ Since by-the-glass sales were legalized in 2024, drinkers increasingly visit whisky bars to taste specific bottles they would not buy whole. Whisky menus also list a product as brand plus age or edition, which keeps name matching tractable for an MVP.

## 4. Main Features

Android app with separate customer and bar-owner flows.

1. **Menu registration from a photo (AI).** The system (OCR or a vision LLM; see section 7) reads the owner's photo and returns product name, price, and pour size per line. Nothing is published automatically: the owner reviews and corrects the result, and low-confidence items are flagged. For the pilot, the team registers menus on behalf of bars with permission through the same screen; owners can later claim and edit their bar.
2. **Alcohol entity resolution (AI).** Different spellings of one bottle (딘스톤 12, Deanston 12YO) link to one canonical product, while products that differ in age or edition stay separate (Glenfiddich 12 ≠ Glenfiddich 15). Matching combines normalization and a Korean/English alias table, then embeddings, then an LLM only for ambiguous cases; when the text is not enough, the owner picks from candidates. The same function resolves search queries.
3. **Product-centered search.** Searching a product returns the bars that serve it, with price, pour size, distance, and the date the menu was last updated; a detail page shows the bar's full menu and map location.

## 5. MVP Scope & Potential Accessory Features

**MVP scope.** Whisky first, with about 20 pilot bar menus in Gwanak-gu, Seoul, all registered by launch: photo registration, entity resolution, and product-centered search. The product catalog is curated by hand from pilot menus rather than imported: products found on menus are added by the operator with their Korean and English aliases, and the schema is fixed at the Iteration 1 kickoff. Real menus are used for evaluation; synthetic menus only for edge cases. We do not scrape without permission.

**Potential accessory features.** 1) Stale-menu warnings and user error reports 2) Taste-based recommendations, new-arrival alerts, and a bar feed 3) Reviews and filterable online menus 4) Natural-language search 5) Other categories such as rum, gin, wine, and sake.

## 6. Device Needed

Samsung Galaxy S22 × 1, Samsung Galaxy S23 × 1

## 7. Test & Demo Plan

**User research and data.** An online survey of university drinking and whisky club members runs through Iteration 1, measuring how much a specific bottle's availability weighs in choosing a bar and how often respondents searched for a bar to try a specific product in the past year; bar owners are interviewed during pilot visits. Twenty candidate bars are registered at three or more per week, and a held-out subset of their menu photos is hand-labeled before the pipeline sees it (10 photos in Iteration 1, about 30 by Iteration 3) as ground truth.

**Test.** On labeled menus we measure extraction accuracy, Top-1 matching accuracy, and false-merge rate, comparing the candidates below on the same photos in Iteration 1, plus simple usability tests for both flows.

| Feature | Candidates | Metrics | Target (Iter. 3) |
|:-:|:-:|:-:|:-:|
| Menu extraction | (A) OCR (Naver Clova / Google Vision) + LLM parsing; (B) vision LLM with JSON-schema output | Line-level name F1, price accuracy | F1 ≥ 0.90, price ≥ 0.95 |
| Entity resolution | Rules + alias table → multilingual embedding (e.g. bge-m3) → LLM fallback | Top-1 accuracy, false-merge rate | Top-1 ≥ 0.90, false-merge ≤ 2% |

Iteration 1 sets the baseline. Later iterations add prompt rules for Korean menu conventions and a confidence threshold that routes uncertain lines to human review, treating false merges as worse than misses.

**Demo.** On one phone a bar owner uploads a menu photo, reviews the extracted results, and publishes; on another a customer searches the drink and sees that bar with price, pour size, location, and update date.

---

¹ Opensurvey, 주류 소비 트렌드 리포트 2024 (recent restaurant/bar drinkers, N=733, %, 2024.07).
