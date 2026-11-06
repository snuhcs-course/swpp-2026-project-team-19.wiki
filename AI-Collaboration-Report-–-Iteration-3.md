# AI Collaboration Report – Iteration 3 (2026-10-24 ~ 2026-11-06)
Written by: Haeul | Contributors: Jinwoo, Haeul, Hojin  
Tools: Claude chat and Claude Code cloud sessions, Claude Opus 5.5 (Jinwoo); Claude Code, Claude Opus 5.5 (Haeul); ChatGPT (Hojin).  
Prompts: [Iteration 3 – Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-19/wiki/Iteration-3-%E2%80%93-Prompt-Log) (J = Jinwoo, Y = Haeul, H = Hojin)

## 1. Where AI Was Used
- **Jinwoo:** Claude chat planned I3, designed and froze the AI evaluation (P5, P10, P30); Claude Code cloud sessions wrote and tested all his code (#66–#69, #71–#73, #76–#79, #111, #112, #114, #141).
- **Haeul:** Claude Code in 15 local sessions proposed the API spec and schema changes for review, implemented the backend with tests. It also checked the specs in `docs/` against the Android and backend code.
- **Hojin:** ChatGPT supported design.md/Tokens.kt and Owner UX planning (H3–H20), staged Compose implementation (H23–H49), Customer UI (H49–H53), API integration (H54–H59), test planning (H62–H65) and Figma wireflows (H72–H75).
- **Done by hand on purpose:** label decisions and freezes, scope and priorities, approving each spec before implementation, server changes (production `.env`, NTS key, setting operators in the DB), and every merge.

## 2. Prompt History
[Iteration 3 – Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-19/wiki/Iteration-3-%E2%80%93-Prompt-Log): J1–J387 from 7 Claude chats, Y1–Y206 from 15 Claude Code sessions, H1–H75 from 13 ChatGPT conversations. Verbatim inputs only, secrets redacted.

## 3. What AI Did Well
- **Jinwoo:** For the 978 I3 labels (#69), two Claude labelers worked independently and agreed on **98.7%**, so he judged only 13 disagreements and 7 guideline gaps and checked a 10% sample. No label problem has surfaced since (Testing 4.2).
- **Haeul:** (1) Asked to compare `docs/` with the code on `main` (Y184–Y192), Claude Code reported **17 mismatches**, each with spec section, code and owner. Two missing backend APIs were built in #113, and `soldOut` was added to the Android DTO. (2) The owner-feature spec was merged first (#92–#95, #97); implementation prompts then pointed at spec sections (Y150, Y165, Y167). #99–#102 merged with **190 new backend tests**, with few design round-trips.
- **Hojin:** ChatGPT split the Owner v4 HTML/PDF into smaller Compose work orders apart from agreed API contracts (H20, H23, H36).

## 4. Hallucinations / Errors
- **Jinwoo:** Claude produced "standard lineups" for 148 brands; asked for the source, it admitted they came from its training knowledge. Every catalog product now needs an external source.
- **Haeul:** The Claude-drafted A7 spec (#94) read cleanly but missed edge cases. Codex review found four, such as a temporary closure disappearing at midnight and photo pixel dimensions never checked (Y120); all were fixed before merge. During the doc review, Claude also claimed the NTS check had no adapter interface; checking the code showed it does.
- **Hojin:** Device QA found an Owner registration visual mismatch (#108, H46) and Customer UI/navigation issues (H50–H51).

## 5. Prompt Revisions
- **Jinwoo:** J247 asked to add embedding candidates to search, and Claude proposed a stricter floor (0.6 vs 0.38). J248 added the missing criterion: a wrong search result costs one glance, a wrong match stays in the DB. Claude then kept 0.38 (#112, built but switched off until the app labels similar results).
- **Hojin:** H3 asked broadly for design files; H4 gave a concrete brief. H68 narrowed a contract review (H66) into revised Stage 6–11 work orders.

## 6. Manual Fixes and Why
- **Jinwoo:** No code was edited by hand. The import-record site blocks automated collection, so he exported 7,320 records himself.
- **Haeul:** No backend code was edited by hand. With fields, errors and edge cases settled in the spec and tests written with the code, problems were fixed by prompting. Only a few spec lines were edited by hand (Y40, Y108, Y113, Y126).
- **Hojin:** No hand-written Kotlin is claimed. Hojin tested Galaxy S23 screens against the PDFs and requested corrections (H46, H50–H51, H56).

## 7. Takeaway for Iteration 4
Let independent AI runs disagree to find what needs a human, and ask where a fact comes from before building on it. Settle the spec before implementation and give agents spec sections, current API contracts and exact design references instead of open questions. Keep AI first-pass review for edge cases, and verify on devices: passing CI is not finished functionality.
