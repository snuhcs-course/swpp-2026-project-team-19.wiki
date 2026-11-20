# AI Collaboration Report – Iteration 4 (2026-11-07 ~ 2026-11-20)
Written by: Hojin | Contributors: Jinwoo, Haeul, Hojin  
Tools: Claude chat, cloud/local Claude Code, Claude Opus 5.5 (Jinwoo); Claude Code (Haeul); ChatGPT (Hojin); Codex PR review.  
Prompts: [Iteration 4 – Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-19/wiki/Iteration-4-%E2%80%93-Prompt-Log) (J = Jinwoo, Y = Haeul, H = Hojin)

## 1. Where AI Was Used
- **Jinwoo:** I4 planning, UAT preparation, P46 evaluation, and AI implementation/tests (#154, #162, #174–#178, #193).
- **Haeul:** Backend A1–A6 specs/code/tests, Issue #190 diagnosis, and owner-web setup, foundation and application forms (#192, #194, #195).
- **Hojin:** HTML prototypes, Android Owner photo-review/navigation/layout integration (#163, #168), and draft/UAT stabilization (#188).
- **Done by hand on purpose:** Physical-device observations, UI/product approvals, gold-label judgments, production SQL execution by Haeul, and merge decisions. 

## 2. Prompt History
[Iteration 4 – Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-19/wiki/Iteration-4-%E2%80%93-Prompt-Log): J1–J75 from nine Claude chats, one cloud and six local Code sessions; Y1–Y166 from four local sessions; H1–H61 from ChatGPT inputs.

## 3. What AI Did Well
- **Jinwoo:** Code-grounded UAT checks requested in J69, blank-wall testing (J18) and visual checks (J20) supported expanding the sheet from 26 to 79 rows, and before the session Claude predicted the review screen of the sample menu exactly (J44). More measurably, `check_pick` reduced correct selections unnecessarily referred to operators from **34.4% to 9.0%** on the reused I3 set (#175); this is not unseen-set performance.
- **Haeul:** For #190, Claude supplied investigation steps/SQL, Haeul returned deployed-DB evidence, and a regression fix followed (Y120–Y130).
- **Hojin:** QA-driven prompting produced checkable corrections: H27 identified duplicate OCR provenance and incorrect publish navigation; H28 confirmed six UI checks. H54 reported **6/6** draft-restoration checks at `eaf3017` (#188).

## 4. Hallucinations / Errors
- **Jinwoo:** After the 11/16 UAT, Claude's code-only diagnoses of three failures were all wrong; the server log and database corrected them (J48–J49). One missed the app's daily NTS-check limit and its off-screen error.
- **Haeul:** Codex asserted that `queue: max` was unsupported. Haeul challenged it (Y140); GitHub documentation confirms support, and #192 retained it. Claude also misidentified the app's fonts; source inspection showed system SansSerif/Serif.
- **Hojin:** H18 reports unauthorized backend edits; lost drafts persisted despite attempted fixes, which took repeated QA rounds and a rollback (H33–H50).

## 5. Prompt Revisions
- **Jinwoo:** J33's vague loosening request became explicit age checks, similarity comparison and Korean-term handling (J34–J35), yielding the measured #175 improvement.
- **Haeul:** Before (Y132): “폰트의 웹 사용 라이선스를 확인한다.” Claude then planned to add Pretendard and Bookk Myungjo font files. → After (Y133): “폰트의 경우에는 지금 안드로이드에서 기본 폰트를 사용하는 것으로 알고 있는데, 다시 확인해줘”. Checking actual code prevented unnecessary font files/licensing work (#192).
- **Hojin:** Before (H33): “지금 draft 저장이 어떻게 이루어지는거야?” → After (H50): “아직도 사진으로 메뉴 검수 초안 복원이 안되고 누락 돼. 일단 현재 문제점을 처음부터 끝까지 명확하게 명세화하여 issue로 등록해줘. 그리고 너도 한번 더 꼼꼼히 문제를 분석해서 해결 방법을 제시해줘 (구현은 하지마)” The revised request stopped speculative implementation and produced an explicit investigation record (#190).

## 6. Manual Fixes and Why
- **Jinwoo:** No implementation was written by hand. Jinwoo corrected observed behavior and checked 14 non-whisky gold lines.
- **Haeul:** No implementation was written by hand. Haeul ran production SQL, selected valid review findings and chose migration policy (Y73–Y74).
- **Hojin:** No implementation was written by hand. Hojin performed device QA and required rollback/scope restrictions; code fixes continued through prompts. For example, `ServerReviewDraftCodec.kt` now normalizes null-versus-absent keys when comparing draft JSON, with an explanatory code comment citing #190.

## 7. Takeaway for Iteration 5
Require reproducible states and current contracts before implementation; verify diagnoses against logs/data and reviewer claims against primary documentation, and turn a vague direction into a criterion that can be measured before building on it. Treat an AI's "fixed" as a claim: re-test it on the exact commit and record that commit.
