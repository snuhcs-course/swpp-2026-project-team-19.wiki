# AI Collaboration Report – Iteration 5 (2026-11-21 ~ 2026-12-04)
Written by: Haeul | Contributors: Jinwoo, Haeul, Hojin  
Tools: Claude chat, cloud/local Claude Code, Claude Opus 5.5 and Fable 5.2 (Jinwoo); local Claude Code, Claude Opus 5.5 (Haeul); ChatGPT and Codex (Hojin); Codex PR review.  
Prompts: [Iteration 5 – Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-19/wiki/Iteration-5-%E2%80%93-Prompt-Log) (J = Jinwoo, Y = Haeul, H = Hojin)

## 1. Where AI Was Used
- **Jinwoo:** Menu-category experiments and code (#221, #222, #236, #254–#257, #259, #260), the mockup 9 owner menu screen and shelf/review fixes (#263, #264, #269), mockups 11–14, Alpha/UAT materials and wiki drafts.
- **Haeul:** Owner web P4–P9 (#196–#199, #209, #210); server recovery and operations: auto-recovery, kill switch, request timing logs, AWS alarms, a load test (#229, #230, #232, #237, #265); owner/operator rules such as change-request approval and bar closure (#224, #227, #228, #233, #235, #250, #252); privacy policy (#220, #223), Discord notices (#238), owner web E2E (#270).
- **Hojin:** HTML previews (ChatGPT); Firebase telemetry (#216), search, coverage tests and store settings (P52) with Codex.
- **Done by hand on purpose:** UI choice after the Alpha test, experiment budgets and pass criteria, gold labels, policy decisions, which review comments to fix, AWS console setup and tests on the deployed server, Galaxy S23 checks.

## 2. Prompt History
[Iteration 5 – Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-19/wiki/Iteration-5-%E2%80%93-Prompt-Log): J1–J75 from 10 Claude chats, 5 project threads and 6 local Code sessions; Y1–Y162 from 14 local Claude Code sessions; H1–H136 from one ChatGPT conversation and 15 Codex chats.

## 3. What AI Did Well
- **Jinwoo:** Ran the whole comparison within budget (**$26.24 of $30**, 64 photos, 5 models), then implemented the chosen option and cleared the Codex findings before merge.
- **Haeul:** Claude Code read the Android code, spec and backend, then listed open points as numbered questions with a recommendation. After one-line answers (Y3, Y16, Y21, Y37) it implemented as decided, so owner web P4–P9 shipped in **six PRs over three days** (#196–#199, #209, #210).
- **Hojin:** The P52 preview made store-change states reviewable before Kotlin implementation (H111–H117). Galaxy S23 QA confirmed that the request showed the new address and phone number, and caught a stale rejected status after cancellation (H118–H119).

## 4. Hallucinations / Errors
- **Jinwoo:** Cause guesses were often wrong (OCR coordinates helped, not hurt); the fallback model wrote bottle prices at a tenth in 2 of 4 runs. Measurement caught them.
- **Haeul:** Errors were missed cases, not invented facts. The owner web told an owner with an approved bar "no applications yet" (Y4) and showed "menu unconfirmed" while loading (Y32); I caught both on screen. Codex review found the AI's deploy rollback could be refused a restart and leave `main` broken (Y91). A teammate found its phone-approval spec would make installed APKs fail with 422 (Y133).
- **Hojin:** `:app:processDebugGoogleServices` failed while parsing malformed JSON (H107). The build log exposed the error before device QA.

## 5. Prompt Revisions
- **Jinwoo:** The request to decide two cocktail-base scoring rules and review 30 label lines became a question on category granularity (J63). The base was dropped; review shrank to 19 lines, one changing a result.
- **Haeul:** Before (Y2): scope only, then “우선 계획 먼저 세워줘.” → seven questions (Y3). After (Y99): “목표: 고객 매장 메뉴에서도 품절 위스키를 볼 수 있게 한다.” plus current behavior, change and tests. Clear changes then needed no questions; the next prompt only asked for the PR (Y101, Y123). The question round stayed for open designs such as change-request approval (Y124–Y125).
- **Hojin:** Asked for previews (H99), then gave exact states and copy (H100–H101) before implementation.

## 6. Manual Fixes and Why
- **Jinwoo:** The post-Alpha redesign was chosen and reworked by the team; AI only implemented it.
- **Haeul:** Steps needing the deployed server or an account console were done by me (Y103–Y118, Y143–Y153). I revised the privacy policy text before AI served it at /privacy (Y62).
- **Hojin:** Checked Google Form settings (H86) and Firebase DebugView (H79), which needed the live form and a device. No manual Kotlin edits.

## 7. Takeaway for the Final Release
Measure an idea or settle open decisions before AI builds it, and spell out clear changes in full. Then accept a change only after checking the real screens, live API, server and device, not only the tests.
