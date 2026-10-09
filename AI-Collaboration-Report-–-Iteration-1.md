# AI Collaboration Report – Iteration 1 (2026-09-25 ~ 2026-10-09)
Written by: Jinwoo | Contributors: Jinwoo, Haeul, Hojin
Tools: Claude Code (Claude Opus 5.5) and Claude chat (Jinwoo), Codex with GPT-6 Sol (Haeul), ChatGPT (Hojin)
Product model, not a collaboration tool: Gemini 3.5 Flash-Lite reads menu photos inside the app.
Prompts: [[Iteration 1 – Prompt Log]] (J = Jinwoo, Y = Haeul, H = Hojin) · AI markers in code: PR #21

## 1. Where AI Was Used
- **Jinwoo:** Task breakdown and work-order drafts were made in Claude chat. Claude Code wrote all the code for the P14 extraction experiment, P17 matching (#5), the A4 extraction module (#10) and the A6 upload wiring (#14).
- **Haeul:** Codex wrote the catalog tables (#8), the search, upload and review APIs (#9, #11, #12, #13), deployment (#16), CI (#17), automatic deployment (#18, #19) and the demo reset (#20).
- **Hojin:** ChatGPT helped with the Figma wireframes (P8), the Android skeleton (P10), mock screens (P19, P22) and backend integration (P25).
- **Done by hand on purpose:** AWS console setup and secrets, every push, PR and merge, the final Figma layout, and device testing.

## 2. Prompt History
Jinwoo J1, J12, J14–J16 · Haeul Y66, Y102, Y112–Y113 · Hojin H1, H3–H6

## 3. What AI Did Well
- **Jinwoo:** From the start we planned with AI and split Iteration 1 into 37 small tasks. A Claude Code work order then only had to carry a task's scope and done-condition into staged steps with stop points (J1), and each work order became one PR.
- **Haeul:** Deployment was finished in one evening (#16), checked on the server from upload to S3 to signed URL (Y66). The agent also found a bug in the Android image decoding from one error message (`b3d5caf`).
- **Hojin:** Work went in order: skeleton, then mock UI, then integration, without building backend behavior that did not exist yet (H4).

## 4. Hallucinations / Errors
- **Jinwoo:** Claude Code assumed the Gemini SDK timeout capped total call time; it only capped each read wait. Calls hung for about 70 minutes; fixed with a 330-second cap per call (`ai_usage_log.md` L102).
- **Haeul:** Tests compared alias lists in database order, but local and CI sort Korean differently, so 3 tests failed on the first CI run (Y102). The tests now sort in Python (#17).
- **Hojin:** The AI pointed the Gradle wrapper at a version that does not exist (9.5), which returned 404; corrected to 9.5.1.

## 5. Prompt Revisions
- **Jinwoo:** We first asked for all 135 runs across 3 conditions (J12). After asking why calls stalled and checking API usage (J14, J15), we found condition B's model allowed only 20 requests a day on the free tier, so we narrowed the run to the Flash-Lite comparison needed for the decision (J16).
- **Haeul:** "Reset to the initial state" (Y112) → "the state right after seeding" (Y113). That is testable: the test checks every seeded table is equal after a reset (#20).
- **Hojin:** "set the project properties as you see fit" (H1) → one small toolchain-only commit, four named files, no screen changes, build checks after (H3). A smaller change made regressions easy to trace. Stating the OS up front would also have saved a turn (H5 → H6).

## 6. Manual Fixes and Why
- **Jinwoo:** No code was edited by hand. Human judgment went only into the design of the experiment and of each task; the detailed implementation was left to AI. When output was wrong, we changed the instruction.
- **Haeul:** AWS console setup, every secret, and every push, PR and merge were done by hand, because the agent had no AWS or GitHub access.
- **Hojin:** The Owner Flow layout in Figma was fixed by hand; moving frames directly was more reliable than describing exact positions in words.

## 7. Takeaway for Iteration 2
- When planning an experiment, check limited resources (request quotas, tokens, time per call) in detail first.
- Give the source of truth, scope, environment and done-condition in the first prompt.
- Log prompts when we send them.
