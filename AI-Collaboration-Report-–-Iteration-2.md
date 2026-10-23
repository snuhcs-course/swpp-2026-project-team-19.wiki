# AI Collaboration Report – Iteration 2 (2026-10-10 ~ 2026-10-23)
Written by: Hojin | Contributors: Jinwoo, Haeul, Hojin  
Tools: Claude chat and Claude Code (Jinwoo); Claude Code (Haeul); ChatGPT (GPT-6 Sol) and Codex (Hojin).  
Prompts: [Iteration 2 – Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-19/wiki/Iteration-2-%E2%80%93-Prompt-Log) (J = Jinwoo, numbered entries = Haeul, H = Hojin)

## 1. Where AI Was Used
- **Jinwoo:** Jinwoo planned the OCR and matching experiments with Claude chat, which also drafted the work orders; Claude Code wrote and ran all his code (#24, #28, #29, #31, #49, #51, #52, #58, #59). Jinwoo approved the labels, adoption criteria, and every merge.
- **Haeul:** Claude code helped plan API/database specifications and scoped tasks; Claude Code also implemented agreed work after Haeul reviewed the plans.
- **Hojin:** ChatGPT (GPT-6 Sol) supported PM task breakdown (H6–H8) and Android UI/UX reviews; Codex assisted implementation of customer search (#23), authentication (#35), nearby-map integration (#41, #53), owner image capture (#47–48), and CI (#38).
- **Done by hand on purpose:** Final scope and API decisions, blind review of Naver-generated alias candidates, real-device UX checks, and acceptance/merge decisions were left to people. AI was not allowed to grade its own alias ground truth.

## 2. Prompt History
[Iteration 2 – Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-19/wiki/Iteration-2-%E2%80%93-Prompt-Log).

## 3. What AI Did Well
- **Jinwoo:** Asked about CLOVA OCR (J112), Claude suggested giving Gemini the OCR lines with the photo. Item accuracy rose from **0.842 to 0.995** (3-run mean; `ai/runs/2026-10-14_e2e/README.md`, #28), and the server now uses it.
- **Haeul:** AI helped turn API and database decisions into an actionable initial plan. Haeul reviewed and adjusted the scope and priorities before using it for implementation.
- **Hojin:** Android CI (#38) separated lint, JUnit tests, and debug APK assembly. Run `39052646147` recorded **53 JVM tests** and an APK (H38–H40). Backend API review for #41 also prevented treating merged code as proof of real-device success.

## 4. Hallucinations / Errors
- **Jinwoo:** Claude's draft labels changed **46 printed names** to standard spellings (`스트랭스` → `스트렝스`) against our copy-as-printed rule. A CLOVA OCR comparison caught them; he fixed the labels (v1.1) and added that check before every review (`ai/docs/labeling_guideline_v2.3.md`).
- **Haeul:** Initial AI plans sometimes proposed more work than the iteration could support; Haeul narrowed goals and priorities before implementation.
- **Hojin:** A Compose/map overlay surfaced during on-device navigation (H34–H35), and CI detected `UnrememberedGetBackStackEntry` (#38). These are verified defects, **not** proof of a specific hallucinated factual claim; their debugging costs were not measured.

## 5. Prompt Revisions
- **Jinwoo:** Jinwoo's first P17/P18 work order (J87) only collected Naver names and left out the team's design of using Naver results as evidence for the LLM's decision (J65–J66). He rewrote it (J88) to add that LLM check and to separate auto-matching from human-reviewed registration.
- **Hojin:** H6: “지금 task 버전이 너무 세분화한 것 같아서 다시 세우려고 해.” → H7: “지금 버전에서 조금만 세분화 해서 ai agent와 협업할 때 task를 완벽히 이해하고 바로 작업을 진행할 수 있도록 해줘”. The revision balanced human-readable and agent-executable tasks. H8 requested recording the result in the schedule.
- **Haeul:** In Iteration 1, AI sometimes went in the wrong direction when its initial plan was not reviewed and refined. In Iteration 2, Haeul improved this process by reviewing AI-generated plans, adjusting them to fit the intended scope, and rewriting the changes as prompts before implementation.

## 6. Manual Fixes and Why
- **Jinwoo:** Jinwoo edited no code by hand. Claude guessed wrong three times about slow server extraction (quota, network, Gemini), so he read the server logs himself (J296); an `UnsupportedProtocol` line (J302) showed a malformed CLOVA URL.
- **Haeul:** Manually corrected specifications and plans when AI drafts diverged from project intent; code defects were generally handled through follow-up prompts rather than direct code edits.
- **Hojin:** Personally reproduced the map overlay and checked marker behavior on a device (H28, H34–H35). No directly hand-edited code can be verified from the supplied records, so none is claimed.

## 7. Takeaway for Iteration 3
Define scope, external API contracts, and acceptance checks **before** agent execution. Check AI-produced reference labels independently; pair CI with real-device validation; and use primary logs rather than repeated AI guesses when debugging stalls. Preserve human responsibility for design decisions, evaluation oracles, and merges.
