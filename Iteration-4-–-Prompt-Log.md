# Iteration 4 – Prompt Log
Back to [[AI Collaboration Report – Iteration 4]]

Prompts are quoted as sent, in their original language (mostly Korean).

- **Jinwoo:** 75 selected prompts (J1–J75) out of 398, from 9 Claude chats, 1 Claude Code cloud session (J1–J68) and 6 local Claude Code sessions (J69–J75), 2026-11-07 ~ 11-20. Kept: prompts that start a task, set a decision, correct the AI, or are cited in the report; only chats whose output went into the project.
  - claude.ai shows no per-message time, so most entries have the date only (KST).
- **Haeul:** To be added.
- **Hojin:** To be added.
- The report cites entries as J# for Jinwoo, Y# for Haeul, and H# for Hojin, e.g. J33.

---

## Jinwoo

Times are KST.

### I4 scope-meeting prep: positions on Hojin's I4 board (Q1–Q6), menu crop-box (bbox) diagnosis, deployed matching/embedding env flags, and AI task rows for the Schedule sheet — Claude chat `1d024d13` (11-08 ~ 11-08)
**[J1] 11-08 ~22:40**

````text
오늘 11시 I4 회의인데, 어떤 얘기 나눌지 정리 한 번 해볼까
````

**[J2] 11-08**

````text
음 약자가 많아서 살짝 어려워. 조금만 더 쉽게 이야기해줄 수 있나?
````

**[J3] 11-08**

````text
잠깐만. 고치자는게 아니고 뭔가 할일 이야기하면 추가 이쁘게 할 수 있게 해두자는 그런 이야기였어.
````

**[J4] 11-08**

````text
그리고 그건 켜놓았을 듯 내 기억으로는 ANTARES로 우리가 직접 들어가서 수정했던 것 같아. 머지 후 서버 env의 해당 4항목 수정 부탁드립니다.
MATCHING_LLM_ENABLED=true
MATCHING_LLM_MODE=tools
MATCHING_LLM_MAX_CALLS=90
EMBEDDING_ENABLED=true
````


### I4 schedule review and P6 AI regression-test fixture selection (15 photos), P46 frozen-set contamination check, and catalog sibling-product policy for P18/P38 — Claude chat `23c24aa8` (11-09 ~ 11-09)
**[J5] 11-09 ~12:03**

````text
시험준비와 별개로, 소개원실 할 일 시트 보고 확인하자.
````

**[J6] 11-09**

````text
그러면 이렇게 할까? 현재까지 검토한 메뉴판에서 15장을 네가 탐색해서 이게 제일 좋을 것 같다고 나한테 제안해. 그리고 현재 존재하는 데이터 15장을 주면 이미 추출되는 부분은 내가 눈으로 검수하고, 나머지는 추가하면 되는거니까. 어때?
````

**[J7] 11-09**

````text
애초에 우리 동결 test라고 할만한게 있기는 해? 다 썼을텐데 제공된 데이터는.
````

**[J8] 11-09**

````text
일단 데이터베이스를 그 데이터들을 이용해서 증강시켰지. 결국 메인 문제는 데이터베이스 증강이라고 판단했었으니까.
````

**[J9] 11-09**

````text
우리가 최종적으로 바라는 건 사실, owner의 수고를 최대한 더는 거야. 따라서 다른 매장 데이터랑 비교해서 엄밀히 따졌을 때 애매모호 하더라도 현실을 보면 아닌 것은 최대한 확정하고, 어쩔 수 없이 확인해야 하는 것들만 다음으로 넘기고 싶은 마음이 있어. 따라서 시스템이 좁히는 게 좋다고 보는데, 지금 쓰면서도 말이 애매모호 하게 느껴지네. 무슨 이야기인지 알겠니?
````


### UAT story selection (frozen stories 4.1/4.3/4.4/4.5/4.9) risk ranking and review of the Week 12 UAT sheet — Claude chat `8d00a791` (11-09 ~ 11-09)
**[J10] 11-09**

````text
UAT 5개 선정할거야
````

**[J11] 11-09**

````text
다 끝나면 구글 드라이브에 있는 UAT 만든 거 점검 한 번 해줘
````


### Independent audit of the owner photo menu-import workflow (Option B, tasks T0–T12) and review of Hojin's new wireframe + team agreement md — Claude chat `072f1588` (11-10 ~ 11-11)
**[J12] 11-10**

````text
프론트엔드 담당 호진에게 너한테 분석 의뢰를 맡겨달라는 과제를 받았어. 현재 진행하는 Bottlemap 앱 개발 프로젝트를 파악한 다음 prompt.md를 읽고 작업을 수행해. 궁금한 거 있으면 물어봐
````

**[J13] 11-10/11**

````text
사진으로 메뉴 등록 UX/UI를 아예 새로 제작해봤습니다. 그리고 claude 보고서에 대한 방향성 합의를 위한 md 파일도 검토해주세요. 호진의 메시지인데 검토해줘
````


### UAT sheet final review and Android-path rewrite (26→79 rows: 4.1/4.3/4.9/4.4/4.5), UAT progress-guide artifact, Minimal UX v5/v10/v13/v18 review, PR #164 spec check, team19-iter4-uat.xlsx submission — Claude chat `f3f20237` (11-11 ~ 11-14)
**[J14] 11-11**

````text
UAT 최종검수 해보자
````

**[J15] 11-11**

````text
제공한 모든 예시 파일이야. 더불어 관련 수업자료도 확인해보보면 좋겠네. Android를 주 경로로 해줘.
````

**[J16] 11-11**

````text
어차피 아직 정식 출시 전이니까, AC6의 경우 우리가 서버에 작업만 잘 해주면 되지 않을까?
````

**[J17] 11-11**

````text
유사시에는 S21 폰 하나 더 제공가능하긴 해서, 관리자가 들고있는 폰 하나를 생각해서 총 3개로 굴린다면 어때?
````

**[J18] 11-11**

````text
사실 네 말 듣고나니 깨달았는데, 빈 벽을 넣어본적이 없어. 이거 테스트 지금 한 번 해볼 수 있니? 3번의 경우, 일단 매장들 다 출시 안해서 두 매장 골라서 더미로 만들면 될듯
````

**[J19] 11-12**

````text
다음 날이 되었어. 그러면 일단 UX 변경 시 발생할 문제점을 제외하고 진행할까? 나머지 부분은 팀원에게 고지하고 채워놓은 뒤, UX 변경 시에 그것만 확인해서 변경하면 될 것 같다는 이야기야. 그리고 어제 TA께 여쭈어보았는데, UX 변경하면 UAT 변경해도 된댔어 WIKI에 있는거 버전 업데이트만 잘 적어주면 된다고 하네
````

**[J20] 11-12**

````text
내 생각에도 1번이 좋아보여. 그리고 아 글이 상상이 잘 안되어서 혹시 시각적 보조자료를 만드는데 품이 안 든다면 각 스텝마다 어떤 화면 상태이고 어떻게 결과를 예상한다는 건지 내가 볼 수 있다면 사이사이 지적을 하기 훨씬 쉬운 것 같아
````

**[J21] 11-12**

````text
4.3 2단계는 어떻게 본다는건지 잘 모르겠어
````

**[J22] 11-13**

````text
1번은 고의로 안 고친거임. 남호진 — 오전 1:06
1번 빼고 수정하겠습니다. 1번의 경우 글렌피딕 12를 하우스 위스키로 수정하는 경우는 절대 없고 만약 글렌피딕 12를 글렌피딕 15로 매장 메뉴 표시만 수정하는 것도 말이 안되는 상황이라 무시해도 될 거 같습니다

1. 박진우 — 오전 1:08
그렇군요 자기 가게에서만 쓰는 은어로 애초에 부르는 경우가 없으니 그렇겠네요
````

**[J23] 11-13**

````text
아직 머지는 못하고, 이 스펙이 최종이라 보면 될듯. 최종 검수 변경된 SPEC 고려해서 제대로 검수하자. https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/164
스펙은 여기 있는대로 봐주시면 될 것 같습니다

위 PR은 안드로이드 변경과 동시에 머지해야한다고 합니다
````

**[J24] 11-13**

````text
제출했어 한 번 더 확인해봐 이게 제출한 파일
````


### I4 AI tasks P6, P12, P24, P18/P19/P38, P25 plus matching-rule fixes and alias suggestions; stacked PRs #154–#159 and #162 with Codex review rounds, A1 8.7 check_pick, brandy kind rule — Claude chat `f34c0656` (11-13 ~ 11-13)
**[J25] 11-13**

````text
UAT는 이제 피드백 받으면 되고, P6부터 하나씩 가보자
````

**[J26] 11-13**

````text
1번 쪽 이야기였어. 그 쪽 방향으로 추천을 해서 최대한 없는 술을 없애기로 했기 때문에, P18에서 그럼 추가적으로 시행해보자.일단 P12로 넘어가자. 초벌구워서 주고 내가 확인할게
````

**[J27] 11-13**

````text
실측은 내가 돌릴건데, 메뉴판 검수를 해봐야하지 않나 싶어서 고민이네. 이미 검수가 되었던 건가?
````

**[J28] 11-13**

````text
아하. 나는 비위스키 항목에 대해 말한거긴 해. 비위스키 항목을 먼저 검수하고 실측해야 하는거 아닌가 싶었던건데. 그럼 2번만 하면 되겠네
````

**[J29] 11-13**

````text
아냐 됐어. 일단 기존 TASK들을 해치우고 가자. 검수해봤는데, 문제 딱 하나있어 자연어로 할게. 오드비_09에서 행사로 나온 술 N종 세트 3줄을 그냥 출력을 안해버렸네
````

**[J30] 11-13**

````text
보틀맵 관리자야. 비위스키도 그냥 같은 매장 DB에 저장하면 될듯. 그리고 해울이 이렇게 질문 했는데 무슨 뜻이지? 지금 스크립트 돌리면 메뉴 전부 등록 가능한가요?
````

**[J31] 11-13**

````text
잠깐만. 여기에서 그럼 임베딩을 넣어서 체크하면 어떻게 돼? 그것까지만 한 번 돌려보면 좋겠어.
````

**[J32] 11-13**

````text
DB 테스트 스스로 돌릴방법 찾아볼래? Antares도 있고 하니까.. I3는 이미 끝나서 동결은 풀어도 돼. 매칭 규칙 파일 바꾸어도 아무 상관 없어. API에 자리가 없으면 해울에게 만들어달라고 요청을 해야한다는거지?
````

**[J33] 11-13**

````text
이걸 보정해서 관리자한테 보내는게 가능한가? 느슨하게 해줘라는 말은 결국 LLM이 처리 한 번 더한다 이정도 뿐이 없어보여서 말야
````

**[J34] 11-13**

````text
네 말 들으니까 생각나는데, 그럼 임베딩에 넣어보면 어때? 연수는 쪼개서 판단, 나머지는 임베딩으로 보정하면 꽤 괜찮을 것 같기도 하구 말야
````

**[J35] 11-13**

````text
한국어가 조금 걱정이네.. 이건  LLM 없이는 방법 없는거지 아무래도? ALIAS를 동원한다던가..
````

**[J36] 11-13**

````text
호진이 이렇게 이야기했어. 아 그리고 뭐가 문제인지 모르겠지만 브랜디는 위스키로 인식되더라구요. 브랜디도 비위스키로 분류되도록 수정이 필요할 것 같습니다
````


### UAT prep and docs (wiki Requirements v1.10 / Testing v1.12), I4 AI tasks (PR stack #156–#158/#162 fixes, #159 closed, P25 #173, recovery #174, #175–#177, P13·P37·P30 #178) and deployed-server UAT data setup — Claude chat `ee8674e6` (11-15 ~ 11-16)
**[J37] 11-15 12:xx**

````text
오늘 가장 먼저 할 건 UAT 대비, 그 다음은 Task들 처리야. UAT 대비부터 차근차근 진행하자. 현재 위키/시트 등 갱신 현황과 준비할 것 점검해줘
````

**[J38] 11-15 12:xx**

````text
AC가 formal하고 abstract한 거고, 제출한 UAT는 훨씬 더 구체적인 문서잖아. 데이터 표의 매장 이름은 그런 관점에서 굳이 넣을 필요 없을 것 같은데. 일반적인 개념을 구체적으로 실증하기 위해 넣은거니까. 빌드는 어떤 점에서 확인하면 좋은 곳으로 적은건지 궁금해.
````

**[J39] 11-15**

````text
논의 거리로 굳이 말할 이유도 없을 듯. 내가 처음에 못 거른게 문제지 뭐. 닫고 끝내자.
````

**[J40] 11-15**

````text
실제로 쓰기로 한 기능이야. 업주면 출력하기 전에 메뉴판을 실제로 가지고 있을테니까
````

**[J41] 11-15**

````text
일단 말을 존댓말로 해야할 것 같고, 쓸 수 있는 것 알아둘 것을 그냥 한번에 넣을 수 있게 md로 만들고, 물어볼 것 하나는 없앤 뒤 검사를 우리가 해서 줘버리면 좋을거 같긴하다. 혹시 어떻게 검사할 계획이야?
````

**[J42] 11-15**

````text
그럼 페이지당 1분 30초(90초)를 곱하는 건 어때?
````

**[J43] 11-16**

````text
검수용 매장을 제외하고 다른 매장은 다 넣는게 맞다고 생각해 개인적으로. 주류 검색이 잘 되는지 확인을 어떻게 해 한 매장만 있으면
````

**[J44] 11-16 ~14:56**

````text
게시가능 3, 확인 필요 5
````


### Iteration 4 UAT (11/16) wrap-up: result tally, root-cause investigation of failures D1–D4 via code/server log/DB and a Claude Code brief, Discord-ready defect summary, defect infographic, 422 "입력값을 확인해 주세요" report, and TA UAT tab review — Claude chat `7646e310` (11-16 ~ 11-18)
**[J45] 11-16**

````text
UAT 끝났으니 정리하자
````

**[J46] 11-16**

````text
D2는 내가 직접 봤는데, 기술과 조금 다르네. 신청하기 버튼을 눌러도 아무 액션이 없었어. 심지어 관리자 페이지에도 안 떴어. 그래서 그 이후 두 행은 아예 못돌린거야. 실패한것들 이유 명징하게 추정해볼래
````

**[J47] 11-16**

````text
다음 날짜를 입력했는데, 분명이 넘어갔거든. 로그 관련해서는 내가 ANTARES 있으니까 내가 웬만하면 다 뜯어봐줄 수 있어.
````

**[J48] 11-16**

````text
혹시 안타레스와 powershell을 너나 claude code에게 맡길 수 없니? 이렇게 주고받는게 토큰 소모도 많이 하고 훨씬 비효율적인데다가, 우린 덤프도 떠놨으니
````

**[J49] 11-16**

````text
산출물은 `C:\Users\user\Desktop\Bottlemap_P14\_outgoing\uat_defects\`에 있어. 읽고 정리해줘.
````

**[J50] 11-16/17**

````text
네가 지금 쓴 조사 좋긴 하지만, 문제 항목, 이유, 어떻게 수정할지 이 항목만 정리해서 공유하면 될거 같거든(어떻게 조사할지 이런건 큰 의미가 없어보여서). 그렇게 다시 정리 한 번 해보자.
````

**[J51] 11-16/17**

````text
"통과했지만 지적받은 것"도 직접 해봐서 검증을 한건거지?
````

**[J52] 11-16/17**

````text
아 ardbeg10 사건이 기억나는게, 매장 내에서는 혹시 우리가 만든 검색 규칙이 가동이 안 되나? 싶었어
````

**[J53] 11-17**

````text
2번 관련해서, 옳은 입력인데 '입력값을 확인해주세요'라는 오류가 뜨는 경우가 보고되었어. 문제 어떤 이유인지 한 번 찾아줄래?
````


### I4 AI wrap-up: I4-P46 frozen-set evaluation (v2 extraction, server-step harness, I3 non-whisky gold, PR #193 and two Codex review fixes), schedule-sheet updates (P6–P38, A7/A8, P46) — Claude chat `a84e05f8` (11-17 ~ 11-18)
**[J54] 11-17**

````text
내일 TA한테 Iter4 보고해야해서, 그 전까지 내가 Iter4에서 해야할 일 다 진행하고 싶은데, 해야할 일 목록 정리해줘.
````

**[J55] 11-17**

````text
먼저 P46 동결 평가셋 무엇을 어떻게 측정했는지 설명해서 내가 검토할 수 있게 해주고, 이전에 한 것 시트 갱신 먼저 해줄래?
````

**[J56] 11-17**

````text
아 v2만 새로 돌리자는 거였구나. 이해 완료 했어. 2번도 그럼 v2에 그럼 하네스를 추가로 붙이자는 말이지? 좋아. 3번은 연림만 더 잘 제거하도록 바꿔봐. 4번은 어쩔 수 없었음을 어필하면 되겠네. 5번과 관련해서, 이전에 이런 작업 했던 거 기억나는데 비위스키 정답도 내가 다 붙이고 실험까지 하지 않았었나?
````

**[J57] 11-17**

````text
비위스키 정답을 새로 만드는게 너무 오래 걸리는 작업이어서 그러니?
````

**[J58] 11-18**

````text
A행으로 추가해주고, Human Hour가 최소 1은 되었던거 같은데 0.25는 4배, 나머지는 2배 정도로 일괄적으로 생각해주면 적당한 거 같아. A도 같이 해줘
````

**[J59] 11-18**

````text
그건 우리 문제가 아니라 백엔드에서 처리할거고, UAT 채우기 전에 우리가 오늘 목표로 해야되는건, TA 미팅 준비야.
````

**[J60] 11-18**

````text
일단 v2가 나왔거든. 노위스키도 같이 추출하기로 하면서 정확도가 조금 떨어진 것 같은데, 이거 분석까지 해서 플로우 다시한번 제안해줄래?
````

**[J61] 11-18**

````text
혹시 지금 swap model 해볼만한 거 있나? 이정도 대규모로 테스트할 구글 api에서 사용가능한 fre
````

**[J62] 11-18**

````text
false merge 하나는 뭐야?
````


### I4 wrap-up: closing P41, Testing Documentation 4.4 for P46/P50 (draft, review, push), schedule-sheet status and hours, I5 AI task list — Claude Code cloud session `01KnKAwJ` (11-19 ~ 11-20)
**[J63] 11-19 11:20**

````text
오늘 I4 남은 일들 진행한 뒤, 폴더 정리하고, TA meeting 피드백 적용해 훌륭한 발표를 만들어보자
````

**[J64] 11-19 13:42**

````text
(review comment on the draft, selected text: "This set is no longer unseen. … fixes seen here are listed in Remaining Issues and go to a new set")
이 부분은 왜 쓴건지 궁금해. 이전에 'unseen'이었던게 있었던건가?
````

**[J65] 11-19 14:00**

````text
여기서 'This set' 이 지칭하는게 명징하지 못한 것 같아서 그렇게 이야기했어.
````

**[J66] 11-20 10:19**

````text
(review comment on the Korean draft, selected text: "새 바를 모을 시간이 없어 이 셋을 다시 썼다")
관악구 내에 있는 '실제 바'(만남보다 술을 판매하는)는 우리가 다 돌아다녔기 때문이야.
````

**[J67] 11-20 10:37**

````text
이 셋에서 찾은 수정 거리는 왜 남은 문제들이야? 저 문제들이 있다는 말인가?
````

**[J68] 11-20 10:39**

````text
일단 I5 태스크로 잡자. v2를 수정 적용하는 세션에서 같이 해결하면 될듯
````


### UAT readiness check from the code: blank-wall extraction test and 18 questions on search, bar detail, registration and photo limits (I4 UAT sheet) — Claude Code `12333c1d` (11-11 ~ 11-11)
**[J69] 11-11 20:31**

````text
BottleMap(Team 19) UAT 준비용 점검이다. 두 가지를 해라.

[공통 규칙]
- 레포: ~\Desktop\Bottlemap_P14\swpp-2026-project-team-19
- 로컬 main은 원격보다 뒤처져 있다. git fetch 후 origin/main 기준으로 본다. 작업 트리는 바꾸지 말고 git worktree로 별도 폴더에 체크아웃해서 읽고 실행한다.
- 커밋·푸시 금지. 운영 서버(https://bottlemap.o-r.kr) 호출 금지. 운영 DB 접근 금지.
- API 키 값은 출력하지도, 파일에 적지도 않는다.
- 추측으로 답하지 않는다. 코드에서 근거를 못 찾으면 "확인 불가"라고 쓰고 무엇을 찾아봤는지 적는다.
- 각 답에는 근거가 된 파일 경로와 줄 번호를 붙인다.
- 결과는 ~\Desktop\Bottlemap_P14\_outgoing\uat-1111\claudecode_check_result.md 에 한국어로 쓴다. 맨 위에 점검한 커밋 해시와 시각을 적는다.

[작업 1] 빈 벽 추출 테스트
~\Desktop\Bottlemap_P14\_outgoing\uat-1111\ClaudeCode_작업지시서_빈벽_추출테스트.md 를 읽고 그대로 수행한다. Gemini 호출은 합계 10회 이하.
EXTRACTION_MODEL, EXTRACTION_THINKING_LEVEL 값을 레포 문서에서 못 찾으면 실행하지 말고 나에게 물어라.

[작업 2] 코드로 확인할 질문 (실행 없이 코드 읽기)

A. 손님 검색 (4.1)
1. 검색어 길이 100자 제한을 어디서 거는가 (앱 / 서버). 101자를 넣으면 사용자에게 무엇이 보이는가.
2. 빈 검색어, 공백만, "!!!" 를 넣으면 각각 무엇이 보이는가 (화면 문구).
3. 검색어 정규화: 대소문자와 앞뒤 공백을 무시하는가. " ardbeg 10 " 과 "Ardbeg 10" 이 같은 결과를 내는가.
4. 최근 검색은 어디에 저장되고 앱 재시작 뒤에도 남는가.
5. 상품별 검색 횟수(인기 위스키 순위용)는 어느 시점에 1 올라가는가: 검색 실행 시, 상품 선택 시, 인기 카드 탭 시 각각.
6. 브랜드 검색 후 상품을 고르고 뒤로 가면 선택 화면과 검색어가 유지되는가.

B. 매장 상세 (4.3)
7. 매장 상세에 새로고침 동작이 있는가. 뒤로 나갔다가 같은 매장을 다시 열면 서버에서 새로 불러오는가, 캐시를 보여주는가.
8. 업주 앱에서 메뉴 품절을 설정하는 화면과 버튼 위치 (어느 화면에서 어떻게 들어가는가).
9. 업주 앱에 할인을 설정하는 화면이 있는가. 있으면 위치와, 이미 끝난 기간의 할인을 넣을 수 있는지.
10. 게시된 메뉴가 없는 매장의 안내 문구, 메뉴가 전부 품절인 매장의 안내 문구, 사진이 없을 때의 기본 이미지.

C. 매장 관리 신청 (4.9)
11. 이미 주인이 있는 매장은 매장 이름 검색에서 어떻게 보이는가 (선택 불가 표시 방식과 문구).
12. 같은 사업자번호로 서로 다른 계정이 신청하면 (PR #150) 신청이 막히는가, 운영자에게 경고만 뜨는가.
13. 국세청 진위확인 하루 5회 제한: 신청 전 확인에서 일치가 나온 뒤 신청하면 횟수가 또 올라가는가, 직전 결과를 재사용하는가. 불일치 1회 + 일치 1회 + 신청 1회를 하면 몇 회로 세는가.
14. 마이페이지에서 신청 상태(pending / approved / rejected / canceled)가 화면에 어떤 문구로 나오는가. pending 신청을 취소하는 버튼이 있는가.
15. 승인 전 계정이 "내 매장 관리"에 들어가면 무엇이 보이는가.
16. 앱의 minSdk 와 targetSdk. 갤럭시 S21에 설치 가능한가.
17. 구글 로그인이 등록된 테스트 사용자만 허용하는 설정인지 코드나 문서에서 알 수 있는가.

D. 메뉴 사진 등록 (4.4)
18. 15장 제한, 10MB 초과, 합계 60MB 초과, GIF/WebP 각각에서 화면에 나오는 문구와 동작 (추가가 막히는지, 추가된 뒤 오류가 뜨는지).
19. 처리 중이거나 검수 대기 중인 import를 앱에서 취소할 수 있는가. 있으면 화면 위치.
20. 한 매장에 미완료 import가 있을 때 새 업로드가 막히는 조건 (처리 중만인지, 검수 대기도 포함인지).

E. 검수·게시 (4.5)
21. 추출 결과가 0줄인 import의 검수 화면은 무엇을 보여주는가. 게시 버튼이 눌리는가.
22. 정확히 매칭된 줄도 업주가 하나씩 확인해야 하는가, 자동으로 확정되는가. "N줄 남았어요"의 N은 무엇을 세는가.
23. 검수는 줄 순서대로만 진행되는가, 임의의 줄을 골라 열 수 있는가. 줄이 남은 채로 게시 단계 화면을 열 수 있는가.
24. 후보가 여러 개인 줄에서 아무것도 고르지 않고 넘어가려 하면 어떻게 되는가.
25. 가격이 없는 줄에서 가격을 비운 채 저장하려 하면 어떻게 되는가.
26. 줄을 건너뛰는 버튼의 문구.
27. 줄의 출처 표시: "메뉴판 N · 몇째 줄" 문구가 지금도 있는가, 사진을 잘라 보여주는가.
28. 기존 메뉴와 가격이 다른 줄에서 업주가 할 수 있는 선택과, 게시 후 완료 화면에 나오는 문구.
29. 게시가 네트워크 오류로 실패했을 때의 화면 문구와 재시도 버튼 문구.

[결과 형식]
작업 1의 결론 세 줄을 맨 위에, 그 아래 작업 2를 질문 번호별로: 답 한두 문장 → 근거(파일:줄) → UAT 시트에 영향이 있으면 한 줄.
````


### I4-P12 prompt v2 measurement on the 15 regression photos (v1 vs v2, repeated runs, latency) — Claude Code `99c96320` (11-13 ~ 11-13)
**[J70] 11-13 12:25**

````text
README_P12_초벌.md 읽고 작업 수행
````

**[J71] 11-13 13:05**

````text
그러면 충분히 실험하는거 승인할게. 돌려보고 결정하자.
````

**[J72] 11-13 14:34**

````text
아하. 그럼 지연시간을 고려했을 때 메뉴판 하나당 1분 내외로 체크한다는 우리 기준은 계속 만족이 될까 아니면 어려울까?
````


### Read-only investigation of the 11/16 UAT failures in the server log and database (BRIEF.md, from D2) — Claude Code `2e1c300d` (11-16 ~ 11-16)
**[J73] 11-16 21:23**

````text
_outgoing/uat_defects/BRIEF.md 읽고 그대로 진행해줘. D2부터.
````


### I4-P46 frozen-set evaluation run from the run instructions — Claude Code `bab7a304` (11-18 ~ 11-18)
**[J74] 11-18 11:10**

````text
\_outgoing\p46 안 P46_실행_지시문.md를 읽고 수행하라.
````


### Catalog v3.1 + M3a matching measurement on the I3 frozen set (measurement only) — Claude Code `e8d65892` (11-18 ~ 11-18)
**[J75] 11-18 16:23**

````text
카탈로그 v3.1 + LLM 층(M3a) 매칭 평가를 I3 동결 33장에 돌리고 결과를 정리해줘. 측정만 하는 작업이야.

## 하지 말 것
- 커밋, 푸시, PR, 브랜치 변경 금지. 팀 레포(`swpp-2026-project-team-19`)의 파일을 고치지 마.
- 정답 파일, 카탈로그 파일, 하네스 코드를 고치지 마. 결과가 이상해도 고치지 말고 보고만 해.
- API 키를 출력하지 마.

## 준비물 (이미 있음)
- 폴더: `~\Desktop\Bottlemap_P14\_outgoing\catalog_v31_eval\`
- 실행 스크립트: `run-llm.ps1` (`run_llm.bat`이 이걸 부름). 레포의 `.venv` 파이썬으로 `ai/eval/i3_match_eval.py`를 9번 돌려.
  1. v3.1 카탈로그, 사람 정답 줄 입력, r1–r3
  2. v3.1 카탈로그, P46 v2 추출 결과 입력(`ai/runs/2026-11-17_p46/hybrid_v2_i3`), r1–r3
  3. 현재 카탈로그(v2.3), 같은 추출 입력, r1–r3 (비교 기준)
- 정답: `gold_remap_v31.json`. I3 정답에서 같은 술의 키 11개만 v3.1 키 이름으로 바꾼 사본이야(`RESULT.md` 참고). 그래서 `--no-gold-sha-check`를 써.
- 하네스는 `GEMINI_API_KEY`를 레포 `.env`에서 읽어.
- 레포는 `feature/i4-p46-frozen-eval` 브랜치(e8af7484)에 있어야 해. 다르면 멈추고 알려줘.

## 할 일
1. `git -C ..\..\swpp-2026-project-team-19 rev-parse --short HEAD`와 브랜치를 확인해.
2. `powershell -NoProfile -ExecutionPolicy Bypass -File run-llm.ps1`을 실행해. 로그는 `run_llm.log`에 남겨.
3. 각 실행 출력에서 `LLM complete=True`인지 확인해. 아니면(할당량 초과, 호출 상한 60회) 같은 스크립트를 한 번 더 돌려. 캐시가 있어서 빠진 요청만 보내. 그래도 안 끝나면 거기서 멈추고 몇 번째 실행인지 보고해.
4. Gemini 새 호출 수는 각 JSON의 `api_calls`(또는 그에 해당하는 필드)를 합쳐서 세. 합이 300회를 넘을 것 같으면 3번 묶음(v2.3 기준선)은 건너뛰고 그렇게 보고해.

## 결과 정리 (`llm\LLM_RESULT.md`에 쓰고, 채팅에도 같은 표를 줘)
`llm\*.json`의 `server` 결과로 아래 표를 만들어. 회차가 여러 번이면 평균과 [최소–최대]로 적어.
- 분모는 정답이 상품인 줄(정답이 `unknown`·`non_whisky`·없음이 아닌 줄) 전체로 고정해. 라벨 입력이면 646줄이야.
- 행: 1순위 정답 줄 수, 1순위 정답이거나 후보 안에 정답이 있는 줄 수(`correct` + `ambiguous_ok`), 후보 없음(`unmatched`), 확신하고 틀린 줄(`false_merge` + `overconfident`), 업주가 직접 풀어야 할 줄(사진당, 하네스 hard/photo), 승인 오류율(accept-err), 확인 권장 중 LLM이 붙인 것의 정답률(CR LLM)
- 열: v3.1 라벨 LLM / v3.1 e2e LLM / v2.3 e2e LLM
- 함께 적을 비교 기준(이미 있음, 다시 돌리지 마):
  - 규칙만: `runs\v23_asis_label_rules_remap.json`, `runs\v31_asis_label_rules_remap.json`, `runs\v23_asis_e2e_r*.json`, `runs\v31_asis_e2e_r*.json`
  - P46 현재 카탈로그 라벨 LLM: `..\..\swpp-2026-project-team-19\ai\runs\2026-11-17_p46\match\asis_label_llm_r*.json`
- LLM을 붙였을 때 v3.1과 v2.3에서 결과가 달라진 줄을 최대 15개 적어. 메뉴 줄 이름, 정답, 매칭 결과, 바뀐 이유를 써. 특히 새로 생긴 확신 오답은 모두 적어.
- 마지막에 Gemini 새 호출 수 합계, 실행한 커밋 해시, 끝나지 못한 실행을 적어.
````

## Haeul

To be added.

## Hojin

To be added.
