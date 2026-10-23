# Iteration 2 – Prompt Log
Back to [[AI Collaboration Report – Iteration 2]]

Prompts are quoted exactly as sent, in the language they were sent (mostly Korean). Nothing was cleaned up or reworded.

- **Jinwoo:** prompts for BottleMap work from 2026-10-10 to 2026-10-21, in time order, from two tools:
  - **Claude Code:** every message Jinwoo typed, exported with the course Session Exporter (16 sessions started in the BottleMap workspace). Tool results, agent replies and background-task notices are not included.
  - **Claude chat (claude.ai):** used for planning, experiment design, result interpretation and drafting the Claude Code work orders. Only chats whose output went into the project are included; course tutorials and slide-only reviews are not. Acknowledgements ("됐어", "완료"), success logs, scheduling remarks, computer-use navigation, empty or attachment-only messages and Claude Code output pasted into the chat are left out. Error messages and failure logs are kept.
  - Many long Claude Code prompts are work orders drafted in a Claude chat and then edited and sent; both sides are listed.
- **Hojin:** prompts for BottleMap Iteration 2 work from 2026-10-10 to 2026-10-21, collected from five ChatGPT conversations (PM planning, Android UI/UX, Android implementation, Android CI/testing, and implementation review):
  - **ChatGPT:** original user inputs are retained verbatim in Korean or English, with their original timestamps. AI responses and tool outputs are excluded.
  - Prompts are grouped by conversation and work topic for readability, rather than listed in global chronological order. Each prompt keeps its stable H1–H74 identifier for citations in the AI Collaboration Report.
- **Haeul:** all prompts written in Claude Code from 2026-10-10 through 2026-10-21 are included below, grouped by task.
- The report cites entries as J# for Jinwoo, the prompt number alone for Haeul, and H# for Hojin, e.g. J12.

---

## Jinwoo

Times are KST.

### Iteration 2 kickoff prep: confidence tiers, evaluation split, role of Naver — Claude chat `bc0ed5a1` (10-11)

**[1] 10-11 09:01**

````text
해야할 일 "어제 iter2 task 정리했는데 내일까지 봐주시면 좋을거 같아요. 그리고 회의록 독스에 1011 킥오프 탭에 내일 정할거 미리 써놨는데 한번 보고 오시면 좋을거 같습니다"
````

**[2] 10-11 09:16**

````text
일단 내가 내용조차 잘 모르고 있어서, 먼저 그것부터 상세히 알려줄래?
````

**[3] 10-11 13:27**

````text
기존에 고민을 많이 했던 6번에 대해 말하면, 정확도가 0.8-0.95 사이면 고르라고 했을 때 이제 그게 너무 많으면 안 돼. 메뉴판 찍었을 때 5개 미만이어야 불쾌하지 않을 것 같아. 등급안의 경우 그래서 망설여지는 부분이 있는 것 같아
````

**[4] 10-11 13:29**

````text
전자긴 해. 확인 표시가 거의 무조건 믿을만 하다면 말이야. AI 평가에 관련해서, 현재 바가 5곳이거든. 20곳까지 늘릴거고. 내가 봤을 때는 지도학습에서 평가/테스트 셋을 나누는 게 기본, 더 나아것는 Var셋까지 따로 나누는 걸로 알고 있는데, 어떻게 할거야?
````

**[5] 10-11 13:30**

````text
별칭과 프롬프트 이미 만든건 5개가 아니라 2개뿐이야. 3개는 아직 굉장히 순수해. 아무것도 안했어.
````

**[6] 10-11 13:31**

````text
Test와 Train 비율이 같아도 되는거야? 3/1/1이 낫지 않나? 왜 그렇게 구분했는지 궁금해. 그리고 이건 사진을 얻는 루트는 앱을 안 거쳐서 깨끗한거야
````

**[7] 10-11 13:32**

````text
그래. 그러면 10/4/6을 목표로, 라벨링 하는거 보면서 잡아보도록 정하면 되겠네. 이제 다시 회의 주제로 돌아가서, 네 몫 3개 중에 내가 더 정해야 하는 부분이 뭐였지?
````

**[8] 10-11 13:38**

````text
Naver가 나온 이유에 대해서 말해줄게. 일단 우리 고민은, alias가 안 맞으면 LLM한테 결정 기회를 주는데, 이때 정보로 줄 수 있는게 편집 거리 뿐이었어. 그런데 다른 팀 발표를 듣다보니, 그 팀은 뉴스 기사 링크를 주면 같은 이슈에 대한 다른 관점의 기사를 찾아 폭넓게 이슈를 보게 해주는 기능을 제공하는 어플리케이션인데, LLM 도입 없이 네이버 API 질의만으로 그 일을 해냈다는거야.
````

**[9] 10-11 13:42**

````text
좋아. 그러면 나는 실시간 근거를 검토해봤는데 실제로 괜낳아보이고, alias 만들때도 추가로 활용할 수 있을 것 같다고 이야기하면 되겠네. 그런데 팀원이 제기했던 의문은, 검색을 했을 때 유의미한 결과가 나올수 있느느냐는 거였어. 어차피 매칭으로 넘어갈 정도면 자료가 안 나오는거 아닐까.. 그런데 동시에 검색했을 때 네이버가 자동으로 교정을 해줄거 같기도 하고 말야 만약 오타라면.
````

**[10] 10-11 13:47**

````text
좋았어. 이제 다른 요소들도 간략하게 한 번 살펴보자. 이후 각 회의 안건에 대해서 내가 할 말들 정리해보자.
````

**[11] 10-11 13:52**

````text
매칭 경로 기반 등급(A–D)을 네가 미는 이유가 있어? clibration/구간표본 문제가 무슨 뜻이야?
````

**[12] 10-11 13:55**

````text
그런데 사실 난, D가 제일 걱정돼. 없다는 걸 도대체 어떻게 자신할 수 있을까
````

### P5 held-out labels, P11/P22 experiment design, Naver API setup — Claude chat `95f8f7e9` (10-12 ~ 10-13)

**[13] 10-12 10:22**

````text
Task 담아놓는 스프레드시트에 iter2 PM이 할 일 정리했대. 11~12일 내가 할 일 쭉 훑고 같이 처리해나가보자.
````

**[14] 10-12 10:27**

````text
손 안 댄 3곳이 P15 평가셋 10장에 섞였는지 레포에서 직접 본다는게 무슨 뜻이야? 팀 레포는 세션에 붙여도 돼.
````

**[15] 10-12 10:34**

````text
아마 찍었는데 사진이 조금 절어서 스샷으로 대체한걸거야. 큰 상관은 없을듯. 그래 일단 라벨링 먼저 하자
````

**[16] 10-12 10:39**

````text
2,3,4 다 좋은데, 1번이 어렵네. 네 추천이 맞는 것 같은데, vision LLM한테 이렇게 세세하게 명령을 내릴 수 있는거야?
````

**[17] 10-12 11:29**

````text
011_미라보_04 #27 | 글렌터렛(Glenturret) 트리플 우드 | 15000 | glass → name : 트피플 우드
011_미라보_06 #52 | 탐두(Tamdhu) 배치스트렝스 8 | 26000 | glass → name : 배치스트랭스 8 브랜디는 고의로 자른거지?
````

**[18] 10-12 11:30**

````text
내 생각에도 법적으로는 달라도 통념적으로 우리 이용자가 찾기를 원할 것 같아서, 제공하는게 낫다고 보이네. 검수는 끝났어. 내가 찾아낸 문제는 이거 두 개가 끝이야. 그럼 P5 끝난건가?
````

**[19] 10-12 11:32**

````text
좋아. 둘 다 처리해줘. 그리고 다음으로 넘어가자.
````

**[20] 10-12 11:38**

````text
그거 내 computer use하면 너가 할 수 있을거야. 어차피 데이터만 올리는거니까 네가 내 컴퓨터 이용해서 직접 해도 될 것 같네. 그리고 실험 계획은 총체적으로 짜보자. 남은 API 토큰을 고려해서, 실험 보고서 결과가 내일까지 나와야 하다보니 견적을 다 잡고 들어가는게 나을 것 같아서 그래.
````

**[21] 10-12 11:45**

````text
git fatal: not a git repository (or any of the parent directories): .git
````

**[22] 10-12 11:46**

````text
올렸어. 이제 다시 계획 이야기하자.
````

**[23] 10-12 11:47**

````text
지금 우리가 하는게 아직 OCR 성능 검사야? 매칭 보는게 아니고?
````

**[24] 10-12 11:53**

````text
그래 지금 우리가 테스트해봐야 할 게 많거든. 일단 그 이야기를 먼저 해보자. 먼저 추출에 대해서, 우리가 GPU서버를 배분 받았거든. vision LLM에 google API만 연결해보았지만, clova 등 다른 후보들과 함께 이 GPU 서버를 이용한 로컬 LLM을 비교해보면 좋을 거 같다는 생각이 들어. 매칭에 대해서, 내 생각에도 false merge문제가 중요하다고 생각하지만, 우리의 DB 늘려가는 방식이 데이터를 모으고 모르는 게 있을 때마다 늘리는 거거든. 따라서 이론적으로는 없는 주류는 DB에 다 들어가는 게 맞아. 따라서 false merge 테스트용과 실제 서비스 가동시 DB에 약간 차이를 두는게 좋을 것 같아. 매칭에 로컬 LLM을 쓸 수 있으면 더 좋고. 이 말들 이해되니?
````

**[25] 10-12 11:55**

````text
1. GPU 설명하는 xlsx를 줄게. 2쪽에 있고, 혹시 모르는거 있으면 말해줘.2.  아마P11, P12까지만 원하겠지. 매칭은 하면 좋을 거 같고. 3. CLOVA 키는 없는데, 절차 알려주면 바로 발급 받아 볼게.
````

**[26] 10-12 11:57**

````text
GPU가 실험용이지 서비스용이 아니라는 건 무슨 말이야? 설명이 갑자기 CPU 서버로 넘어가는데, 일단 CPU 서버 우리가 받아놓긴 했는데 네가 알듯이 우리 배포는 이미 amazon aws로 해놓은 상태라서..
````

**[27] 10-12 12:02**

````text
아하. 요컨데 실험용으로 사용해서 결과가 어떻게 나오더라도 추가적인 절차 없이는 사용이 불가능하다? 그럼 이걸 대체 어떻게 써먹으라고 준거지..
````

**[28] 10-12 12:13**

````text
그렇구나. 이해 됐어. 그래. 로컬 VLM으로 OCR을 테스트해보지 말고, 그런게 얼마나 가능한지를 한 번 테스트 해보면 좋겠네. 그런데 spec은 저 xlsx만으로 다 파악한거지? 어떤 GPU를 무료 제공하고.. 그런것들 말야
````

**[29] 10-12 12:14**

````text
```
no healthy upstream
```

으로 나오네 사이트 들어가보려고 하니까
````

**[30] 10-13 11:10**

````text
지금 실험이 뭐 하려는지 알려줄래? 다시 진입점을 잡아야 겠어.
````

**[31] 10-13 11:11**

````text
아하. 매칭이므로 DB하고는 아예 관계가 없겠구나. DB 업데이트를 안 하고 하는 것 아닌가 해서 그래
````

**[32] 10-13 11:12**

````text
좋아. 그럼 실험은 claude code로 진행해야 할 것 같네
````

**[33] 10-13 11:44**

````text
이게 push가 되어서, wiki같은 공식문서에 올라가는 건 아닌거지?
````

**[34] 10-13 11:57**

````text
그러네. 그러면 판정 규칙만 붙이면 다른 건 문제가 없는데, 가격 밀림을 어떻게 처리할지가 새로운 문제가 되었구나. 다음 예정된 실험은 뭐였지?
````

**[35] 10-13 11:58**

````text
매칭 실험 설계해보자.
````

**[36] 10-13 12:01**

````text
음.. 그런데 지금은 사실 매칭기랄게 아예 없는데, 이 환경에서 실험을 해야하나? 추출해서 매칭이 안 된 게 base 숫자가 되는 것 같고, 편집거리 등 추가 요소를 도입하고 매칭을 시키는게 맞지 않나 하는 생각이 들어.
````

**[37] 10-13 12:04**

````text
맞아. 매칭은 지금도 그대로야. test 라벨 내가 검수해야하나? 근데 test를 내가 검수해야하나? 이미 내가 검수한 메늎나 추출 데이터만 지상진실 DB로 옮기면 되는거 아닌지 싶네. 그리고 서로상이랑 위스키복춘 내 기억으로는 스스로를 빼도 0.996이 나왔었는데 매칭이 유능하게 활용될지도 잘 모르겠네. 상황에 따라 test에서 몇 개 더 빼와야 할지도
````

**[38] 10-13 12:06**

````text
그래. 그렇게 가보자.
````

**[39] 10-13 12:14**

````text
Buffalo Trace / Makrt’s Mark	한 줄에 두 상품, 가격 하나 → 둘 중 하나면 정답 이게 궁금해. Kavalan Solist	어느 캐스크인지 없음 → 판단 불가(업주 선택 대상) 이것도. Macallan 18yo	Sherry Oak / Double Cask 구분 없음 → 판단 불가 이것도.
````

**[40] 10-13 12:17**

````text
이해 됐어. 그런데 내 생각에, Buffalo Trace와 Makrt's Mark는 두 개 다 자동인식하게 만드는게 더 좋을 거 같은데 말야. 그게 너무 어려운건가?
````

**[41] 10-13 12:17**

````text
그래. 다시 프롬프트 써줘.
````

**[42] 10-13 13:45**

````text
전반적으로 결과가 개선된 것 같고, naver api 등을 통해 alias 및 DB를 더 보강하면 여기서 우려하는 문제들도 해결되지 않을까 싶은 생가깅 드네.
````

**[43] 10-13 13:48**

````text
이게 무슨 말이야? 조금 더 자세히 설명해줄 수 있겠니
````

**[44] 10-13 13:49**

````text
기본제품 아이디어 참 좋네. 그럼 이제 무엇을 하면 되지?
````

**[45] 10-13 13:50**

````text
좋아. 시작해.
````

**[46] 10-13 16:13**

````text
1. 시그나토리 스페이사이드는 진짜 없는 건데?
2. 이것도 넘버링이 있어서 뭐 하나로 추정할 수가 없네
3. 인정할게.
4. 라산타는 15년으로 자주 부르는 것 같아. Lasanta에 연결하고, alias에 15년을 추가해도 될듯!
5. 그니까 이게, 오리지널 리뉴얼하면서 오리지널에 +몇 년 이런식으로 연도가 되어있어서 다 밀린거야. 16년 맞음!
6. 이건 기존에 18이라 불리다가 똑같이 18년 숙성인데 인피니트로 이름이 리뉴얼된거네. 어떻게 하는게 좋을까..
7. 인정
8. 인정
9. 인정
10. 인정
11. 내가 찾아봤는데, solist는 카발란의 다른 제품군인데? 비노 바리끄는 애초에 solist가 아니야.
12. 인정
16. 와일드 터키 라이는, 81 프루프는 애초에 이름이 wild turkey rye로 나오는거 같아
17. 인정
18. 포레스트라는 건 찾아봐도 안 나오는데, 더 자세히 말해줄 수 있어?
19. 인정
20. 에드라두어 10년과 에드라두어 10년 발레친은 다른것 같아.
나머지 unknown은 한 번만 더 찾아봐줄래?
````

**[47] 10-13 16:24**

````text
둘이 다른거야. 우드포드 더블XO가 따로 있는거 같아. XO라는 메뉴가 있어
````

**[48] 10-13 16:26**

````text
패치 어디 넣어놨어? 내가 넣어놔야 하나?
````

**[49] 10-13 16:37**

````text
그럼 오늘 그냥 test까지 돌려버릴까? 별 일 아니면.
````

**[50] 10-13 16:44**

````text
잘 된거니? 결과 해석해줄래?
````

**[51] 10-13 17:55**

````text
wiki 작성 가이드라인 처럼 과제 관련된건 공개 저장소에 올리긴 애매해서 저는 로컬로 gitignore 되는 /data 에 넣어서 관리하고있습니다 라고 하는데 팀원이, 혹시 우리 이런거 올리고 있나?
````

**[52] 10-13 17:57**

````text
일단 결과 요약 써줘. 보면서 내가 궁금한거 더 물어보고 이해할게.
````

**[53] 10-13 18:07**

````text
S1 S2 S3가 뭔지 알고 싶네. 그리고 DB에 모든 술을 어차피 추가해야 하니 추가한 후 테스트도 한 번 돌려보고 싶고.. 이게 테스트가 정말 애매하구나. DB는 그 특성상 반드시 우리가 한번이라도 찾아낸 술을 들고 있어야 하고, 동시에 테스트는 그러면 안되는거고.. 이런 경우에는 어떻게 해야하지?
````

**[54] 10-13 18:19**

````text
그럼 최종적으로 DB를 고치면, 사실 지금까지의 데이터는 모두 체크가 필요없는 문제가 될 것 같네 아무래도. 그렇지?
````

**[55] 10-13 18:22**

````text
14일에 할 일이 뭐뭐 있지?
````

**[56] 10-13 18:40**

````text
CLOVA API 인증키 받아왔어! 그러면 네이버 API 검토하면서 alias 먼저 추가 하고 완성된 DB 올려보고 싶은 욕망이 있긴 하네
````

**[57] 10-13 18:41**

````text
P17과 P18은 원래 몇 월 몇일에 하는건데?
````

**[58] 10-13 18:41**

````text
네가 열어서 봐바
````

**[59] 10-13 18:44**

````text
그럼 P17 18 지금 바로 안 할 이유가 있나? 그래야 진도 따라가는거지. 가보실까요
````

**[60] 10-13 18:46**

````text
발급하는 방법 알려줘. 애플리케이션을 등록해야한다 식으로 나오던데..
````

**[61] 10-13 18:47**

````text
사용 API가 이렇게 나와.
````

**[62] 10-13 18:53**

````text
내려가지가 않아.
````

**[63] 10-13 18:56**

````text
정말 미안한데 없다고 여러 번 말했어. 보이는 항목은 저게 전부야.
````

**[64] 10-13 19:03**

````text
잠깐만. 네이버 후보결과 제안 뿐만 아니라, 매칭하는 LLM한테 맡겨서 체크도 할건데. 매칭하는 LLM은 나중 과제인건가?
````

**[65] 10-13 19:56**

````text
잠깐만. 그건 구상과 조금 다른데.. LLM이 높은 정확도로 매칭하면 그건 소비자한테 결정된채로 serve되는거 아니었어?
````

**[66] 10-13 20:05**

````text
그러면 지금은 아직 LLM 판정을 안 하는게 맞아? P17 네이버 검색이 난 그걸 체크하는 건줄 알았어..
````

**[67] 10-13 20:05**

````text
합쳐서 프롬프트 한 번 작성해줘.
````

**[68] 10-13 20:07**

````text
어 잠깐만. 그런데 쇼핑에 쇼핑인사이트가 있더라고
````

### P11 held-out extraction benchmark (first attempt, restarted) — Claude Code `903a8ac1` (10-13)

**[69] 10-13 11:12**

````text
BottleMap P11 실험을 진행해줘. 작업 폴더는 ~\Desktop\Bottlemap_P14\swpp-2026-project-team-19 야.

## 목적
현재 추출 설정(A2: gemini-3.5-flash-lite + thinking medium)을 held-out test 셋(미라보·Beck·포레스트 14장, 575항목)에서 재고, 프롬프트 v2가 기존 val 셋(9장) 점수를 떨어뜨리지 않는지 확인한다. 추출 실험이라 백엔드·DB·카탈로그는 건드리지 않는다.

## 단계 (각 단계 끝에 결과를 보여주고 멈춰서 내 확인을 받을 것)
1. 준비
   - git fetch origin → git switch -c i2-p11-heldout-benchmark origin/i2-p5-heldout-labels
   - git am ..\0001-P11-I2-Benchmark-extraction-on-the-held-out-test-set.patch
   - python -m pytest -q ai/eval/test_score.py (25개 통과 확인)
   - git push -u origin i2-p11-heldout-benchmark
2. 사진 준비
   - python ai/eval/prepare_test_photos.py <내가 알려줄 다운로드 폴더>
   - eval_photos_test에 14장과 photo_map.json이 생겼는지 확인
3. 파일럿 (1회만)
   - BOTTLEMAP_PROMPT_VERSION=v2 로 설정
   - python ai/extract/run_experiment.py --set test --tag pilot_v2 --conditions A2 --runs 1 --photos 011_mirabeau_05.jpeg
   - 출력 JSON에서 미라보 항목 이름에 브랜드 제목이 붙는지, unit이 glass인지 확인해서 보여줘
4. 본 실행
   - test: --set test --tag test_v2 --conditions A2 --runs 3  (42회)
   - val:  --set val  --tag val_v2  --conditions A2 --runs 3  (27회)
   - 중간에 끊기면 같은 명령을 다시 실행 (끝난 호출은 건너뜀)
5. 채점·리포트
   - python ai/eval/score.py --set test ai/runs/2026-10-13_test_v2_A2
   - python ai/eval/score.py ai/runs/2026-10-13_val_v2_A2
   - python ai/eval/report.py ai/runs/2026-10-13_test_v2_A2 > ai/runs/2026-10-13_test_report.md
   - python ai/eval/report.py ai/runs/2026-10-13_val_v2_A2 > ai/runs/2026-10-13_val_report.md
   - 두 리포트와 score 출력 전체를 보여줘

## 하지 말 것
- 프롬프트(prompt_v1.md, prompt_v2.md), 라벨(eval/*.json), score.py 채점 규칙 수정 금지. 결과를 보고 고치고 싶으면 제안만 할 것
- 사진, prepared 폴더,
````

### P11 held-out extraction benchmark — Claude Code `41d211a4` (10-13)

**[70] 10-13 11:13**

````text
BottleMap P11 실험을 진행해줘. 작업 폴더는 ~\Desktop\Bottlemap_P14\swpp-2026-project-team-19 야.

## 목적
현재 추출 설정(A2: gemini-3.5-flash-lite + thinking medium)을 held-out test 셋(미라보·Beck·포레스트 14장, 575항목)에서 재고, 프롬프트 v2가 기존 val 셋(9장) 점수를 떨어뜨리지 않는지 확인한다. 추출 실험이라 백엔드·DB·카탈로그는 건드리지 않는다.

## 단계 (각 단계 끝에 결과를 보여주고 멈춰서 내 확인을 받을 것)
1. 준비
   - git fetch origin → git switch -c i2-p11-heldout-benchmark origin/i2-p5-heldout-labels
   - git am ..\0001-P11-I2-Benchmark-extraction-on-the-held-out-test-set.patch
   - python -m pytest -q ai/eval/test_score.py (25개 통과 확인)
   - git push -u origin i2-p11-heldout-benchmark
2. 사진 준비
   - python ai/eval/prepare_test_photos.py <내가 알려줄 다운로드 폴더>
   - eval_photos_test에 14장과 photo_map.json이 생겼는지 확인
3. 파일럿 (1회만)
   - BOTTLEMAP_PROMPT_VERSION=v2 로 설정
   - python ai/extract/run_experiment.py --set test --tag pilot_v2 --conditions A2 --runs 1 --photos 011_mirabeau_05.jpeg
   - 출력 JSON에서 미라보 항목 이름에 브랜드 제목이 붙는지, unit이 glass인지 확인해서 보여줘
4. 본 실행
   - test: --set test --tag test_v2 --conditions A2 --runs 3  (42회)
   - val:  --set val  --tag val_v2  --conditions A2 --runs 3  (27회)
   - 중간에 끊기면 같은 명령을 다시 실행 (끝난 호출은 건너뜀)
5. 채점·리포트
   - python ai/eval/score.py --set test ai/runs/2026-10-13_test_v2_A2
   - python ai/eval/score.py ai/runs/2026-10-13_val_v2_A2
   - python ai/eval/report.py ai/runs/2026-10-13_test_v2_A2 > ai/runs/2026-10-13_test_report.md
   - python ai/eval/report.py ai/runs/2026-10-13_val_v2_A2 > ai/runs/2026-10-13_val_report.md
   - 두 리포트와 score 출력 전체를 보여줘

## 하지 말 것
- 프롬프트(prompt_v1.md, prompt_v2.md), 라벨(eval/*.json), score.py 채점 규칙 수정 금지. 결과를 보고 고치고 싶으면 제안만 할 것
- 사진, prepared 폴더, .env를 커밋하지 말 것
- 백엔드 코드, DB, 카탈로그 파일 수정 금지
- 한도 초과(429)가 나면 재시도를 반복하지 말고 멈춰서 알려줄 것

## 마무리
- 실행 기록(ai/runs/2026-10-13_*)과 리포트를 커밋해서 같은 브랜치에 push
- ai/runs/ai_usage_log.md에 기존 형식대로 이번 작업 항목 추가 (도구, 시간, Gemini 토큰 합계, 사람 결정)
````

**[71] 10-13 11:17**

````text
1. push 진행해도 돼.
2. 다운로드 폴더는 ~\Downloads\heldout 이야.
3. 지시서대로 끝까지 진행해 (Gemini 69회, 커밋/push 포함). 단 3단계 파일럿 결과는 보여주고 멈춰서 확인받아.
   pytest는 앞으로도 --basetemp를 scratchpad로 지정해서 돌려.
````

**[72] 10-13 11:20**

````text
파일럿 확인했어. 4단계 본 실행 진행해 (test 42회 → val 27회).
채점 규칙은 바꾸지 말고 지금 score.py 그대로 채점해.
429 재시도가 로그에 보이면 바로 멈추고 알려줘.
끝나면 5단계까지 하고 리포트 두 개와 score 출력 전체를 보여줘.
````

**[73] 10-13 11:37**

````text
(a)로 진행해. report.py는 조건 A가 없으면 판정 대신 "판정 생략: I1 판정 규칙은 A/A2/B 3조건 비교용"을 출력하게 고치고, val 리포트를 다시 만들어.

그다음 지금까지의 실행 기록(pilot·test·val)과 리포트 두 개, report.py 수정을 커밋하고 push해. 채점 결과는 이대로가 "사전 등록 기준" 결과야.

이어서 분석 두 가지만 해줘. 코드·라벨은 수정하지 말고 결과만 보여줘.
1. Beck_04의 오류를 3회 합쳐서 분류해줘. 가격이 한 줄씩 밀린 건지, 45ml 줄이 빠진 건지, 이름 문제인지. 출력 예시 3~4줄과 같이.
2. 미라보_01·02에서 오탐·누락으로 잡힌 항목 중 "출력 이름 = 라벨 이름에서 앞의 병입사·브랜드 제목만 뺀 것"인 쌍이 몇 개인지 세줘. 제목 목록별로(LMDW, TWA, 고든앤맥페일 등) 나눠서.
````

**[74] 10-13 11:41**

````text
보고서 혹시 어디서 볼 수 있어?
````

**[75] 10-13 11:45**

````text
분석 고마워. 해석을 정정할게. v2 프롬프트에는 "줄에 이미 제품명이 있으면 제목을 붙이지 않는다"가 있어서, 병입사 제목이 빠진 출력은 프롬프트대로 한 거고 라벨이 그 규칙과 어긋나 있는 거야. 라벨·프롬프트·score.py는 여전히 수정하지 마.

대신 진단 지표 하나만 계산해줘 (사후 진단, 판정 미반영):
- "제목 규칙 무관 정답률": 기존 score.py 대응이 끝난 뒤 남은 오탐·누락끼리, 한쪽 이름이 다른 쪽 이름에서 앞의 "제목(괄호 포함)" 부분만 뺀 것과 normalize 기준으로 같고 unit·가격이 맞으면 정답으로 다시 친다. 방향은 양쪽 다(라벨에만 제목이 있는 경우, 출력에만 제목이 있는 경우).
- test 3회 각각과 평균, 바별·사진별로. val에도 똑같이 적용해서 같이 보여줘.
- 이 계산 스크립트는 ai/eval/diag_header.py로 따로 만들고, score.py는 건드리지 마.

끝나면 그 스크립트와 결과를 커밋·push하고, 지금까지 커밋·push가 다 됐는지(report.py 수정, 실행 기록, 리포트) 알려줘.
````

**[76] 10-13 11:50**

````text
Desktop\Bottlemap_P14\0001-P11-I2-Summarize-the-held-out-extraction-benchmark.patch 를 i2-p11-heldout-benchmark 브랜치에 git am으로 적용하고 push해줘. 다른 파일은 건드리지 마.
````

### P22/P23 matching rules S1–S3 and test pre-registration — Claude Code `8f03ac8b` (10-13)

**[77] 10-13 13:27**

````text
BottleMap 매칭기 S1·S2 단계를 구현하고 dev에서 측정해줘.
작업 폴더: ~\Desktop\Bottlemap_P14\swpp-2026-project-team-19

## 배경
- 매칭 평가 설계와 M0 기준선은 ai/docs/eval_plan.md의 "매칭 평가" 절에 사전 등록돼 있어. 먼저 읽어.
- 평가: ai/eval/match_eval.py, 2층 정답: eval/match_gold_v1.json (생성: ai/eval/build_match_gold.py)
- 분할: dev = 위스키복춘·서로상·Beck, test = 미라보·포레스트. test는 이번 작업에서 절대 평가하거나 들여다보지 마.
- M0 기준선(dev): C0 Top-1 0.867 / C1 0.803, false merge 0, 업주 부담 5 미만 사진 0.62 / 0.85

## 0단계: 준비 (끝나면 보여주고 멈춤)
1. i2-p11-heldout-benchmark 기준으로 i2-p22-matching-eval 브랜치를 만들고
   ..\0001-P22-I2-Add-matching-evaluation-harness-layer-2-gold-.patch 를 git am으로 적용, push
2. 정답 수정 1건: build_match_gold.py에서 "Buffalo Trace / Makrt's Mark"의 의미를 "둘 중 하나"에서 "두 상품 모두"로 바꿔.
   - gold 표기는 "both:new:buffalo-trace|makers-mark"
   - match_eval.py 판정: 두 상품을 모두 낸 경우만 correct, 하나만 exact로 낸 경우는 false_merge가 아니라 "partial"(새 결과 종류)로 세고, 확정하지 않으면 ambiguous_ok/unmatched
   - REVIEW 문구도 맞게 고치고 match_gold_v1.json 재생성
3. python ai/eval/match_eval.py 로 M0 숫자가 위 기준선과 같은지 확인

## 1단계: S1 이름 전처리
백엔드 매칭 코드(backend/app/matching/)에 구현하되, 지금 운영에 쓰는 resolve_product의 동작은 바꾸지 마.
단계를 켜고 끌 수 있는 새 진입점(예: resolve_product_staged(item, catalog, stages={"S1",...}))을 만들고,
match_eval.py의 MATCHERS에 "S1", "S1+S2" 같은 이름으로 등록해.

S1 규칙:
a. 괄호 병기 풀기: "제목(English) 나머지" → 후보 이름 "제목 나머지", "English 나머지" 를 추가로 조회
   (예: "아벨라워(Aberlour) 12년" → "아벨라워 12년", "Aberlour 12년")
b. 두 상품 묶음 감지: " / "로 나눈 양쪽이 (1) 같은 문자 체계(둘 다 영문 또는 둘 다 한글)이고
   (2) 각각 서로 다른 브랜드의 상품으로 exact 매칭되면, 결과를 "상품 두 개"로 반환.
   ResolutionResult에 status "multi"를 추가하거나 동등한 방식으로. 한영 병기(양쪽이 같은 상품)는 기존처럼 하나로.
c. 정규화 함수(app/core/normalize.py)는 바꾸지 마. 규칙은 전부 조회 후보를 늘리는 방식으로.

측정 후 결과를 보여주고 멈춰.

## 2단계: S2 브랜드 + 속성
S1 위에 추가. 이름 전체로 별칭 매칭이 안 될 때만 동작.
a. 브랜드 찾기: 카탈로그의 brand_aliases(한글 포함)로 이름 앞부분 또는 괄호 제목에서 브랜드를 찾음
   (memory_catalog/db_catalog에 브랜드 조회가 없으면 CatalogLookup에 메서드를 추가하고 두 구현 모두 채워)
b. 이름에서 연수(숫자+년/Y/yo 등)와 나머지 토큰(에디션 후보)을 뽑음
c. 그 브랜드 상품 중 연수가 같은 것으로 좁힘
   - 연수 같은 상품이 1개이고, 남은 토큰이 그 상품의 에디션·별칭과 충돌하지 않으면 → exact
   - 여러 개면 → 에디션 토큰으로 더 좁히고, 그래도 여러 개면 ambiguous (업주 선택)
   - 이름에 에디션 토큰이 있는데 어느 상품과도 안 맞으면 → exact 금지 (ambiguous 또는 unmatched)
   - 연수가 없는 이름(예: "Kavalan Solist")은 에디션 토큰이 상품 하나에 명확히 맞을 때만 exact
d. evidence에 어느 경로로 매칭됐는지 남겨 (brandMatch, ageMatch, editionMatch 등)

측정 후 결과를 보여주고 멈춰.

## 측정과 보고 (각 단계마다)
- python ai/eval/match_eval.py --matcher M0 S1 S1+S2 --json ai/runs/2026-10-13_match_dev.json
- 표: 단계 × C0/C1 별로 알려진 상품 Top-1, false merge 비율, partial, 업주 부담 5 미만 사진 비율, 바별 결과
- 새로 맞힌 줄, 새로 틀린 줄(특히 false_merge·overconfident) 목록 전부
- 사전 등록된 중단 규칙: dev false merge 비율이 0.02를 넘으면 그 단계는 채택하지 않고 원인만 보고

## 하지 말 것
- test 분할(미라보·포레스트) 평가·열람 금지
- match_gold의 정답을 결과에 맞춰 바꾸지 말 것 (0단계의 Buffalo Trace 수정만 허용). 정답이 이상해 보이면 제안만
- 카탈로그 JSON(ai/catalog/*) 수정 금지
- resolve_product 기존 동작, normalize.py 변경 금지
- 메뉴 등록·게시 코드(services/menu_import_*, publish) 수정 금지. "multi" 결과를 게시에 반영하는 건 해울과 정할 일

## 마무리
- 백엔드 pytest 전체 실행 (DB 테스트는 skip돼도 됨). 새 단계 단위 테스트 추가: 괄호 병기, 두 상품 묶음, 한영 병기는 하나로 유지, 연수 충돌 시 exact 금지, 같은 연수 여러 상품이면 ambiguous
- 커밋·push, ai/runs/ai_usage_log.md에 항목 추가
- 모든 새 코드 파일 첫 줄에 기존 형식의 AI 생성 표시 주석
````

**[78] 10-13 13:33**

````text
M0 확인 결과

	C0	C1
알려진 상품 Top-1	0.867 (기준선과 같음)	0.798 (기준선 0.803)
false merge	0	0
partial	0	1
업주 부담 5 미만 사진	0.62	0.85

C1이 기준선과 달라. M0는 C1에서 이 줄을 Buffalo Trace 하나로 exact 매칭해. 예전 정의("둘 중 하나")에서는 correct였고, 새 정의에서는 partial이라 138/173이 됐어. 매칭기 동작은 그대로고, 이번 정의 변경에서 바로 나오는 차이야.

정해줘야 할 것: eval_plan.md에 사전 등록된 M0 기준선(C1 0.803)을 어떻게 할지.

(a) “Buffalo 정의 변경으로 0.798(partial 1)”로 고치고 사유를 한 줄 남긴다 (내 추천: 앞으로 S1·S2를 같은 정답으로 비교하니까)
(b) 0.803은 그대로 두고 비교만 0.798 기준으로 한다

정해주면 정답 수정 커밋과 같이 push하고 1단계(S1)로 넘어갈게
````

**[79] 10-13 13:33**

````text
(a)로 해. eval_plan.md의 M0 기준선을 고치되 옛 값은 지우지 말고 이렇게 남겨줘:
"C1 Top-1 0.798 (partial 1). 2026-10-13 S1 착수 전 정답 정의 변경: 'Buffalo Trace / Makrt's Mark'를 '둘 중 하나'에서 '두 상품 모두'로. 변경 전 0.803. 매칭기 동작은 같음."
정답 수정 커밋과 같이 push하고 1단계(S1)로 넘어가.
````

**[80] 10-13 13:39**

````text
S2로 넘어가, uv 설치하고 uv sync 해도 돼
````

**[81] 10-13 13:47**

````text
마무리로 넘어가. ai/runs/2026-10-13_match_dev.json도 같이 커밋하고 push, ai_usage_log.md 항목 추가해.

eval_plan.md 매칭 절에 S1·S2 dev 결과 표와 함께 두 줄을 추가해줘:
1. "S1은 dev에 괄호 병기 형식이 없어 dev 숫자 변화 없음. 단위 테스트로만 확인했고 test(미라보)에서 처음 검증된다. 두 상품 묶음 규칙도 dev에서 발동 0회(오타 때문)."
2. "알려진 위험: S2는 브랜드의 해당 연수 상품이 카탈로그에 하나뿐이면 exact. 카탈로그에 없는 같은 연수의 다른 에디션이면 false merge가 된다. test 평가 전에 정책을 정한다."

test 평가는 아직 하지 마.
````

**[82] 10-13 13:50**

````text
S2 보완과 S3를 dev에서 구현·측정해줘. test(미라보·포레스트) 평가·열람은 계속 금지야.

## S2b: 기본 제품 규칙 (S2 위에)
브랜드+연수로 좁힌 결과에 아래를 적용해.
1. 같은 연수 상품 중 에디션 없는 상품(edition_name이 null)이 정확히 1개이고, 이름에 남은 에디션 토큰이 없으면 → 그 상품으로 exact. (예: Glenfiddich 12와 12 Sherry Cask Finish가 있을 때 "글렌피딕 12년" → Glenfiddich 12)
2. 남은 후보가 1개라도 그 상품에 에디션이 있고 이름에는 에디션 토큰이 없으면 → exact 금지, 후보 1개짜리 ambiguous ("확인 권장"). evidence에 confirmRecommended: true. (예: "Macallan 15yo" → 15 Double Cask 후보)
3. 이름에 에디션 토큰이 있고 그 상품 에디션과 맞으면 기존 S2대로 exact.
eval_plan.md에 이 규칙을 사전 등록 문장으로 먼저 추가한 뒤 측정해.

## S3: 편집거리 (S2b 위에)
이름 전체 별칭 매칭과 S2가 모두 실패했을 때만 동작.
1. 비교 대상: 상품 별칭과 브랜드 별칭 (normalize된 값)
2. 숫자 부분(연수, 배치 번호 등)은 순서까지 완전히 같아야 함. 숫자가 다르면 후보 아님
3. 숫자를 뺀 나머지의 편집거리: 길이 6자 이하 1, 그보다 길면 2까지 허용 (한글은 음절 단위)
4. 브랜드 이름에 편집거리를 적용해 브랜드를 찾은 경우(예: 납크릭→놉크릭, Dalwhinny→Dalwhinnie)는 그 뒤 S2b 규칙으로 상품을 좁힘
5. 편집거리로 찾은 결과는 exact 금지, 항상 ambiguous("확인 권장"). 단 후보가 1개이고 편집거리 1이고 숫자 부분이 있으면 exact 허용
6. 같은 거리의 후보가 여러 개면 ambiguous

## 측정
python ai/eval/match_eval.py --matcher M0 S1+S2 S1+S2b S1+S2b+S3 --json ai/runs/2026-10-13_match_dev.json
- 이전과 같은 표 + 확인 권장(confirmRecommended) 건수를 별도 칸으로
- 새로 맞힌 줄, 새로 틀린 줄, exact→확인 권장으로 바뀐 줄 목록
- 중단 규칙: dev false merge 0.02 초과 시 그 단계 채택 안 함

## 하지 말 것
- 정답·카탈로그·normalize.py·resolve_product 기존 동작 변경 금지
- S3 임계값을 dev 결과 보고 조정하지 마. 위 값으로 한 번 재고, 바꾸고 싶으면 제안만

## 마무리
단위 테스트 추가 (기본 제품 우선, 에디션 상품 확인 권장, 숫자 다르면 편집거리 후보 제외, 편집거리 결과 exact 조건), 전체 pytest, 커밋·push, ai_usage_log 항목. 결과 보여주고 멈춰.
````

**[83] 10-13 16:25**

````text
Desktop\Bottlemap_P14의 패치 0001→0002→0003을 순서대로 적용할 것. 그다음 match_eval.py의 C1을 "평가하는 split의 정답이 참조하는 new 상품만 카탈로그에 추가"하도록 바꿀 것. 바꾼 뒤 dev 숫자가 그대로인지 확인할 것: S1+S2 기준 C0 0.937, C1 0.884. match_gold_test_draft.json은 match_gold_v1.json에 split “test”로 합칠 것. POST_TEST_ALIASES는 카탈로그에 넣지 말 것. test split은 실행하지 말 것. 이후 S2b(기본 제품 규칙)와 S3(편집거리)를 dev에서 계속 진행.
````

**[84] 10-13 16:30**

````text
위치 여기야. 


`0001-P22-I2-Draft-layer-2-match-gold-for-test-split.patch`

* `0002-P22-I2-Apply-review-to-test-match-gold-draft.patch`
* `0003-P22-I2-Woodford-Double-XO-Blend.patch`
````

**[85] 10-13 16:38**

````text
test 평가 전 최종 사전 등록을 eval_plan.md에 적고 커밋·push할 것. dev 숫자는 다시 재지 말 것.

1. test 대상 매처: M0(기준선), S1+S2, S1+S2b+S3(최종 후보). 조건 C0·C1. test는 각 1회만 실행.
2. 주 지표는 false merge rate (overconfident 포함, 채택 조건 0.02 이하). Top-1은 보조 지표. S2b·S3는 exact를 확인 권장으로 바꾸는 정책이라 Top-1이 낮아지는 게 정상이라고 명시.
3. 업주 부담 세분화를 `match_eval.py`에 추가: 확정이 아닌 줄을 (a) 확인 권장(후보 1개이고 정답이 그 후보) (b) 선택(후보 여러 개) (c) 직접 등록(unmatched) (d) 오답 후보(ambiguous_bad)로 나눠서 사진당 집계. 기존 "부담 5 미만" 지표는 그대로 두고, “(b)+(c)+(d) 5 미만”을 보조 지표로 추가. dev로 동작만 확인하고 dev 결과 표에 열을 추가할 것.
4. 최종 매처 판정 규칙: S1+S2b+S3의 test false merge가 S1+S2보다 낮거나 같고 0.02 이하이면 채택. 판정은 이 규칙으로만 하고, 결과를 본 뒤 규칙을 바꾸지 않음.
5. 이걸 마지막으로 매처 코드와 정답을 동결함. 이후 커밋 해시를 eval_plan.md에 적을 것.
````

**[86] 10-13 16:41**

````text
6. 동결 커밋 해시를 eval_plan.md에 적었는지 확인하고, 그 커밋에서 test를 실행할 것: python ai/eval/match_eval.py --split test --matcher M0 S1+S2 S1+S2b+S3 --condition C0 C1 --json ai/runs/2026-10-13_match_test.json (매처 이름은 실제 등록명에 맞출 것). 딱 1회.
7. 실행 후에는 매처 코드, 정답, 임계값을 고치지 말 것. 이상해 보이는 결과가 있으면 고치지 말고 그대로 보고할 것.
8. 보고 내용: 조건별 표(알려진 Top-1, false merge, overconfident, partial, 확인 권장, 부담 세분화, 부담 5 미만 사진 비율), 4번 판정 규칙을 적용한 채택 여부, 바별(미라보·포레스트) 분해. false merge가 난 줄은 전부 나열하고, 나머지 오답은 유형별 개수만 쓸 것.
9. 결과 JSON과 eval_plan.md의 결과 절을 커밋·push할 것.

두 결정(C0·C1 둘 다 만족해야 채택, unknown이면서 후보 1개인 줄은 (b)) 그대로 확정. 동결 파일은 건드리지 말고, 결과 보고에만 "정답이 unknown인 줄 중 confirmRecommended가 붙은 건수"를 별도로 집계해서 적을 것. 이건 판정과 무관한 보고 항목임. 그다음 사전 등록한 명령으로 test를 1회 실행하고, 실행 커밋 해시와 함께 6–9번대로 보고·커밋·push할 것.
````

### P17/P18 Naver candidates (first attempt, restarted) — Claude Code `db407145` (10-13)

**[87] 10-13 19:02**

````text
P17·P18 (I2, 마감 10/13): Naver 후보 프로토타입 + 중복·출처 위험 평가. `i2-p22-matching-eval` 최신 커밋 위에 새 브랜치 `i2-p17-naver`를 만들 것.
0. 시작 전 확인

* `.env`가 git 추적 대상이 아닌지 확인할 것(`git check-ignore .env`). 키 값은 출력하지 말고, 변수가 있는지만 확인할 것: `NAVER_HUB_CLIENT_ID`, `NAVER_HUB_CLIENT_SECRET`, CLOVA 관련 변수.

원칙 (`ai/docs/naver_plan.md`에 먼저 적고 시작)

* Naver 결과는 후보 제안만 함. DB 자동 등록은 하지 않고, 정식 상품 등록은 사람 검토를 거쳐야 함.
* 모든 후보에 출처를 기록함: endpoint, query, 결과 URL, 조회 시각, 원문 title.
* 로그와 결과 파일에 키를 남기지 않음.

P17 프로토타입 (`ai/naver/`)

1. `client.py`: NAVER API HUB(네이버클라우드) 검색 API를 호출함.
   * 헤더: `X-NCP-APIGW-API-KEY-ID`, `X-NCP-APIGW-API-KEY`
   * 엔드포인트 경로와 응답 형식은 ncloud 공식 문서(“NAVER 연동 API 호출”, “naver-api-hub-search-examples”)로 확인할 것.
   * 사용하는 endpoint는 blog, webkr, encyc, cafearticle뿐임. 쇼핑 검색은 종료됐으므로 제외.
   * 초당 5회 이하로 호출하고, 실패하면 재시도함.
   * 응답은 `<data_dir>/naver_cache/`에 캐시함. 이 경로는 gitignore 대상.
2. `candidates.py`: 상품 정보(영문 표준명, 브랜드, 연수, 에디션)를 받아 질의를 만들고, 결과 title·description에서 한글 표기 후보와 연수·에디션 토큰을 뽑아냄. HTML 태그와 판매·홍보 문구는 제거함.
3. 후보마다 현재 매처(S1+S2b+S3)로 카탈로그를 조회해서 아래 넷 중 하나로 태그를 붙임.
   * `same`: 입력 상품으로 확정됨
   * `other_product`: 다른 기존 상품으로 확정됨 → 잘못된 별칭 위험
   * `ambiguous`
   * `new`
4. 단위 테스트는 응답 픽스처로 작성함. 실제 API 호출 테스트는 키가 있을 때만 실행되게 함.
5. P28 표본을 지금 고정: `match_gold_v1.json`의 new 상품 337개에서 seed를 고정하고 40개를 층화 추출함(독립병입 20, 정규품 20). 결과는 `eval/naver_sample_v1.json`으로 커밋함.
6. 스모크: 위 40개와 겹치지 않는 new 상품 10개(독립병입 5, 정규품 5)로 실제 호출을 함. endpoint별 결과 수, 한글 후보 수, 태그 분포만 보고할 것. 정밀도 측정은 P28(10/15)에서 함.

P18 중복·출처·잘못된 등록 위험 (`ai/docs/naver_plan.md`에 이어서)

1. 출처 스키마 제안
   * 상품: `sources`(`menu:<bar>`, `naver:<endpoint>`, `standard` 등), `first_seen`(바, 날짜), `reviewed_by` 추가
   * 별칭: 기존 `sources`에 `naver:<endpoint>` 추가
   * `catalog_v1_draft`를 어떻게 이전할지 적을 것. 실제 DB 마이그레이션은 하지 말 것 (해울과 협의 필요).
2. 위험 목록과 대응 규칙
   * (a) 중복 등록: 이미 있는 상품을 새로 만드는 경우. 근거는 test C1에서 있는 상품을 못 찾은 168줄. 대응: 등록 전에 매처를 돌려서 후보가 있으면 경고함.
   * (b) 잘못된 별칭: Naver 결과의 다른 상품명이 별칭으로 들어가는 경우. 스모크의 `other_product` 비율로 측정함.
   * (c) 독립병입 ↔ 정규품 혼동: 병입사 이름이 빠진 후보는 정규품 별칭으로 넣지 않음.
   * (d) 리뉴얼·단종명(글렌모렌지 사례): 연수가 다른 후보는 같은 상품으로 자동 연결하지 않음.
3. 지금 데이터로 계산할 수 있는 수치
   * 서로 다른 상품이 같은 정규화 별칭을 공유하는 건수
   * 독립병입 상품 중 정규품과 브랜드·연수가 겹치는 건수

보고: 파일 목록, 테스트 결과, 스모크 수치, P18 위험별 수치를 보고할 것. 커밋·push하고 `ai_usage_log.md`에 기록할 것.
````

### P17/P18 Naver candidates and duplicate risk — Claude Code `b5a2bac5` (10-13)

**[88] 10-13 20:08**

````text
Bottlemap_P14의 P17_P18_prompt.md대로 진행해.
````

The prompt points to a file. Its content as sent (`P17_P18_prompt.md`, last saved before this message was sent):

````markdown
# P17·P18 (I2, 마감 10/13): Naver 후보 프로토타입 + LLM 확인 + 중복·출처 위험 평가

`i2-p22-matching-eval` 최신 커밋 위에서 새 브랜치 `i2-p17-naver`를 만들 것.

## 0. 시작 전 확인
- `git check-ignore .env`로 `.env`가 추적되지 않는지 확인할 것.
- 키 값은 출력하지 말고, 아래 변수가 있는지만 확인할 것:
  - `NAVER_HUB_CLIENT_ID`, `NAVER_HUB_CLIENT_SECRET`
  - Gemini 키
  - CLOVA 키 (이번에는 쓰지 않음)

## 1. 원칙
`ai/docs/naver_plan.md`에 아래 내용을 먼저 적고 시작할 것.
- Naver 결과와 LLM 판정은 **후보 제안과 판정 기록까지만** 함. 이번 작업에서는 DB와 카탈로그에 아무것도 반영하지 않음.
- 나중에 서비스에 붙일 때의 구분:
  - **매칭**(메뉴 줄 → 기존 상품): LLM 신뢰도가 임계값 이상이면 자동 확정해서 바로 서비스함.
  - **등록**(새 상품·새 별칭 생성): 판정과 상관없이 사람이 검토함 (P36).
  - 임계값은 P29(10/15)에서 측정 근거로 정함. 이번에는 정하지 않음.
- 모든 후보에 출처를 기록함: endpoint, query, 결과 URL, 조회 시각, 원문 title.
- 키는 로그와 결과 파일에 남기지 않음.

## 2. 평가 표본 먼저 고정 (P28용)
- 대상: `eval/match_gold_v1.json`의 new 상품 337개 (dev 30 + test 307)
- 방법: seed를 고정해 40개를 층화 추출함 (독립병입 20, 증류소 정규품 20).
- 결과는 `eval/naver_sample_v1.json`으로 **다른 작업보다 먼저 커밋**함.
- 이 40개는 이번 작업에서 **실행도, 열람도 하지 말 것.** 15일 P28에서 처음 씀.

## 3. P17: Naver 후보 수집 (`ai/naver/`)
1. **`client.py`**: NAVER API HUB(네이버클라우드) 검색 API 호출
   - 헤더: `X-NCP-APIGW-API-KEY-ID`, `X-NCP-APIGW-API-KEY`
   - 엔드포인트 경로와 응답 형식은 ncloud 공식 문서로 확인할 것 ("NAVER 연동 API 호출", `naver-api-hub-search-examples`).
   - 사용하는 endpoint: blog, webkr, encyc, cafearticle만. **쇼핑 검색은 종료됐으므로 제외.**
   - 초당 5회 이하로 호출하고, 실패하면 재시도함.
   - 응답은 `<data_dir>/naver_cache/`에 캐시함 (gitignore 대상).
2. **`candidates.py`**
   - 입력: 상품 정보 (영문 표준명, 브랜드, 연수, 에디션)
   - 질의 예: 영문명, "브랜드 한글명 + 연수", "영문명 위스키"
   - 결과 title·description에서 **한글 표기 후보**와 연수·에디션 토큰을 뽑음.
   - HTML 태그와 판매·홍보 문구는 제거함.
3. **매처 태그**: 후보 별칭마다 현재 매처(S1+S2b+S3)로 카탈로그를 조회해서 아래 중 하나를 붙임.
   - `same`: 입력 상품으로 확정됨
   - `other_product`: 다른 기존 상품으로 확정됨 (잘못된 별칭 위험)
   - `ambiguous`
   - `new`

## 4. P17: LLM 확인 단계 (`ai/naver/judge.py`)
1. **인터페이스**: `judge(candidate) -> verdict`
   - 입력: {입력 상품(또는 메뉴 줄), 후보 별칭 또는 매처 후보 목록, Naver 근거 title·snippet·URL, 매처 태그}
   - 출력: {`same` / `different` / `unsure` (매칭 용도에서는 선택한 상품 id 또는 `none`·`new`), 신뢰도 0–1, 근거 한 줄}
   - 이 형식은 나중에 S4(메뉴 줄 매칭)에서도 그대로 쓸 수 있게 만들 것.
2. **모델**: 지금 쓰는 `gemini-3.5-flash-lite` (무료 등급). 프롬프트는 `ai/naver/judge_prompt_v1.md`로 버전 관리함.
3. **판정 지침**
   - 아래 경우는 `different`:
     - 독립병입 ↔ 증류소 정규품
     - 연수가 다름
     - 에디션이 다름 (캐스크 스트렝스, 피니시, 배치 번호 등)
     - 리뉴얼 전후 이름이라도 연수가 다름
   - 근거에서 브랜드와 연수(또는 에디션)가 모두 확인되지 않으면 `unsure`.
   - 근거에 없는 사실은 추측하지 말 것.
4. **프롬프트 수정은 스모크 10개와 dev 상품으로만** 함. P28 표본 40개로는 하지 말 것.
5. **자동 확정 임계값은 정하지 않음.** 판정은 결과 파일에 기록만 함.
6. 호출 수와 지연 시간을 기록함. 무료 등급 일일 한도를 넘지 않게 함.

## 5. P17: 스모크 실행
- 대상: P28 표본 40개와 겹치지 않는 new 상품 10개 (독립병입 5, 정규품 5)
- 결과 파일: `ai/runs/2026-10-13_naver_smoke/` (후보, 매처 태그, LLM 판정, 출처 포함)
- 보고할 것:
  - endpoint별 결과 수, 상품당 한글 후보 수
  - 매처 태그 분포, LLM 판정 분포
  - **LLM 판정과 매처 태그가 엇갈린 사례는 전부 나열**
  - 호출 수, 지연 시간
- 단위 테스트는 응답 픽스처로 작성함. 실제 API·LLM 호출 테스트는 키가 있을 때만 실행함.

## 6. P18: 중복·출처·잘못된 등록 위험 (`ai/docs/naver_plan.md`에 이어서)
1. **출처 스키마 제안**
   - 상품: `sources`(`menu:<bar>`, `naver:<endpoint>`, `standard` 등), `first_seen`(바, 날짜), `reviewed_by`
   - 별칭: 기존 `sources`에 `naver:<endpoint>` 추가
   - LLM 판정으로 만든 연결: `matched_by: llm`, 모델, 프롬프트 버전, 신뢰도 기록
   - `catalog_v1_draft`를 어떻게 이전할지 적을 것. **실제 DB 마이그레이션은 하지 말 것** (해울과 협의).
2. **위험 목록과 대응 규칙**
   - (a) **중복 등록**: 이미 있는 상품을 새로 만드는 경우. 근거는 test C1에서 있는 상품을 못 찾은 168줄. 대응: 등록 전에 매처를 돌려서 후보가 있으면 경고함.
   - (b) **잘못된 별칭**: Naver 결과의 다른 상품명이 별칭으로 들어가는 경우. 스모크의 `other_product` 비율과 LLM `different` 비율로 측정함.
   - (c) **독립병입 ↔ 정규품 혼동**: 병입사 이름이 빠진 후보는 정규품 별칭으로 넣지 않음.
   - (d) **리뉴얼·단종명** (글렌모렌지 사례): 연수가 다른 후보는 같은 상품으로 자동 연결하지 않음.
   - (e) **LLM 오판**: 자동 확정 경로의 false merge는 기준 0.02 이하. 40개 표본으로는 이를 증명할 수 없으므로(0건이어도 95% 상한 약 7.5%), 메뉴 줄 단위의 leave-one-bar-out과 새 바 test로 재야 한다고 적을 것.
3. **지금 데이터로 바로 계산할 수치**
   - 서로 다른 상품이 같은 정규화 별칭을 공유하는 건수
   - 독립병입 상품 중 정규품과 브랜드·연수가 겹치는 건수

## 7. 마무리
- 커밋은 순서대로 나눌 것: 표본 고정 → 코드·테스트 → 스모크 결과 → 문서
- push하고 `ai_usage_log.md`에 기록할 것.
- **보고 내용**: 파일 목록, 테스트 결과, 스모크 수치(엇갈린 사례 포함), P18 위험별 수치, 막힌 점(엔드포인트 경로, 한도, 오류 등).
````

### Result interpretation, M3 matching design, OCR comparison, meeting deck — Claude chat `86cdac13` (10-13 ~ 10-14)

**[89] 10-13 21:59**

````text
이거 보고 결과 해석해줄래
````

**[90] 10-13 22:10**

````text
오늘 우리가 한 걸 총집합해서 한 번 보여줄래?
````

**[91] 10-14 13:16**

````text
P12 방향을 바꾼것 보다는 둘 다 써보고 싶었던 거여서, CLOVA OCR 능력 확인 한 번 해볼까?
````

**[92] 10-14 13:18**

````text
아하. 그럼 우리가 지금까지 하던건 OCR이 아니라 그냥 LLM 호출이었던거야? 나는 Vision LLM이라는 시스템에 Gemini를 연결한 건 줄 알았어.
````

**[93] 10-14 13:20**

````text
뭐야. 그럼 결론적으로 Gemini를 한 번 거치고, alias 테이블 맞는지 본 다음, 아니면 NAVER API 이용해서 정보 가져오고 다시 한 번 Gemini를 거치는 시스템이었던거네?
````

**[94] 10-14 13:25**

````text
그러면 Naver 별칭 추출 등록 시스템은 넣어봤어?
````

**[95] 10-14 13:26**

````text
아하. 혹시 편집 거리 및 임베딩도 각각 Task가 나누어진 게 있어?
````

**[96] 10-14 13:29** — pasted Claude Code output omitted

````text
claude code에서 이런 요청사항이 왔는데, 각각 조치방법 알려줘.
````

**[97] 10-14 13:34**

````text
그럼 내 생각에, 편집 거리랑 임베딩 다 추가해서 궁극버전을 한 번 실험해보는게 좋을 듯 하네..
````

**[98] 10-14 13:37**

````text
그러니까 일단 오늘 할 것까지 Task는 일단 다 끝났다는 말이구나. 그럼 그거 먼저 정리부터 좀 해보자. 내가 지금까지 성취한 Task 쭉 보여줄래.
````

**[99] 10-14 13:39**

````text
그래 표를 Completed로 바꾸고 발표할 자료 한 번 만들어보자.
````

**[100] 10-14**

````text
Q: 발표 자료는 어디에 쓰는 거야?
A: 오늘 진행하는 회의. 14일에 회의하기로 했어.

Q: 자료 언어는?
A: 한국어

Q: 어떤 형식으로 만들까?
A: Claude Slides (Recommended)
````

**[101] 10-14 14:50**

````text
그러면 내가 못 잡은 오타들이 있었다는 거네..
````

**[102] 10-14 15:44**

````text
그래. 검수까지는 이해되고, 혹시 s2, s2B, s3는 각각 어떻게 이어지고 있는거야?
````

**[103] 10-14 15:47**

````text
이해 됐어. 그럼 이제 실험에 대해서. 지상진실 DB에 존재하는 술을 다 넣고 실험은 돌려본건가?
````

**[104] 10-14 15:48**

````text
그러면 정답이 있엇는데도 정답을 못 찾았다는거니 일련의 실험에서?
````

**[105] 10-14 15:48**

````text
LLM 판정은 아직 실행하는 TASK가 아니라고?
````

**[106] 10-14 15:50**

````text
그러면 매칭하는데 LLM을 한 겹 씌워서 실험을 해보면 제일 좋을 거 같은데. 그러면 개선이 상당히 크게 될 것 같아. 지금까지의 결과를 바탕으로, 추출 다시 고치고 매칭에 LLM까지 넣어서 최종 파이프라인을 점검해보면 어때?
````

**[107] 10-14 15:51**

````text
어. 수이와 오드바가 각각 추가되었어.
````

**[108] 10-14 15:53**

````text
최종 점검용 바 잠금은 일단 아예 하지 말자. 어차피 CLAUDE CODE는 이런게 있는지 정보를 몰라. 매칭 LLM은 혹시 우리의 추출 기록들 중 어떤 기록을 가지고 하는거니?
````

**[109] 10-14 15:54**

````text
아하. 그러면 이제 우리가 다음 단계로 스텝 업 하는거니까, 라벨 V1.1을 만드는 작업을 먼저->그다음 LLM 매칭을 가보자.
````

**[110] 10-14 15:56**

````text
flash lite 3.5가 185회, flash lite 3.1이 365회 남았어. 이 정도면 괜찮겠지?
````

**[111] 10-14 15:58**

````text
오늘 남은 일일 한도.
````

**[112] 10-14 16:00**

````text
그럼 작동하는 동안 CLOVA 입력으로 돌아가보자. CLOVA OCR의 장점과 단점을 한 번 확인해줘.
````

**[113] 10-14 16:03**

````text
그럼 현재 우리가 추가로 해야될 것은, 추출 부분에서 입력을 하이브리드로 넣어서 체크해 보는 것, 매칭에 LLM을 추가하는 것, 최종 파이프라인을 새로 들어온 데이터 두 가지로 실험해 보는 것 맞나?
````

**[114] 10-14 16:17**

````text
혹시 P11 추출 벤치마크가 의미하는 것은 뭐야?
````

**[115] 10-14 16:17**

````text
val은 혹시 뭐니?
````

**[116] 10-14 16:18**

````text
P17 네이버 후보 프로토타입은 결국 뭘 찾은거지? 10개로 실험해봤는데 50%는 추가 별칭을 확보했다?
````

**[117] 10-14 16:19**

````text
P18 중복/출처 위험 평가는 뭘 한거지?
````

**[118] 10-14 16:21**

````text
좋아. 그럼 내 생각에, 가장 먼저 해봐야할 테스트는 추출 부문에서 OCR 결과를 입력으로 LLM을 돌리는 거야. 어떻게 생각해? 추출이 아직 완벽하지 못하니까.
````

**[119] 10-14 16:21**

````text
이해가 되었어. 일단 라벨 갱신 끝났거든. 매칭부터 시작하자.
````

**[120] 10-14 16:23**

````text
그래서 혹시 틀렸더라도 추후 DB를 보완하면 갱신될 여지가 있는 상태인지 확인해보겠다는 거구나. 좋아. 일단 LLM호출량은 초기화되지 않았는데, 그거 감안해도 그냥 진행하면 되겠지?
````

**[121] 10-14 16:29**

````text
그러면 업데이트한 DB는, 이전처럼 alias 처리까지 다 돌리고 할 건 아니지?
````

**[122] 10-14 16:29** — pasted Claude Code output omitted

````text
클로드 코드 답변이야.
````

**[123] 10-14 16:31**

````text
Naver 후보를 구하는 프로토타입은 어떤 식으로 설계되어 있어? 정보를 뽑아와서 LLM이 뽑아내게 하는건가?
````

**[124] 10-14 16:32**

````text
한글 브랜드명을 카탈로그에서 가져온다는 게 무슨 말인지 잘 모르겠어.
````

**[125] 10-14 16:33**

````text
아하. 그럼 이거 DB를 아직 구축을 안 한거야? 그러니까 이름만 적고 병입사를 비워둔 상태인건가?
````

**[126] 10-14 16:35**

````text
그렇군. 그럼 현재 매칭도 DB에 우리가 꾸며넣은 미라보/Beck/포레스트 술을 가지고 하는거지?
````

**[127] 10-14 16:37**

````text
이해가 되는군. 진짜 최악 상황의 DB인 것이네. 5개의 모든 주류를 습득하는 등 DB 규모를 키우기만 하면 이것도 크게 개선될 수 있어보이는구나.
````

**[128] 10-14 16:40**

````text
DB가 커지면 비슷한 상품이 늘어난다는 건, 같은 제품을 두 번 넣는다는 말이 아니라, 에디션들이 많아지면서 점점 잘못 판정할 확률이 증가한다는 말인거지?
````

**[129] 10-14 16:41** — pasted Claude Code output omitted

````text
C0와 C1이 각각 뭐니?
````

**[130] 10-14 16:45**

````text
생각해보니까, OCR이 반드시 필요한게, 확인하고 메뉴 이름 넣어달라고 할 때 그 부위 사진이 있어야 오해가 없을 것 같다는 생각이드네
````

**[131] 10-14 16:46** — pasted Claude Code output omitted

````text
일단 claude code 결과부터 보자.
````

**[132] 10-14 16:53** — pasted Claude Code output omitted

````text
더 좋아진거니? 수정 1회차 결과야.
````

**[133] 10-14 16:58**

````text
실험결과 나오기 전에, 해울의 이 채팅에 따라 computer use로 한 번 봐줘. wiki의 test documentation의 1, 3.1부분을 작성했습니다
앞으로 작성할 테스트케이스의 포맷 정의가 핵심이고, 
TBD는 나중에 결정되면 채워주시면 됩니다
````

**[134] 10-14 17:00**

````text
CI가 뭔데?
````

**[135] 10-14 17:11**

````text
안 그래도 슬라이드를 재구성하고자 하는 마음이 있어. 모든 실험을 적을 필요는 없고, 팀원의 입장에서 궁금한 건 그래서 최종적으로 네가 설계한 파이프라인이 무엇이며 결과가 어떠한지, 무엇을 논의하고 싶은지 일것 같아. 일단 내용을 구성하고 그 다음 ppt를 다시 만들어봦.
````

**[136] 10-14 17:13**

````text
생각해보니까 CLOVA로 이미지 정보 넣어서 실험은 아직 안 한거구나. 신기하게도 Google AI Studio 토큰 usage 변화가 없어.
````

**[137] 10-14 17:14**

````text
아하. 그건 아니야. 이것 하나밖에 없어서. 그럼 내 생각에 정보추가한 매칭 실험까지 빠르게 돌리고 최종 정리하는 게 제일 좋을 것 같은데.
````

**[138] 10-14 17:21**

````text
4번 결과에 대해서, 문제가 있던 41줄 중 대부분이 미라보야?
````

**[139] 10-14 17:25**

````text
그러네. 그럼 대부분 미라보가 문제인 거 추가해야할 것 같고, 5번은 빼버리고, 로컬 LLM 검토 결과를 추가해야하겠고, 6번 아직 남은 거셍 있던 처리 시간은 4번 겨로가로 가야 할 것 같고, DB를 언제 만드는지 추가해주어야 할 것 같아(NAVER랑 같이 하기로 했으니 PASS). 7번 오늘 정할 것에는, DB는 내가 만들어 주기로 했으니까 해울은 빼고, 업주 부담을 위해 우리가 나눈 케이스를 보여주고, 각 상황 별로 표준 구현을 확인해 보는 것이 좋아보여. 그리고 test documentation 파일 피드백도.
````

**[140] 10-14 17:35**

````text
가격 98% 정확이면 8개는 잘못 고른 거잖아. 이건 그럼 감지가 되기 어려워보이는데 그냥 입력이 되는건가?
````

**[141] 10-14 17:39**

````text
아니. 그 2%가 오로지 밀림 뿐이라는 것만 적어주면 될 것 같아. 그러면 바로 ppt 제작해보자.
````

**[142] 10-14 18:35**

````text
회의 끝. 일단 Task 다 완료부터 칠까?
````

**[143] 10-14 18:37**

````text
Human Hour에 전반적으로 0.5씩 더해서 하면 될 것 같아.
````

**[144] 10-14 18:51**

````text
잠깐만. 원격에 PUSH하는 것도 BRANCH에만 PUSH한다는 뜻인거지?
````

### P12 CLOVA OCR comparison — Claude Code `b69e1196` (10-14)

**[145] 10-14 13:18**

````text
P12 (I2): CLOVA OCR 능력 확인. P11 E1 코드(score.py `--labels`, test 사진, photo_map)가 있는 브랜치를 `git log`로 찾아서 그 위에 `i2-p12-clova`를 새로 만들 것.
원칙

* 키는 레포 `.env`의 `CLOVA_OCR_INVOKE_URL`, `CLOVA_OCR_SECRET`에서만 읽음. 로그나 결과 파일에 키를 남기지 말 것
* 파싱 프롬프트는 val 사진에서만 수정함. test는 프롬프트를 동결하고 커밋한 뒤 한 번만 실행
* 시작 전에 `ai/docs/p12_plan.md`에 아래 지표와 판정 규칙을 먼저 적고 커밋할 것 (사전 등록)

구현 (`ai/ocr/`)

1. `clova.py`: CLOVA General OCR 호출(V2 형식, 헤더 `X-OCR-SECRET`, 이미지 base64). 응답 원본 JSON을 캐시(`<data_dir>/ocr_cache/`, gitignore 대상). 사진별 지연 시간 기록. 문서에 표 인식 옵션이 있으면 켜고 끈 두 버전을 모두 저장
2. `lines.py`: field의 `inferText`, `boundingPoly`, `lineBreak`로 줄 단위 텍스트와 좌표를 복원
3. `recall.py` (1단계): 정답 라벨 대비 이름 재현율(완전 일치 / 근사 일치), 가격 재현율을 바별, 사진별로 계산
4. `parse.py` (2단계): 줄 텍스트와 좌표를 텍스트 LLM(E1과 같은 flash-lite)에 주고 E1과 같은 항목 JSON 스키마로 출력. 프롬프트는 `ocr_parse_prompt_v1.md`로 분리. 결과를 score.py로 채점
5. (선택) `hybrid`: 사진과 OCR 줄 텍스트를 같이 Gemini Vision에 주는 조건. 2단계가 끝난 뒤에 진행
6. 응답 픽스처 기반 단위 테스트를 작성. 실제 API 테스트는 키가 있을 때만 실행

실행 순서

1. val 사진 전체를 OCR한 뒤 1단계 재현율을 보고
2. val에서 2단계 파싱 프롬프트를 다듬음 (수정 이력은 `ai_usage_log.md`에 기록)
3. 프롬프트를 동결하고 커밋 → test 14장에서 1·2단계를 각 1회 실행 (LLM 파싱은 E1처럼 3회 반복)
4. 특정 사례 확인: 크라이넬리시 오독 사진, Beck_04 가격 줄 밀림이 2단계에서 어떻게 나오는지

보고 형식 (`ai/runs/<날짜>_p12_clova/`)

* 표 하나에 E1(Vision LLM) / CLOVA 읽기 상한 / CLOVA+LLM / (하이브리드)의 정답률, 바별 수치, 사진당 지연, 호출 수를 정리
* 위 두 사례의 결과
* CLOVA가 틀리게 읽은 이름 전체 목록 (손글씨, 2단 메뉴, 영문 섞인 줄 등 유형별로 묶어서)
* DB와 카탈로그는 건드리지 말고, PR은 만들지 말 것
````

**[146] 10-14 13:33**

````text
진행해. 두 가지 추가: (1) CLOVA는 동시 호출이 제한되니까 사진을 순차로 1장씩 호출할 것. (2) 이미지 장축이 8,000px 이상이면 줄여서 보낼 것.
````

**[147] 10-14 13:35**

````text
넣었어.
````

**[148] 10-14 13:48**

````text
바꿨어. 절차가 더 있었네. 다시 한 번 해볼래?
````

**[149] 10-14 13:53**

````text
표 추출 켜 놨어. 진행하자.
````

**[150] 10-14 13:55**

````text
진행해. val 27회 돌려줘.
````

**[151] 10-14 14:22**

````text
진행해. test 돌려줘.
````

### Label v1.1 (printed spelling) and rescoring — Claude Code `7d0fd72e` (10-14)

**[152] 10-14 15:55**

````text
L1: 라벨 v1.1 (메뉴판 인쇄 표기대로) + 재채점. 로컬의 P12 브랜치 위에서 `i2-labels-v1-1`을 만들 것. P12 브랜치에 `i2-p22-matching-eval` 커밋이 없으면 먼저 merge.
원칙

* `eval/labels_heldout_v1.json`과 `eval/labels_v1.json`은 수정하지 않음. 새 파일 `*_v1_1.json`을 만듦. 항목 id, 가격, unit, 순서는 그대로 두고 `raw_name`만 고침
* 기준은 하나: 메뉴판에 인쇄된 그대로. 표준 표기로 고치지 않음. 인쇄가 오타여도 인쇄를 따름
* API 호출 0회. CLOVA 캐시와 기존 실행 결과만 사용

1단계: 수정안과 검토 페이지 (여기서 멈춤)

1. P12 리포트의 B(라벨이 인쇄와 다름, 41개)와 C(백틱 → 아포스트로피, 5개)를 수정안으로 만듦. A(CLOVA 오독)는 라벨이 맞으니 손대지 않음. D(판독 불확실 3개)는 수정하지 말고 검토 항목으로만 올림
2. val 라벨도 같은 방식으로 점검: CLOVA 줄과 `labels_v1.json`을 대조해 B·C 유형 후보를 찾고, 수정안에 포함하되 val이라고 표시
3. 검토 페이지 `review/labels_v1_1.html`: 수정안을 패턴별로 묶어 보여줌(예: "스트렝스 → 스트랭스, 28개"). 패턴마다 해당 줄 사진 크롭을 사진별로 1장 이상, 기존 표기, 새 표기, CLOVA 원문을 나란히. D 3개는 크롭과 함께 "진우 판독 필요"로 따로
4. 여기서 멈추고 진우에게 검토 페이지를 줄 것. 승인 전에는 v1.1 파일을 커밋하지 않음

2단계: 승인 후

1. 승인된 수정만 반영해 `eval/labels_heldout_v1_1.json`, `eval/labels_v1_1.json` 작성. `eval/labels_changelog.md`에 사진, 항목 id, 이전, 이후, 근거(인쇄 확인, 승인자 박진우)를 기록
2. `match_gold_v1.json`이 `raw_name` 텍스트에 의존하는지 확인. 의존하면 v1.1 기준으로 다시 생성하고, 상품 연결이 v1과 한 줄도 다르지 않은지 검증
3. 재채점 (기존 출력 그대로, 라벨만 v1.1):
   * 추출: E1 val·test(P11), CLOVA+LLM test(P12)
   * 매칭: P22 동결 설정(M0, S1+S2, S1~S3 × C0·C1)을 v1.1 이름 입력으로
4. `ai/runs/<날짜>_labels_v1_1_rescore.md`: v1과 v1.1 숫자를 나란히. 기존 리포트는 고치지 않음. 바뀐 숫자마다 어떤 수정 때문인지 한 줄씩

재발 방지 도구: `ai/eval/label_ocr_check.py` — 라벨 파일과 CLOVA 캐시를 받아 표기가 다른 줄만 뽑아 검토 페이지로 만드는 스크립트. 앞으로 새 바 라벨링 때 검수 전에 돌리는 용도. `labeling_guideline_v2.2.md`에 "검수 전 OCR 대조" 절차를 v2.3으로 추가
PR은 만들지 말 것.
````

**[153] 10-14 16:10**

````text
퀸타가 맞음.
백틱이 맞다고봄.

미아기쿄 싱글몰트
12년 셰리캐스크 셀렉트
시그니처 시리즈
퀀타루반


다 이해했니?
````

**[154] 10-14 16:10**

````text
엠버스 맞아. 파일 버전 문자열은 무슨 뜻이야?
````

**[155] 10-14 16:11**

````text
이건 오타를 고친거니까, 그냥 가는게 낫지 않을까 싶네
````

### M3 matching LLM layer — Claude Code `b0e8eeb3` (10-14)

**[156] 10-14 16:24**

````text
M3 (I2): 매칭 LLM 층, dev 개발 후 확인 1회. 로컬 `i2-labels-v1-1` 위에서 `i2-m3-llm-match`를 만들 것. `i2-p17-naver`의 `ai/naver/judge.py`, `judge_prompt_v1.md`는 참고용으로 가져와도 됨. 운영 매칭(`resolve_product`), 메뉴 등록·게시 코드, 카탈로그 시드는 건드리지 않음.
입력과 데이터

* 메뉴 줄 이름: `eval/labels_v1_1.json`(val), `eval/labels_heldout_v1_1.json`(Beck·미라보·포레스트)
* 정답: v1.1 기준 `match_gold_v1`. 하네스는 `ai/eval/match_eval.py`에 단계만 추가
* 조정은 dev(val + Beck)에서만. 미라보·포레스트는 동결 후 확인 1회

원칙 (실행 전에 `eval_plan.md`에 “M3 사전 등록” 절로 적고 커밋)

1. LLM은 S1~S3가 exact로 확정하지 못한 줄에만 씀
2. LLM이 만든 결과는 절대 exact가 아님. 후보 1개면 "확인 권장", 여러 개면 ambiguous. 자동 확정 기준은 P29에서 정함
3. 거부권: 병입사 누락(bottler_missing), 연수 불일치, 다른 상품으로 확정된 표기. 걸리면 LLM 결과를 버리고 evidence에 규칙 이름을 남김
4. 모델은 `gemini-3.1-flash-lite`로 고정, thinking low. 추출용 3.5 한도는 쓰지 않음
5. 실행 1회당 LLM 호출 200회를 넘으면 멈추고 보고. 응답은 (모델, 프롬프트 해시, 입력) 기준으로 캐시. 재채점은 캐시로만

M3a: 번역 후 규칙

* 사진 1장당 1회 호출. 그 사진의 줄을 순서대로 모두 주고, 대상 줄(확정 못 한 줄)만 표시. 위쪽 병입사·브랜드 제목을 문맥으로 쓰게 함
* 대상 줄마다 출력: `{bottler_en|null, distillery_en|null, brand_en|null, age|null, edition_tokens_en[], kind: whisky|non_whisky|unclear}`
* 이 번역으로 (1) 영문 이름을 만들어 S1~S3를 다시 돌리고, (2) 토큰 일치 후보를 찾음: 상품 영문 표준명의 핵심 토큰(일반 단어 제외)이 번역에 모두 있고 연수가 같으면 후보. 둘 다 원칙 2·3 적용
* 번역은 카탈로그와 무관하므로 C0·C1에 같은 결과를 씀

M3b: 후보 중 고르기 (M3a로도 후보가 안 나온 줄만)

* M3a 번역의 병입사·증류소·브랜드로 같은 계열 상품 목록을 뽑아(상품당 영문 표준명, 연수, 에디션) "이 중 하나 / 목록에 없음 / 모름"을 고르게 함. 목록이 비면 호출하지 않고 기록
* 줄 단위 호출이니 dev에서만 돌리고 호출 수를 따로 보고

채택 기준 (사전 등록)

* dev C1에서 M3a가 S1~S3 대비 (c) 직접 등록 줄을 줄이고, LLM이 낸 확인 권장의 정답 비율이 0.95 이상이면 M3a 채택
* "확인 권장을 전부 수락했을 때 틀리는 줄"을 false merge 후보로 세고, dev에서 0.02 이하일 것
* M3b는 M3a 위에 더해서 같은 기준으로 판정

지표 (기존 match_eval 표에 열 추가, C0·C1 각각)

* 알려진 상품 Top-1(exact 기준. LLM은 exact를 안 만드니 변하지 않아야 정상)
* 업주 부담 (a) 확인 (b) 선택 (c) 직접 등록 (d) 오답 후보, 사진당 (b)+(c)+(d)
* LLM 확인 권장 수, 그중 정답 수와 비율
* (c) → (a)·(b)로 올라온 줄 수와 그중 정답 수
* 거부권이 막은 줄 전체 (번역, 후보, 규칙, 정답)
* 호출 수, 평균 지연, 입력·출력 토큰

순서

1. 사전 등록 커밋 → dev에서 M3a 조정(프롬프트 수정 이력은 `ai_usage_log.md`) → M3b 추가
2. 프롬프트·규칙 동결 커밋 → 미라보·포레스트에서 1회 실행, 동결 커밋 해시 기록
3. `ai/runs/<날짜>_m3/README.md`: S1~S3 / M3a / M3a+M3b 비교표(dev, 확인), 채택 판정, LLM이 틀린 줄 전체 목록, 번역이 틀린 사례 유형별 정리

PR은 만들지 말 것.
````

**[157] 10-14 16:26**

````text
혹시 아까 오타 고쳤던 그 json이 match_gold_v1_1.json맞아? 보강할 실험이라 추가해도 괜찮을 거 같아. test 평가에 이미 한 번 썼어도 사용해도 좋을 것 같아
````

**[158] 10-14 16:30**

````text
1, 3, 4, 7은 그대로. 세 가지만 바꾸고 커밋해.

* 6: 정밀도(≥0.95)와 (c) 감소는 dev C1로 판정. "확인 권장 수락 시 오답률 ≤ 0.02"는 dev C0와 C1 둘 다 만족해야 채택. C0가 false merge 시험이라 안전 기준은 거기서도 봐야 함.
* 5: S1~S3 후보를 대체하지 말고 합침. LLM 선택을 1순위로, S1~S3 후보는 유지. 확인 권장(후보 1개)은 S1~S3 후보가 없었거나 LLM 선택이 S1~S3 후보 안에 있을 때만. 지금의 대체 방식은 비교용으로 같은 표에 숫자만 보고.
* 2: 병입사 목록은 P17이 쓴 독립병입/정규품 구분과 같은 기준으로 만들 것. `match_gold`에서 독립병입인 상품의 병입사 중 목록에 없는 게 있으면 전부 나열하고 목록에 추가. 최종 목록과 근거를 사전 등록 절에 적을 것.
* 추가: 보고서에서 확인 권장을 "규칙이 낸 것"과 “LLM이 낸 것”으로 나눠서 정답 비율을 따로 보여줄 것.
````

**[159] 10-14 16:42**

````text
진행해. dev 전체 M3a 돌리고, 문제 사례를 유형별로 다 모아서 보고해 줘. 프롬프트·조립 수정은 그다음 한 번에 하자. 수정 후보는 세 가지: (1) 번역 이름 재조회 시 흔한 단어(“cask” 등)를 에디션 일치에서 빼고, 에디션 토큰이 하나라도 안 맞는 후보는 버림 (2) 약어는 그대로 두고 expansions 칸을 따로 받아 후보 검색에만 사용 (3) 라인업 이름이면 소유 브랜드를 brand_en에. 수정은 최대 2회까지만 하고, 각 수정 전후 dev 숫자를 표로 남겨줘.
````

**[160] 10-14 16:48**

````text
결과 해석부터 하면, C1은 기대대로 잘 됐고 C0에서 우리가 걱정하던 위험이 정확히 나왔어.

* C1: 직접 등록 10 → 6, LLM 확인 권장 8/8 정답. 번역이 한글·영문 간극을 메운다는 게 확인됐어
* C0: LLM 확인 권장 4/7. 틀린 3개가 전부 같은 패턴이야. 메뉴에는 "Cask Strength", "Quarter Cask"처럼 에디션이 적혀 있는데, DB에 그 에디션이 없으니 에디션 없는 형제 상품에 붙인 거야. 정확히 false merge의 전형이고, 지금 0.017로 기준선에 붙어 있는 이유야

다행히 원인이 하나라서 고치기 쉬워. 세 질문에 대한 답이야.
1. 적용해. 다만 거부권으로 올리자.
"메뉴 줄에 있는 에디션 토큰이 후보에 하나라도 없으면 그 후보는 버린다"를 토큰 규칙만이 아니라 LLM 경로의 모든 후보에 거는 네 번째 거부권(`edition_mismatch`)으로 만들자. 유형 A 3개, B, C가 전부 이 규칙 하나로 정리돼. 사전 등록 규칙을 엄격하게 바꾸는 거라 승인할게. 느슨하게 바꾸는 거였으면 안 됐겠지만, 엄격하게 바꾸는 건 결과를 보고 해도 기준을 유리하게 만드는 게 아니야.
2. 목록은 그대로 OK.
cask를 빼도 "Cask Strength"는 "strength", "Quarter Cask"는 "quarter"가 남아서 구분이 유지돼. 다만 이 단어들은 일치 근거로도 안 쓰고, 불일치 근거로도 안 쓰는 완전 중립으로 처리해야 해.
3. 이건 다르게 하자. 검사에서 빼면 위험해.
"발베니 18년 PX"에서 PX를 검사에서 빼면, C0처럼 DB에 18 PX가 없고 18 기본만 있을 때 기본 18에 확인 권장이 붙어. 유형 A와 똑같은 false merge야. 짧은 토큰을 S2에서 뺀 이유는 부분 문자열로 잘못 걸리기 때문이었으니(단어 안에 "dr"가 들어간 경우), 빼는 대신 단어 단위 완전 일치로 검사하자.

* 후보의 에디션이나 별칭에 "PX"가 단어로 있으면 맞음
* 없으면 그 후보는 확인 권장 불가. 후보 목록에는 남겨서 업주가 고르게
* expansions가 있으면 그것도 단어 단위로 검사

이렇게 하면 정답 상품에 PX가 있는 한 발베니 18 PX도 안 떨어져.
하나 더: C0의 LLM 확인 권장 정밀도는 사전 등록 기준(C1에서만 판정)에 없지만, 보고서 맨 위에 계속 같이 보고해 달라고 하자. 기준을 지금 바꾸진 않되, 이 숫자가 회복됐는지가 수정의 진짜 성공 여부야.
Claude Code에 이렇게 보내면 돼.
세 가지 답:

1. 적용. 단, 토큰 규칙만이 아니라 LLM 경로(재조회·토큰 규칙·합치기)의 모든 후보에 거는 거부권 `edition_mismatch`로 추가: 메뉴 줄 번역의 에디션 토큰(흔한 단어 제외)이 후보의 에디션명·별칭에 하나라도 없으면 그 후보를 버림. 사전 등록 절에 "r0 결과를 보고 엄격 방향으로 추가"라고 이유와 함께 기록.
2. 목록 OK. 흔한 단어는 일치 근거로도 불일치 근거로도 쓰지 않는 중립으로 처리.
3. 검사에서 빼지 말고 단어 단위 완전 일치로 검사(대소문자 무시, 부분 문자열 금지). 짧은 토큰이 후보에 없으면 그 후보는 확인 권장 불가, 목록에는 남김. expansions도 같은 방식으로 검사.

그리고 E(라인업)는 프롬프트 v2에 "라인업·하위 브랜드면 소유 브랜드를 brand_en에, 라인 이름은 에디션 토큰에. 모르면 null" 추가. 보고서에는 C0 LLM 확인 권장 정밀도를 판정 기준과 별도로 맨 위에 계속 표시해 줘. 수정 1회차 넣고 dev 다시 돌려.
````

**[161] 10-14 16:54**

````text
2회차 진행. 프롬프트만 세 가지 고치고(예시는 eval에 없는 단어로), M3b를 붙여서 r2를 돌려.

* 되돌림 규칙 (지금 사전 등록에 기록): r2에서 LLM 확인 권장 오답이 1개라도 생기거나 C0·C1 수락 시 오답률이 0을 넘으면, 프롬프트는 v2(r1)로 되돌리고 M3b만 붙인 버전을 최종으로 함.
* Machrie Moor가 이번에도 안 고쳐지면 더 손대지 말고 한계로 기록.
* 동결 전 필수: 거부권 4개(bottler_missing 양방향, age_mismatch, alias_of_other, edition_mismatch) 단위 테스트를 eval에 없는 가짜 예시로 작성. 특히 독립병입 ↔ 정규품 양방향이 dev에서 한 번도 발동 안 했으니 반드시 포함. 테스트 통과 후 동결 커밋 → 미라보·포레스트 1회.
* 보고서에 r0 → r1a → r1 → r2 표를 그대로 이어서 남겨줘.
````

### End-to-end check: hybrid extraction and M3a matching — Claude Code `bc82e95b` (10-14)

**[162] 10-14 17:15**

````text
E2E (I2): 하이브리드 추출 → M3a 매칭, 종단 점검. `i2-m3-llm-match` 위에서 `i2-e2e-hybrid`를 만들 것. 라벨은 v1.1.
1. 하이브리드 추출 (`ai/ocr/hybrid.py`)

* 입력: 사진 + CLOVA 줄(캐시 사용, 새 CLOVA 호출 0회, 줄 번호와 좌표 포함)
* 프롬프트: E1 프롬프트 v2 + "글자 철자와 가격 숫자는 OCR 줄을 근거로, 줄 구조와 제목·섹션은 사진을 근거로" + P12 v3의 행 정렬 규칙
* 출력: E1 스키마에 `source_lines: {name: [L..], price: [L..]}` 추가. 업주 검토 화면에서 그 줄을 잘라 보여주는 용도
* 누락 감지: 사진마다 "어느 항목도 가리키지 않은 OCR 줄 중 가격처럼 보이는 줄 수"를 기록. 출력이 끊긴 호출을 잡는 용도
* 모델: `gemini-3.5-flash-lite` thinking medium (E1과 같음). 프롬프트 조정은 val에서만, 최대 1회
* test 14장 1회 → score.py(v1.1)로 채점. 시간이 되면 3회로 늘림

2. 종단 매칭

* 추출 결과 세 가지(E1 test r1, P12 CLOVA+LLM test r1, 하이브리드 test r1)를 각각 S1+S2b+S3 → M3a(동결 커밋 `1ace927`)에 넣음
* 추출 항목을 score.py 짝짓기로 정답 줄에 맞춘 뒤, M3 지표(Top-1, false merge, (a)(b)(c)(d), 수락 시 오답률)를 C0·C1로 계산
* 추가 지표: 짝 없는 추출 항목(지어낸 줄)의 매칭 결과, 놓친 정답 줄 수, 사진당 업주 부담 (a) 따로 / (b)+(c)+(d) 따로
* 라벨 입력 M3a 결과와 같은 표에 나란히 놓아, 추출 때문에 얼마나 떨어지는지 보이게

3. 보고: `ai/runs/<날짜>_e2e/README.md`. 추출 비교표(E1 / CLOVA+LLM / 하이브리드: 정답률, 가격 정확도, Beck_04, 크라이넬리시, 지연), 종단 매칭 표, `source_lines` 정확도(근거 줄이 정답 줄과 맞는 비율), 누락 감지가 잡은 사진. 호출 한도: 3.5는 실행당 80회, 3.1은 실행당 60회 넘으면 멈추고 보고. PR은 만들지 말 것.
````

**[163] 10-14 18:21**

````text
그러면 결과적으로, clova와 llm을 섞으니까 더 좋아진거야?
````

### Push local I2 branches — Claude Code `b3e3122d` (10-14)

**[164] 10-14 18:52**

````text
원격에 없는 로컬 `i2-*` 브랜치만 origin에 push해줘.
- 브랜치마다 이름을 지정해서 `git push -u origin <브랜치>:<브랜치>`로 하나씩 push
- main(및 기본 브랜치)은 push하지 말 것. `--all`, `--force`, `--mirror` 쓰지 말 것
- PR은 만들지 말 것
- 끝나면 push한 브랜치 이름과 각 최신 커밋 해시만 알려줘
````

### Remaining I2 tasks, catalog v2 plan, overnight work orders — Claude chat `5ba52199` (10-14 ~ 10-15)

**[165] 10-14 18:56**

````text
이번 iter에서 나한테 남은 과제 일람해줘.
````

**[166] 10-14 19:08**

````text
아. Naver를 매칭에 LLM을 사용할 때 넣을 추가 정보로 쓰는 건 아예 폐기하기로 한 건가 실험 결과를 검토해서?
````

**[167] 10-14 19:09**

````text
아하. 그리고 로컬 LLM으로 임베딩 설계하는 것도 빠진 것 같네. DB 제작도 그렇고.
````

**[168] 10-14 19:12**

````text
메뉴쪽 임베딩을 실시간으로 만든다는게 무슨 말이야? 그냥 카탈로그 임베딩만 사용하면 문제가 생기는건가?
````

**[169] 10-14 19:14**

````text
아하. 그럼 일단 내비러두고, DB 작업부터 해보고 싶네. 내 생각엔 우리가 테스트에 사용할 5개만 포함한 DB 1개, 최종적으로 적재 요청할 가장 최신본 DB 1개 이렇게 총 2개를 만들면 될 것 같고, 그 전에 선행되어야 할 Task는 Naver API 사용해 DB 뽑아내는 부분일 것 같아.
````

**[170] 10-14 19:16**

````text
그러네. 수이/오드바를 제외한 나머지 5개의 바가 test. 그런데 7개중에 5개만 검수하고 술 뽑았지 나머지 2개는 내가 해야되는 거 아니야?
````

**[171] 10-14 19:31**

````text
상품 등록은 이해가 되는데, 기존에 alias 테이블까지 같이 만들어서 DB를 제공했던 것 같아서, 먼저 그렇게 하는게 좋지 않을까 싶었어.
````

**[172] 10-14 19:33**

````text
좋아. 지시서 써줘.
````

**[173] 10-15 00:24**

````text
다 했어. 혹시 15일에 할 일 뭐뭐 있지? 미리 클라우드 코드를 짜놓고, 자는 동안 다 실행시키고 자고 결과만 확인하는 그림을 구상중이야.
````

**[174] 10-15 00:26**

````text
밤 작업 더 할 것들 있나? 이참에 몰아서 한꺼번에 다 돌려버릴까 싶어
````

**[175] 10-15 00:27**

````text
좋아. 초벌 할 수 있는 거 그냥 다 해버리자. 6시간 정도는 자율 세션 돌 수 있을테니까.
````

### A3 catalog v2 and Sui/Odbi labels — Claude Code `06c3abe5` (10-14 ~ 10-15)

**[176] 10-14 20:43**

````text
A3 (I2): 카탈로그 v2와 수이·오드바 정답 라벨. 최신 AI 브랜치 `i2-e2e-hybrid`에서 새 브랜치 `i2-catalog-v2`를 만들 것. 먼저 `git merge-base --is-ancestor`로 `i2-m3-llm-match`와 `i2-labels-v1-1`이 포함돼 있는지 확인하고, 빠져 있으면 멈추고 보고.
원칙

* 기존 파일은 고치지 않음: `ai/catalog/catalog_v1_draft.json`, `eval/match_gold_v1*.json`, `eval/labels_*v1*.json`, 매처 코드(`backend/app/matching/`, `ai/match_llm/`), 추출 프롬프트. 새 파일만 만듦.
* 수이·오드바 사진으로는 Gemini 추출, 하이브리드 추출, 매칭을 돌리지 말 것. P47(10/17)에서 한 번만 씀. 예외는 라벨 검수용 CLOVA OCR 캐시 하나(가이드라인 v2.3 "검수 전 OCR 대조")뿐.
* 라벨 초벌은 네가 사진을 직접 보고 작성함. 우리 파이프라인 출력을 초벌로 쓰지 말 것.
* 모든 별칭에 출처(`sources`)를 정직하게 달 것. 메뉴를 보고 만든 변형(템플릿 포함)은 그 바 출처.
* id는 기존과 같은 UUIDv5 네임스페이스(`6b1a1f4e-19b0-4c7a-9a7e-b0771e3a0019`, `'<kind>:<key>'`)로 생성.
* 작업 기록은 `ai/runs/ai_usage_log.md`에 이어서 적을 것.

0. 동결 기록 (`ai/docs/p47_plan.md` 새로 작성, 먼저 커밋)

* P47에 쓸 구성의 커밋 해시를 적음: 매처(S1+S2b+S3), M3a(translate prompt v3), 하이브리드 추출 프롬프트 v1.
* "이 커밋 이후 수이·오드바를 보고 바꾼 규칙·프롬프트는 P47 결과에 쓰지 않는다"를 명시.
* 지표는 eval_plan과 같게 적음: 추출(이름, 가격), 알려진 상품 Top-1, false merge 비율, 사진당 업주가 볼 줄 수, 지연.

1. 카탈로그 v2 핵심 (`ai/catalog/build_catalog_v2.py` → `ai/catalog/catalog_v2_draft.json`)

* 시작점: `catalog_v1_draft` 전체.
* `eval/match_gold_v1_1.json`의 `new_products` 337개를 상품으로 등록. 브랜드가 없으면 브랜드도 새로 만듦.
* 별칭:
   * 표준 영문명 → `standard`
   * 각 바 라벨(`labels_heldout_v1_1`, Beck 포함)에서 그 상품으로 연결된 메뉴 표기 → `menu:<바>`
   * `match_gold_test_draft.py`의 `POST_TEST_ALIASES` → `menu:미라보`
* 상품에도 `sources`와 `first_seen`(바)을 추가함. 평가 전용 필드로, 적재기는 무시. README에 명시할 것.
* 카탈로그 규칙을 지킬 것: 독립병입은 병입사가 브랜드, 공식 연수가 있으면 `age_years`, 비위스키(코냑 등)는 제외.
* `unknown`, `both:`, `non_whisky` 줄은 상품을 만들지 않음.

2. 수이·오드바 정답 라벨

* 사진 위치를 `BOTTLEMAP_DATA_DIR` 아래에서 찾아 보고. 못 찾으면 멈출 것.
* 1층: 가이드라인 v2.3, 라벨 v1.1 규칙(메뉴판 인쇄 표기 그대로) → `eval/labels_final_v1.json`
* `ai/eval/label_ocr_check.py`로 OCR 대조표 생성
* 2층: 줄마다 카탈로그 v2 상품 key / `new:<key>` / `both:` / `unknown` / `non_whisky` → `eval/match_gold_final_v1.json` (split `"final": ["수이", "오드바"]`)
* 애매한 연결(연수·에디션·병입사·리뉴얼명)은 따로 목록으로 뽑을 것.
* ⏸ 멈추고 보고: 1층 전체, OCR 불일치, 2층 애매한 연결 목록을 박진우가 검수함. 검수 반영 전에는 3단계로 넘어가지 말 것.

3. 수이·오드바 반영

* `new:` 상품을 카탈로그 v2에 추가. 상품 `sources`는 `menu:수이` / `menu:오드바`.
* 그 바에서 본 표기를 별칭으로 추가(`menu:<바>`). 이미 있는 별칭이면 출처만 리스트에 추가.

4. 검증 (`ai/catalog/check_catalog_v2.py`, 결과는 README에)

* 백엔드 공통 정규화 함수로 정규화했을 때 서로 다른 상품이 같은 별칭을 공유하는 경우 0건. 있으면 목록으로 보고하고 임의로 고치지 말 것.
* 같은 상품 안의 정규화 중복 건수(적재 시 skip 대상)
* FK 무결성, id 재생성 시 동일성
* 출처별 별칭 수, 바별 상품 수

5. 스냅샷 두 개 (`ai/catalog/export_snapshot.py`)

* `catalog_v2_service.json`: 전체. 백엔드 적재 요청용. `catalog_v1_draft`와 같은 형식이라 기존 README 매핑 그대로.
* `catalog_v2_eval_5bars.json`: 수이·오드바 상품은 남기되, 출처가 `menu:수이`·`menu:오드바`뿐인 별칭은 제거. 다른 출처가 함께 있는 별칭은 남김. 정답이 항상 DB에 있게 하는 C1 방식.
* `--drop-products` 옵션: 수이·오드바에서만 나온 상품까지 빼는 버전(새 상품 판정 테스트용). 기본값은 끔.
* 바 정보도 함께: `bars_v2.json`에 5곳 추가. 주소·좌표·`kakao_place_id`는 카카오맵에서 확인하고, 확인 못 한 칸은 null과 TODO로 둘 것.

보고: 단계별 상품·별칭 수, 4번 검증 결과, 2번 검수 목록, 막힌 점. push는 단계별 커밋 후 브랜치로만 하고, main에는 PR로.
````

**[177] 10-14 20:59**

````text
사진 eval_photos_final에 넣었어, PHOTO_SETS 등록 괜찮아. 조회해서 값도 넣는게 맞을듯.
````

**[178] 10-14 21:57**

````text
'셰리'가 맞아. held-out menu 별칭이라는게 혹시 뭐야?
````

**[179] 10-14 22:02**

````text
우리 목표는 alias에서 최대한 걸러내는 거야. 지금 체크되는 모든 alias를 DB에 넣어서 최대한 걸러내는 게 우리 목표야. 나도 지금대로 유지가 좋아보여
````

**[180] 10-14 22:04**

````text
맥주와 알마냑은 카테고리에 써있어?
````

**[181] 10-14 22:04**

````text
그럼 지금 라벨대로 유지해.
````

**[182] 10-14 22:05**

````text
2층 애매한 연결 44건이 어디있어?
````

**[183] 10-14 22:07**

````text
나머지 건들도 혹시 사진으로 이어서 html 파일로 해줄 수 있나? 나머지 html은 지워도 돼. 다시 처음부터 해야하면 하지 말고
````

**[184] 10-14 22:13**

````text
달모어 17y는 달모어 17이라는게 아예 없었던거지?
````

**[185] 10-14 22:14**

````text
응, 7줄도 검색해서 확인해 줘
````

**[186] 10-14 22:31**

````text
발베니 싱글배럴 찾아보는데, 보통은 12년/15년을 말하고, 가격으로 추정이 가능하다고 이야기하네? 매칭에서는 애매모호 남기고 매칭에서 가격을 이용해 싱글배럴에서 몇 년인지 규명하는게 순서겠지만 이런건 너한테 알려줘야하는건지 아닌건지 궁금해
````

**[187] 10-14 22:32**

````text
그래. 같이 검토해봐.
````

**[188] 10-14 22:35**

````text
인정합니다.
````

**[189] 10-14 22:36**

````text
apple 제외해. 진행.
````

**[190] 10-14 22:41**

````text
일단 브랜치로만 두고, 필요한것만 PR하면 어때? 지금 브랜치에 있는게 모조리 PR해야할 건가?
````

**[191] 10-14 22:43**

````text
그래, 그 세 파일만 PR 만들어서 push해줘. merge는 한 명 승인이 필요했던 거 같고.
````

**[192] 10-14 22:59**

````text
그런데, Knob creek은 왜 그냥 연도 없이 놉 크릭으로만 써있는거야 지상진실 DB에?
````

**[193] 10-14 23:01**

````text
1번으로 두고 P47 이후 할 일에 적어줘
````

**[194] 10-14 23:08**

````text
잠깐만. 재검토하다 보니, 27번 포로지스를 포로지스 버번으로 둔 이유가 있어?
````

**[195] 10-14 23:09**

````text
그럼 유지하자 에반 윌리엄스도 비슷한 맥락이니?
````

**[196] 10-14 23:13**

````text
유지해. 30번 아란 셰리는 아란10 대신에 밑 아란 셰리 사진을 붙여줬어야 했을 것 같은데, 잘못 넣은거지?
````

**[197] 10-14 23:50**

````text
엘드바튼이나 산시바는 왜 unknwon이야?
````

**[198] 10-14 23:54**

````text
응, 고쳐줘
````

**[199] 10-15 00:23**

````text
아냐 거기까진 됐어.
````

### Overnight unattended run (P28, M4, P29, P35, P36) — Claude Code `47fe7a4b` (10-15)

**[200] 10-15 00:29**

````text
야간 자율 작업 (2026-10-15). 박진우가 자는 동안 무인으로 진행함. 질문할 사람이 없으니, 막히면 그 작업을 멈추고 기록한 뒤 다음 작업으로 넘어갈 것. 작업 순서는 아래 번호대로.
공통 원칙

* 작업마다 지정한 base에서 새 브랜치를 만들고, 단계별로 커밋한 뒤 그 브랜치에만 push. main 머지, PR 머지, DB 변경, 백엔드 배포는 금지.
* 데이터 분할 준수:
   * 조정·실험은 dev(위스키복춘, 서로상, Beck)에서만
   * 미라보·포레스트(test)는 실행하지 않음
   * 수이·오드비 사진과 정답은 열지도, 실행하지도 않음 (P47 전용)
* 실험은 먼저 `ai/docs/<작업>_plan.md`에 지표와 판정 규칙을 적고 커밋(사전 등록)한 뒤 실행함.
* Gemini 한도:
   * 호출 수를 작업마다 기록함
   * 429나 `RESOURCE_EXHAUSTED`가 나오면 그 시점부터 Gemini를 쓰는 작업은 모두 중단함. 어디까지 했는지 기록하고 캐시를 남겨서 이어서 할 수 있게 함
   * 우선순위: 1 > 2 > 5
* 키는 레포 `.env`에서만 읽음. 로그와 결과 파일에 남기지 말 것.
* 각 작업이 끝나거나 멈출 때마다 `ai/runs/2026-10-15_overnight.md`에 상태, 브랜치, 커밋, 핵심 숫자, 실패 원인을 추가하고, `ai/runs/ai_usage_log.md`에도 기록함.

1. P28: Naver 후보 정밀도 실행 (base `origin/i2-p17-naver`, 브랜치 `i2-p28-naver-precision`)

* `ai/docs/naver_plan.md`의 P28 등록 그대로 실행함:
   * 코드·프롬프트는 `a22bfee` 기준, 표본은 `eval/naver_sample_v1.json` 40개, 매처 태그는 `catalog_v1_draft` 기준
   * 판정 프롬프트를 고치지 말 것
* 매처 태그를 `catalog_v2_draft`(`origin/i2-catalog-v2`) 기준으로도 계산해 참고 열로 추가함. 대표 숫자는 v1 기준.
* 산출물:
   * `ai/runs/2026-10-15_p28/results.json`
   * 검수표 `review/p28_review.csv`. 열: 상품 표준명, 후보 표기, 매처 태그(v1/v2), LLM 판정, 신뢰도, 근거 title·snippet·URL, 빈 `human_verdict`(same/different/unsure), 빈 `note`
* 정밀도 계산 스크립트 `ai/naver/p28_score.py`도 만들어 둘 것. `human_verdict`를 채우면 바로 돌릴 수 있게. 내용: LLM same의 정밀도, 신뢰도 구간별 오판률, 독립병입/정규품 층별 결과, 95% 상한.

2. M4: Naver 근거 실시간 판정, dev 실험 (base `origin/i2-catalog-v2`, `origin/i2-p17-naver`를 머지해서 시작. 브랜치 `i2-m4-naver-match`)

* 목적: S1+S2b+S3 → M3a 뒤에도 확정되지 않은 줄에 대해, 메뉴 줄 이름과 M3a 번역 영문명으로 Naver를 검색하고 스니펫과 카탈로그 후보를 `judge.py` match 모드에 넣어 판정함. 이렇게 하면 업주 부담이 줄어드는지 잼.
* 규칙:
   * M4 출력은 최대 "확인(confirm)" 상태까지만. 자동 확정(exact) 금지.
   * M3a의 거부권 4개(bottler_missing 양방향, age_mismatch, alias_of_other, edition_mismatch)를 그대로 적용함.
   * 새 상품 생성 금지. 판정 결과는 기존 상품 id / `none` / `new` 중 하나.
* 조건: M3 dev 실험과 같은 카탈로그 조건(C0, C1, `catalog_v1_draft` 기준)으로 비교가 되게 함. M3a 번역은 `ai/runs/2026-10-14_m3/cache`를 재사용함.
* 사전 등록 지표 (`ai/docs/m4_plan.md`):
   * 사진당 업주 부담: (a) 확인 (b) 선택 (c) 직접 등록 (d) 오답 후보
   * (b)+(c) 줄 수의 감소율
   * M4가 "확인"으로 올린 줄 중 오답 비율
   * 지연(Naver + Gemini), 호출 수
* go 조건 (제안값, 진우 확인 전 잠정): dev에서 (b)+(c)가 M3a 대비 20% 이상 줄고, M4 "확인" 오답 비율이 10% 이하이며, exact 단계의 false merge가 늘지 않을 것. 판정은 문서에 "잠정"으로 표시함.
* 프롬프트는 dev에서 최대 2회까지만 고치고, 고친 내역을 모두 기록함. Gemini 호출 상한은 200회.

3. P29 준비: 신뢰도·검토 기준 표 (2번 브랜치에 이어서, API 호출 없음)

* dev 결과(P22 매처, M3a, M4)로 매칭 경로별 정밀도와 줄 수 표를 만듦. 경로는 예를 들어 별칭 정확 일치, S2b, S3 편집거리, M3a 번역, M4 Naver.
* 경로를 등급 A–D로 묶는 정책안을 2~3개 만들고, 정책마다 사진당 업주가 골라야 하는 줄 수(목표 5개 미만)와 그 정책에서의 오답 노출을 시뮬레이션함.
* LLM 신뢰도 점수 구간별 정답률도 같이 적음.
* 산출물 `ai/docs/p29_proposal.md`. 결론은 쓰지 말고 비교표와 각 정책의 trade-off만 적을 것.

4. P35: 하이브리드 추출을 백엔드에 옵션으로 연결 (base `origin/i2-catalog-v2`, 브랜치 `i2-p35-hybrid-backend`)

* `backend/app/adapters/`에 하이브리드 추출 어댑터를 추가함. 내용은 CLOVA OCR 호출 + `ai/ocr/hybrid.py`의 동결 프롬프트 v1.
* 환경변수(예: `EXTRACTION_MODE=gemini|hybrid`)로 선택하고, 기본값은 현재 동작(gemini) 그대로.
* 추출 결과에 OCR 줄 좌표(bbox)를 같이 저장함. 나중에 업주 확인 화면에서 메뉴 줄 사진을 잘라 보여주기 위한 것. 스키마 변경이 필요하면 코드에 넣지 말고 `ai/docs/p35_backend_notes.md`에 제안으로만 적을 것 (해울 영역).
* 테스트는 CLOVA·Gemini 응답 fixture를 쓰는 mock만. 실제 API 호출 금지.
* CLOVA 실패 시에는 기존 Gemini 단독 추출로 fallback하고 로그를 남김.
* 기존 백엔드 테스트를 전부 통과해야 함. 실패하면 원인을 기록하고 멈출 것.
* push만 하고 PR 초안 설명을 `ai/docs/p35_backend_notes.md`에 적어둘 것. PR은 만들지 말 것.

5. P36 준비: 카탈로그 v2 전체 Naver 별칭 후보 대기열 (1번 브랜치에서 새 브랜치 `i2-p36-naver-queue`. `origin/i2-catalog-v2`를 머지)

* 대상: `catalog_v2_service.json`의 모든 상품. 단, P28 표본 40개는 1번 결과를 재사용함.
* 1단계(Naver만): 후보 수집과 추출, 매처 태그를 `catalog_v2_service` 기준으로. Naver API는 초당 4회 이하, 캐시 사용, 하루 25,000회 안에서.
* 자동 제외 규칙(LLM 없이 규칙으로):
   * `other_product`로 확정되는 후보
   * 병입사가 빠진 독립병입 후보
   * 연수가 다른 후보
   * 이미 있는 별칭과 정규화 결과가 같은 후보
* 2단계: 1, 2번 이후 Gemini 한도가 남아 있을 때만 남은 후보에 판정을 붙임. 못 한 상품은 `pending_judge`로 표시함.
* 산출물: `review/p36_alias_queue.csv`. 열: 상품, 후보, 출처(`naver:<endpoint>`), 근거, 매처 태그, 제외 사유, LLM 판정, 빈 `human_decision`.
* 카탈로그와 DB에는 아무것도 넣지 말 것.

6. 문서 초안 (API 호출 없음, 브랜치 `i2-docs-ai-results`, base `origin/i2-catalog-v2`)

* 실험 원장 `ai/docs/results_ledger.md`: 지금까지의 실험(P14/I1, P11, P12 CLOVA, E2E 하이브리드, P22, M3, 오늘 밤 P28·M4)을 한 표로 정리함. 열: 날짜, 커밋, 데이터 분할(dev/test), 표본 수, 핵심 지표, 결론, 원본 run 경로. 숫자는 각 run README와 JSON에서만 옮기고, 새로 계산하거나 반올림을 바꾸지 말 것.
* Testing documentation AI 영역 초안 `ai/docs/testing_doc_ai_draft.md`: 평가 방법(분할, 사전 등록, 지표 정의, 단위 테스트 목록과 실행 명령, CI에서 도는 AI 테스트)을 위 원장에 근거해 정리함. 과목 가이드라인 문서는 레포에 없으니, 형식은 일반적인 wiki 테스트 문서로 쓰고 맨 위에 "가이드라인 대조 필요"라고 적을 것.

마지막: `ai/runs/2026-10-15_overnight.md` 맨 위에 요약을 적음.

* 작업별 상태 (완료/부분/중단)
* 브랜치와 커밋
* 핵심 숫자
* Gemini·Naver 사용량
* 진우가 아침에 해야 할 일 목록 (검수 파일 경로 포함)

이 요약 파일만 `i2-docs-ai-results` 브랜치에 커밋함.
````

**[201] 10-15 09:01**

````text
review/p28_review.csv는 어디에 있는거야? 내부 파일에는 없는데..
````

**[202] 10-15 09:02**

````text
i2-p28-naver-precision 브랜치로 체크아웃해줘. 이후 P10 한 번 확인해줘. 머지는 P9부터 해야한다고 하니 내가 진행할게
````

**[203] 10-15 09:06**

````text
P9는 머지했는데, 그러고 나니 P10은 문제 있는것처럼 나오네
````

**[204] 10-15 09:15**

````text
P28은 내가 뭘 봐주면 되니?
````

### Gemini quota, P28 review, closing P36, Korean aliases, PR split — Claude chat `da14fbf5` (10-15)

**[205] 10-15 09:44**

````text
오늘 밤샘 작업 리포트 확인하고, 15일 16일 Task 해결을 도와줘.
````

**[206] 10-15 09:53**

````text
회의는 어제 한 게 끝이야. 오늘은 추가로 없어. 다시 한 번 계획 짜줄래?
````

**[207] 10-15 09:59**

````text
gemini api보니까 flash-lite3.5 호출 횟수 RPD가 500을 꽉 채웠더라고. TPM은 엄청 낮고. 그래서 호출이 안 되는 거 같은데, 지금 해봤자 안 될 거 같네
````

**[208] 10-15 10:07**

````text
Naver Candidate가 1123건이 남았단느거지?
````

**[209] 10-15 10:08**

````text
그러면 왜 그걸 Gemini로 검수해야해? claude가 하면 안되나?
````

**[210] 10-15 10:08**

````text
아 142줄은 내가 해? 난 그것도 너가 한 번 더 초벌해도 괜찮지 않을까 싶긴 한데
````

**[211] 10-15 10:09**

````text
시작해.
````

**[212] 10-15 10:16**

````text
혹시 142건 보는 방법이 어떻게 돼?
````

**[213] 10-15 10:32** — attachment: p28_human.csv

````text
지금 25개까지 검수했는데, 시간이 너무 많이 걸릴 것 같은데다 한국어로 음차한 거 뽑는거 제외하면 대부분 오류인 거 같네.. 확인해봐.
````

**[214] 10-15 10:59**

````text
잠깐만. 그럼 내가 검토하면서 든 생각은, 결론적으로 NAVER API가 필요할까 였어. 한국어로 가능한 쌍들을 다 기입하면 되는거 아닐까 싶어서. 그게 NAVER 검색 결과 조합보다 힘드려나..
````

**[215] 10-15 11:15**

````text
좋아. 닫아버리고 다음 스텝으로 넘어갑시다
````

**[216] 10-15 11:19**

````text
혹시 가각을 조금 더 설명해주지 않을래? p36_close빼고는 잘 이해가 안 되어서..
````

**[217] 10-15 11:24**

````text
업주가 직접 등록할 남은 줄들은 혹시, 각각 어느정도 난이도인지까지 말해줄 수 있어?
````

**[218] 10-15 11:31**

````text
이해했어. 그럼 일단 규칙은 나중에 보고,  등록할 줄 세 41개 세부사항까지 포함해서  넣어두면 되겠다.
````

**[219] 10-15 11:34**

````text
좋아. 그 다음 오늘 해야할 일 정리해봐
````

**[220] 10-15 11:36**

````text
P47은 내일 하고, 사실 DB 적재를 내가 추가로 하기로 했으니 7개 바에 대해 alias 만들기까지 해서 서버에서는 완성된 DB를 올려놓고 싶은 마음이 있거든. 어려우려나
````

**[221] 10-15 11:39**

````text
오전 작업 레포 반영 했고, 실험 원장 업데이트에서 과제명은 안했대. PR은 그냥 올렸다고 하면 될 것 같고, GEMINI 키는 우리가 직접 확인 할 수 없는건가? 시트업데이트 먼저 진행하고 DB 올린다음 메시지 한 번에 보내자.
````

**[222] 10-15 11:43**

````text
sheet 커넥터 연결함. 레포로는 못 본다니 물어봐야 겠네. DEPLOY.md는 잘 못들어간거야. 유료 키를 쓸수가 없어
````

**[223] 10-15 11:54**

````text
고칠 거 하나도 없어. 혹시 이전에 DB 적재 어떻게 했는지 알아봐줄수 있나? 지금 서버에 올라가 있는거. 내 기억으로는 내가 어떻게 올리고 해울이 넣어주어야 했던 것 같은데.
````

**[224] 10-15 11:57**

````text
방금 연 PR27에 합쳐서 다 넣어버리면 어때? 그리고 PR24가 안 합쳐져서, 이건 어떻게 하지..
````

**[225] 10-15 11:59**

````text
아하. 그러니까 네 말은 PR27이 지금 너무 과도하게 올라가 있으니 정리하면서 같이 넣자 이런 말인가?
````

**[226] 10-15 12:13**

````text
혹시 4)는 우리가 직접 고칠 수 없는거야?
````

**[227] 10-15 12:17**

````text
좋았으. 그러면 이제 할 일은 초기화 되는거 기다리는 것 뿐인거지?
````

**[228] 10-15 12:18**

````text
지금 할 것중에는 3번만 남았어. 네가 추정해봐. 내가 검토할게.
````

**[229] 10-15 12:20**

````text
P28 검토만 1시간 한 거 같은데, 1.5 1.5로 고쳐야 할 것 같아.
````

**[230] 10-15 12:20**

````text
그리고 우리 발표할 때는, 사실 오너는 들어가 있고 서치에 매칭이 들어갈텐데, 사용자 서치 관련해서 매칭 정책이 따로 되어있나?
````

**[231] 10-15 12:21**

````text
아 검색은 내가 맡은 일이 아닌가? 우리 팀이 논의할 때는 검색에 매칭이 들어간다고 했었는데
````

**[232] 10-15 12:23**

````text
아하. 매칭이 좀 길게 걸리니 그렇다는 말이군. 편집거리나 규칙은 바로 넣어도 될 것 같긴 한데, 이게 명시된 TASK는 없는거지?
````

**[233] 10-15 12:24**

````text
그럼 그건 어플리케이션이 필요하겠네
````

**[234] 10-15 12:24**

````text
그래 함 돌려보자
````

**[235] 10-15 12:31**

````text
아하. 그럼 그 빈틈을 추가했을 때 어떻게 되나? 사실 검색이 이정도면 너무 쓰레기잖아
````

**[236] 10-15 12:34**

````text
그럼 내가 다른 LLM에 시켜서 만들어올까? 어떻게 사용자 테스트를 잘 할지 궁리해보고 싶네
````

**[237] 10-15 12:42**

````text
아하. 그러면 일단 이건 우리가 신경쓰지 말자. 규칙을 동봉할지 말지도 나중에 회의할 때 이야기하시죠. 그럼 오후 4시에 보실까요
````

**[238] 10-15 17:21**

````text
음.. 지금 aistudio 들어가보니까 680회로 되어있는데?
````

**[239] 10-15 17:25**

````text
```
uv run python ..\..\drafts\p35_smoke.py ..\..\bottlemap-p14\data\eval_photos\007_bokchun_03.jpg
```

가 안 돼. uv : 'uv' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는 프로그램 이름으로 인식되지 않습니다. 이름이 정확한지
확인하고 경로가 포함된 경우 경로가 올바른지 검증한 다음 다시 시도하십시오.
위치 줄:1 문자:1
+ uv run python ..\..\drafts\p35_smoke.py ..\..\bottlemap-p14\data\eval ...
+ ~~
    + CategoryInfo          : ObjectNotFound: (uv:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException
````

**[240] 10-15 17:30**

````text
EXTRACTION_MODE 우리가 직접 바꿀 수는 없는건가?
````

**[241] 10-15 17:32**

````text
좋아. 이제 Completed check도 하자.
````

**[242] 10-15 17:37**

````text
28번 머지 이미 했어. 회고도 Completed로 바꿔줘. 회의 때 간략하게 다루고 넘어간거니 다른 회의들이랑 같이 적용하면 될 것 같네. Google Vision은 근데 CLOVA랑 또 다른 거지?
````

**[243] 10-15 17:43**

````text
CLOVA 하이브리드 결합시 추출에 결함 없는 걸로 나와서 그렇게 한 거니까, 이렇게 가자.  A3 행 추가해. 후속 지시도 완료 했어.
````

### Commit following drafts/COMMIT_GUIDE — Claude Code `53f51652` (10-15)

**[244] 10-15 11:33**

````text
~\Desktop\Bottlemap_P14\drafts 의 COMMIT_GUIDE를 읽고 진행해.
````

The prompt points to a file. Its content as sent (`COMMIT_GUIDE.md`, last saved before this message was sent):

````markdown
# 10/15 오전 작업 반영 가이드 (로컬 Claude Code에 그대로 붙여넣기)

레포: `C:\Users\user\Desktop\Bottlemap_P14\swpp-2026-project-team-19`. 초안 폴더: `C:\Users\user\Desktop\Bottlemap_P14\drafts`.
규칙: `review/final_gold_review.html`은 절대 add·commit하지 말 것. 각 브랜치 작업 후 push. PR·머지는 6번(P35)만.

1. **`i2-p28-naver-precision`** (지금 체크아웃된 브랜치, 작업 트리에 이미 수정돼 있음)
   - `git add review/p28_review.csv ai/runs/2026-10-15_p28/README.md ai/runs/2026-10-15_p28/score.json`
   - 커밋: `P28 (I2): Blind human review (68 rows) and score: M1 0.922, decision hold`
2. **`i2-m4-naver-match`**
   - `drafts/p29_decision.md` 내용을 `ai/docs/p29_proposal.md` 끝에 덧붙이기
   - `drafts/m4_confirm.md` 내용을 `ai/runs/2026-10-15_m4/README.md` 끝에 덧붙이고, 맨 위 "판정 (잠정, 진우 확인 전): **잠정 no-go**"를 "판정: **no-go (2026-10-15 확정)**"으로 바꾸기
   - 커밋: `P29 (I2): Decision P1 (LLM confirms need one owner tap); M4 no-go confirmed`
3. **`i2-p36-naver-queue`**
   - `drafts/p36_close.md` → `ai/docs/p36_close.md`
   - 커밋: `P36 (I2): Close the Naver alias test; move to generated aliases in I3`
4. **`i2-docs-ai-results`**
   - `drafts/p41_heldout_remeasure.md` → `ai/docs/p41_heldout_remeasure.md`
   - `drafts/i3_unmatched_41.md` → `ai/docs/i3_unmatched_41.md`, `drafts/i3_unmatched_41.csv` → `ai/docs/i3_unmatched_41.csv`
   - `ai/docs/results_ledger.md`의 P28 행: 지표 칸 끝에 "; 사람 검수 68줄: M1 0.922 (47/51), 95% 상한 0.171", 결론 칸을 "**보류** (독립병입 오판 1건). Claude 참고 0.958"로 바꾸기
   - 커밋: `Docs (I2): P41 held-out re-measurement summary, test C1 unmatched 41-line analysis; P28 result in the ledger`
5. 마지막에 체크아웃을 `i2-catalog-v2`로 되돌리기.
6. **P35 PR** (`i2-p35-hybrid-backend` → `main`): 제목은 팀 규칙대로 `I2-P35: Hybrid extraction (CLOVA OCR + Gemini) as an option behind EXTRACTION_MODE`, 본문은 `ai/docs/p35_backend_notes.md` 5절 그대로. 리뷰어 해울. 머지는 하지 않음.
````

### PR #28 cleanup and PR #24 catalog fixes — Claude Code `a04b4b21` (10-15)

**[245] 10-15 12:01**

````text
@"~\Desktop\Bottlemap_P14\drafts\PR_GUIDE.md"
````

The prompt points to a file. Its content as sent (`PR_GUIDE.md`, last saved before this message was sent):

````markdown
# PR #24 · #27 정리 가이드 (로컬 Claude Code에 그대로 붙여넣기)

레포: `C:\Users\user\Desktop\Bottlemap_P14\swpp-2026-project-team-19`. `review/final_gold_review.html`은 절대 add 하지 말 것. 머지는 하지 않음(해울 리뷰).

## A. PR #24 (`i2-catalog-v2-service`): 별칭 추가한 카탈로그로 갱신

1. `git checkout i2-catalog-v2-service && git pull`
2. `C:\Users\user\Desktop\Bottlemap_P14\alias_gen\catalog_v2_service.json` → `ai/catalog/catalog_v2_service.json` 덮어쓰기
3. `ai/catalog/README.md` 맨 끝에 아래 절 추가:

   ```
   ## 생성 별칭 (2026-10-15)

   `catalog_v2_service.json`에 출처 `generated:claude-2026-10-15`인 별칭을 더했다: 브랜드 한국어 표기 216개, 상품 한국어 별칭 940개(상품 480개). Claude가 웹 검색 없이 만들고, 자동 검사(다른 상품·브랜드 별칭과 정규화 충돌, 상품에 없는 숫자, 연수 누락, 독립병입 병입사 누락, 에디션 없이 브랜드+연수만 있는 표기)를 통과한 것을 박진우가 검토했다. `check_catalog_v2.py`: 상품 간·브랜드 간 충돌 0, integrity OK. 평가용 스냅샷(`catalog_v2_eval_5bars.json`, P47)에는 넣지 않았다. 되돌릴 별칭 id 목록은 이 PR 설명에 첨부.

   적재: `cd backend && uv run --no-sync --env-file .env python scripts/seed_catalog.py --catalog ../ai/catalog/catalog_v2_service.json --bars ../ai/catalog/bars_v2.json` (추가만 하고 기존 행은 지우지 않음).
   ```
4. 커밋 `A3 (I2): Service catalog: generated Korean brand and product aliases (216 + 940)` → push
5. PR #24 설명 끝에 적재 명령 한 줄과 "되돌리기: `alias_gen/rollback_alias_ids.txt`의 id들을 brand_aliases / product_aliases에서 삭제"를 덧붙이기

## B. PR #27 (`i2-p35-hybrid-backend`): P35 코드만 남기기

지금 PR #27은 `i2-catalog-v2` 위에서 만들어져 main 대비 커밋 62개·파일 558개(실험 기록·정답 파일 포함)가 같이 올라가 있다. P35 커밋 하나만 main 위로 옮긴다.

1. `git fetch origin && git checkout -b i2-p35-hybrid-backend-clean origin/main`
2. `git cherry-pick 4b396ca` — `ai/runs/ai_usage_log.md`에서 충돌하면 그 파일은 main 쪽 그대로 두고(`git checkout --ours ai/runs/ai_usage_log.md` 또는 파일이 main에 없으면 `git rm`) 계속 진행
3. `cd backend && uv run pytest tests/test_hybrid_extraction_adapter.py -q` (프롬프트 대조 테스트 1개는 main에 `ai/ocr/`가 없어 skip되는 게 정상)
4. `git push -f origin i2-p35-hybrid-backend-clean:i2-p35-hybrid-backend` (같은 브랜치를 덮어써서 PR #27 번호 유지)
5. PR #27 파일 수가 10개 안팎인지 확인
````

**[246] 10-15 12:06**

````text
1. git push origin i2-p35-hybrid-backend-clean
2. 이 브랜치로 main 대상 PR 생성
   - 제목: I2-P35: Hybrid extraction (CLOVA OCR + Gemini) as an option behind EXTRACTION_MODE
   - 본문: ai/docs/p35_backend_notes.md 5절 + 맨 위에 "Replaces #27 (rebased onto main; only the P35 commit)." 한 줄
   - 리뷰어: 해울
3. PR #27에 "Replaced by #<새 번호>: same change rebased onto main. #27 was branched from the AI experiment branch and carried 62 commits." 코멘트 달고 close (머지 X)
4. 새 PR 파일 수가 10개 안팎인지 확인
````

**[247] 10-15 12:07**

````text
PR #28 본문 테스트 줄을 main 위 실제 결과로 고쳐줘.
````

**[248] 10-15 12:15**

````text
브랜치 i2-catalog-v2-service (PR #24)에서:
1. backend/scripts/seed_catalog.py 133–134행, backend/scripts/reset_demo.py 150–151행의 기본값을
   catalog_v1_draft.json → catalog_v2_service.json, bars_v1.json → bars_v2.json 으로 변경
2. 두 파일 맨 위 AI 생성 표시 주석 아래에 한 줄 추가:
   # Modified with Claude Code (Jinwoo Park, 2026-10-15): default seed files are now catalog v2 (PR #24).
3. backend/README.md 139행의 (`bars_v1.json`, `catalog_v1_draft.json`)을 (`bars_v2.json`, `catalog_v2_service.json`)으로
4. eval_alias_matching.py와 tests/는 건드리지 말 것 (v1 평가·테스트용)
5. cd backend && uv run pytest tests/test_reset_demo.py tests/test_db_catalog.py -q  (DB 없으면 skip 정상)
6. 커밋 "A3 (I2): Seed and demo reset default to catalog v2 and bars v2" → push
````

**[249] 10-15 15:07**

````text
PR24 포레스트 주소에 "경기 하남시 미사강변중앙로 193 에코브릿지 209호" 추가해서 올려줄 수 있니? 더 기입할 정보가 있나?
````

**[250] 10-15 15:11**

````text
혹시 0507로 시작하는 가상 번호를 줘도 되나?
````

**[251] 10-15 15:13**

````text
오드비 : 0507-1369-1669 넣어줘.
````

### Catalog v2.1 PR — Claude Code `ed9de091` (10-15)

**[252] 10-15 17:39**

````text
drafts\PR_GUIDE_catalog_v2_1.md
````

The prompt points to a file. Its content as sent (`PR_GUIDE_catalog_v2_1.md`, last saved before this message was sent):

````markdown
# 카탈로그 v2.1 후속 PR (로컬 Claude Code에 그대로 붙여넣기)

PR #24는 별칭 1차(생성 940 + 브랜드 216)까지만 들어간 상태로 main에 머지됐다(c6a11e3). 괄호 제거 별칭 265개와 복구한 생성 별칭 19개는 아직 main에 없다.

1. `git fetch origin && git checkout -b i2-catalog-v2-1-search-aliases origin/main`
2. `C:\Users\user\Desktop\Bottlemap_P14\alias_gen\catalog_v2_service.json` → `ai/catalog/catalog_v2_service.json` 덮어쓰기
3. `ai/catalog/README.md` "생성 별칭" 절 끝에 추가:
   "괄호 제거 별칭(출처 `template:paren-strip`) 265개: 메뉴 별칭의 괄호 부분을 뺀 형태(예: '쿨일라(Caol Ila) 12년' → '쿨일라 12년'). 고객 검색은 메뉴 매칭 S1과 달리 괄호를 처리하지 않아서 넣음. 연수·에디션이 빠지거나 다른 상품과 겹치면 제외. 검사 규칙 오류로 빠졌던 생성 별칭 19개(숫자 에디션 등)도 복구. 오프라인 검색 측정(손님형 검색어 600개): 47% → 51%, 실제 Naver 표기 49개: 21 → 26."
4. 확인: `git diff --stat origin/main` 에서 파일 2개만 바뀌었는지
5. 커밋 `A3 (I2): Service catalog v2.1: parenthesis-stripped aliases for customer search (+265), restore 19 generated` → push → main 대상 PR, 리뷰어 해울
6. PR 설명 끝에: "머지 후 서버에서 `uv run --no-sync --env-file .env python scripts/seed_catalog.py` 한 번 더 (추가만 함). 되돌리기: `alias_gen/rollback_alias_ids_v2_1.txt`"
````

### P47 run and follow-up analysis, 10/18 meeting prep — Claude chat `81216feb` (10-17 ~ 10-18)

**[253] 10-17 12:39**

````text
금일 해야되는 일 정리
````

**[254] 10-17 12:43**

````text
2순위 지워주고, 내가 이 프젝에서 원하는 건 10월 17일까지 내가 해야할 소개원실 작업 현황과 끝내는 걸 도와달라는 말이었어.
````

**[255] 10-17 13:47**

````text
넣어줘.
````

**[256] 10-17 15:21**

````text
그거 claude code가 실행 ok 대기만 기다리고 있는 상황인건데, 어떻게 주는게 좋을까?
````

**[257] 10-17 15:37** — pasted Claude Code output omitted

````text
결과가 이렇게 나오네.
````

**[258] 10-17 15:43**

````text
그런데, 결과에 대해서 조금 궁금한 것들이 있어. 실제 매칭률이 0.4쯤 되던데, 왜 결과가 좋다고 하는거야?
````

**[259] 10-17 15:47**

````text
그렇구나.. 이런 문제를 어떻게 해결할지 체크를 좀 해보고 싶은데.. 조사를 어떻게 해보는게 좋을까?
````

**[260] 10-17 15:49**

````text
혹시 왜 10/15에 만든 한국어 별칭은 넣지 않기로 한거야?
````

**[261] 10-17 15:52**

````text
혹시 너한테 조사를 맡겨도 되나? claude code를 반드시 동원해야 하는건가?
````

**[262] 10-17 15:54**

````text
잠깐만. 그 전에 계획 한 번만 출력해줘. 내가 검토 먼저 해보게
````

**[263] 10-17 15:56**

````text
M3a와 관련해서는 claude code가 필요하고, 외부 사례 조사 이후 실험해봤을 때 더 얻을 게 많을 거 같아서, 이렇게 승인할게.
````

**[264] 10-17 18:06**

````text
음.. 외부조사를 좀 더 해봤음 좋겠는데.. 이렇게 계속 찾고 규칙 땜질하는 것만으로 95%를 달성할 수 있을지 확신이 안 서.
````

**[265] 10-18 10:57**

````text
해울의 검색 API 수정 읽고 무엇이 바뀌는지 알려줘. 양해울 — 어제 오후 10:59

1. 검색 API 수정 >>
2. 양해울 — 어제 오후 11:00
검색 기능 테스트를 하던 중 특정 상황에서 결과가 아쉬운 상황이 있어서 수정하는 중이고 곧 PR 올라갈 예정입니다
3. 예를 들어
Royal Brackla 검색 -> 12년 하나만 나옴
로얄브라클라 검색 -> 12 18 21년 전부 나옴

이렇게 되는 이유가 12년 상품에만 브랜드 이름과 같은 상품별칭이 등록되어있어서, 1단계인 상품 별칭 확인 과정에서 12년을 찾아서 거기서 멈추게 되고 나머지를 못찾게 되는 것입니다
4. 그래서 바꾼 방식은 다음과 같습니다

검색어가...
   1. 브랜드 이름과 같은가? → 같으면 그 브랜드의 상품 전체
   2. 상품 이름과 같은가? → 같으면 그 상품
   3. 상품 이름의 일부인가? → 그 일부를 포함하는 상품들
5. 여기에서도 하나라도 나오는 단계가 있다면 거기서 멈춥니다.
6. 이렇게 하면 생길 수 있는 문제점이 브랜드 이름을 먼저 검색하기때문에 상품 이름이 정확하게 일치하는 부분이 검색 결과에서 아래쪽에 나올 수 있다는 것입니다.
그래서 이 부분을 보완해서 검색어와 상품 별칭이 정확히 같은 상품을 맨 앞에 두도록 했습니다
7. 양해울 — 어제 오후 11:07
결론: 브랜드 이름으로 검색하면 어떤 표기로 쓰든 그 브랜드의 상품을 모두 보여 주고, 검색어와 별칭이 정확히 같은 상품을 맨 위에 둔다. 그보다 구체적인 검색어는 지금처럼 해당 상품만 찾는다.
8. 남호진 — 어제 오후 11:09
네 좋습니다
9. 양해울 — 어제 오후 11:20
@박진우 추가로 실제 카탈로그 전수 검사하는 테스트파일도 만들었습니다
앞으로 카탈로그를 바꾸는 PR은 이 검사를 통과해야한다는 점 알아두시면 될 것 같습니다
````

**[266] 10-18 11:01**

````text
오늘 오후 2시에 회의인데, 그럼 우리는 17일까지 할 일 다했다+DB현황+실험결과+추후 보완계획 설명하면 될 것 같다는 생각이 드네
````

**[267] 10-18 11:03**

````text
이게 무슨 말이야? 아직 머지 안 된게 있다는 거니?
````

**[268] 10-18 11:05**

````text
이것에 관해 논의하기 전에 DB 관련해서, 해울이 기능 만들어줬거든. github actions -> workflows에서 seed catalog 선택 -> run workflow 에서 DB 적재 바로 하실 수 있습니다

1. 박진우 — 2026-10-15 오후 6:45
네 감사합니다
2. 양해울 — 2026-10-15 오후 6:45
dry-run: 실제 DB 적용은 하지 않고 예상 결과만 보기
apply: 실제 DB 적용
````

**[269] 10-18 11:08**

````text
매칭을 서버에 반영하는 건, 백엔드 수고가 많이 드는 작업인가?
````

**[270] 10-18 11:15**

````text
그러니까 코드 구현해서 백엔드에 집어넣는것까지 내가 가능하고, 해울은 리뷰만 해주면 된다는 말이구나.
````

**[271] 10-18 11:17**

````text
우리 Task에 이게 지금 들어가 있는 게 있나? 그리고 이게 우리 범위인가?
````

**[272] 10-18 11:18**

````text
근데 궁금한건, 서치 할 때 매칭 알고리즘을 돌려쓰면 된다는 식으로 이야기 되었던 거 같은데, 그럼 최소한 서치에라도 매칭을 넣어야 하는 거 아냐?
````

**[273] 10-18 11:20**

````text
외부 사용자 검색 테스트가 내 담당이야?
````

**[274] 10-18 11:20**

````text
좋아. 그럼 성과보고 ppt 만든다고 할 때 넣을 내용 추려봐.
````

**[275] 10-18 11:22**

````text
이게 무슨 말인지 잘 모르겠어. 한국어 별칭이 alias에 등록 되는 것과 범용 검색이 무슨 상관이지?
````

**[276] 10-18 11:23**

````text
아하. 그럼 글자 유사도로 후보 찾기만 해도 거의 대부분 찾는다는 말이네 너 말은?
````

**[277] 10-18 11:26**

````text
중간 발표 자료는 Iter2 PM이 만들거고, 회의 때 이야기해보려고 정리하려고 하는거야. DB 현황에서 템플릿 432는 어떻게 생성한거야?
````

**[278] 10-18 11:28**

````text
표준명은 어떤거야?
````

**[279] 10-18 11:31**

````text
음.. 이것도 통일하면 좋겠네. 왜 이후에 만들때는 이런 규칙들을 다 적용하지 않은거지
````

**[280] 10-18 11:37**

````text
그래. 이건 월요일에 공학수학2 시험 끝나고 검토해보자. sheet 적지 말고 19일 할 일로 기억해둬. 그리고 그 DB 보정을 하면 5등 안 정답은 거의 100% 되겠네. 지금 정보가 되게 많이 들어가 있어서, 기교 대신에 줄임말을 줄이고 풍부한 설명 넣어서 담백하게 구성 되나?
````

**[281] 10-18 11:41**

````text
매칭 성능을 표현할 때, 1차 통과-업주에게 확인필요로 뜨는거-골라야 하는거-직접 넣어야 하는거 각각 보여줘야 할 것 같아. 그 앞에 각각 기준 어떻게 정했는지 하는 슬라이드 하나 더 넣고. 그렇게 한 번 짜볼래? ppt도 내용이 들어가는게 중요하고 담백하게 구성해. 기교 쓰지 말구
````

**[282] 10-18 11:56**

````text
이렇게 보니까 설명할 게 정말 많고 응집성이 적어지네. 사진 한장당 업주 부담은 업생도 될 것 같고, 위스키가 아닌 술 11줄과 목록에 업슨 ㄴ새 술 9줄은 혹시 무슨 말이야? 추출에 맥주도 추출을 했어야 되는데 안했다 이말인가? 원래 맥주면 안하는게 맞잖아
````

**[283] 10-18 12:01**

````text
LLM 매칭이 극적으로 바꾼 2번과 4번을 강조하는 식으로 수정만 좀 해주면 좋을 것 같아. 그 다음 두 바 각각의 문제에서 한국어 alias를 만든다를 오드비에서 도출/수이는 PM 한테 물어보려고 그 21줄을 보여줬으면 좋겠어.
````

**[284] 10-18 12:05**

````text
음.. 이걸 보니까 더 모르겠네. 정답이 있다는 건 그걸로 매칭하면 된다는 거아니야? 나는 동등한 빈도로 출몰하는 게 두 개라 둘 중 하나를 정해야 하는 상황에 봉착한 줄 알았어.
````

**[285] 10-18 12:07**

````text
아하. 그럼 이미 어느정도 문제 해결 방법을 알고 있는건데, Hibiki , Royal Brackla만 두고 가격 비교의 필요성을 도출했다고 써. 독립병입 상품은 뭐가 틀렸다는 말이야?
````

**[286] 10-18 12:11**

````text
지금의 한계/회의에서 정할 것 없애고, 구조를 바꾸는 근거 발견 적은 슬라이드 하나, 2차 남은 기간 동안 매칭 알고리즘에서 LLM을 제외한 부분 검색에 적용한다고 하자. 내 생각에 유사도를 2차에 추가하면 정말 좋을 것 같은데
````

**[287] 10-18 12:15**

````text
그래. 그리고 2차 남은 기간에 내가 추가 할 일들이 뭐 있는지 쭉 정리해줘.
````

### P47 final evaluation on unseen bars — Claude Code `b9c5b53d` (10-17)

**[288] 10-17 13:55**

````text
레포: swpp-2026-project-team-19 (Bottlemap_P14 폴더). 데이터·OCR 캐시: ../bottlemap-p14/data (eval_photos_final 14장, ocr_cache의 009_odbi_*·010_sui_* table-off).

P47(I2)을 실행해 줘. 동결 기록은 origin/i2-catalog-v2의 ai/docs/p47_plan.md이고, 그 문서가 최우선 기준이야. 먼저 전부 읽어.

1. 준비
   - `git fetch` 후 d3163c0에서 새 워크트리/브랜치 `i2-p47`을 만들어.
   - origin/i2-catalog-v2에서 데이터 파일만 가져와: ai/catalog/catalog_v2_eval_5bars.json, ai/catalog/catalog_v2_eval_5bars_drop_products.json, eval/labels_final_v1.json, eval/match_gold_final_v1.json, ai/docs/p47_plan.md (+ 실행에 필요한 데이터 파일이 더 있으면 목록을 보여주고 가져와).
   - d3163c0의 하네스는 split이 dev/test만 받아(hybrid.py `--set val|test`, e2e_match.py·match_eval.py `--split dev|test`, GOLD 경로 고정). `final` split(수이·오드비, eval_photos_final, labels_final_v1, match_gold_final_v1, catalog_v2_eval_5bars)을 고르는 배선만 추가해.
   - 다 고친 뒤 `git diff d3163c0 -- backend/app/matching ai/match_llm ai/ocr/hybrid_prompt_v1.md ai/ocr/lines.py` 가 비어 있는지 보여줘. 매칭 규칙·프롬프트·별칭은 한 글자도 바꾸지 마.
   - 실행 전 점검: API를 부르지 않는 드라이런(사진 14장 OCR 캐시 로드, 정답·카탈로그 로드, 줄 수 집계)을 돌리고, Gemini 호출 예상 수(하이브리드 14 + M3a 최대 60)를 알려준 뒤 내 OK를 기다려.

2. 실행 (내 OK 후, 딱 한 번)
   - 하이브리드 추출 v1 × r1 (CLOVA 재호출 금지, 캐시만) → S1+S2b+S3 → M3a. 결과 보고 재실행·회차 선택 금지. API 무응답일 때만 E1 재시도 정책.
   - 라벨 입력 기준선(--source label)도 같은 카탈로그·매처로 한 번.
   - 보조: drop-products 스냅샷으로 새 상품 판정 표(대표 숫자에는 안 씀).

3. 결과
   - ai/runs/2026-10-17_p47/ 에 원본 출력·manifest·scores, ai/docs/p47_result.md 에 p47_plan.md 4절 지표 전부(추출 항목 정답률·가격 정확도·F1, 라벨/종단 Top-1, false merge, 사진당 업주가 볼 줄 수 (a)~(d), 지연 평균·p50·p95, 바별 분리)와 5절 알려진 한계에 해당한 줄 표시.
   - 커밋 메시지는 `P47 (I2): ...` 형식, 모든 코드 파일에 AI 생성 주석. PR 설명 초안까지 써 주고 push는 내가 확인한 뒤에.
   - 마지막에 스케줄 시트 P47 행에 넣을 값(ACTUAL END DATE, HUMAN/AGENT HOURS, STATUS, FINAL COMMIT ID)을 한 줄로 정리해 줘.
````

**[289] 10-17 15:21**

````text
OK. 아래 순서대로 진행해 줘. 각 단계는 딱 한 번만 하고, 결과를 보고 다시 돌리거나 회차를 고르는 건 금지야.

0. 실행 전 커밋 (API 호출 전에)
   - 데이터 5개, 배선 4개 파일(e2e_match.py, score.py, clova.py, hybrid.py), ai/eval/p47_preflight.py, ai/runs/2026-10-17_p47/preflight.json을
     i2-p47 브랜치에 `P47 (I2): final split wiring and frozen data`로 커밋해.
   - 커밋 해시를 알려 주고, 이후 모든 실행 기록(manifest)에 이 해시를 적어.
   - 커밋 뒤 `git status`가 깨끗한지 확인해. 깨끗하지 않으면 거기서 멈추고 보고해.

1. 하이브리드 추출: `--set final --runs 1` (사진 14장, CLOVA는 캐시만 쓰고 새로 부르지 마)
2. 종단 평가: `e2e_match.py --source <1번 결과 폴더> --split final` (M3a 호출 최대 60번)
3. 라벨 입력 기준선: `--source label --split final`
4. 보조 평가: 2번과 같은 추출 결과로 `--catalog drop_products` (보조 표에만 쓰고 대표 숫자에는 안 씀)

멈출 조건 (아래 중 하나라도 생기면 다음 단계로 넘어가지 말고 보고해):
   - API 무응답·오류가 E1 재시도 정책을 다 써도 해결이 안 될 때
   - 호출 수가 예상(추출 14번 + M3a 60번)을 넘어갈 것 같을 때
   - 사진 하나라도 결과 기록이 없을 때

결과 정리:
   - 원본 출력, manifest, scores는 ai/runs/2026-10-17_p47/ 에 저장해.
   - ai/docs/p47_result.md 에 p47_plan.md 4절 지표를 전부, 바별로 나눠서 적고, 5절 알려진 한계에 해당하는 줄도 표시해.
   - 결과 문서에 이 한 줄을 꼭 넣어: "동결 대상 파일 중 ai/ocr/hybrid.py는
````

**[290] 10-17 15:46**

````text
OK. push하고 PR 열어 줘. 단 base는 main이 아니라 i2-e2e-hybrid로 해.
(d3163c0이 main에 없어서 main 기준이면 커밋 44개가 딸려 들어감. i2-e2e-hybrid 끝이 d3163c0이라 diff가 커밋 2개만 나옴)

- git push -u origin i2-p47
- gh pr create --base i2-e2e-hybrid --head i2-p47, 제목은 pr_p47_draft.md에 있는 그대로
- 본문은 pr_p47_draft.md에서 "base: 확인 필요" 문단을 아래 내용으로 바꿔서 써:
  "base: i2-e2e-hybrid (d3163c0, P47 동결 구성). 이 브랜치는 아직 main에 머지되지 않았으므로 이 PR은 i2-e2e-hybrid 위에 쌓이는 PR이다. 데이터 5개는 i2-catalog-v2와 내용이 같다."
- 리뷰어는 yhaeul로 지정
- PR 번호와 링크를 알려 줘
````

### Server extraction latency (CLOVA URL), P47 merge — Claude chat `4cb8fe60` (10-19)

**[291] 10-19 15:07**

````text
메뉴판이 서버에서 1장당 3~4분이 걸린다는데.. 우리 매칭 LLM도 아직 안 넣지 않았나?
````

**[292] 10-19 15:12**

````text
지금 보니까 3.5 Flash Lite가 500회 꽉 차있네. 언제 사용됐는지 확인도 혹시 가능한가?
````

**[293] 10-19 15:19**

````text
지금 한도가 비어있어? 금일 새벽 3시 50분쯤 했다고 하던데.. CLOVA도 한 번 봐줄래?
````

**[294] 10-19 15:30**

````text
키 문제인거 같네. 우리가 CLOVA 호출했을 떄 사용했던 키 bottlemap-p14의 .env 아니었나?
````

**[295] 10-19 15:31**

````text
EXTRACTION_MODE=hybrid인거, 키가 똑같은거 다 확인했어
````

**[296] 10-19 15:33**

````text
400에 0.몇초 떠
````

**[297] 10-19 15:34**

````text
서버 응답을 확인해보면, CLOVA에서 계속 fail이 뜨다가, 포기하고 Gemini 연결하기로 하면 바로 돼.
````

**[298] 10-19 15:36**

````text
우리가 지금 가지고 있는거랑 똑같아서, 전자로 되어있어 서버는. 로그는 지금 물어보기가 어려워.
````

**[299] 10-19 15:37**

````text
그래 이것도 바꿔두자.
````

**[300] 10-19 15:38**

````text
고치는 순서 formal하게 요약해
````

**[301] 10-19 15:57**

````text
계속 서버에서 실패로 뜬다고 하네.. 이거 말고는 방법이 없는 건가?
````

**[302] 10-19 15:57**

````text
Oct 19 06:55:36 ip-172-31-42-97 uvicorn[104110]: hybrid extraction: CLOVA OCR failed, falling back to Gemini only: CLOVA OCR request failed: UnsupportedProtocolOct 19 06:55:36 ip-172-31-42-97 uvicorn[104110]: hybrid extraction: CLOVA OCR failed, falling back to Gemini only: CLOVA OCR request failed: UnsupportedProtocol
````

**[303] 10-19 15:59**

````text
UnsupportedProtocol은 그렇게만 해석이 가능한거지 또는 유력한거지? 일단 디코에 있는거 보니까 한글자도 안틀리던데
````

**[304] 10-19 16:04**

````text
P47 머지도 하자.
````

**[305] 10-19 16:20**

````text
눌렀어. 시트 갱신해줘
````

### Owner-review simulation and demo menu seed (PR #49) — Claude chat `7d8cd788` (10-19)

**[306] 10-19 16:12**

````text
그런데, 우리가 단계로 구분한 것과 별개로 5단계 프론트엔드가 갖추어진 부분이 아니잖아. 그러면 CLOVA OCR+GEMINI LLM을 거쳐서 추출 및 GITHUB에 올라가 있는데로 매칭이 갖추어져 있지 않은 상태면 프론트엔드 어떻게 뜰지 추정이 가능해?
````

**[307] 10-19 16:20**

````text
그럼 우리가 DB에 걸어놓은게, 손님 검색에서 뜨는지 안 뜨는지도 봐줄수 있어?
````

**[308] 10-19 16:25**

````text
그럼 지금 카탈로그에는 바 2개만 들어가있는거구나. 나는 DB 적재하면 자도응로 적재되는 건줄 알았어
````

**[309] 10-19 16:27**

````text
우리가 적재가 가능한건가? 우리는 DB만 적재가능한건가?
````

**[310] 10-19 16:53**

````text
이거 오늘 데모 촬영할 때 필요해서, 우리가 포레스트와 Beck을 제외한 우리가 검증한 바들 먼저 데모에 넣어줄 수 있을까?
````

**[311] 10-19 16:54**

````text
잠깐만. 데모라는 말은 그거인거 알지? 데모 영상 찍게 현재 서버 DB 카탈로그에 넣어서 검색 될 수 있게 해달라는 말인거. 이해됐으면 진행해.
````

**[312] 10-19 17:06**

````text
우리가 DB 적재할 권한은 받았던걸로 기억하는데, 카탈로근 ㄴ안 돼?
````

**[313] 10-19 17:17**

````text
이건 github에 안 올리는거지?
````

**[314] 10-19 17:18**

````text
아 뭐야 그럼 깃허브에 PR 거쳐서 업로드하면 되는거 아냐? 그게 정식루트라면 해울한테 안 기대어도 되고 말야
````

**[315] 10-19 17:19**

````text
그렇게 가자. 머지는 네가 끝났다고 알려주면 내가 할게. 촌각을 다투는 상황이라 승인받았어.
````

**[316] 10-19 17:38**

````text
seed
Process completed with exit code 1.
seed
The server runs 'a7b6288', main is 5b5302a. Wait until the deployment of main has finished, then run again.
````

**[317] 10-19 17:40**

````text
보통 얼마나 걸릴까
````

### AI CI (PR #51), matching rules in menu import (PR #52), Design and Testing Documentation, matching rule in candidate evidence (PR #58), backend CI stall at 89% (PR #59) — Claude chat `9ecc04b8` (10-20 ~ 10-21)

**[318] 10-20 11:16**

````text
오늘 해야할일 과제랑 github 마감해야될거 같은데 정리좀 해줄래
````

**[319] 10-20 20:09**

````text
demo 브랜치는 우리 일 아니고, CI 진행하자. 그런데 지금 컴퓨터는 못켜서, 구상만 해야 할거 같은데, 이런것도 지원해주나 너?
````

**[320] 10-20 20:12**

````text
준비만 해두고, 내가 집가면 바로 켜줄게. 그런데 테스팅 관련해서 수업했던게 있어서, 그런 자료 있으면 너가 더 좋은 결과를 낼 수 있는건가ㅡ
````

**[321] 10-20 20:19**

````text
커버리지가 무슨 뜻인지 잘 모르겠어. 무결성 검사는 무엇을 의미하는거야?
````

**[322] 10-20 20:21**

````text
아하. 그런데 권장되는 커버리지가 있지 않아? 일단 듣기에는 100프로가 제일 좋은 것 같은데.
````

**[323] 10-20 20:22**

````text
그래 그렇게 가자 그럼. 근데 숫자 깔끔하게 한 55프로 하고 테스트케이스 더 추가하는건 별로인가?
````

**[324] 10-20 20:23**

````text
2번으로 가시죠.
````

**[325] 10-20 22:40**

````text
연결했어. 그런데 일이 하나 더 있어. 일단 CI 먼저 올리고 내일 ta meeting에서 design document 도 포함해야해서 시간 되실 때 간단하게 wiki에 업데이트해주시면 바로 반영하겠습니다 이거 이야기하자
````

**[326] 10-20 22:47**

````text
1. 그래. AI 관련해서 최신화 해주고 그렇게 하면 될 것 같아. 2. hybrid. 3. 매칭 표현 안올라갔어? 안올렸으면 우리 LLM 직전까지는 업로드하는게 원칙이니까 같이 올려야 할 것 같아. 확인 한번 부탁해.
````

**[327] 10-20 22:50**

````text
그거 업로드 해도 괜찮아. 오류 안 일어나게만 하면 돼. 거기까진 공유되는게 iter2 약속이었으니까. 고쳐서 CI랑 업로드 하고 빠르게 documentation 진행하자. 이거 갔다줘야 해 호진에게
````

**[328] 10-20 23:06**

````text
바꾼건 이게 끝인거지?어떤 이미지 넣었는지도 보고싶어
````

**[329] 10-20 23:11**

````text
보니까 50도 있는데, 이거 검증해주고 맞으면 네가 컴퓨터 use로 다 머지해. 그리고 Wiki 실행하자. 빨리 바꾸는게 좋을듯
````

**[330] 10-20 23:30**

````text
좋아. 그럼 다 되고 있으니까. 바로 bat 실행하는게 좋지 않을까? 업로드 한거나 다름없으니..
````

**[331] 10-20 23:49**

````text
4번은 무슨 말이야? 3번은 네가 추가했으니 알아서 해줘.
````

**[332] 10-20 23:52**

````text
2가 수요일 완료야? 2는 금요일 완료일듯
````

**[333] 10-20 23:52**

````text
그게 DESIGN DOCUMENT가 아닌게 확실한거지? 그러면 됐어.
````

**[334] 10-21 10:56**

````text
Testing Doucmentation도 TA 미팅 전에 변경해야 한다고 하네. 어떻게 바꿀 생각이야?
````

**[335] 10-21 10:59**

````text
내용 좋은 것 같아. 이대로 진행하자.
````

**[336] 10-21 11:09**

````text
결과가 이상하게 나온 것 같은데?
````

**[337] 10-21 17:02**

````text
문서 불일치 3가지 발견. 제가 과제 제출하느라 리뷰를 못했었는데 문서 불일치가 있는 것 같습니다 

1. staged.py:6의 모듈 설명 (Jinwoo 님 파일)

With no stages this is exactly `resolve_product`, which menu import still uses.
메뉴 등록은 이제 S1~S3을 쓰니까 "which menu import still uses"가 틀렸어요.

2. resolve.py:4-6의 모듈 설명 (Jinwoo 님 파일)

Iteration 1 covers normalization and exact alias matching only. Brand lookup,
similarity scoring and LLM reranking are not implemented yet, so a name with
no exact alias match is returned as unmatched.
이 함수 자체는 여전히 정확 일치만 해요. 하지만 "브랜드 조회는 아직 구현되지 않음"은 이제 S2에 있으니 틀린 말이에요. "이 함수는 정확 일치만 하고, 확장은 staged.py가 한다" 정도로 고치면 돼요.

3. schema_draft.dbml:428의 initial_resolution_status 설명 (팀 공용 스펙)

exact_match for one conflict-free exact alias match, ambiguous when non-exact candidates remain ...
이제 exact_match는 별칭 정확 일치뿐 아니라 S1(이름 변형), S2b(기본 상품), S3(오타 1자)에서도 나와요. 그런데 스펙에는 "정확 별칭 일치일 때만"이라고 적혀 있어서, 앞서 말한 "규칙으로 판단한 exact가 정확 일치와 구분되지 않는다" 문제와 직결돼요.
````

**[338] 10-21 17:04**

````text
해울이 찾은 문제점이야. 바로 고치자.
````

**[339] 10-21 18:58**

````text
[Backend CI/CD / backend-tests (pull_request)](https://github.com/snuhcs-course/swpp-2026-project-team-19/actions/runs/39580084105/job/119155251865?pr=58)
Started 7 minutes ago — This check has started... 이게 89%쯤에서 멈추는 현상이 2회 보고되었어.
````

**[340] 10-21 19:03**

````text
좋아. 패치랑 formal 보고서 식으로 한 번 만들어봐.
````

---

## Haeul

Times are KST. 

### P3 API contract documentation — PR #22

**[1] 10-12 23:47**

````text
P3: Confirm Google authentication, product-search, and bar-detail API requests, responses, missing fields, and error cases. [I2-02A]

이 작업에 대한 문서를 작성할거야. 우선 계획 먼저 세워줘.
특히 supabase auth를 사용하기로 정했었는데, 그 방향으로 진행하면 어떨지 분석해줘
````

**[2] 10-12 23:59**

````text
P3 중 Google 인증 API 문서를 frontend_backend_api_spec.md에 확정해 줘.
인증만 다루고, 코드는 수정하지 않는다.

결정 사항: Supabase Auth의 Google provider를 쓴다.
- Android: Credential Manager로 Google ID token → Supabase SDK 로그인 → Supabase access token을 Bearer로 전송
- Backend: Supabase JWKS로 검증 → sub를 users.auth_subject로 매핑 → GET /api/me에서 최초 사용자 생성
- 토큰 갱신·로그아웃은 Supabase SDK 담당. temp-login은 로컬 개발용으로 유지
- Supabase 세부 값(JWKS 경로, 알고리즘, issuer, audience)은 공식 문서로 확인하고, 못 하면 "확인 필요"로 표시
- Android SDK 추가는 "FE 확인 필요"로 남긴다

먼저 현재 스펙(3.1~3.3)과 백엔드 인증 코드를 비교해서 차이와 빠진 부분을 보고하고,
내가 확인한 뒤에 문서를 수정해 줘.

문서에 담을 것:
- 로그인부터 첫 API 호출까지의 흐름
- /api/me 요청·응답, nullable 필드, Google 계정 claim이 없을 때의 처리
- 기본 userType과 operator 승격 방법
- 401(토큰 없음·만료·서명 오류), 403, 503 오류와 프론트엔드 처리, 토큰 만료 시 재시도 흐름
- 백엔드 설정 항목 (비밀값 제외)


````

**[3] 10-13 00:16**

````text
현재 임시 로그인 api만 존재하기 때문에, 따로 user와 연결되는 로그인 api는 존재하지 않는 상태야. 임시 로그인은 남겨둔 상태로 가자. 그리고, 최초 가입은 일반 사용자로 되고, 운영자 계정 전환 및 바 사장 등록은 나중에 따로 로직을 만들 예정이야.
익명 사용자는 로그인을 하지 않은 사용자를 뜻해.
나머지는 추천안대로 진행해줘
````

**[4] 10-13 00:32**

````text
displayname은 20글자로 제한해줘.
google login token의 실제 이름 키는 name.
나머지 확인이 필요한 부분은 더 설명해줘
````

**[5] 10-13 00:36**

````text
아직 supabase 프로젝트를 만들지 않아서 권장 설정을 명시해도 돼. 프론트엔드 sdk 설정이 api 설계에 큰 영향을 미치는 부분이야?
지운 부분은 코드로 쉽게 확인할 수 있는 부분이라 지웠어.
````

**[6] 10-13 00:38**

````text
supabase sdk 관련 내용도 지웠어. 다시 로그인 api 명세를 검토하고, docs의 나머지 설계 문서도 수정할 필요가 있는지 검토해줘
````

**[7] 10-13 01:28**

````text
A: 임시 로그인 app에서 구글로그인이 가능하다면 서버에서 끄는 것으로
B: 새 오류 코드 만들어서 해결
C: 그렇게 수정해줘
D: 둘 다 updated_at 넣는 것으로 하자
````

**[8] 10-13 01:31**

````text
인증 제공자는 supabase로 확정하고 문서 수정. 
앱에서 Google 로그인이 가능해지면 으로 바꾸자
````

**[9] 10-13 02:08**

````text
P3 중 고객 상품 검색 API(GET /api/search/bars, 스펙 3.10) 문서를
docs/frontend_backend_api_spec.md에 확정해 줘. 상품 검색만 다루고, 코드는 수정하지 않는다.

먼저 현재 스펙과 백엔드 검색 코드를 비교해서 차이와 빠진 부분을 보고하고,
내가 확인한 뒤에 문서를 수정해 줘.

문서에 담을 것:
- query 파라미터의 필수 여부, 길이 제한, 기본값
- 응답 JSON 예시, nullable 필드, 정렬 기준, 개수 제한
- 결과에서 빠지는 대상 (게시 안 된 메뉴, 비활성 업장, 비상품 항목)
- 결과 0건일 때의 응답
- 검색어 없음·빈 문자열·너무 긴 검색어 등의 오류와 프론트엔드 처리

````

**[10] 10-13 02:58**

````text
Q1. 굳이 문서에 적지 않아도 괜찮다고 생각해
Q2, Q3은 추천안으로 해줘
````

**[11] 10-13 03:04**

````text
P3 중 업장 상세 API 문서를 docs/frontend_backend_api_spec.md에 확정해 줘.
업장 상세만 다루고, 코드는 수정하지 않는다.

업장 상세 API는 GET /api/bars/{barId}(3.6)와  GET /api/bars/{barId}/menu(3.9)
두 개가 있다. 두 API를 확정하기 위해 제안을 해줘.

그다음 현재 스펙과 백엔드 코드를 비교해서 차이와 빠진 부분을 보고하고,
내가 확인한 뒤에 문서를 수정해 줘.

문서에 담을 것:
- 응답 JSON 예시, nullable 필드(주소, 좌표, 연락처, 가격 등), 메뉴 정렬 기준
- 게시된 메뉴가 없을 때와 메뉴 등록이 진행 중일 때의 응답
- 업장 없음, 비활성 업장, 잘못된 barId 형식, 권한 없음 오류와 프론트엔드 처리
````

**[12] 10-13 03:49**

````text
Q1. 3.6 3.9로 분리하는 방향이 적절해보여
나머지는 추천안으로 하면 될 것 같아
````

**[13] 10-13 03:52**

````text
좋아. 그러면 operator/customer 기준으로 나눴을 때의 조회 api까지 완성된거 맞아?
````

**[14] 10-13 04:04**

````text
지금은 user의 role이 고객/운영자로만 나눠져있지?
````

**[15] 10-13 04:14**

````text
이제 바 사장을 추가할거야. user_type에 넣지 않고, 사용자와 업장을 잇는 별도 관계로 표현할거야. 관련해서 DB 설계, 업주 등록 및 운영자 승인 과정을 문서에 작성해줘
````

**[16] 10-13 04:36**

````text
agents.md도 그것에 따라 바꿔줘.
결국 규모가 커지면 운영자가 하나하나 등록하는 것이 아니라, 바 사장이 직접 등록하는 과정을 거치게 될거야
````

**[17] 10-13 16:45**

````text
API 문서를 중심으로 판단해줘. 현재 서버에서 API를 전부 구현하면 안드로이드 앱 내부에서 기능을 빠짐없이 구현하기에 적합한지 검토해줘
````

**[18] 10-13 16:51**

````text
A,B는 명세에 추가가 필요하고, C,D는 아직 결정하지 않아도 돼
E~K에 대해서는 문서를 보완해줘
````

**[19] 10-13 16:58**

````text
다시 안드로이드 앱 내부에서 기능을 구현하기에 적합한지 검토해줘
````

**[20] 10-13 17:00**

````text
PR 한번에 올릴거야. PR 제목과 본문 작성해줘
````

### P4 test-document review

**[21] 10-13 20:49**

````text
Establish a shared test-case format, prioritizing customer search while tracking owner flows for I3. [I2-02B]
위 작업 하고있어.
github wiki의 Testing Documentation의 1번 부분에 테스트 계획과 규칙 등등을 적어놓았어. 보완할 부분이 있는지 검토해줘
````

**[22] 10-13 20:56**

````text
그렇게 다듬어줘.
1번 하면 이제 3.1만 하면 지금 다 한거야?
````

**[23] 10-13 20:58**

````text
1.3의 경로 수정, 1.4의 coverage 수치 조건을 수정해줘.
3번의 1, 2, 4, 6, 8번을 반영해서 보완하자.
그리고 로컬에서 test DB로 테스트하는건 원래 그렇게 하고 있었으니까 그대로 두자.
````

**[24] 10-13 21:05**

````text
추가적으로 수정했는데 간단히 확인해줘
````

**[25] 10-13 22:31**

````text
위키에서 eval/ 제외해줘.
1.5는 로컬에서의 지침같은 부분인데 2.1로 옮기는게 나을까?
````

**[26] 10-13 22:32**

````text
옮겨줘.
````

**[27] 10-14 04:34**

````text
3.1도 작성했는데 리뷰해줘
````

**[28] 10-14 04:37**

````text
priority가 꼭 필요하지 않은 것 같아.
````

**[29] 10-14 04:39**

````text
Deferred to Iteration 3라는 말도 굳이 안써도 괜찮지 않을까
````

**[30] 10-14 04:44**

````text
나중에 docs와 api 명세와 wiki의 api 명세 번호를 맞추면 될까?
````

**[31] 10-14 04:45**

````text
그래
````

**[32] 10-14 04:49**

````text
3.2 매트릭스는 Basis 칸으로 만든다

Section 3.2 is built from the Basis column of every case.

매트릭스를 따로 관리하지 않고 케이스의 Basis에서 뽑아요. 같은 정보를 두 곳에 적으면 서로 어긋나기 쉬워서요.
케이스를 추가하거나 Basis를 고치면 3.2도 맞춰 갱신해요(P34).


이거 더 자세히 설명
````

**[33] 10-14 04:52**

````text
test documentation의 지금까지 작성한 부분 보완할 부분이 있는지 검토해줘
````

**[34] 10-14 12:12**

````text
Document Revision History
작성해줘.
````

**[35] 10-14 12:12**

````text
지금꺼를 1.0으로
````

### Review of another author’s Android search PR

**[36] 10-14 17:46**

````text
원격의 feature/i2-p13-p14-search-polish 브랜치 설명해줘(PR 23번)
````

**[37] 10-14 17:50**

````text
내가 짜놓은 API 명세와 일치하는지 검토해줘
````

### P9 Google token verification planning and implementation — PR #25

**[38] 10-14 22:09**

````text
지금 main에 리뷰했던것들 반영되어있어.
이제 내 작업을 해야해
우선 P9: Implement server verification of Google login tokens; handle invalid and expired credentials.
이것을 하기 위한 계획을 짜보자

우선 프론트 작업 상황 간단하게 분석해줘
````

**[39] 10-14 22:13**

````text
위 task에 대해 계획만 세워 줘. 내가 확인해보고 실행할 예정.

spec 문서의 3.1(로그인과 토큰 검증), 3.2(GET /api/me) 위주로, 필요한 것을 구현해야 해. 범위가 애매한 부분은 근거와 함께 제안해 줘.

추가로, Supabase 프로젝트는 아직 없기 때문에 그것도 계획에 넣어줘
````

**[40] 10-14 22:26**

````text
D1~D7은 추천안대로 진행해 줘. 단, D5는 처음부터 In production으로 한다.

그리고 아래도 반영해 줘.
Android Google 로그인은 P19 task
권한 출처를 DB로 바꾸는 것까지만 P9에서 하고, API별 권한 규칙은 바꾸지 마. 그건 P10 범위
테스트 케이스 목록은 위키 Testing Documentation 3.1 양식으로 정리해서 마지막에 보여 줘. 위키에는 내가 올릴게.

작업은 커밋 단위로 진행하고 직접 확인할 예정이라, 어떤 순서로 할지 설명해줘
````

**[41] 10-14 22:30**

````text
좋아. 그 전체 AGENTS.md의 브랜치 네이밍 규칙을 iteration 번호를 포함하게 해줘(현재 브랜치명 참고)
````

**[42] 10-14 22:31**

````text
PR 제목도 규칙을 바꿔줘
````

**[43] 10-14 22:31**

````text
이제 P9의 첫 커밋 작업을 진행해줘. 커밋은 내가 직접 할게
````

**[44] 10-14 22:37**

````text
supabase 프로젝트를 만드는 지침을 설명해줘
````

**[45] 10-14 23:00**

````text
이렇게 설정하면 될까
````

**[46] 10-14 23:03**

````text
Access token 만료 시간은 기본값 1시간(3600초)을 유지합니다. 스펙 3.1.2와 같습니다.
URL Configuration의 Site URL은 기본값 http://localhost:3000 그대로 둡니다. Android 네이티브 로그인(ID token 방식)은 redirect를 쓰지 않습니다. 이 값은 §7의 브라우저 확인에만 쓰입니다.

이건 어디서 찾는거야?
````

**[47] 10-14 23:11**

````text
google cloud client가 2개 생성되어야하는거 맞아?
````

**[48] 10-14 23:37**

````text
일단 프로젝트를 만들어서 설정은 전부 했어. 다음 커밋 작업으로 넘어가자
````

**[49] 10-14 23:41**

````text
다음 작업으로 넘어가자
````

**[50] 10-15 00:06**

````text
배포 서버에 하는 설정 가이드라인
````

**[51] 10-15 00:12**

````text
ec2 서버의 .env파일 업데이트했어
````

**[52] 10-15 00:19**

````text
커밋했어. 다음 작업 진행하자
````

**[53] 10-15 00:31**

````text
다음 작업 진행해줘
````

**[54] 10-15 00:34**

````text
이번 브랜치에서 생긴 변화에 대해서 분석하고 다시 리뷰해줘.
````

**[55] 10-15 00:50**

````text
이제 docs, README 등 관련 문서 업데이트해줘.
먼저 바뀐 부분을 다시 짚어주고, 어떻게 업데이트할지 보여줘
````

**[56] 10-15 00:53**

````text
좋아 이대로 반영해줘. 로컬 테스트용 SQL은 넣지 않아도 돼. testing documentation은 나중에 작성할 예정
````

**[57] 10-15 00:58**

````text
PR하기 전, 우리 task의 요구사항을 빠짐없이 구현했는지 다시 확인해줘
````

**[58] 10-15 01:10**

````text
operator 전용 API의 OpenAPI 문서에 503을 추가해줘.
````

**[59] 10-15 01:55**

````text
:"Unsupported provider: provider is not enabled"} 오류 해결법
````

**[60] 10-15 02:02**

````text
그리고 PR 작성해줘.
실제로 구글 로그인 후 토큰을 받아서 토큰으로로그인 성공했어
````

### P10 guest search and permission checks — PR #26

**[61] 10-15 02:07**


**[62] 10-15 04:31**

````text
P10: Enable guest product search and enforce permissions on protected owner endpoints. [I2-05B]

위 작업을 진행하거야. 우선 계획 먼저 작성해줘
````

**[63] 10-15 04:37**

````text
상황:
- 게스트 검색은 이미 동작한다(GET /api/search/bars, GET /api/bars/{barId}/menu는 공개 API).
- 업주 관계(bar_owners)와 업주 신청은 Iteration 3이다. 지금 보호할 API는 operator 전용 API들이다.

docs/frontend_backend_api_spec.md 2.2(권한 표), 3.1.5(인증 오류와 공개 API 처리), 3.9, 3.10를 중심으로 판단해줘

점검하고 계획에 넣을 것:
1. 지금 구현된 모든 API가 2.2 표와 같은 권한으로 동작하는지. 다른 곳은 목록으로.
2. 보호된 API마다 게스트 401, customer 403, operator 성공을 확인하는 테스트가 빠짐없이 있는지.
   없는 것은 추가 계획에 넣는다. Supabase token과 임시 token 모두 확인한다.
3. 게스트 검색이 Google 로그인 도입 뒤에도 막히지 않는지. 만료되거나 잘못된 token을 보낸 경우 포함.
4. 배포 서버의 temp-login으로 누구나 operator token을 받을 수 있는 문제를 어떻게 다룰지 제안.
   서버 설정 변경은 내가 직접 하니, 코드나 문서에서 할 일만 제안해 줘.

Iteration 3 범위(업주 권한, 업주 신청)는 제외한다. 범위가 애매한 것은 근거와 함께 제안해 줘.
````

**[64] 10-15 04:50**

````text
D1~D4 모두 추천안으로 하는게 좋아보여.
````

**[65] 10-15 04:54**

````text
확인했어. C2 시작하자
````

**[66] 10-15 04:58**

````text
다음 작업 진행하자
````

**[67] 10-15 05:08**

````text
다음 작업 진행해줘
````

**[68] 10-15 05:13**

````text
이제 문서 작업으로 넘어가자. 수정할 부분을 먼저 보여주고, 내가 확인하면 수정해
````

**[69] 10-15 05:17**

````text
AGENTS.md에 추가하는 것은 좋아보여
operator 지정하는 SQL은 굳이 추가하지 않아도 될 것 같아. 일단 현재로서는 수동 DB 조작으로만 operator 역할이 부여된다는 정도로 짧게 설명하는게 어떨까
````


### Review of another author’s catalog PR and bar data

**[70] 10-15 14:00**

````text
pr 24 분석해줘.
````

**[71] 10-15 14:53**

````text
db의 base 정보로 사용하기 위한 값들이 들어있는거 맞아? v1과v2를 함께 사용하는거야?
````

**[72] 10-15 14:54**

````text
테스트를 전부 v2로 바꾸면 문제가 생길까?
````

**[73] 10-15 15:06**

````text
카카오맵에서 찾았어. 넣고나서 추가로 수정해야 할 부분 있을까?
````

**[74] 10-15 15:08**

````text
팀원이 곧 바꿀 예정이라 내가 4번 해서 커밋 쌓고, 머지해서 5번 하면 되는걸까
````

**[75] 10-15 15:09**

````text
진우님 먼저 푸시하고 내가 마지막으로 테스트 커밋 푸시해서 보면 되는거 아니야?
````

**[76] 10-15 15:11**

````text
그 테스트를 통과해야 ec2에서 seed 성공한다는 보장을 할 수 있는거지?
````

### Review of another author’s hybrid-extraction PR

**[77] 10-15 15:21**

````text
pr28도 분석
````

### A4 catalog-seeding workflow in GitHub Actions — PR #30

**[78] 10-15 18:00**

````text
env 파일의 특정 값만 서버에 접속하지 않고도 바꾸는 방법이 있을까? 예를 들어 extraction_mode 같은거
````

**[79] 10-15 18:01**

````text
커밋 없이도 하는 방법이 궁금해
````

**[80] 10-15 18:04**

````text
혹시 env파일 변경 말고..
db 적재하는걸 팀원이 하려면 어떻게 해야할까
````

**[81] 10-15 18:07**

````text
"Seed catalog" 수동 실행 워크플로
하는법 자세히 알려줘
````

**[82] 10-15 18:09**

````text
이건 자동으로 실행되게 하는건 아니고 반드시 수동으로만 되는거야?
````

**[83] 10-15 18:10**

````text
현재 seed_catalog의 흐름을 설명해줘. 어떤 파일을 대상으로 뭘 하는지
````

**[84] 10-15 18:18**

````text
그러면 1번 방향으로 진행하는게 좋겠다.
````

**[85] 10-15 18:26**

````text
one time setup은 지웠어. 직접 할일 자세히 설명해줘
````

**[86] 10-15 18:27**

````text
DEPLOY.md 195줄과 197줄에 "(below)"로 seed 키를 가리키는 문장이 남아 있는데, 이제 아래에 그 설명이 없어요. 문장을 고치거나 "(below)"를 빼 주세요

이건 직접 해줘
````

**[87] 10-15 18:30**

````text
ssh -i ~/bottlemap-seed [REDACTED:email] ls
[REDACTED:email]: Permission denied (publickey).
````

**[88] 10-15 18:34**

````text
PR 작성해줘
````

### P15 product-search response-field verification — PR #33

**[89] 10-17 20:01**

````text
P15: Check backend product search fields for bar identity, prices, pour sizes, and menu update dates. [I2-08A]

이거할거야. 작업 계획 작성해줘 검토해볼게
````

**[90] 10-17 20:06**

````text
위 작업을 진행할거야. GET /api/search/bars가 결과 카드에 필요한 값을 스펙 3.10.3대로 돌려주는지 점검해 줘.

1. app/services/search.py와 tests/test_search_api.py가 바 정보, 가격, 용량, 메뉴 갱신일 등 필요한 항목을 모두 검증하는지 확인하고, 빠진 경우는 테스트를 추가한다.
2. 코드와 스펙이 다르면 고치기 전에 알려 줘.
3. alias, empty 응답, 오류 처리는 P16 범위라 제외할게.

브랜치는 내가 새로 만들었어. 여기에서 진행하면 되고, 커밋은 내가 확인 후에 할게
````

**[91] 10-17 20:14**

````text
여기까지 하면 다른 할 작업이 있을까?
````

**[92] 10-17 20:19**

````text
거기서 말한 라이브 데모는 이미 끝나서 해당 내용 readme에 지워줘
````

**[93] 10-17 20:20**

````text
위스키복춘에는 seed 메뉴가 없다는 무슨 뜻이야?
````

**[94] 10-17 20:21**

````text
응
````

**[95] 10-17 20:22**

````text
pr 작성
````

### P16 Korean and English aliases, empty results, and search failures — PR #37

**[96] 10-17 20:24**

````text
P16: Test Korean/English product aliases, empty responses, and network/server search failures. [I2-08B]
이것도 P15와 비슷한데 계획 작성해줘. 내가 봤을땐 한국어/영어 별칭에 대해서는 같은 상품에 대해서 한국어/영문으로 검색했을 때 같은 응답이 나오는지 테스트를 추가해야 할 것 같아.
````

**[97] 10-17 20:25**

````text
너가 미리 확인했을 때 고칠 부분이 있어?
````

**[98] 10-17 20:26**

````text
응
````

**[99] 10-17 20:31**

````text
그럼 그거랑 이외에 작업 범위에 맞는 테스트를 검토해줘
````

**[100] 10-17 21:43**

````text
브랜드 이름으로만 될 별칭이 어떻게 추가된거야? 우리 로직에 문제가 있나
````

**[101] 10-17 21:46**

````text
b 안으로 하는게 좋은게 어차피 매칭에는 18을 의도했는데, 12만 나오면 어차피 age가 달라서 걸러지고 브랜드 검색으로 가서 18이 매칭되니까 괜챃은거지?
````

**[102] 10-17 21:49**

````text
1. 브랜드 이름으로 검색할 때 별칭에 따라 결과가 달라지는 이슈는 다음으로 해결하자
-> 검색어가 브랜드 별칭과 정확히 같으면 상품 별칭과도 일치하더라도 브랜드 결과(브랜드 상품 전체)를 보여 주기
````

**[103] 10-17 21:51**

````text
1. 브랜드 이름으로 검색할 때 별칭에 따라 결과가 달라지는 이슈는 다음으로 해결하자
-> 검색어가 브랜드 별칭과 정확히 같으면 상품 별칭과도 일치하더라도 브랜드 결과(브랜드 상품 전체)를 보여 주기

2. 하이픈, 공백 + 5개 브랜드 관련해서는 나중에 PR로 작성할게.

3. 실제 카탈로그 전수 검사에 대해서도 진행하자
````

**[104] 10-17 22:44**

````text
현재 변경 사항을 docs/의 md파일들에도 반영해줘
````

**[105] 10-17 22:46**

````text
브랜드를 먼저 시도하는 것으로 변경했을 때의 단점이, 상품 별칭이 정확하게 일치하는게 먼저 뜨지 않을 수 있을 것 같은데 이것을 보완해야 할 것 같아.
````

**[106] 10-17 22:50**

````text
B안으로 진행하자. 또한 다른 브랜드의 상품 별칭과도 일치 하는 경우에, 그 상품을 포함하도록 해줘
````

**[107] 10-17 22:58**

````text
2. `brand_aliases.normalized_alias` 정확 일치(해당 브랜드의 활성 상품 전체), `product_aliases.normalized_alias` 정확 일치, 상품 별칭 부분 일치 순서로 상품을 찾고 활성 상품이 나온 첫 단계에서 멈춘다. 브랜드 별칭과 정확히 같은 검색어는 상품 별칭과도 같더라도 브랜드 결과가 된다. 그래서 브랜드 이름은 어떤 표기로 검색해도 같은 상품 집합을 낸다. 이때 검색어와 같은 별칭을 가진 상품(다른 브랜드 상품 포함)을 결과 앞에 둔다. 검색 시점에는 임베딩과 LLM을 사용하지 않는다.

이 내용을 설명해줘
````

**[108] 10-17 23:04**

````text
검색어와 이름이 정확히 같은 상품을 맨 앞에 둔다는게,,,
여기에서 이름은 alias를 말하는거지?
````

**[109] 10-17 23:05**

````text
결론은 검색 결과 자체는 최대한 많이 보여주되 일치하는 것을 위쪽에 올려서 보여주는 것으로 되었다

이게 맞는거지?
````

**[110] 10-17 23:10**

````text
이제 다음 작업 진행하자
````

**[111] 10-17 23:12**

````text
계속 진행
````

**[112] 10-17 23:14**

````text
이제 실제 카탈로그를 통해 검사해줘.
모든 활성 상품의 검색용 별칭이 같은 상품 집합을 찾는지,
모든 브랜드 별칭이 같은 브랜드 결과를 내는지(상품 집합 기준)
등
````

**[113] 10-17 23:21**

````text
지금 상태는 P16의 한국어 영어 별칭 관련된거 끝난거야?
````

**[114] 10-17 23:25**

````text
이제 빈 응답에 대한 테스트 확인해줘. 내가 확인한 것으로는 이미 다 작성된 것 같은데 검토해줘
````

**[115] 10-17 23:26**

````text
세가지 모두 간단한거라 바로 진행해도 될 것 같아. 진행해줘
````

**[116] 10-17 23:30**

````text
네트웤, 서버 오류 처리 관련해서 진행하자. 내가 봤을때는 공통 형식이 없어서 지금  제각각으로 있는 것 같은데 그 점 포함해서 검토 먼저 해줘
````

**[117] 10-18 00:31**

````text
예상하지 못한 오류는 500 INTERNAL_ERROR로 통일하자. 프록시 오류 형식도 추천안으로 진행해줘
````

**[118] 10-18 00:54**

````text
계속 진행해줘
````

**[119] 10-18 01:24**

````text
p15는 이미 머지됨.p16에 대한 pr 작성
````

### P21 bar-menu and bar-detail API contract — PR #39

**[120] 10-18 01:38**

````text
P21 Finalize bar menu/detail API and map-coordinate contract, including missing-data behavior. [I2-11]
이제 이거 할차례인데, 이미 되어있는 부분도 있어서 이미 된 부분과 안된 부분 나눠서 분석해줘
````

**[121] 10-18 01:43**

````text
그거는 지금 작업해야겠다. 뭔가 추가할만한 부분은 없을까?
````

**[122] 10-18 01:47**

````text
진행해보자
````

**[123] 10-18 01:52**

````text
pr내용 써줘
````

### A9 public nearby-bars API — PR #43

**[124] 10-18 22:15**

````text
주변바 검색을 위해서 backend에서 bar 위치 api가 필요하다고 하네요
https://github.com/snuhcs-course/swpp-2026-project-team-19/blob/feature/i2-a7-a8-nearby-bars/docs/android_a7_a8_nearby_testing.md?utm_source=chatgpt.com
https://github.com/snuhcs-course/swpp-2026-project-team-19/issues/42?utm_source=chatgpt.com

이거 보고 내가 뭘 해야하는지 알려줘
````

**[125] 10-18 22:19**

````text
메뉴가 없는 바도 넣을지. Issue에는 "활성 업장 전부"라고 되어 있어요. 저는 포함하고, menuUpdatedAt 필드를 추가해 메뉴가 없으면 null로 보내는 걸 추천해요. 그러면 카드에서 메뉴가 없다고 표시할 수 있어요.
이것을 해보자.
우선 계획먼저 해줘
````

**[126] 10-18 22:24**

````text
I2-A9: 비로그인 손님도 쓸 수 있는 내 주변 바 API를 만든다. Issue #42, Draft PR #41를 참조.

계약 (스펙에 새 섹션으로 추가하고, 2.2 권한 표와 3장 API 요약 표에도 넣는다):
GET /api/search/nearby-bars?lat=&lng=&radiusMeters=500
- 권한: 공개 API다. 비로그인 사용자, customer, operator 모두 쓸 수 있다.
  토큰 처리(잘못된 토큰이면 401, 확인할 수 없는 토큰이면 비로그인 처리)는 GET /api/bars/{barId}/menu와 같다.
- lat, lng는 필수다. 범위는 2.1의 좌표 규칙을 따른다.
  radiusMeters는 정수이고 기본값 500, 1~3000이다.
- 반경 안의 활성 업장을 페이지 없이 전부 돌려준다. 비활성 업장은 넣지 않는다.
  메뉴가 없는 업장도 넣는다.
- 거리는 서버가 app/services/search.py의 distance_meters(하버사인 공식)로 계산한다.
  거리가 radiusMeters와 같은 업장도 포함한다.
  스펙에 "서버가 반경으로 거르므로 앱은 다시 거르지 않는다"고 적는다.
- 응답: {"items": [{barId, name, address, latitude, longitude, distanceMeters, menuUpdatedAt}]}
  - 거리 오름차순으로 정렬하고, 거리가 같으면 barId 순으로 정렬한다.
  - menuUpdatedAt은 menu_boards.published_at이다. 메뉴판이 없으면 null이다.
    메뉴판은 있는데 항목이 0개면 값이 있다(3.9.1과 같은 규칙).
  - 좌표는 Latitude/Longitude 타입을 쓴다(app/schemas/common.py).
- 근처에 업장이 없으면 200과 함께 items: []를 돌려준다.
- 오류: 422 VALIDATION_FAILED(lat/lng가 없음, 범위를 벗어남, radiusMeters가 범위를 벗어남), 500 공통 형식.
  요청 수 제한(429)은 없다.
- 위치 정보: 서버는 lat/lng를 DB에 저장하지 않는다.
  다만 URL에 들어가므로 접근 로그에는 남는다. 기존 검색 API와 같다고 스펙에 적는다.

구현:
- route는 얇게 두고, 로직은 app/services/에 둔다. 쿼리 수가 업장 수에 비례해 늘지 않게 한다.
- 업장 수가 적으니 우선 위도·경도 범위(bounding box)로 DB에서 먼저 거른 뒤 하버사인으로 정확히 거르는 정도로 충분하다. PostGIS는 쓰지 않는다.
- test_route_permissions.py에 새 route를 등록하고, OpenAPI 설명과 오류 응답을 기존 route처럼 적는다.

이렇게 해보자.
````

**[127] 10-18 22:31**

````text
반경 경계 관련해서는 추천하는 방식으로 구현해줘.
그리고 토큰을 검증하지 않는 방식이 나을 것 같아
스펙의 3.12로 추가해줘
우선 위 내용 바탕으로 스펙 먼저 작성해줘
````

**[128] 10-18 22:38**

````text
이제 구현과 테스트 진행해줘
````

**[129] 10-18 22:49**

````text
나머지 문서 작업도 진행해줘
````

**[130] 10-18 22:50**

````text
지금까지 커밋된거 안드쪽에서 원하는 내용 다 만족했는지 검토
````

**[131] 10-18 22:53**

````text
이슈에 답변 달기보다 pr을 이슈에 연결하는거 어때?
````

**[132] 10-18 22:54**

````text
응 pr 작성
````

### A16 remove location data from access logs, initial change — PR #45

**[133] 10-19 01:23**

````text
Android A7/A8 integration review (frontend owner): API spec 3.12 resolves the original complete-catalog/access contract blocker in #42. The public, unpaginated active-bar list, barId/name/address/latitude/longitude/distanceMeters/menuUpdatedAt, items: [] empty semantics and no Authorization header are sufficient. I wired GET /api/search/nearby-bars?lat=&lng=&radiusMeters=500 into Android PR #41, with DTO contract/JUnit tests. Android preserves server rounded integer meters (including 500.4m→500m) and does not re-filter or re-sort; null menuUpdatedAt displays a no-menu label.

Remaining cross-team verification: (1) PR #43 must merge/deploy before the release Android base URL can use it; please confirm deployed endpoint responds to guest requests. (2) Spec 3.12.3 states raw lat/lng remain in server URL access logs. Android now bypasses debug OkHttp logging for this route, but please review server access-log retention/redaction policy because this is precise foreground user location. No request to change the API field names or underlying DB is implied. (3) We will still verify completeness, 500m rounded boundary, and live Kakao map on Samsung once deployed. Thanks!


이런 코멘트가 왔어. 로그를 전체로 지우는 것보다 쿼리스트링에 있는 것만 저장하지 않는게 나을 것 같은데 어떻게 진행하는게 좋을지 추천해줘
````

**[134] 10-19 01:38**

````text
A로 진행하자
````

**[135] 10-19 01:43**

````text
아직 실사용자가 쓴건 아니라서 테스트할때 쓴 로그는 둘게
````

**[136] 10-19 01:44**

````text
이제 pr 올리자
````

### A16 revise access-log location handling and scope — PR #46

**[137] 10-19 01:45**

````text
이건 그 api에 대해서만 쿼리스트링을 저장하지 않는거지?
````

**[138] 10-19 01:46**

````text
그럼 유저분석같은게 나중에 필요할 일이 있을건데 그러면 어려워지지 않을까?
````

**[139] 10-19 01:47**

````text
그럼 다시 구현해줘. 위치 정보만 안나오도록
````

### System diagram

**[140] 10-19 01:53**

````text
우리 위키에 구조도 그림같은게 있을건데, 그거 다시 최신화해서 그려줄 수 있어?
````

**[141] 10-19 01:58**

````text
혹시 사진같은것도 넣을 수 있을까? 예를들어 EC2, GEMINI등 로고 같은거..
````

**[142] 10-19 02:00**

````text
로고도 직접 그린거야?
````

**[143] 10-19 02:01**

````text
지금 MENU IMPORT에 어떤 과정을 쓰고있어?
````

**[144] 10-19 02:02**

````text
이제 hybrid 방식으로 쓰는 것으로 알고있어
````

**[145] 10-19 02:04**

````text
1, 2 위치 바꾸는게 낫지 않을까
````

**[146] 10-19 02:05**

````text
png도 바꾼거 맞아?
````

### Making a seeded menu into a published menu

**[147] 10-19 15:36**

````text
시드메뉴 가지고 github actions로 카탈로그 DB에 적재하는건 했는데, 그걸 실제로 메뉴판으로 저장하는 것도 만들 수 있을까?
````

### P27 bar-menu API regression tests — PR #50

**[148] 10-20 17:04**

````text
P27: Test bar-detail menu API, update times, missing fields, and recoverable errors
위 작업을 진행할거야.


이미 대부분의 테스트가 있는 것 같아. 반드시 추가해야할 테스트는 다음과 같다고 생각했어
추가할 테스트:
1. 스펙 3.9.2에서 메뉴 등록 작업이 ready_for_review이거나 failed여도 메뉴 API는 기존 게시 메뉴를 그대로 돌려준다.
   tests/review_support.py의 upload_sample_review를 활용한다.
2. 같은 업장의 세 값이 같다: 검색 menuUpdatedAt(3.10), 주변 바 menuUpdatedAt(3.12), 메뉴 API publishedAt(3.9).
3. 메뉴 API에서 DB 오류가 나면 500 INTERNAL_ERROR를 공통 형식으로 돌려주고, 응답에 내부 정보가 없다.
   tests/test_errors.py의 database_down 패턴을 따른다.

우선 또다른 테스트할 항목이 있는지 검토해줘
````

**[149] 10-20 17:08**

````text
추가로 테스트할 것 추천한것은 확인했어. F에 대해서는 지금 동작을 유지하는 방향으로 하자.
````

**[150] 10-20 17:28**

````text
그건 테스트에 포함하지 않기로 결정함.
pr 작성해줘
````


### A20 bar-name search and map-area API — PR #54

**[151] 10-21 01:40**

````text
최신 API 명세에는 업장명 검색용 GET /api/search/bar-names가 정의되어 있지만, 현재 Backend 라우트에는 구현되어 있지 않습니다. 따라서 이번에는 Backend를 수정하지 않고 현재 지도 영역에서 조회한 BottleMap 업장을 이름·주소로 검색하는 기능을 추가하겠습니다. 이렇게 하면 Geocoder가 모르는 등록 업장도 조회된 지도 영역 안에서는 찾을 수 있습니다.
라고 하는데 
````

**[152] 10-21 01:43**

````text
그러면 api를 따로 정의하는게 나을까?
````

**[153] 10-21 01:44**

````text
pr #53 참고해봐.
````

**[154] 10-21 01:46**

````text
1, 2한번에 하고싶어. bar-names를 확장하는것으로 가능할까?
그리고 3번은 뭔지 다시 설명해줘
````

**[155] 10-21 01:54**

````text
그러면 우선 명세 먼저 작성하도록 계획 작성해줘. (일단 1, 2만 할거야)
````

**[156] 10-21 02:06**

````text
3번에 대해서는 이번 범위는 아니지만 android 내 기능이 있어서 겸사겸사 포함해서 구현했다고 하는데, 지금 할 때 포함해서 구현하는게 좋을까?
````

**[157] 10-21 02:13**

````text
지도 화면(#53)용 백엔드 API 두 개의 명세를 작성한다. 이번에는 docs만 고치고 코드는 건드리지 않는다.

#53의 지도 검색은 이미 불러온 업장(최대 반경 3 km) 안에서만 이름으로 찾고, 3 km보다 넓은 화면은 일부만 보여 준다.

1. GET /api/search/bar-names (스펙 3.11.11) 확장: 기존 규칙은 그대로 두고, items[]에 latitude, longitude를 추가. 3.9.4 좌표 규칙을 따르고 null이 아니다. 용도는 고객 지도 검색.

2. GET /api/search/map-bars 신설 (3.13)
   - 입력: south, west, north, east (WGS84). 지도에 보이는 영역이다.
   - 결과: 영역 안의 활성 업장 전부. 페이지가 없고 자르지 않는다. 경계 위의 업장도 포함한다.
   - 항목은 3.12에서 distanceMeters만 뺀 형식이다: barId, name, address, latitude, longitude, menuUpdatedAt.
   - 정렬: barId 순 (지도 마커용이라 결정적이기만 하면 된다).
   - 메뉴가 없는 업장도 포함한다 (3.12와 같다).
   - 영역 상한은 값을 제안하고 근거를 적는다
   - 공개 API이고 Authorization 헤더를 읽지 않는다 (3.12와 같다).
   - 위치 정보: 영역 좌표도 사용자 위치를 드러내므로 DB에 저장하지 않고, 접근 로그에서도 지운다고 적는다(3.12.3처럼).

끝나면 커밋하지 말고, docs에서 바뀐 부분, 정한 규칙의 근거를 알려줘.
````

**[158] 10-21 02:20**

````text
지금 docs 수정했는데 확인해줘
````

**[159] 10-21 02:22**

````text
AGENTS.md의 공개 API 목록에도 추가해줘
````

**[160] 10-21 02:24**

````text
GET /api/search/bar-names 를 명세에 따라 구현해줘
````

**[161] 10-21 02:32**

````text
hasOwner는 현재 false가 되는게 맞고, 스펙에도 그렇게 적어줘.
I3에서 업주 관련 기능이 만들어지면 수정될거야
````

**[162] 10-21 02:37**

````text
GET /api/search/map-bars도 명세에 따라 구현해줘.
````

**[163] 10-21 02:44**

````text
이제 더 할부분은 없는거지?
````

**[164] 10-21 02:45**

````text
pr 작성해줘
````

### Rename a catalog bar — PR #55

**[165] 10-21 02:48**

````text
지금 바 데이터에서 "수이바"를 "수이" 로 명칭을 변경하고 싶어 어느 부분을 고쳐야하는지 검토해줘. 이미 DB에 등록된 사항은 내가 수동으로 수정할 수 있어
````

**[166] 10-21 02:55**

````text
계속 진행해줘
````

**[167] 10-21 03:01**

````text
간단 pr 작성
````

### Improve architecture-diagram readability

**[168] 10-21 04:45**

````text
여기 그림이 github wiki에서 그렇게 가독성이 좋지 않은 것 같은데, 더 가독성 좋게 표현하는 툴이나 방법 있을까?
````

**[169] 10-21 04:46**

````text
d2는 어때?
````

**[170] 10-21 04:48**

````text
draw.io는 설치 필요해?
````

**[171] 10-21 04:49**

````text
응 해봐
````

**[172] 10-21 04:55**

````text
확실히 좋아졌네. 예전에 high level architecture도 이렇게 만든거야?
````

**[173] 10-21 04:56**

````text
위키의 그림 바꿔줘
````

### P39 failure-check PR — PR #56

**[174] 10-21 13:12**

````text
Verify existing backend pytest/coverage workflow and pull-request success/failure behavior. [I2-20A]
이거 할건데, 우선
실패 확인용 브랜치 만들어서 커밋해줘
````

**[175] 10-21 13:15**

````text
이제 커버리지 98퍼센트 아래 체크하도록 작성해줘
````

**[176] 10-21 13:19**

````text
테스트가 tests/test_search_api.py까지 하고 멈춰있어
````

**[177] 10-21 13:28**

````text
FAIL Required test coverage of 98.0% not reached. Total coverage: 97.60%
이렇게 뜨지만 ci 자체는 성공 초록 체크표시 떠
````

**[178] 10-21 13:30**

````text
TOTAL	3682	61	742	25	98%	summary는 이렇게 뜨네 보니까? 반올림되나?
````

**[179] 10-21 13:32**

````text
확인해줘
````

### P39 coverage-threshold fix — PR #57

**[180] 10-21 15:08**

````text
우선 지금 실패 확인용 브랜치니까 먼저 여기서 테스트해보고, 실제 반영될 사항을 따로 브랜치 만들어서 ㅎ ㅐ보자
````

**[181] 10-21 15:11**

````text
정상적으로 실패하는 것 확인. main용 브랜치 만들어서, 수정사항만 반영
````

**[182] 10-21 15:13**

````text
PR 간단 작성
````

### P40 regression-test scenario instructions — PR #60

**[183] 10-22 00:43**

````text
Extend backend automated regression coverage for guest search, login, and bar-detail APIs. [I2-20B]
위 task를 진행하자. 현재 테스트가 어디까지 커버하고있는지 분석하고, 부족한 부분을 찾아줘
````

**[184] 10-22 00:47**

````text
G1 G2 G3 L1진행하면 좋을 것 같아.
operator 입장에서 비활성 업장을 보는 경우는 사실상 거의 없어서 테스트가 필요없을 것 같아.
````

**[185] 10-22 00:49**

````text
pr 작성하자
````

---

## Hojin

Times are KST.

### I2 ! PM

#### I2 ! PM — Iteration 2 kickoff planning and assignment of team responsibilities

**[1] 10-10 04:09**

````text
요구사항

1. docs에 정리한 내용들의 가독성이 안좋음. 가독성 개선 필요. 가능하다면 시각화 자료도 첨부요망.(이전 대화에서 한 것처럼)
2. frontend에서 wireframe 작업을 훨씬 구체적으로 진행하여 UI/UX에서 실제 구동 가능한 어플리케이션 수준까지 향상 필요. (어플리케이션 flow를 매우 구체적이고 세밀화하여 표현 필요)
3. 회의 결과 naver 검색 api를 활용하는 방향으로 정함. 다만 완전 자동화가 아닌 최대한 네이버 검색으로 자동화, 신뢰도가 낮으면 업주가 직접 정보 입력 (이때 신뢰도 수치 정해야 함)
4. 최대한 멤버 별 역할이 침범 당하지 않는 선에서 업무 분할 할당
5. 현재 임의 가용시간과 실제 작업 예상 시간의 차이가 커서 task를 더 세분화하여 예상 가능한 모든 시나리오를 작성해 놓아라
6. 구글 혹은 카카오톡 로그인 기능 구현 필요

위 내용을 반영해서 Iter2 개인별 task와 전체 task 문서에 다시 재작성하여 정리하여라

그리고 kickoff 회의에서 fix해야 하는 사항들을 모두 1011 kickoff 탭에 정리하라

[https://docs.google.com/document/d/1VAjLY7Gtkd_ZIcZKfK_emWh_1L2JANWqiykkrlBr2aQ/edit?tab=t.z3ye1oyu9fve](https://docs.google.com/document/d/1VAjLY7Gtkd_ZIcZKfK_emWh_1L2JANWqiykkrlBr2aQ/edit?tab=t.z3ye1oyu9fve)
````

**[2] 10-10 19:46**

````text
이번에 신규로 추가한 테스트 케이스 task는 굳이 각 담당자가 각 테스트 케이스를 만드는 것보다는 한명이 맡아서 테스트 케이스 업무를 전부 처리하는 것이 더 일관적이고 좋아보여

그리고 docs에 정리할 때 신규 task로 분리하여 따로 작성하지 말고 기존 문서에 알맞은 위치에 배치해서 더 가독성이 좋도록 해줘 그냥 시각화 부분은 없애도 좋을 것 같고 task 들을 표로 정리하면 더 깔끔할 것 같아.
````

**[3] 10-10 19:57**

````text
i2 전체 task docs는 다음과 같이 정리하면 좋을 것 같아
표 형식으로
남호진 | 양해울 | 박진우
task1   | task2 | task3 |
          task4(공통)
task5 |      |        |  <- critical path
task6 |    task7      |

이렇게 정리하면 시간 순으로 어떤 식으로 일이 진행될지 한눈에 보기 쉬울 것 같아. 그리고 docs 두 문서 모두 표 앞서 있는 텍스트 들도 정리해서 가독성을 높여줘
````

**[4] 10-10 20:02**

````text
테스트 케이스 작업 책임자를 남호진이 아닌 다른 멤버에게 업무 분담하는 것으로 가용시간 문제를 완화해줘
````

**[5] 10-10 23:24**

````text
회의록의 1011 kick off 진행을 위한 간단한 ppt를 만들어줘
````

#### I2 ! PM — Refining task granularity, effort estimates, and the iteration schedule

**[6] 10-11 17:11**

````text
지금 task 버전이 너무 세분화한 것 같아서 다시 세우려고 해. 
우선 task들을 봤을 때 어떤 것을 해야하는지 이해가 어려운 것들도 있어서 사람이 읽었을 때 직관적으로 이해 가능하게 task를 나누고 굳이 나눠도 되지 않는 것들 (ex. 남호진 wireframe 작업)은 합쳐도 될 것 같아.

회의록의 1011 kickoff 탭에서 결정된 사항을 보고 잘 판단해줘. 또 proposal과 req & spec 문서도 한번 더 확인해줘.

task의 문서 양식은 지금 양식으로 해줘

[Attachment: 붙여넣은 텍스트(1).txt]
````

**[7] 10-11 17:39**

````text
지금 버전에서 조금만 세분화 해서 ai agent와 협업할 때 task를 완벽히 이해하고 바로 작업을 진행할 수 있도록 해줘
그리고 현재 예상 가용시간을 10시간 인것도 있고 너무 오래 걸리게 상정한 것 같아서 최대 4h을 넘지 않도록 조금 더 짧게 잡아도 될 것 같아. 비율과 task 난이도를 생각해서 조정해줘.
0.5h 이런식으로 .5 단위로 쪼개도 돼
````

**[8] 10-11 17:49**

````text
지금 이 버전의 task 계획을 확정하고 sheet의 schedule 탭에 정식으로 schedule을 등록하면 될 것 같아. iter1에서 schedule을 어떻게 등록했는지 꼼꼼히 살펴보고 반드시 같은 양식으로 schedule sheet를 채워줘. buffer도 고려해야 할 수도 있고 추가 task가 생길 수도 있어. 충분히 고민해서 필요하다면 추가해도 돼.&#x20;
[https://docs.google.com/spreadsheets/d/10qN9zPfC1f2wMGWWC0PBmljBa0ui8VNrWv9WpvJAB6g/edit?gid=1533464390#gid=1533464390](https://docs.google.com/spreadsheets/d/10qN9zPfC1f2wMGWWC0PBmljBa0ui8VNrWv9WpvJAB6g/edit?gid=1533464390#gid=1533464390)
````

**[9] 10-11 17:55**

````text
영어로 다시 작성해주고 지금 iter2 섹션을 보면 몇 줄 당 1개의 굵은 선으로 분리되어 있는데 굵은 선은 iter 끼리의 분리 선이므로 기존의 얇은 선으로 바꿔줘. 그리고 기존에 mideterm 발표나 kickoff 미팅들도 시간 순에 맞춰서 다시 잘 조정해줘.

그리고 docs에서도 sheet에서도 DOD에 대한 부분은 없어도 될 것 같아. task를 조금 더 상세히 설명하는 것으로 대체해줘

이번 작업으로 task schedule을 확정하자
````

#### I2 ! PM — Monitoring Iteration 2 progress and preparing team discussions

**[20] 10-14 17:42**

````text
10/14 오늘 회의를 진행하려고 하는데 어떤 것들을 의논하면 좋을지 회의록 docs의 10/14 탭에 간략하게 작성해줘
````

#### I2 ! PM — Reviewing CI readiness, beta delivery timing, and quality gates

**[41] 10-18 03:11**

````text
회의록 1018 탭에 스케쥴의 진행 상황을 보고 무엇을 의논하면 좋을지 저번처럼 간략하게 작성해줘. 일정이 약간 촉박해져서 (10/19까지 mid-presentation 자료 제출) 조금 서둘러야 할지 몰라. 발표 자료만 10/19까지이고 실제 발표는 10/21 부터이니 10/20에 필요한 추가 구현할 시간은 있을 것 같아. 발표 자료 구성은 다음과 같이 해야 해.

- 발표자료는 아래 구성에 따라 작성해 주세요 (총 9–11장)
  - **Title & Concept:&#x20;**&#xD300; 소개와 프로젝트 핵심 개념 (1p)
  - **Motivation & Competitive Landscape:&#x20;**&#xD574;결하려는 문제, 타깃 사용자, 기존 서비스와의 차별점 (1p)
  - **Key Features:&#x20;**&#xC8FC;요 사용 시나리오와 핵심 기능 (1p)
  - **Demo Video:** 현재 구현된 주요 기능의 시연 (1p)
  - **System Architecture:&#x20;**&#xC804;체 시스템 구조, 구성요소별 역할과 데이터 흐름 (1p)
  - **Technical Depth:&#x20;**&#xD575;심 기술적 문제 한 가지, 해결 방식, 선택 근거와 현재 검증 결과 (1–2p)
  - **PM Summary:&#x20;**&#xD300;원별 역할과 기여, 주요 이슈·PR 등 Git 활동 요약, 현재 진척도 (1p)
  - **Next Steps:&#x20;**&#xCD5C;종 결과물의 범위와 남은 구현 계획 (1p)
  - **AI-assisted Development Reflection:&#x20;**&#x41;I 사용 방식, Spec을 주는 방식, 생성 결과의 검토·검증 방식, 효과 및 한계 (1–2p)
- 팀당 시간은 **11분(발표 8분 + Q&A 3분)**&#xC785;니다. 팀 수가 많아 일정이 빠듯하니, 발표를 준비하실 때 8분 내에 마칠 수 있도록 분량에 유의해 주세요.
- 발표자료는 영어로 작성해 주시고, 발표는 한국어와 영어 중 편한 언어로 진행하시면 됩니다.

우선 현재 진행 상황에 맞춰서 아래 링크 google ppt에 발표 자료 초안을 작성해줘. 발표 자료 구성에 대해서는 다음의 안내도 참고하면 좋을 것 같아

공지된 항목들은 모두 포함해주시되, 각 항목의 상세한 내용을 슬라이드에 모두 담으실 필요는 없습니다. 발표자료의 가독성을 위해 내용을 간소화하고, 이해를 돕기 위한 사진이나 핵심 내용 위주로 슬라이드를 구성한 뒤 구두 발표를 통해 설명해주셔도 충분합니다.

@제목 없는 프레젠테이션

[Attachment: 제목 없는 프레젠테이션.pptx]
````

**[42] 10-18 03:30**

````text
회의록에 작성한 것은 영어가 아닌 한글로 바꿔줘. 앞으로 회의록에는 반드시 한글로 작성해줘
````

**[43] 10-18 19:41**

````text
이전에 올려준 발표 자료 구성을 보고 각 팀원의 담당 영역에 맞게 슬라이드 구성을 나눠줘. pm이 해야 하는 부분은 남호진이 담당하면 돼.
````

#### I2 ! PM — Coordinating external user testing and reprioritizing remaining work

**[51] 10-19 04:21**

````text
@발표 자료 내용
위 링크에 발표 자료에 합쳐야 하는 것들을 collect하기로 했어. 아직 tech depth (박진우) 탭에는 채워지지 않았지만, 이전에 업로드해준 bottlemap ai 2차결과 pdf 내용을 참고하면 충분히 발표자료로 활용할 수 있을 것 같아 (만약 충분하지 않다고 생각이 든다면 중단하고 얘기해줘)
이제 우리가 만드는 모든 슬라이드를 발표자료내용 docs를 참고해서 완성해줘. 지금 남호진 담당 슬라이드 디자인처럼 깔끔하게 하면 좋을 것 같아.
지금 바로 슬라이드 작업하지 말고 발표 자료 내용에 해당하는 탭에 일단 먼저 정리해줘
&#x20;ai assistance 10번 슬라이드는 모두의 의견과 자료가 필요해 보이지만 거의 다 비슷하게 사용했을 것 같으니 이전에 올려준 ai collaboration 문서와 지금 docs의 부분, 그리고 내가 다른 채팅방에서 대화 내역을 업로드해줄테니 잘 요약해서 발표 자료에 핵심을 잘 담아주면 될 것 같아. 우선 발표 자료 내용 docs의 ai assistance 탭에 나의 경우에 대해서 이미 작성된 형식과 똑같게 정리 해줘.

[Attachment: 발표 자료 내용.docx]

[Attachment: ChatGPT-PR 검토 및 병합 판단-20261019-0418.md]

[Attachment: ChatGPT-I2 ! Frontend Plan Review-20261019-0418.md]

[Attachment: ChatGPT-Android 구현 검토-20261019-0418.md]

[Attachment: ChatGPT-Android Skeleton-20261018-2334.md]
````

**[52] 10-19 04:28**

````text
좋아 이제 슬라이드 작업을 시작해줘. 참고로 pm summary 부분은 지금은 10/18 기준이지만 10/19 기준으로 최종 발표 자료 점검 때 수정할거야. 이 부분은 나중에 수행해줘.
````

**[53] 10-19 15:18**

````text
지금 팀원 (박진우)가 발표 자료 내용에 ai assistance에 대해 내용을 추가했고 발표 슬라이드에 8,9,13 페이지를 추가하였어 보고 적절히 합쳐줘
````

#### I2 ! PM — Preparing the midterm presentation and consolidating test findings

**[56] 10-19 16:46**

````text
1. 이제 10/19 기준으로 pm summary 수정해줘

2. Illustrative UI — sample bar names and prices are not live product data. 이런식으로 매우 작게 작성한 것은 꼭 필요한 내용이야? 그렇지 않으면 없애는게 나을 것 같아

3. Demo video는 url로 삽입할 거야

4. 5 페이지에서 menu processing  칸이 밑의 작은 글씨들 때문에 내부의 글자가 박스 밖으로 나왔어 작은 글씨를 없애도 된다면 없애서 이를 올바르게 해줘

5. next steps 페이지의 내용에 대해서

   1. Heuristic Evaluation 전까지 owner flow 완성. owner 업장 인증/등록 -> owner의 업장별 관리 페이지 -> owner 메뉴 등록 등 전체 owner flow UX 완성. 그리고 지금 적혀 있는 것처럼 메뉴 추출 성능 개선, 새로운 프로덕트 등록시 human decision ui 등등 개선
   2. evaluate 단계에서 customer + owner flow polish 하여 진짜 프로토타입 배포
   3. final release에서는 최대한 출시 앱 수준까지 기술 수준을 개선

6. BOTTLEMAP  /  TEAM 19

   10 / 10

이렇게 밑에 페이지가 어딘지 안 나타내도 될 것 같아

참고로 스케쥴 시트에서 hold인 것은 그 task를 완료하지 않은 것이 아니라 다른 A{n}이렇게 추가 task로 나눠서 수행했거나 다른 task 에 겹쳐서 수행 할 필요가 없어졌거나 그래서 그런거니 수행하지 않았다고 보지 않아도 될 것 같아. 그리고 5번 페이지 system architecture에 발표 자료 내용에 있는 system architecture 탭의 사진을 삽입하면 좋을 것 같아. 텍스트는 줄여도 되니 사진을 우선적으로 삽입해줘.
````

**[57] 10-19 17:12**

````text
슬라이드 전체 서식을 한번 더 검토해서 통일해주고 (페이지별 제목 위치, 색상, 크기 등/글자 글꼴 등) demo video 페이지에 url은 위에 박스에 삽입하면 되니 여백에 demo video 이해에 도움이 될만한 것을 작성해도 될 것 같아. 
그리고 최종적으로 demo video 시나리오 가이드와 발표 스크립트 초안을 작성해줘
````

**[58] 10-19 18:40**

````text
demo video에서 owner flow도 어느정도 보여줄려고 해

bar select -> 사진 갤러리에서 선택 / 앱에서 사진 찍어서 추가하기 -> 추출 -> 추출 완료 화면

이렇게 하면 될 것 같아.

이걸 반영해서 발표 슬라이드, 발표 스크립트, 데모 비디오 시나리오 등을 수정해줘
````

**[59] 10-19 19:22**

````text
몇 가지 질문이 있어

1. 스크립트에서 slide 6 부분의 "보지 않았던 두 바의 메뉴 사진 14장, 총 326개 항목에서 이름·가격·제공 형태까지 맞춘 추출 정확도는 94.5%였습니다" 에서 보지 않았다는게 뭘 말하려는 건지, slide 7에서 "저희는 규칙으로 먼저 판단하고" 이것도 뭘 말하려는 건지, "한 번 확인하면 되는 항목은 14개에서 82개로 늘었습니다." 이것은 자칫하면 부정적으로 들릴 수 있을 것 같은데 맞는것인지
2. 수업 자료 소스를 꼼꼼히 검토해서 "저희 팀은 AI를 코드 작성뿐 아니라 설계 검토와 테스트 작성, PR 리뷰에도 활용했습니다." 이 부분에서 ai를 이런 작업에서 활용해도 괜찮은 것인지 강의 자료에서 어떻게 판단하는지 알려줘. 만약 ai를 활용하면 안되는 부분이 있다면 슬라이드와 스크립트를 수정해야 할 것 같아.
````

**[60] 10-19 19:32**

````text
그럼 슬라이드 수정사항을 반영해서 슬라이드 수정해주고
발표 스크립트에서 "보지 않았던" -> "새로 등록하는" 으로 "규칙으로 먼저 판단한다" -> "정해진 규칙에 따라 먼저 매칭한다" 로 수정하면 좋을 것 같아
LLM 후보 추천을 추가하면서 업주가 직접 상품을 입력해야 하는 항목이 92개에서 34개로 감소했습니다. 대신 많은 항목을 추천 결과의 확인만으로 처리할 수 있게 되어 업주의 입력 부담을 줄였습니다. 이것도 수정하면 좋을 것 같아

slide 10도 일단 반영해주는데 전체 발표 예상 시간이 7분 30초 이내가 되도록 (demo video 1분 30초 포함) 분량을 잘 조정해줘
````

**[61] 10-19 23:49**

````text
7페이지의 내용이 약간 수정되어서 이거에 맞춰서 발표 스크립트 7페이지에 해당하는 것만 제공해줘

1. LLM 도입하면 130건 미확인중에 80건 정도가 정상처리 됩니다
2. 확인해보니까 사진당 편차가 크긴 란데
3. 최대 70초도 되네요
4. 아무래도 LLM을 걷어내고 쓰는게 시연영상에도 맞고 견고하게 되는 것 같아서
````

#### I2 ! PM — Final midterm presentation preparation and Iteration 2 wrap-up

**[67] 10-21 02:19**

````text
10/21 TA meeting을 위한 자료를 준비해야해 @TA meeting

1. 3번 슬라이드의 live demo video url은 내가 준비할게
2. 5번 슬라이드는 아직 작업하지 마
3. github는 ta meeting 전까지 계속 작업이 올라갈 수 있지만 일단은 현재 기준으로 하면 되고 pr에 있는 draft도 ta meeting 전에 merge 될 것 같아서 만약 포함해야 한다면 포함해도 돼. (backend 라우트에 구현 예정이여서 코드 수정 예정)

전체적으로 이전에 작업한 중간발표 자료의 내용을 참고하면 큰 어려움 없을거야. 그래도 작업하기 전에 우리 프로젝트 드라이브와 깃허브, figma 등등 모든 소스를 꼼꼼히 살펴서 최신 버전으로 자료를 구성해줘

참고할 이전 ta meeting 자료를 첨부해줄게. 첨부 pdf 처럼 모든 내용을 꽉꽉 담을 필요는 없고 핵심적으로 보여줄만한 것 위주로 구성하면 돼.

[Attachment: TA meeting.pptx]

[Attachment: (Team19)TA Meeting Template (1).pdf]
````

**[71] 10-21 04:50**

````text
현재 업데이트 된 깃허브와 스케쥴 시트 등을 검토해서 2,4,8 페이지를 업데이트해줘.

그리고 discussion 부분은 우리가 현재 겪고 있고 고민인 문제를 작성해야 하는데 지금 작성해준 것은 맞지않아

실제로는

1. owner Ux 문제: 실제로 업장을 업주가 직접 등록하거나 자신의 업장 페이지를 관리하기 위해 최초 업장의 업주 인증? 제휴? 같은 실제 관계 증빙 같은 절차. -> 아직 고민 중. 다른 비슷한 B2C 어플의 사례를 더 살펴보고 결정 예정
2. 메뉴 추출, 소비자 검색, 메뉴 등록 등 전반적인 alias나 ai 관련 그런 것들의 성능 개선 -> iter3에서 임베딩 실험 및 도입 결정

discussion도 업데이트해줘.&#x20;

그리고 **TA INPUT: beta acceptance bar, reliable fallback demo and usability priorities 이건 무슨 뜻이야? 왜 작성한거야?**
````

**[72] 10-21 15:46**

````text
업데이트 된 design documentation 문서와 업데이트 된 req & spec, design docs 문서를 꼼꼼히 검토해서&#x20;

5번 슬라이드 작업과

6번 슬라이드 최종 업데이트 진행해줘

4번 슬라이드에서 기존 templete에 내용이 충실하지 않은 것 같아서 다시 한번 작업해줘. 이전에 내가 #53이 pr draft 였다가 merge 했다는 것에 너무 신경쓸 필요 없이 현재 github와 implementation을 기준으로 4번 슬라이드를 새로 작업한다고 생각해줘

- List your working Git branches
- For each branch, briefly explain its **purpose**, **origin branch**, and **merge plan**
- Anything you would like to share about your implementation

[Attachment: Design-Documentation.md]

[Attachment: Requirements-and-Specifications.md]

[Attachment: Testing-Documentation.md]
````

**[73] 10-21 16:02**

````text
templete에 따른 schedule 시트 캡쳐도 첨부하라고 되어 있는데 모든 것을 담긴 어려울 것 같은데 어떻게 어디를 캡쳐하는 것이 좋을지 알려주고

이 발표 자료의 발표 스크립트를 작성해줘. 분량은 7~10분 이내로 해줘. 최대한 핵심 사항은 전달하면서 간략한게 좋을 것 같아.
````

**[74] 10-21 17:06**

````text
내가 잘 모르는 담다 업무가 아니거나 내 영역이지만 내 리뷰가 많이 없어서 이해가 필요한 문장들을 작성할테니 추가 설명을 부탁해

마지막은 AI 테스트를 GitHub Actions에서 실행하고, 테스트가 임의로 삭제되거나 건너뛰어지는 문제를 감지하도록 한 작업입니다.
Android의 MVVM 구조
Android에서는 JUnit 기반 단위 테스트 53개가 통과했으며, 검색·바 상세·로그인 상태 관리와 API 데이터 변환 등을 검증했습니다.
Backend에서는 PostgreSQL을 이용한 테스트 807개가 통과했고, 커버리지 98.93%를 기록했습니다.
AI는 총 141개의 테스트가 수집되어 140개가 통과했고, 실제 외부 CLOVA API 호출이 필요한 테스트 1개는 허용된 조건에 따라 제외되었습니다.
AI 모듈별 커버리지도 측정해 설정한 목표를 달성했습니다.
다만 **Android의 코드 커버리지는 아직 측정하지 않았습니다.** 또한 CI에서 단위 테스트가 통과했다고 해서 실제 Google 로그인이나 Kakao Map 동작까지 보장되는 것은 아니기 때문에, 이러한 부분은 실기기 테스트로 별도 확인하고 있습니다.
````

### Android UI UX 작업!

#### Android UI UX 작업! — Refining Figma user flows and Android UI/UX designs

**[10] 10-12 21:39**

````text
![image.png](https://chatgpt.com/backend-api/estuary/content?id=file_0000000056cc81ffba0ef6866f23668e&ts=497924&p=fs&cid=1&sig=e48485bfd0b136e0959153fcd7b9d38c99148768f721929ba816b7b175106d2b&v=0)

# BottleMap I2 — Android UI/UX & Figma Design

## 1. 작업 목표

BottleMap Iteration 2의 Android UI/UX와 Figma Clickable Prototype을 제작하려고 합니다.

이번 작업은 I1에서 제작한 Wireframe을 기반으로, I2 소비자 중심 기능에 맞게 UX를 개선하고 시각적 완성도를 갖춘 High-Fidelity UI를 제작하는 것이 목표입니다.

특히 이번에는 **검색 화면(Search Screen)과 바 상세 화면(Bar Detail Screen)의 UI 디자인을 먼저 완성하고**, 이 두 화면을 기준으로 디자인 시스템을 확정한 후 나머지 화면으로 확장하고 싶습니다.

단순 Wireframe이 아니라 실제 Android 앱으로 구현할 수 있는 수준의 디자인을 목표로 합니다.

## 2. 참고 자료

### I1 Figma Wireframe

[https://www.figma.com/design/IvR6zZcQB5dsp0TRtqmWHq/BottleMap-Wireframe?t=pkLVGIjtiIdsZZwO-0](https://www.figma.com/design/IvR6zZcQB5dsp0TRtqmWHq/BottleMap-Wireframe?t=pkLVGIjtiIdsZZwO-0)

기존 Figma 파일을 먼저 분석해주세요.

- 기존 화면 구성
- 공통 UI 컴포넌트
- Navigation 구조
- 레이아웃과 간격
- Android 구현과 연결되는 부분
- I2에서 재사용할 수 있는 요소

I1 디자인을 무작정 폐기하거나 처음부터 재구성하지 말아주세요.

### 수정된 I2 UX Diagram

이번 메시지에 함께 첨부한 `bottlemap_i2_ux_flow.png`를 기준으로 작업해주세요.

**가장 중요한 결정은 비로그인 사용자도 검색 기능을 이용할 수 있다는 점입니다.**

- Guest도 주류 검색 가능
- Guest도 검색 결과, 바 상세, 지도 확인 가능
- Google 로그인은 선택 사항
- 로그인 취소나 실패 후에도 Guest 검색 가능
- 로그인 회원은 세션을 유지하며 메인 화면 진입
- 업장 등록 및 메뉴 업로드는 I3로 연기

첨부 다이어그램을 분석하고, Android Navigation이나 UX 측면에서 문제가 있다면 수정안을 제시해주세요.

## 3. 공식 I2 작업 범위

### I2-P6 [I2-04A]

Guest Browsing, Google Sign-in, Whisky Search, Results, Android Navigation을 포함한 전체 UX Flow를 확정합니다.

### I2-P7 [I2-04B]

Bar Detail 및 Map 화면의 Clickable Figma Prototype을 제작합니다. 메뉴, 위치, 뒤로 가기 등의 상호작용을 포함합니다.

### I2-P8 [I2-04C]

Empty Results, Errors, Retries, Return Navigation을 검토하고 개선합니다.

I2-P6, P7, P8을 완료하는 것이 이번 작업의 공식 목표입니다.

디자인 시스템 정립과 검색 화면의 시각적 개선은 이 세 작업을 효율적으로 완수하기 위한 설계 활동입니다. 별도의 대규모 리디자인으로 작업 범위를 확장하지 말아주세요.

## 4. 가장 중요한 작업 전략

이번 Figma 작업은 다음 순서로 진행합니다.

**Phase 1 — 기존 설계 분석**

I1 Figma Wireframe과 수정된 I2 UX Diagram을 분석하고, 기존 화면에서 무엇을 유지하거나 개선할지 결정합니다.

**Phase 2 — 디자인 방향 결정**

BottleMap에 적합한 UI 스타일 2\~3가지를 간단히 제안합니다.

**Phase 3 — 핵심 화면 2개 디자인**

다음 두 화면을 가장 먼저 High-Fidelity로 디자인합니다.

1. 주류 검색 화면 (Search Screen)
2. 바 상세 화면 (Bar Detail Screen)

두 화면의 디자인을 함께 검토하고 최종 스타일을 선택합니다.

**Phase 4 — 디자인 시스템 확정**

핵심 화면에서 선택한 Color, Typography, Spacing, Component 규칙을 공통 디자인 시스템으로 정리합니다.

**Phase 5 — 나머지 화면 확장**

확정된 디자인 시스템을 검색 결과, Google 로그인, 마이페이지, 위치/지도 등 나머지 I2 화면에 적용합니다.

**Phase 6 — Clickable Prototype**

검색 → 검색 결과 → 바 상세 → 지도 확인을 중심으로 실제 클릭 가능한 Figma Prototype을 구현합니다.

**Phase 7 — UX 검증**

Empty, Loading, Error, Retry, Back Navigation 등 주요 시나리오를 검증하고 수정합니다.

각 Phase를 순서대로 진행하고, 디자인 방향에 영향을 미치는 중요한 의사결정은 다음 단계 전에 확인받아주세요.

## 5. UI 디자인 방향

BottleMap은 사용자가 특정 위스키를 취급하는 바를 찾아가는 서비스입니다.

위스키의 고급스러운 분위기를 반영하면서도, 일반적인 모바일 검색 앱처럼 직관적이고 사용하기 편해야 합니다.

다음 디자인 방향을 고려해주세요.

- Modern Premium
- Minimal & Refined
- Whisky Bar Atmosphere
- Dark Charcoal / Deep Navy
- Warm Amber / Subtle Gold Accents
- 높은 텍스트 가독성
- 명확한 정보 계층
- 과도하지 않은 시각적 장식
- 충분한 여백과 일관된 디자인 규칙
- Material 3 및 Android UX 관례

위 방향은 아직 확정된 디자인이 아닙니다.

기존 I1 디자인과 비교하여 적절한 방향 2\~3개를 제안하고, 각 스타일의 장단점과 Android 구현 난이도를 설명해주세요.

선택한 디자인에 대해서는 Color Palette, Typography, Spacing, Buttons, Search Field, Cards, Bottom Navigation 등 주요 Design Tokens와 Components를 정의해주세요.

## 6. 가장 먼저 디자인할 화면

### A. Search Screen

검색 화면은 BottleMap의 가장 핵심적인 화면입니다.

목표는 사용자가 원하는 위스키를 빠르고 정확하게 찾을 수 있도록 하는 것입니다.

포함할 요소:

- BottleMap 앱 정체성을 나타내는 상단 UI
- 명확한 주류 검색 입력창
- 검색어 입력 및 삭제
- 검색 제안 또는 자동완성
- 한국어/영어 주류명 검색 고려
- 검색 진행 중 Loading
- 검색 결과로의 자연스러운 전환
- 검색 결과가 없을 때의 안내
- 네트워크 오류와 재시도
- Bottom Navigation과의 일관성

디자인 우선순위:

1. 검색창의 발견 가능성
2. 입력 및 검색 흐름의 직관성
3. 검색 결과와의 시각적 연결
4. 데이터가 부족한 초기 서비스에서도 자연스러운 Empty State
5. 시각적 완성도

### B. Bar Detail Screen

바 상세 화면은 사용자가 실제로 방문할 바를 판단하기 위해 정보를 확인하는 화면입니다.

포함할 요소:

- 바 이름
- 바 기본 정보
- 전체 주류 메뉴
- 각 주류의 가격과 용량
- 메뉴의 마지막 갱신일
- 주소 또는 위치 정보
- 지도 확인 진입 버튼
- 이전 검색 결과로 돌아가는 Back Navigation
- 데이터가 없는 필드의 표시 방식

디자인 우선순위:

1. 바와 메뉴 정보의 명확한 계층
2. 가격과 용량의 높은 가독성
3. 메뉴 갱신일을 통한 정보 신뢰성 전달
4. 위치/지도 기능의 명확한 접근성
5. 검색 결과와 이어지는 일관된 UI

API에 존재하는 것이 확인되지 않은 데이터는 실제 제공되는 정보처럼 설계하지 말고 Mock/Assumption으로 표시해주세요.

## 7. 추가 화면

핵심 화면 두 개의 디자인 방향이 승인된 다음, 다음 화면으로 확장합니다.

- Main / Bottom Navigation
- Search Results
- Google Sign-in
- Guest Account State
- My Page
- Location / Map
- Empty / Error / Retry States

I2에서 제외한 업주 기능은 완성할 필요가 없습니다.

또한 자동완성, 지도 SDK, 로그인 세션 등 백엔드 계약이나 기술 선택이 필요한 요소는 확정된 내용과 제안을 구분해주세요.

## 8. Android 구현을 고려한 설계

최종 디자인은 Android Jetpack Compose 구현을 염두에 두고 제작합니다.

다음 사항을 고려해주세요.

- 재사용 가능한 Compose Components
- Material 3
- Navigation / Back Stack
- 화면별 UI State
- 로딩 및 네트워크 실패
- 검색어와 선택한 바의 상태 유지
- 작은 Android 기기에서의 레이아웃
- 시스템 Back 및 Edge-to-Edge
- 터치 영역과 접근성
- 실제 구현 가능한 애니메이션과 인터랙션

Figma 화면을 디자인할 때 해당 화면에 필요한 데이터, 상태, 인터랙션을 함께 정리하면 좋겠습니다.

## 9. Figma 산출물

최종적으로 다음 산출물이 필요합니다.

1. I1 Wireframe 분석 및 I2 Gap Analysis
2. I2 UX Flow 검토 및 확정
3. UI 디자인 방향 비교
4. High-Fidelity Search Screen
5. High-Fidelity Bar Detail Screen
6. 공통 Design Tokens 및 Components
7. 나머지 I2 화면
8. Clickable Prototype
9. Empty / Loading / Error / Retry / Back Navigation 검증 기록
10. Android 구현을 위한 화면별 State 및 Component 정리

Figma에서 실제로 편집할 수 있는 Frame과 Component를 만드는 것을 우선해주세요. 정적인 이미지 목업만으로 최종 작업을 완료했다고 판단하지 않습니다.

## 10. 작업 운영 방식

한 번에 모든 화면을 제작하지 말고 단계별로 진행해주세요.

우선 I1 Figma 분석 → I2 UX Gap Analysis → 디자인 방향 비교까지 진행해주세요.

그다음 Search Screen과 Bar Detail Screen의 디자인을 먼저 제작하고, 제가 디자인 방향을 확인한 후 나머지 화면에 적용하고 싶습니다.

완료 기준은 화면의 시각적 완성도뿐 아니라, 기존 I1 산출물과의 일관성, I2 MVP 범위 준수, Android 구현 가능성, Figma Prototype 동작 및 예외 상태 검증입니다.

**지금은 Phase 1부터 시작해주세요. 기존 I1 Figma를 확인하고, 수정된 UX Diagram과의 차이 및 I2에서 디자인해야 할 화면 목록을 먼저 정리해주세요.**

ux diagram에서 오해방지를 위해 flow를 확실히 할게

1. 메인페이지가 따로 존재하지 않게. 검색 탭  페이지가 default로 되어 있고 하단 탭에서 마이 페이지를 클릭하면 마이페이지로 넘어가는 느낌
2. 위스키 검색 -> 목록 -> 목록에서 클릭하면 bar detail 로 가는 구조
````

**[11] 10-12 21:49**

````text
모두 확인했고 다음 phase 작업을 진행하면 돼. 추가로 I1의 wireframe 대로 demo를 확인했을 때 상하 여백을 주지 않아서 실제 기기에서 안드로이드 폰의 버튼이나 카메라 렌즈 등에 가려지는 경우가 생겨서 상하 여백을 적절히 주는 것도 필요해보여
````

**[12] 10-12 22:04**

````text
Navy Refined 방향으로 Phase 3을 진행해줘. Search Screen과 Bar Detail Screen을 실제 편집 가능한 Figma High-Fidelity 프레임으로 먼저 제작해줘. Android Safe Area 규칙도 두 화면에 반영해줘.
````

**[13] 10-12 22:56**

````text
![image.png](https://chatgpt.com/backend-api/estuary/content?id=file_0000000006b481ffbe8ca1fa5de7def8&ts=497924&p=fs&cid=1&sig=ae02f45e6299ceba70ad2ff92eb138285d000ec37b10aac28ad2f2892e46103c&v=0)

피드백

1. 검색 페이지에서 활동하고 (검색 하거나 바 상세 페이지이거나 지도 페이지이거나 등등) 마이페이지 탭을 눌러 마이페이지를 갔다가 다시 검색 탭을 누르면 마지막 활동의 검색 페이지가 아닌 처음 화면으로 돌아 오게 되는데 이것은 안드로이드 구현에서는 마지막 활동의 검색 페이지가 나타나는게 좋을 것 같아
2. 바 상세에서 지도에서 위치보기 하여 넘어가고 다시 뒤로 오는 버튼과 바 상세로 돌아가기 버튼의 기능이 겹쳐 하나만 남기고 만약 바 상세로 돌아가기 버튼을 없애면 그 자리에 뭐가 있으면 좋을지 고민해줘
3. 처음 검색 페이지에서 "한 잔의 목적지를 더 가깝게" 문구가 있는 frame을 없애고 칸을 좌우로 나누어서 오른쪽 칸에는  내 위치 기반으로 지도에서 바를 표시해주는 새로운 기능을 위해 지도 모양 아이콘 같은 버튼을 추가하고 왼쪽 칸에는 내 주변 바 리스트를 1개씩 카드 형태로 보여주는 것이 좋을 것 같아.이미지 참고하여 움직이는 느낌으로.

이것을 반영해서 최종본을 완성해줘
````

**[14] 10-12 23:31**

````text
최종 요청 사항

1. 상단 뒤로 가기 역할: 이전 페이지로 돌아가는 것. 현재 검색 홈의 주변 바 지도를 클릭하고 지도에서 바를 클릭해서 들어갔을 때 바 상세 페이지에서 뒤로 가기 버튼을 누르면 검색 홈으로 가짐. 주변 바 지도 페이지로 가져야해(이전 페이지 이므로) 마찬가지로 모든 상황에서 상단 뒤로 가기 역할은 이전 페이지로 가야해
2. 주변 바 지도 페이지에서 지도 위에 점으로만 바를 표시하지 않고 점 위에 바 이름을 표시해야해
3. 지도에서 위치보기 에서 하단의 바 주소를 확인만 하는 게 아니라 누르면 주소를 클립보드 복사할 수 있도록 하는 것이 좋아보여. 바 주소 확인은 위에 바 이름 밑에 작게 써있어

이렇게 최종적으로 완성해줘. api 제약이 있는 것이 맞으니 tbd로 남기는 것이 맞아
````

**[15] 10-13 10:41**

````text
figma의 I2에서 내가 몇 가지 수정했어

1. &#x20;Editable Screen Masters 에서 정렬이 잘 못된 부분을 수정함. 이것을 기준으로 export 부분에도 적용하여 기존의 것을 바꿔줘
2. 뒤로가기를 너무 강박적으로 보여주는 느낌. 한번만 보여줘도 충분하다고 생각해서 부분부분 필요 없는 부분은 삭제했어. 확인하고 section 크기나 설명 같은 것을 수정해줘. 그리고 back 기능에 대해서는 과하게 user story로서 역할이라기 보다는 당연한 ux 이므로 한번만 짚고 간단하게 언급만하는 느낌인게 맞는 것 같아
3. Outcome A — unresolved search term 이 부분에서 deanston 21이라고 표기한 것은 canonical product error이라는 것을 표현하기 위해서 일부로 수정한 것이야
4. 굳이 비슷한 사례를 반복한 것도 삭제했어

figma를 모두 수정하고 다시 documentation 채팅에 넣을 수정 프롬프트를 다시 작성해줘.
````

### Android Skeleton

#### Android Skeleton — Implementing search UI and search results using the existing API

**[16] 10-13 11:45**

````text
# BottleMap I2 — 10/13 Android Search Implementation

## 1. 작업 목표

오늘(2026년 10월 13일)은 BottleMap Iteration 2의 Android Frontend 담당 Task인 **I2-P13과 I2-P14를 실제 구현하고 검증**하려고 합니다.

I1에서 작성한 Android Skeleton과 검색 기능을 기반으로, I2 Figma 디자인을 반영하여 검색 UI를 개선하고 Backend의 실제 검색 API까지 연동하는 것이 목표입니다.

이번에는 Backend의 검색 결과에 필요한 바 식별 정보, 가격, 잔 용량, 메뉴 갱신일 필드가 준비되어 있다고 확인했습니다.

따라서 Mock 데이터만 사용하는 수준에서 끝내지 말고, **실제 API 응답을 기반으로 검색 결과를 표시하고 정상·빈 결과·오류·재시도까지 동작하도록 완성해주세요.**

## 2. 공식 작업 범위

### I2-P13 [I2-07A] — 3시간

Polish Compose search input, loading indicator, and successful results UI against approved UX flows.

완료 목표:

- I2 Figma 디자인을 검색 입력창에 반영
- 검색어 입력 및 검색 실행
- Loading Indicator 표시
- Backend 검색 API 호출
- 정상 검색 결과 표시
- UI 상태를 ViewModel에서 관리

### I2-P14 [I2-07B] — 3시간

Display price, pour size, freshness date, and bar details in result cards; implement empty and retry states.

완료 목표:

- 검색 결과 카드에 바 이름, 가격, 용량, 메뉴 갱신일 표시
- Backend 응답을 UI Model에 올바르게 매핑
- 검색 결과가 없는 경우 Empty State 제공
- 네트워크/서버 오류 시 Error State 제공
- Retry 버튼으로 재요청
- 재시도할 때 이전 검색어 유지
- 검색 결과 → 바 상세 화면 진입을 위한 기존 Navigation 유지

오늘 작업 범위를 넘어서는 Google 로그인, 지도 SDK, 바 상세 전체 화면 구현은 진행하지 마세요. 이 작업들은 이후 일정에서 진행합니다.

## 3. 반드시 먼저 확인할 자료

실제 코드를 작성하기 전에 다음 자료를 확인해주세요.

1. GitHub의 최신 Android 프로젝트 구조와 현재 브랜치
2. I1에서 구현한 SearchScreen 및 관련 컴포넌트
3. SearchViewModel, Repository, API Service, DTO 구조
4. 10/12에 확정한 I2 Figma 검색 화면 디자인
5. 최신 Backend Product Search API 계약
6. Guest 사용자의 검색 API 접근 가능 여부

Figma:

[https://www.figma.com/design/IvR6zZcQB5dsp0TRtqmWHq/BottleMap-Wireframe?t=pkLVGIjtiIdsZZwO-0](https://www.figma.com/design/IvR6zZcQB5dsp0TRtqmWHq/BottleMap-Wireframe?t=pkLVGIjtiIdsZZwO-0)

이 링크는 I1 Wireframe입니다. I2에서 수정한 Figma 파일이 별도로 있다면 해당 디자인을 우선 적용해주세요.

기존 코드를 확인하기 전에는 새로운 아키텍처나 API 필드를 임의로 만들지 마세요.

## 4. 구현 전 간단한 분석

먼저 다음 내용을 짧게 정리해주세요.

- 현재 검색 기능에서 이미 구현된 부분
- I2 디자인과 다른 부분
- 실제 검색 API의 Endpoint, Query Parameter, Response DTO
- 응답 필드의 Nullable 여부
- 기존 ViewModel/Repository를 재사용할 수 있는지
- 변경해야 할 파일 목록
- 예상 테스트 방법

이 분석을 마친 후 구현을 시작해주세요.

## 5. 구현 순서

### Step 1 — 기존 검색 기능 및 실제 API 확인

현재 Android 검색 흐름을 추적해주세요.

SearchScreen → ViewModel → Repository → API Service → Backend

특히 현재 코드가 실제 서버를 호출하는지, Mock 데이터나 임시 응답을 사용하고 있는지 확인해주세요.

최신 API 계약을 기준으로 요청·응답을 검증하고, 실제 서버로 정상 검색이 가능한지 확인합니다.

필요한 설정은 기존 프로젝트의 방식에 따라 처리해주세요.

API Base URL, 네트워크 권한, 에뮬레이터와 실제 기기의 서버 접근 차이를 검토하되, 비밀값을 코드에 하드코딩하지 마세요.

### Step 2 — Search UI 개선 (P13)

10/12에 확정한 Figma 디자인을 기준으로 Compose 검색 화면을 개선해주세요.

구현할 항목:

- Search TextField
- 검색 실행 및 키보드 검색 액션
- 검색어 삭제
- 검색 진행 상태
- 정상 검색 결과로의 전환
- 입력 상태 유지
- 중복 요청 방지
- 필요한 경우 키보드 및 포커스 처리

기존 Compose 컴포넌트와 Theme를 우선 재사용해주세요.

검색 UI를 개선하기 위해 프로젝트 전체 구조를 재작성하지 마세요.

### Step 3 — 검색 결과 카드 (P14)

실제 API에서 수신한 데이터를 검색 결과 카드에 표시해주세요.

필수 정보:

- 바 이름 및 식별 정보
- 해당 주류 이름
- 가격
- 잔 용량
- 마지막 메뉴 갱신일

실제 DTO 필드명과 자료형은 Backend 계약을 그대로 사용해주세요.

DTO를 Compose에서 직접 가공하는 방식보다는, 기존 구조가 허용한다면 UI Model 또는 Mapper에서 날짜·가격·용량 표시를 처리하는 방식을 권장합니다.

가격이나 용량, 갱신일이 누락되었을 때도 앱이 Crash되지 않도록 처리해주세요.

서버에서 제공하지 않은 정보를 임의로 만들어 표시하지 마세요.

결과 목록은 기존의 LazyColumn 구조를 우선 활용해주세요.

검색 결과 카드를 누르면 기존 Navigation 구조를 통해 바 상세 화면으로 진입할 수 있도록 연결하되, 10/15 예정인 바 상세 화면 자체의 전면 구현은 오늘 범위에 포함하지 마세요.

### Step 4 — UI State 구현

검색 화면에 다음 상태를 구현해주세요.

1. Initial — 검색어 입력 전
2. Loading — API 요청 처리 중
3. Success — 검색 결과 수신
4. Empty — 검색 결과 0건
5. Error — 네트워크 또는 서버 오류

상태 관리는 기존 ViewModel 구조를 우선 활용합니다.

중요한 요구사항:

- API 호출 중 Loading 표시
- 정상 응답 시 결과 목록 표시
- 결과가 없을 때 사용자에게 명확히 안내
- 네트워크 오류와 서버 오류에 적절한 메시지 표시
- Retry 버튼 제공
- Retry 시 기존 검색어 유지
- 중복 요청이나 이전 요청의 늦은 응답이 화면을 잘못 덮어쓰지 않도록 검토

Compose의 recomposition으로 불필요한 API 재요청이 발생하지 않도록 해주세요.

### Step 5 — Backend 실제 연동

Guest 사용자가 로그인하지 않은 상태에서도 검색 기능을 사용할 수 있어야 합니다.

따라서 기존 인증 인터셉터나 세션 처리 때문에 검색 API가 차단되지 않는지 확인해주세요.

실제 Backend를 사용하여 다음을 검증해주세요.

- 정상 검색
- 한글 주류명 검색
- 영어 주류명 검색
- 여러 바 검색 결과
- 검색 결과 없음
- 서버 오류
- 네트워크 연결 실패
- Retry 후 정상 검색 복구

한글/영어 Alias 매칭 알고리즘 자체는 Backend/AI 담당 영역이므로 Android 쪽에서 새롭게 구현하지 마세요.

백엔드 응답이 기대와 다르면 프론트에서 임의로 보정하기보다 계약과 실제 응답의 차이를 기록해주세요.

### Step 6 — 테스트

가능하면 ViewModel 및 UI State 전환을 검증하는 자동화 테스트를 작성해주세요.

최소 검증 항목:

- 입력한 검색어가 API 요청에 올바르게 전달되는지
- Loading → Success
- Loading → Empty
- Loading → Error
- Error → Retry → Success
- Retry 시 검색어 유지
- 결과 DTO의 UI 표시 매핑
- Nullable 필드로 인한 Crash 방지
- 검색 결과 다중 카드 렌더링

Mock/Fake Repository는 테스트에 사용할 수 있지만, 실제 구현은 실제 API와 연결되어야 합니다.

테스트 후 Debug APK 빌드도 확인해주세요.

## 6. 범위 제한

오늘은 다음 기능을 구현하지 않습니다.

- Google Sign-in SDK (10/14)
- 로그인 세션 전체 구현 (10/14)
- Bar Detail 전체 Compose 화면 (10/15)
- 지도 SDK 및 위치 이동 (10/15)
- 업주 메뉴 등록 및 업로드 기능 (I3)
- 새로운 검색 추천 알고리즘
- 백엔드 스키마 수정
- 불필요한 Android 아키텍처 전면 개편

추가 기능보다 P13과 P14의 완성도가 우선입니다.

## 7. 작업 진행 방식

다음 순서로 작업해주세요.

1. 최신 코드를 확인하고 구현 계획 제시
2. 변경 파일과 의존성을 설명
3. P13의 검색 입력 / Loading / Success 구현
4. P14의 결과 카드 / Empty / Error / Retry 구현
5. 실제 Backend API와 E2E 검증
6. 자동화 테스트 및 Debug 빌드 확인
7. 변경 사항 요약 및 최종 완료 판정

가능하면 단계별로 작고 검증 가능한 변경을 적용해주세요.

이미 잘 동작하는 기존 코드는 최대한 유지하고, 수정이 필요한 부분에 집중해주세요.

## 8. Definition of Done

다음 조건이 모두 충족되면 오늘 작업을 완료한 것으로 판단합니다.

- P13 검색 입력 UI가 Figma 디자인에 맞게 구현됨
- Loading 및 Success 상태가 동작함
- 실제 Backend Search API 연동 성공
- Guest 검색 가능
- P14 검색 결과 카드에 필수 정보 표시
- Empty State 구현
- Error State 구현
- Retry 동작 및 검색어 유지
- 실제 API 요청 및 결과 검증
- 관련 테스트 통과
- Android Debug 빌드 성공
- 수정 파일, 테스트 결과, 미해결 문제 정리

## 9. 최종 결과 보고

구현을 완료하면 다음 내용을 보고해주세요.

**Implementation Summary**

- 변경한 파일
- 구현한 기능
- 기존 코드에서 재사용한 부분
- 주요 설계 결정

**API Integration**

- 실제 연동한 Endpoint
- 요청·응답 DTO 일치 여부
- Guest 검색 동작 여부
- 오류 처리 방식

**Testing**

- 실행한 테스트
- 통과/실패 결과
- Debug 빌드 결과
- 실제 서버 연동 검증 결과

**Remaining Issues**

- 발견된 버그
- API/Backend 의존성
- 10/14 및 10/15 작업으로 넘겨야 하는 사항

**Course Documentation**

- 이번 작업에서 AI를 사용한 부분
- AI가 작성한 코드와 직접 검증한 부분
- Git Commit 또는 PR에 기록할 내용

테스트하지 않은 기능을 완료했다고 보고하지 말아주세요.

---

## 지금 시작할 작업

우선 현재 GitHub Android 프로젝트를 확인하고, SearchScreen → ViewModel → Repository → API Service 흐름과 최신 Backend API 계약을 비교해주세요.

그 결과를 바탕으로 변경 파일 및 구현 순서를 정리한 다음, I2-P13/P14 구현을 시작하겠습니다.
````

**[17] 10-13 18:52**

````text
![image.png](https://chatgpt.com/backend-api/estuary/content?id=file_00000000185081ff948a3e1a525ad7c8&ts=497918&p=fs&cid=1&sig=4a73016afb5e8cbf8e2c954e94be4ab4ea9cd4f94f6c518dfd43255eb0f8bf9b&v=0)

android test 중인데 ui는 수정하지 않았어? 뭘 확인해야 하는지 그 방법을 처음부터 차근차근 자세하게 설명해줘.
````

**[18] 10-13 19:06**

````text
너가 말한대로 하고 앱을 에뮬레이터에서 삭제하고 다시 해봐도 여전히 영어 화면이야
````

**[19] 10-13 19:19**

````text
![image.png](https://chatgpt.com/backend-api/estuary/content?id=file_00000000c21c81ff9c5f61a4248e5231&ts=497918&p=fs&cid=1&sig=0f0913280830895b504deb9a3c93e6a1901a29da9e6605471b86222abeb70bd8&v=0)

정상적으로 실행했는데 몇 가지 문제가 있어

1. 한글 검색 불가 - 아예 입력 자체가 안됨
2. 글자 색 문제 - 찾는 위스키, 어디에서 마실까요? / 위스키 검색 글자 색이 하얀색이어야 하는데 배경색과 유사하여 안보임
3. 검색 목록 스크롤 - 정상적으로 검색 완료했을 때 뜨는 리스트들이 스크롤 되지 않아서 다 보이지 않음. 만약 스크롤 기능을 이번에 추가하게 되면 스크롤바 요소는 없어도 됨(지저분해보여)
4. 화면 회전 시에 화면이 뒤틀리거나 꺼져버리는 문제 - 어짜피 이 앱은 세로로 사용하는 것을 가정했으니 아예 회전을 막고 세로 화면을 고정으로 해버리는 것이 좋아보여
````

**[21] 10-14 18:37**

````text
pr에 달린 review를 보고 어떻게 문제를 해결할지 계획을 세워줘
````

**[22] 10-14 19:01**

````text
빌드해서 테스트 완료했고 정상이야. merge전에 main과 충돌 여부를 확인해주고 pr 을 작성해줘
````

#### Android Skeleton — Implementing the Bar Detail screen and Kakao Map integration

**[23] 10-17 16:44**

````text
# BottleMap I2 — Task 1: Bar Detail Implementation (P24)

## 1. 작업 배경 및 목표

오늘은 2026년 10월 17일입니다.

BottleMap Iteration 2에서 10/14 이후 Android Frontend 작업이 지연되어, 남은 작업을 의존성 순서에 따라 집중적으로 진행하려고 합니다.

**전체 I2 Scope는 축소하지 않습니다.** 기능적으로 중복되는 작업만 통합하고, 모든 요구사항을 구현·검증할 예정입니다.

이번 요청은 전체 작업 중 첫 번째인 **I2-P24 [I2-13A] Bar Detail 구현**에 집중합니다.

공식 Task:

"Implement Compose bar-detail menu, last-update date, and back-stack navigation."

### 최종 목표

기존 검색 기능에서 사용자가 검색 결과 카드를 선택하면 해당 바의 상세 화면이 열리고, 실제 Backend API를 통해 전체 메뉴 정보를 불러와 표시할 수 있어야 합니다.

또한 바 상세에서 뒤로 가면 이전 검색 결과와 검색어가 유지되어야 합니다.

이번 작업을 완료하면 다음 작업인 Kakao Map SDK 통합(P25 + A6)으로 넘어갈 것입니다.

---

## 2. 반드시 먼저 확인할 사항

코드 작성 전에 현재 GitHub Repository의 최신 Android 구현 상태를 확인해주세요.

특히 다음 사항을 점검해주세요.

1. 현재 작업 브랜치 및 최신 Commit
2. I1에서 구현한 Android Navigation 구조
3. I2-P13/P14에서 구현한 검색 화면 및 검색 결과 카드
4. SearchScreen, SearchViewModel, Repository 구조
5. 기존 Bar Detail 관련 Screen 또는 Placeholder 존재 여부
6. 최신 Backend Bar Detail / Bar Menu API 계약
7. 기존 Retrofit, DTO, Mapper 및 네트워크 오류 처리
8. I2에서 완성한 Figma Bar Detail 디자인

I1 Figma 참고 링크:

[https://www.figma.com/design/IvR6zZcQB5dsp0TRtqmWHq/BottleMap-Wireframe?t=pkLVGIjtiIdsZZwO-0](https://www.figma.com/design/IvR6zZcQB5dsp0TRtqmWHq/BottleMap-Wireframe?t=pkLVGIjtiIdsZZwO-0)

I2 Figma가 별도로 존재한다면 최신 디자인을 우선 사용해주세요.

기존 코드가 이미 구현한 부분은 재사용하고, 불필요하게 재작성하지 마세요.

## 3. 요구사항 및 API 계약

Backend API는 최신 팀 API 명세를 Source of Truth로 사용합니다.

다음 정보를 확인해주세요.

- Bar ID 및 검색 결과와의 연결 방식
- Bar Detail API Endpoint
- Bar Menu API Endpoint
- 바 이름과 기본 정보
- 메뉴 항목과 표준화된 주류명
- 가격과 용량
- 마지막 메뉴 갱신일
- Nullable 필드 및 데이터 부재 처리
- 네트워크 실패와 서버 오류 응답

API 필드명, 데이터 타입, Endpoint를 추측해서 구현하지 마세요.

실제 API 계약과 코드 구현이 다르면 먼저 차이를 명시해주세요.

Backend의 내부 설계나 DB Schema 변경은 이번 작업에 포함하지 않습니다.

## 4. 구현 순서

### Step 1 — 기존 코드 분석

Search Results → Bar Detail로 이어지는 기존 Navigation 경로를 확인해주세요.

이미 Bar Detail 화면이나 Repository가 존재한다면 현재 구현 수준과 부족한 부분을 설명해주세요.

확인 결과를 바탕으로 수정 파일 목록과 구현 계획을 짧게 정리해주세요.

### Step 2 — Bar Detail UI Model 및 API 연결

실제 Backend 응답을 Android UI에 연결해주세요.

기존 프로젝트 구조에 맞추어 DTO → Domain/UI Model → Compose 화면으로 데이터를 전달합니다.

다음 정보를 표현해야 합니다.

- 바 이름
- 바 상세 기본 정보
- 전체 메뉴
- 각 메뉴의 주류명
- 가격
- 잔 용량
- 마지막 메뉴 갱신일

누락된 필드는 기존 계약에 맞게 안전하게 처리하고, 존재하지 않는 데이터를 임의로 생성하지 마세요.

### Step 3 — Compose Bar Detail Screen

I2 Figma 디자인을 기준으로 실제 Compose 화면을 구현해주세요.

특히 다음을 신경 써주세요.

- 검색 화면과 일관된 디자인 시스템
- 적절한 Typography 및 Spacing
- 메뉴 정보의 명확한 계층
- 가격·용량의 가독성
- 마지막 갱신일 표시
- 스크롤 가능한 전체 메뉴
- 작은 Android 화면에서도 정상적인 레이아웃
- 접근 가능한 터치 영역

기존 Material 3 Theme 및 재사용 가능한 Compose Component를 우선 활용해주세요.

### Step 4 — Navigation 연결

검색 결과 카드를 누르면 해당 바의 상세 화면으로 이동하게 해주세요.

- 실제 Bar ID 전달
- 해당 바의 데이터 요청
- 기존 NavHost / Navigation 구조 유지
- 뒤로 가기 시 이전 검색 결과 복귀
- 검색어 및 검색 목록 상태 유지
- 불필요한 중복 API 호출 방지

Bar Detail로 이동할 때 전체 메뉴 데이터를 Navigation Argument로 전달하기보다, 기존 설계에 따라 Bar ID를 활용하는 방식을 우선 검토해주세요.

### Step 5 — UI State 및 오류 처리

다음 상태를 고려해주세요.

- Loading
- Success
- Empty Menu
- Error
- Retry
- 필수 정보 누락

네트워크 오류나 API 실패로 앱이 종료되어서는 안 됩니다.

Retry는 해당 바의 데이터를 다시 불러오도록 처리해주세요.

검색 결과 화면으로 돌아왔을 때 기존 검색어와 결과가 유지되는지도 확인해주세요.

### Step 6 — 테스트

최소한 다음 시나리오를 검증해주세요.

1. 검색 결과 카드 클릭 → 올바른 Bar Detail 표시
2. 실제 API로 전체 메뉴 조회 성공
3. 주류명·가격·용량·갱신일 정상 표시
4. 여러 메뉴 항목 정상 스크롤
5. 메뉴 데이터가 없을 때 Empty State
6. 네트워크 오류 → Retry → 정상 결과
7. 누락된 필드로 인한 Crash 없음
8. Back → 기존 검색 결과 복귀
9. 검색어와 검색 결과 유지
10. Android Debug Build 성공

가능하면 ViewModel 테스트 및 UI 상태 테스트도 추가해주세요.

테스트에 Fake Repository를 사용해도 되지만, 실제 기능은 실제 Backend와 연결되어야 합니다.

## 5. 이번 작업에서 제외할 범위

다음 작업은 이후 단계에서 진행하므로 이번에 미리 구현하지 마세요.

- Kakao Map SDK 화면 구현 (다음 작업)
- 주변 500m 바 탐색 및 캐러셀
- Google/Supabase 로그인
- 업주 메뉴 등록 및 업로드
- CI Pipeline 전체 구성
- 발표 자료 제작

단, 다음 작업에서 사용할 바 좌표나 지도 진입 데이터가 이미 API에 존재한다면 구조를 확인하고 재사용할 수 있도록 준비해주세요.

지도 버튼은 기존 디자인에 맞게 배치할 수 있지만, 실제 지도 구현 완료라고 보고하지 마세요.

## 6. 구현 방식

다음 원칙을 지켜주세요.

- 기존 Android Skeleton 아키텍처 유지
- 작은 단위의 변경과 검증
- 최신 API 계약 준수
- 불필요한 파일 생성 최소화
- 테스트 가능한 ViewModel 및 UI 상태 관리
- Compose UI와 네트워크 로직 분리
- 검색 기능에 대한 회귀 오류 방지
- 개발 과정에서 기존 I2-P13/P14 구현을 손상하지 않을 것

## 7. Definition of Done

다음 조건을 모두 충족해야 P24를 완료했다고 판단합니다.

- 최신 코드와 API 계약 확인
- Compose Bar Detail 화면 구현
- 실제 Bar Detail/Menu API 연결
- 전체 메뉴 정상 표시
- 가격·용량·갱신일 표시
- 누락 데이터 처리
- Loading/Empty/Error/Retry 동작
- 검색 결과 → 바 상세 Navigation
- 뒤로 가기 및 검색 상태 유지
- 관련 테스트 실행 및 통과
- Android Debug 빌드 성공

## 8. 완료 후 보고

구현이 완료되면 다음 형식으로 결과를 보고해주세요.

**Implementation**

- 수정 또는 추가한 파일
- 구현 내용
- 주요 기술적 결정

**API**

- 실제 사용한 Endpoint
- DTO 및 응답 매핑
- API 연동 테스트 결과

**Verification**

- 테스트 시나리오와 결과
- 빌드 결과
- 실행 기기 또는 Emulator
- 발견된 문제

**Task Tracking**

- I2-P24 완료 여부
- 실제 Human/Agent 작업 시간
- Commit ID
- 다음 Task인 P25 + A6에 필요한 준비 사항

코드 변경이나 테스트를 실제로 수행하지 않았다면 완료했다고 주장하지 말아주세요.

---

## 지금 시작할 작업

먼저 최신 Android GitHub 코드를 확인해주세요.

기존 검색 결과 화면, Navigation, Backend Bar Detail API를 분석하여 **재사용할 코드와 변경해야 할 파일을 확인한 후 P24 구현을 시작**해주세요.

분석만 하고 중단하지 말고, 확인 가능한 범위에서 실제 구현과 테스트까지 진행해주세요.

이 작업을 했던 기억이 있는지 가물가물해서 이미 완료했다면 완료했다고 알려줘
````

**[24] 10-17 17:19**

````text
# BottleMap I2 — Task 2: Kakao Map SDK & Bar Location Integration

## 1. 작업 목표

BottleMap Iteration 2의 Android Frontend 작업을 이어서 진행합니다.

이전 작업인 **I2-P24 Bar Detail 구현은 완료했습니다.**

이번에는 다음 두 Task를 통합하여 구현해주세요.

### I2-P25 [I2-13B] — 3시간

"Connect bar-detail location to map navigation and handle unavailable coordinates."

### I2-A6 — 3.5시간

"Add embedded Kakao Map SDK screen with markers for bars using coordinates returned by the backend."

두 Task를 하나의 구현 단위로 묶되, 각각의 완료 조건을 모두 충족해야 합니다.

### 최종 목표

사용자가 검색 결과에서 바 상세 화면으로 들어간 후 위치 버튼을 누르면 앱 내부의 Kakao Map 화면이 열리고, 실제 Backend에서 제공한 좌표를 사용해 선택한 바의 위치를 마커로 확인할 수 있어야 합니다.

좌표가 없는 경우, 네트워크 오류, 지도 초기화 실패, 뒤로 가기까지 정상적으로 처리해주세요.

**이번 작업에서는 외부 지도 앱으로 이동하는 기능만 구현하고 끝내지 마세요. 실제 Kakao Map SDK를 사용하는 앱 내부 지도 화면이 필수입니다.**

---

## 2. 구현 전 확인

코드를 수정하기 전에 최신 Android Repository 상태부터 확인해주세요.

확인 사항:

1. P24에서 구현한 Bar Detail 화면
2. Bar ID를 전달하는 Navigation 구조
3. Backend Bar Detail DTO와 좌표 필드
4. 기존 Location/Map 관련 코드
5. 현재 Compose 및 Android 프로젝트 구조
6. Kakao Map SDK 의존성 및 초기화 설정 유무
7. Kakao Developers의 Android 앱 키 및 패키지 등록 상태
8. 현재 사용 중인 minSdk, targetSdk, Gradle 및 Kotlin 버전

기존 지도 구현이 있다면 재사용하고, 이미 구현된 기능은 다시 작성하지 마세요.

Kakao Map SDK의 최신 공식 문서를 확인하여 실제 프로젝트 환경과 호환되는 설정을 선택해주세요.

## 3. Backend 좌표 계약

지도에 사용할 바 좌표는 반드시 기존 Backend API에서 제공된 데이터를 사용해야 합니다.

다음을 확인해주세요.

- Bar ID
- 위도
- 경도
- 바 이름
- 주소
- 좌표가 없는 경우의 실제 응답 형태

DTO 필드명을 임의로 추측하지 마세요.

위도와 경도의 순서가 바뀌지 않도록 주의하고, 실제 유효한 좌표인지 검증해주세요.

서울 관악구의 임의 좌표를 하드코딩하여 실제 바 위치처럼 보여주면 안 됩니다.

좌표가 없으면 지도를 임의 위치로 표시하는 대신 적절한 안내를 제공해주세요.

## 4. 구현 순서

### Step 1 — Kakao Map SDK 설정

공식 Kakao Map SDK를 Android 프로젝트에 통합해주세요.

- Gradle 의존성 설정
- Android Manifest 설정
- 필요한 권한 확인
- Android 앱 키 설정
- 패키지명 및 키 등록 확인
- SDK 초기화 및 기본 지도 표시

API 키나 기타 민감한 설정은 저장소에 노출되지 않도록 기존 프로젝트의 설정 관리 방식을 따르세요.

설정이 완료되면 먼저 빈 지도가 실제 기기 또는 Emulator에서 정상적으로 표시되는지 검증해주세요.

### Step 2 — Compose Map Screen

기존 Compose 및 Navigation 구조와 호환되는 지도 화면을 구현해주세요.

필수 요소:

- Kakao Map
- 선택된 바 이름 또는 위치 정보
- 지도 화면 상단 Back 버튼
- 지도 Loading 상태
- 지도 초기화 실패 안내
- 정상적인 지도 렌더링

Compose에서 SDK View를 사용해야 하는 경우 기존 구조와 호환되는 방식으로 통합해주세요.

Composable 재구성이나 화면 복귀 때문에 지도가 불필요하게 반복 생성되지 않도록 Lifecycle을 고려해주세요.

### Step 3 — 실제 바 좌표와 Marker

Backend의 실제 좌표를 Map Screen에 전달해주세요.

구현 항목:

- 선택한 바의 좌표 수신
- 올바른 위치로 지도 중심 이동
- 해당 위치에 Marker 표시
- 바 이름 표시
- 다른 바로 진입했을 때 해당 바 좌표 반영
- 잘못된 좌표 처리

지도에 표시하는 마커가 실제 선택한 바와 일치하는지 확인해주세요.

지도 SDK에 별도의 Marker 객체 관리나 Lifecycle 정리가 필요하다면 그 부분도 구현해주세요.

### Step 4 — Bar Detail과 Navigation 연결

P24에서 구현한 Bar Detail의 위치 버튼을 실제 Map Screen과 연결해주세요.

기대 흐름:

Search Results → Bar Detail → Kakao Map → Back → Bar Detail → Back → Search Results

다음 조건을 만족해야 합니다.

- 기존 NavHost 구조 유지
- 선택한 Bar ID 일관성 유지
- 바 상세 화면의 데이터와 지도 좌표 일치
- 시스템 Back과 상단 Back 모두 정상 동작
- 지도에서 돌아왔을 때 바 상세 정보 유지
- 검색 결과로 복귀하면 검색어와 결과 유지

불필요한 API 재요청이나 화면 재생성이 발생하지 않도록 확인해주세요.

### Step 5 — 좌표 누락 및 오류 처리

다음 상황을 처리해주세요.

1. 정상적인 위도/경도 제공
2. 좌표가 Null인 경우
3. 좌표 범위가 잘못된 경우
4. Backend 응답 실패
5. 네트워크 연결 실패
6. Kakao Map SDK 초기화 실패
7. 지도 렌더링 실패
8. 화면 이동 중 또는 뒤로 가기 시 Lifecycle 변경

좌표가 없는 경우 임의 위치에 마커를 표시하지 마세요.

오류 상태에서는 사용자에게 간단하고 이해하기 쉬운 메시지를 제공해주세요.

복구 가능한 오류에는 Retry를 제공해주세요.

### Step 6 — 테스트

최소한 다음 시나리오를 검증해주세요.

- Bar Detail 위치 버튼 클릭 → Map Screen
- 실제 Backend 좌표 기반 지도 중심 설정
- 선택한 바에 정확한 Marker 표시
- 다른 바 선택 시 올바른 위치 표시
- 위도/경도 순서 검증
- 좌표가 없을 때 적절한 안내
- 잘못된 좌표로 앱이 Crash되지 않음
- 네트워크 오류 처리
- 지도 초기화 오류 처리
- 지도 → Bar Detail Back
- Bar Detail → Search Results Back
- 검색어 및 결과 상태 유지
- Android Debug 빌드 성공
- 실기기 또는 Emulator에서 실제 지도 렌더링 확인

테스트에 Mock 좌표를 사용할 수는 있지만, 최종 실제 연동 검증에서는 Backend가 제공한 좌표를 사용해주세요.

## 5. 다음 작업을 고려한 설계

이후 다음 작업을 수행할 예정입니다.

- A7: 사용자 위치 기반 반경 500m 주변 바 탐색 및 캐러셀
- A8: 주변 바 캐러셀과 지도 마커 연동

따라서 지도 화면과 Marker 관리 구조는 향후 여러 바의 마커를 지원할 수 있도록 적절히 설계해주세요.

다만 이번 Task에서는 다음 기능을 미리 구현하지 않아도 됩니다.

- 사용자 위치 권한 요청
- 500m 주변 바 조회
- Nearby Bars 캐러셀
- 캐러셀 선택 시 마커 포커스 변경

확장 가능성을 고려하되 지금 불필요한 추상화나 과도한 구조 설계는 피해주세요.

## 6. 구현 원칙

- 기존 P24 코드 재사용
- 현재 Android 아키텍처 유지
- 실제 Backend API 사용
- 공식 Kakao Map SDK 사용
- Jetpack Compose와 Lifecycle 호환성 검증
- 코드 변경 범위 최소화
- 작은 단계별 구현 및 검증
- 위치 데이터 누락과 지도 실패에 안전하게 대응
- 기존 검색 및 Bar Detail 동작을 손상하지 말 것

Backend/AI 구현은 수정하지 마세요.

## 7. Definition of Done

### P25 완료 조건

- Bar Detail에서 지도 진입 가능
- 선택한 바의 위치 정보 전달
- 좌표 없는 경우 처리
- 뒤로 가기 및 기존 상태 유지
- 관련 테스트 통과

### A6 완료 조건

- Kakao Map SDK 실제 통합
- Compose 내 지도 렌더링
- 실제 Backend 좌표 기반 마커
- 올바른 바 위치 확인
- SDK 실패 및 Lifecycle 처리
- 실기기/Emulator 검증
- Debug 빌드 성공

두 Task 모두 검증되어야 이번 작업을 완료한 것으로 판단합니다.

## 8. 작업 완료 후 보고

완료하면 다음 내용을 알려주세요.

**Implementation Summary**

- 변경한 파일
- SDK 의존성과 설정
- 새로 추가한 Composable
- Navigation 변경 사항
- 좌표 및 Marker 처리 구조

**API Integration**

- 사용한 실제 Backend DTO 필드
- 좌표 검증 방식
- 실제 바 위치 확인 결과

**Testing**

- 실행한 테스트
- 성공/실패
- Debug 빌드 결과
- 실제 지도 렌더링 확인 여부

**Remaining Issues**

- SDK 제한 및 알려진 문제
- 누락된 Backend 데이터
- 추후 A7/A8에 필요한 작업

**Task Tracking**

- P25 완료 여부
- A6 완료 여부
- Commit ID
- Human/Agent 작업 시간

실제로 검증되지 않은 부분은 완료라고 보고하지 마세요.

---

## 지금 시작할 작업

우선 현재 Android 코드를 분석하고, P24 Bar Detail과 기존 Navigation을 확인해주세요.

그다음 Kakao Map SDK 통합 → Compose Map Screen → Backend 좌표 Marker → Navigation → 오류 처리 → 테스트 순서로 구현해주세요.

계획만 작성하고 멈추지 말고, 확인 가능한 범위에서 실제 코드 변경과 테스트까지 수행해주세요.
````

#### Android Skeleton — Validating and fixing nearby-bar and map behavior

**[25] 10-17 17:37**

````text
지금 테스트 실행 전에 우선 그전에 작업한 p24 pr을 먼저 작성해줘. 이것을 우선 merge하는 것이 좋을 것 같아. 그리고 카카오 앱 키 설정하는 방법을 앱 키 발급부터 시작해서 더 자세하게 설명해줘.
````

**[26] 10-17 19:54**

````text
![image.png](https://chatgpt.com/backend-api/estuary/content?id=file_00000000f3e081ffbf9fe1a00b318007&ts=497918&p=fs&cid=1&sig=e8d6073af23b767ac65a88577120d072ef1da52eab93cbbfe94612ca7bdc8840&v=0)

.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug "-PBOTTLEMAP_API_BASE_URL=https://bottlemap.o-r.kr/"

> Task :app:compileDebugKotlin
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/navigation/BottleMapNavHost.kt:173:31 Unresolved reference 'navController'.
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/navigation/BottleMapNavHost.kt:178:43 Argument type mismatch: actual type is 'Any', but 'ViewModelStoreOwner' was expected.
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/ui/customer/BarLocationMapScreen.kt:301:43 Argument type mismatch: actual type is 'String', but 'LabelTextBuilder' was expected.
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/ui/customer/BarLocationMapScreen.kt:302:62 Only safe (?.) or non-null asserted (!!.) calls are allowed on a nullable receiver of type 'LabelManager?'.
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/ui/customer/BarLocationMapScreen.kt:302:68 Only safe (?.) or non-null asserted (!!.) calls are allowed on a nullable receiver of type 'LabelLayer?'.

> Task :app:compileDebugKotlin FAILED

[Incubating] Problems report is available at: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/build/reports/problems/problems-report.html

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':app:compileDebugKotlin' (registered by plugin 'com.android.internal.application').
> A failure occurred while executing org.jetbrains.kotlin.compilerRunner.btapi.BuildToolsApiCompilationWork
   > Kotlin compiler: UNRESOLVED_REFERENCE
       Kotlin compiler error
         Unresolved reference 'navController'.
         Location: C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/navigation/BottleMapNavHost.kt line 173

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights from a Build Scan (powered by Develocity).
> Get more help at https://help.gradle.org.

BUILD FAILED in 12s
22 actionable tasks: 4 executed, 18 up-to-date

이런 에러가 나왔어. 그리고 이번에는 실제 s23에서 실행하려고 하는데 캡쳐 화면과 같이 usb를 통해 연결은 했는데 어떻게 테스트 하는 것인지 자세하게 설명해줘
````

**[27] 10-17 20:12**

````text
![Screenshot_20261017_200901_BottleMap.jpg](https://chatgpt.com/backend-api/estuary/content?id=file_000000003e7c81ffa1f3a8f88539a731&ts=497918&p=fs&cid=1&sig=5d6af766641be5dae60afb92295d1fd97285dd3137aff9acb9c7b66842b5e2c1&v=0)

실 기기에서 지도를 확인해봤는데 다음의 캡쳐화면 처럼 오류가 나왔어. log는 다음과 같아
--------- beginning of main
10-17 20:08:42.275  7735  7735 E BottleMapKakao: Kakao Map error: MapAuthException
10-17 20:08:42.275  7735  7735 E BottleMapKakao: com.kakao.vectormap.MapAuthException: MapAuthException(401): Unauthorized
10-17 20:08:42.275  7735  7735 E BottleMapKakao:        at com.kakao.vectormap.MapAuthHttpClient.run(MapAuthHttpClient.java:96)
10-17 20:08:42.275  7735  7735 E BottleMapKakao:        at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1154)
10-17 20:08:42.275  7735  7735 E BottleMapKakao:        at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:652)
10-17 20:08:42.275  7735  7735 E BottleMapKakao:        at java.lang.Thread.run(Thread.java:1563)
10-17 20:08:51.452  7735  7735 E BottleMapKakao: Kakao Map error: MapAuthException
10-17 20:08:51.452  7735  7735 E BottleMapKakao: com.kakao.vectormap.MapAuthException: MapAuthException(401): Unauthorized
10-17 20:08:51.452  7735  7735 E BottleMapKakao:        at com.kakao.vectormap.MapAuthHttpClient.run(MapAuthHttpClient.java:96)
10-17 20:08:51.452  7735  7735 E BottleMapKakao:        at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1154)
10-17 20:08:51.452  7735  7735 E BottleMapKakao:        at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:652)
10-17 20:08:51.452  7735  7735 E BottleMapKakao:        at java.lang.Thread.run(Thread.java:1563)
````

**[28] 10-17 20:27**

````text
테스트를 정상적으로 실행했고 지도와 마커까지 확인했어. 한 가지 문제는 지도의 배율을 다르게 조정했을 때 마커의 위치가 고정적이어서 그런지 몰라도 실제 위치에서 왜곡되어서 표시되는 문제가 있어. 이를 수정해줘
````

**[29] 10-17 21:05**

````text
merge 완료했어 그럼 기존의 feature/i2-p25-a6-kakao-map 브랜치는 삭제할까?
````

#### Android Skeleton — Integrating Google/Supabase sign-in and guest access

**[30] 10-17 21:15**

````text
# BottleMap I2 — Task 3: Google Sign-in + Supabase Auth Integration

## 1. 작업 배경 및 목표

BottleMap Iteration 2 Android Frontend 개발을 이어서 진행합니다.

현재까지 완료한 작업:

- I2-P13/P14: Compose 검색 UI 및 실제 Backend 검색 API 연동
- I2-P24: Bar Detail 및 메뉴 조회, Navigation
- I2-P25 + A6: Kakao Map SDK, Backend 좌표 기반 Marker, 바 상세와 지도 연결

이번에는 아래 세 Task를 통합하여 구현합니다.

### P19 [I2-10A] — 3시간

Integrate Google sign-in SDK and success, cancel, and error callbacks in Android.

### P20 [I2-10B] — 2시간

Preserve guest search accessibility and login/session state across app restart and logout.

### A5 — 3시간

Implement Supabase-backed Google sign-in in Android, including session restoration and guest search access.

**목표는 기능 축소 없이 세 Task를 하나의 일관된 Android 인증 구현으로 완성하는 것입니다.**

기존 앱의 검색, 바 상세, 지도 기능은 모두 유지해야 합니다.

---

## 2. 핵심 제품 요구사항

BottleMap은 Guest 사용자를 지원합니다.

따라서 다음 사항은 필수입니다.

1. 로그인하지 않아도 앱 사용 가능
2. Guest도 주류 검색 가능
3. Guest도 검색 결과 확인 가능
4. Guest도 Bar Detail 접근 가능
5. Guest도 Kakao Map 확인 가능
6. Google 로그인은 선택 사항
7. 로그인 취소/실패 시 Guest 사용 유지
8. 로그인 성공 시 사용자 상태 반영
9. 앱 재시작 시 유효한 세션 복원
10. 로그아웃 시 Guest 상태로 전환

**로그인 화면을 앱의 필수 통과 단계로 만들어서는 안 됩니다.**

I2 UX Flow와 기존 Navigation 구조를 유지해주세요.

---

## 3. 구현 전 필수 확인

코드를 수정하기 전에 최신 GitHub Android Repository와 팀의 최신 인증 계약을 확인해주세요.

특히 다음 사항을 조사해주세요.

### Android

- 현재 MainActivity와 NavHost 구조
- 기존 Login / Signup / My Page 관련 화면
- 현재 로그인 상태 관리 방식
- Credential Manager 또는 Google Sign-in 관련 의존성
- Supabase 관련 라이브러리/설정
- 검색 API 요청의 인증 헤더 처리
- 앱 시작 시 초기 Navigation 처리

### Backend / Supabase

- 팀이 합의한 최종 인증 구조
- Supabase Auth 사용 방식
- Google OAuth 설정
- Android에서 생성된 토큰을 Backend에 전달해야 하는지
- Backend가 어떤 토큰을 검증하는지
- 인증이 필요한 API와 Guest 접근 가능한 API
- 세션 갱신 및 만료 처리
- 로그아웃 시 필요한 처리

기존 Backend가 Google ID Token을 직접 검증하는 구조와 Supabase JWT 기반 구조가 서로 충돌하지 않는지 확인해주세요.

**두 방식을 임의로 동시에 적용하지 마세요.**

현재 팀 계약에 맞는 하나의 일관된 인증 흐름으로 구현해야 합니다.

Backend의 인증 설계를 임의로 변경하지 말고, 계약에 문제가 있으면 명확히 보고해주세요.

---

## 4. 구현 순서

### Step 1 — 인증 구조 및 기존 코드 분석

현재 앱에 이미 존재하는 인증 구현을 확인해주세요.

- 기존 Login Screen
- 기존 Google 로그인 코드
- 현재 Session State
- Supabase 초기화 코드
- 인증 Repository 또는 Manager
- API Client의 Authorization 처리
- Guest Navigation

기존 코드에서 재사용할 부분과 수정해야 할 부분을 구분합니다.

변경 예정 파일 목록과 간단한 구현 계획을 제시한 뒤 작업을 진행해주세요.

### Step 2 — Google Sign-in 연동

현재 프로젝트와 공식 Android 인증 SDK 문서에 맞는 방식을 사용해주세요.

구현해야 하는 결과:

- Google 로그인 시작
- 계정 선택 또는 인증 UI
- 로그인 성공 Callback
- 사용자가 취소한 경우
- 네트워크/인증 오류
- 중복 로그인 요청 방지
- 로그인 진행 중 Loading 상태

사용자 취소와 실제 인증 실패는 구분해서 처리해주세요.

Google 인증 Client ID와 Android 패키지/SHA 설정이 필요한 경우 현재 프로젝트 및 Supabase 설정과 일치하는지 확인해주세요.

비밀 키 또는 비밀값을 Repository에 하드코딩하지 마세요.

### Step 3 — Supabase Auth 통합

Google 로그인 결과를 팀에서 합의한 Supabase 인증 방식에 따라 처리해주세요.

필수 구현:

- Google 계정을 통한 Supabase 로그인
- 인증 결과 확인
- 사용자 Session State 업데이트
- 필요한 토큰 저장·관리
- 세션 만료 및 갱신 처리
- 인증 실패 처리

기존 프로젝트에서 사용하는 Supabase 라이브러리 및 아키텍처를 우선 활용해주세요.

인증 상태는 화면별로 중복 관리하지 말고 기존 구조에 맞는 단일한 상태 원천으로 관리해주세요.

### Step 4 — Guest / Signed-in UI State

최소한 다음 상태를 명확하게 구분해주세요.

- Initializing
- Guest
- SigningIn
- SignedIn
- SignInError

다음 동작을 구현합니다.

**Guest**

- 검색 화면 접근
- 검색 결과 접근
- Bar Detail 접근
- Kakao Map 접근
- Google 로그인 선택 가능

**Signed-in**

- 모든 고객 검색 기능 접근
- 로그인된 사용자 상태 표시
- 마이페이지에서 계정 상태 확인
- 로그아웃 가능

**SignInError**

- 오류 안내
- 다시 로그인 가능
- Guest 검색으로 돌아갈 수 있음

인증 실패로 검색 화면 전체가 차단되거나 앱이 종료되지 않도록 해주세요.

### Step 5 — 세션 복원 및 로그아웃

앱을 완전히 종료한 후 다시 실행했을 때 다음 동작을 검증합니다.

- 유효한 세션 존재 → 로그인 상태 복원
- 세션 없음 → Guest 상태
- 만료된 세션 → 안전한 갱신 또는 Guest 전환
- 세션 확인 중 → 일관된 초기 Loading
- 로그아웃 → 기존 인증 상태 제거 및 Guest 복귀

Android Lifecycle, Activity 재생성, 백그라운드 복귀도 고려해주세요.

세션이 없는 것을 오류로 취급하지 마세요. 정상적인 Guest 상태입니다.

### Step 6 — Backend API와의 통합

실제 검색 API가 Guest 사용자에게 정상 동작하는지 확인해주세요.

다음 항목을 확인합니다.

- Guest 검색에 불필요한 인증 요구가 없는지
- Signed-in 상태에서 필요한 인증 헤더가 정확히 전달되는지
- 인증된 사용자 전용 요청만 보호되는지
- 만료 토큰으로 인해 앱 전체가 무한 재시도하지 않는지
- 로그아웃 이후 이전 사용자 토큰이 요청에 남지 않는지

API 요청/응답 및 인증 헤더는 최신 계약을 기준으로 처리합니다.

토큰 종류와 서버가 요구하는 형식을 추측하지 마세요.

---

## 5. UI/UX 요구사항

기존 I2 Figma와 Compose Theme를 최대한 재사용해주세요.

필요한 화면:

- Google Login UI
- Login Loading
- Login Error
- Guest Account State
- Signed-in Account State
- Logout

Google 로그인 버튼과 Guest 경로는 명확하게 구분되어야 합니다.

로그인을 유도하기 위해 Guest 검색을 불필요하게 차단하거나 반복적인 로그인 팝업을 띄우지 마세요.

새로운 UI 디자인 시스템을 만드는 작업은 필요하지 않습니다.

현재 BottleMap의 디자인 일관성을 유지하는 데 집중해주세요.

---

## 6. 테스트 및 검증

다음 테스트를 반드시 고려해주세요.

### Google 로그인

- 정상 로그인 성공
- 사용자가 계정 선택/로그인 취소
- 로그인 실패
- 인터넷 연결 실패
- 로그인 버튼 반복 클릭
- 오류 이후 재시도

### Supabase 세션

- 로그인 후 Signed-in 상태 반영
- 앱 재실행 후 세션 유지
- 유효하지 않은 세션 처리
- 세션 갱신 또는 만료 처리
- 로그아웃 후 Guest 전환
- 로그아웃 후 이전 토큰 제거

### Guest 접근

- 로그인 없이 검색 가능
- 검색 결과 정상 표시
- Bar Detail 진입
- Kakao Map 진입
- Google 로그인 취소 후 Guest 검색 유지
- Google 로그인 실패 후 Guest 검색 유지

### Android 안정성

- Activity 재생성 시 상태 일관성
- 백그라운드 복귀
- 화면 이동 중 로그인 상태 변경
- 관련 Unit Test 통과
- Android Debug Build 성공

Mock/Fake Auth Repository를 테스트에 사용할 수 있지만 최종 구현은 실제 Supabase 인증과 연결해야 합니다.

실제 Google 계정 로그인은 가능한 경우 실기기에서 검증해주세요.

---

## 7. 이번 작업 범위 제한

다음 작업은 지금 구현하지 않습니다.

- Nearby Bars 500m 기능
- Nearby Carousel / Map Marker 연동
- Android CI Pipeline
- 외부 사용자 테스트
- 데모 전용 업주 메뉴 등록
- 발표 자료 작성

기존 검색, 바 상세, 지도 구현도 불필요하게 재작성하지 마세요.

---

## 8. Definition of Done

세 Task는 다음 기준으로 개별 완료 판단합니다.

### P19 완료 조건

- Google 로그인 SDK 통합
- 로그인 성공 처리
- 사용자 취소 처리
- 오류 및 재시도 처리
- 실제 로그인 검증

### P20 완료 조건

- Guest 검색 유지
- 앱 재실행 후 세션 처리
- 로그아웃 후 Guest 전환
- 로그인 상태에 따른 Navigation 안정성

### A5 완료 조건

- Supabase Auth 실제 통합
- Google 계정 인증과 Supabase 세션 연결
- 유효한 세션 복원
- 인증 오류와 만료 처리
- 실제 Backend와 인증 계약 일치
- Guest 검색 회귀 테스트

모든 조건을 만족해야 이번 통합 작업을 완료한 것으로 판단합니다.

---

## 9. 완료 후 보고 형식

구현을 완료하면 다음 내용을 보고해주세요.

**Implementation**

- 수정한 파일
- 인증 아키텍처
- Google/Supabase 연결 방식
- UI/Navigation 변경

**API / Session**

- 사용한 토큰 종류
- Backend 인증 헤더 처리
- 세션 저장 및 복원 방식
- Guest API 접근 확인

**Testing**

- 실행한 Unit/UI Test
- 실제 Google 로그인 테스트
- 세션 복원 및 로그아웃 테스트
- Debug Build 결과
- 미검증 사항

**Task Tracking**

- P19 완료 여부
- P20 완료 여부
- A5 완료 여부
- Git Commit ID
- Human/Agent 작업 시간
- 남은 문제 및 후속 작업 영향

작업이 실제로 수행되었는지와 테스트가 통과했는지 구분해 보고해주세요.

---

## 지금 시작할 작업

먼저 최신 Android 코드와 팀의 Google/Supabase 인증 계약을 확인해주세요.

특히 Google ID Token 직접 검증과 Supabase Auth 구조가 충돌하거나 중복되지 않는지 분석하세요.

그다음 기존 코드를 최대한 재사용하여 Google Sign-in → Supabase Session → Guest/Signed-in 상태 → 세션 복원/로그아웃 → 실제 API 검증 순서로 구현해주세요.

계획만 작성하고 멈추지 말고, 확인 가능한 범위에서 실제 코드 변경과 테스트까지 수행해주세요.
````

**[31] 10-17 22:18**

````text
backend 담당자가 이미 supabase url, publishable key, google web client id를 제공해줬어. 여기서부터 어떻게 해야 하는지 자세하게 차근차근 설명해줘
````

**[32] 10-17 22:47**

````text
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug "-PBOTTLEMAP_API_BASE_URL=https://bottlemap.o-r.kr/"                                                                                                                                       

> Task :app:compileDebugKotlin
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/data/AuthRepository.kt:11:46 Unresolved reference 'IDToken'.
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/data/AuthRepository.kt:82:21 Cannot infer type for type parameter 'C'. Specify it explicitly.
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/data/AuthRepository.kt:82:21 Cannot infer type for type parameter 'R'. Specify it explicitly.
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/data/AuthRepository.kt:82:21 Cannot infer type for type parameter 'Provider'. Specify it explicitly.
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/data/AuthRepository.kt:82:32 Unresolved reference 'IDToken'.
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/data/AuthRepository.kt:82:41 Cannot infer type for type parameter 'C'. Specify it explicitly.
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/data/AuthRepository.kt:83:13 Unresolved reference 'provider'.
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/data/AuthRepository.kt:84:13 Cannot infer type for type parameter 'C'. Specify it explicitly.
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/data/AuthRepository.kt:84:18 Unresolved reference 'idToken'.
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/data/AuthRepository.kt:85:13 Unresolved reference 'nonce'.
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/data/AuthRepository.kt:113:53 Unresolved reference 'accessToken' on receiver of type 'Unit'.

> Task :app:compileDebugKotlin FAILED

[Incubating] Problems report is available at: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/build/reports/problems/problems-report.html

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':app:compileDebugKotlin' (registered by plugin 'com.android.internal.application').
> A failure occurred while executing org.jetbrains.kotlin.compilerRunner.btapi.BuildToolsApiCompilationWork
   > Kotlin compiler: UNRESOLVED_IMPORT
       Kotlin compiler error
         Unresolved reference 'IDToken'.
         Location: C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/data/AuthRepository.kt line 11

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights from a Build Scan (powered by Develocity).
> Get more help at https://help.gradle.org.

BUILD FAILED in 53s
````

#### Android Skeleton — Android integration tests, device-specific defects, and final PR checks

**[33] 10-18 00:09**

````text
# BottleMap I2 — Task 4: UI State & Lifecycle Stabilization

## 1. 작업 배경 및 목표

BottleMap Iteration 2 Android Frontend 개발을 이어서 진행합니다.

현재까지 다음 작업을 완료했습니다.

- P13/P14: Compose 검색 화면 및 Backend 검색 API 연동
- P24: Bar Detail 및 실제 메뉴 조회
- P25 + A6: Kakao Map SDK 및 실제 바 위치 표시
- P19 + P20 + A5: Google/Supabase 인증 및 Guest Session

이번에는 다음 두 Task를 통합합니다.

**P31 [I2-16A]**

Handle loading, empty, error, and retry states while preserving entered search and selected bar.

**P32 [I2-16B]**

Verify screen state after rotation, background return, and small-device layout changes.

총 계획 시간은 5시간입니다.

이번 작업의 목표는 기존 검색·바 상세·지도·인증 기능이 네트워크 오류, 화면 이동, 백그라운드 복귀, 앱 상태 변경 상황에서도 안정적으로 동작하게 만드는 것입니다.

## 2. 중요한 프로젝트 결정: Portrait-only

BottleMap은 사용자 결정에 따라 화면 방향을 세로(Portrait)로 고정했습니다.

기존 Android 구현 과정에서 화면 회전이 필요하지 않다고 판단하여, 앱 기본 방향을 세로로 고정한 상태입니다.

따라서 다음 원칙을 적용해주세요.

- 화면 회전 지원 기능을 새로 구현하지 않습니다.
- 회전 시 가로 화면 레이아웃을 별도로 작성하지 않습니다.
- 화면 방향은 Portrait-only를 유지합니다.
- 기존의 Portrait 고정 설정을 먼저 확인하고 불필요하게 수정하지 않습니다.
- AndroidManifest나 Orientation 관련 설정을 중복 추가하지 않습니다.
- 코드에 남아 있는 회전 전용 처리 중 불필요한 부분이 있다면 영향도를 검토한 후 정리합니다.
- 회전과 무관한 Lifecycle 안정성 처리는 반드시 유지합니다.

**화면 회전 미지원과 Activity 재생성 미지원은 다른 문제입니다.**

앱이 세로로 고정되어 있더라도 Android 시스템에 의해 Activity가 재생성되거나 프로세스가 종료된 뒤 복원될 수 있으므로, 필요한 UI 상태 복원은 구현해야 합니다.

P32의 원래 요구사항에 회전 검증이 포함되어 있다는 사실을 기록하고, Portrait-only 정책으로 테스트 범위를 변경한 이유를 Course Documentation에 남겨주세요.

## 3. 구현 전 코드 분석

기존 구현을 먼저 분석해주세요.

확인 대상:

1. MainActivity 및 AndroidManifest
2. Portrait 고정 설정
3. SearchScreen / SearchViewModel
4. SearchResultCard 및 검색 결과 상태
5. BarDetailScreen / BarDetailViewModel
6. MapScreen 및 지도 SDK Lifecycle
7. Auth/Session 상태 관리
8. Navigation / Back Stack
9. remember, rememberSaveable, SavedStateHandle 사용 현황
10. 기존 Unit/UI Tests

먼저 화면별 상태 관리가 어떻게 구성되어 있는지 정리해주세요.

이미 구현된 Loading, Empty, Error, Retry를 다시 작성하지 말고 누락되거나 잘못된 부분만 보완해주세요.

전체 아키텍처를 재작성하지 마세요.

## 4. Step 1 — Search State 안정화

다음 상태를 점검하고 필요한 부분을 구현해주세요.

- Initial
- Loading
- Success
- Empty
- Error
- Retry

필수 동작:

1. 검색어 입력 후 API 호출
2. Loading 표시
3. 검색 성공 시 결과 표시
4. 검색 결과 0건 시 Empty 표시
5. 네트워크/서버 오류 시 Error 표시
6. Retry 시 기존 검색어로 재요청
7. 중복 요청 방지
8. 이전 요청의 늦은 응답으로 최신 결과가 덮어써지지 않도록 처리
9. Bar Detail에서 Back 시 검색어와 결과 유지

검색어와 검색 결과를 서로 독립적으로 관리하여 오류나 화면 전환으로 검색어가 초기화되지 않도록 해주세요.

기존 ViewModel과 Repository 구조를 우선 활용해주세요.

## 5. Step 2 — Bar Detail State 안정화

다음 상태를 확인해주세요.

- Loading
- Success
- Empty Menu
- Error
- Retry
- 좌표 또는 일부 메뉴 필드 누락

필수 동작:

1. 선택한 Bar ID 유지
2. API 요청 중 Loading
3. 정상 응답 시 메뉴 표시
4. 메뉴가 없을 때 Empty 안내
5. 네트워크 오류 시 Retry
6. Retry 시 동일한 Bar ID 사용
7. Map Screen 진입 후 돌아와도 기존 바 상세 정보 유지
8. 검색 결과 화면으로 복귀 시 기존 검색 상태 유지

Null 또는 잘못된 API 데이터가 앱 Crash로 이어지지 않도록 검증해주세요.

## 6. Step 3 — Map 및 Auth 상태 안정화

기존 Kakao Map과 Supabase 인증 코드도 회귀 검토해주세요.

### Map

- 지도로 진입 후 Back
- 지도 SDK 초기화 중 화면 종료
- 백그라운드 복귀 시 지도 표시
- 좌표 없는 바 처리
- SDK 오류 발생 시 복구
- 화면 복귀 후 중복 Marker 또는 중복 Map Instance 방지

### Auth

- Guest 상태 유지
- Signed-in 상태 유지
- 로그인 실패 후 Guest 검색 가능
- 백그라운드 복귀 시 유효한 세션 유지
- 세션 만료 시 안전한 상태 전환
- 로그아웃 후 보호된 요청에 이전 토큰이 남지 않도록 처리

이번 작업에서는 인증 기능을 새로 설계하지 말고 기존 구현의 안정성을 검증하는 데 집중해주세요.

## 7. Step 4 — Lifecycle 및 UI State 복원

다음 상황을 확인해주세요.

### A. 백그라운드 복귀

검색 중 앱을 백그라운드로 보냈다가 돌아오는 경우 검색 상태가 불필요하게 초기화되지 않아야 합니다.

바 상세 및 지도에서도 정상적으로 화면을 복원해야 합니다.

### B. Activity 재생성

Portrait-only와 무관하게 Android가 Activity를 재생성할 수 있다는 점을 고려합니다.

필요한 상태는 기존 SavedStateHandle, ViewModel 또는 rememberSaveable 등의 방식으로 복원해주세요.

검색어, 선택한 바 ID, Navigation에 필요한 최소 상태를 우선 복원합니다.

대용량 응답 데이터를 SavedStateHandle에 무조건 저장하지 말고, 필요하면 Repository 캐시 또는 API 재요청을 사용해주세요.

### C. 프로세스 재시작

시스템에 의해 프로세스가 종료된 뒤 복원되는 경우 앱이 Crash되지 않아야 합니다.

완전한 강제 종료 후 모든 화면 데이터를 그대로 복원하는 것을 새 요구사항으로 추가하지는 마세요.

기존 앱 요구사항에 맞게 Guest/Signed-in 상태와 필수 Navigation을 일관되게 처리하면 됩니다.

### D. 작은 화면

Galaxy S22/S23 및 작은 세로 화면을 고려해주세요.

- 텍스트 잘림
- 버튼 가림
- 메뉴 리스트 스크롤
- IME/키보드에 의한 UI 가림
- 시스템 바와 콘텐츠 충돌
- 긴 주류명 및 긴 바 이름
- 글꼴 크기 증가에 따른 레이아웃 문제

가로 화면 레이아웃은 구현하지 않습니다.

## 8. Step 5 — 테스트

다음 시나리오를 검증해주세요.

### Search

- Loading → Success
- Loading → Empty
- Loading → Error
- Error → Retry → Success
- Retry 시 검색어 유지
- 중복 검색 요청 처리
- 오래된 응답이 최신 결과를 덮어쓰지 않음

### Bar Detail / Map

- 검색 결과 → Bar Detail
- Bar Detail → Map
- Map → Bar Detail
- Bar Detail → Search Results
- 전체 이동 후 검색어와 결과 유지
- Bar Detail Error → Retry
- 지도 진입·복귀 시 안정성
- 좌표 없음 처리

### Auth

- Guest 검색 가능
- 로그인 상태에서 검색 가능
- 로그아웃 후 Guest 전환
- 백그라운드 복귀 시 인증 상태 유지

### Lifecycle / Layout

- Portrait 고정 확인
- 백그라운드 복귀
- Activity 재생성
- 시스템 프로세스 재생성 상황의 최소 상태 복원
- 작은 세로 화면에서 레이아웃 확인
- 긴 텍스트 및 키보드 표시
- Android Debug Build 성공

화면 회전을 통한 가로 화면 지원 테스트는 수행하지 않습니다.

가능하면 Unit Test와 Compose UI Test를 자동화해주세요.

테스트를 실제 수행한 결과와 수행하지 못한 항목을 구분해 보고해주세요.

## 9. 변경 범위 및 구현 원칙

- 기존 코드를 우선 재사용합니다.
- 이미 동작하는 상태 관리를 중복 구현하지 않습니다.
- 기존 Portrait 고정 정책을 유지합니다.
- UI State는 ViewModel 중심으로 일관되게 관리합니다.
- 기존 API 계약을 변경하지 않습니다.
- Backend/AI 코드는 수정하지 않습니다.
- 검색·바 상세·지도·인증 기능의 회귀 오류를 방지합니다.
- 수정 파일과 이유를 명확히 기록합니다.

## 10. Definition of Done

### P31

- 검색 Loading/Empty/Error/Retry 동작
- 바 상세 오류 및 Retry 동작
- 검색어와 선택한 바 유지
- Back Navigation 상태 유지
- 관련 테스트 통과

### P32 — Portrait-only 조정 범위

- 기존 세로 화면 고정 유지
- 백그라운드 복귀 정상 동작
- Activity 재생성 시 필요한 상태 유지
- 작은 세로 화면 레이아웃 검증
- 시스템 바/키보드 레이아웃 문제 점검
- 회전 미지원 설계 결정 문서화

두 Task의 검증을 완료한 후에만 작업을 완료했다고 보고해주세요.

## 11. 최종 보고 형식

**Implementation**

- 수정한 파일
- 수정 이유
- 개선한 UI State
- Lifecycle 및 Portrait 고정 관련 변경

**Verification**

- 자동화 테스트 결과
- Emulator/실기기 테스트 결과
- Debug Build 결과
- 회귀 테스트 결과

**Design Decision**

- Portrait-only 정책
- 회전 지원 제외 이유
- P32 공식 요구사항과 달라진 검증 범위

**Task Tracking**

- P31 완료 여부
- P32 완료 여부
- Commit ID
- Human/Agent 작업 시간
- 남은 문제

구현 완료와 실제 검증 완료를 구분해주세요.

---

## 지금 시작할 작업

우선 최신 Android Repository를 확인하여 P31/P32에서 이미 충족한 요구사항과 부족한 부분을 식별해주세요.

그다음 Search State → Bar Detail State → Map/Auth 회귀 검증 → Lifecycle 및 작은 화면 테스트 → Debug Build 순서로 진행해주세요.

기존 Portrait-only 설정은 유지하고 회전 지원 기능은 추가하지 마세요.

분석만 하고 멈추지 말고, 실제 코드 수정과 검증까지 수행해주세요.
````

**[34] 10-18 00:54**

````text
모두 테스트 완료되었고 모두 정상이야. UI도 화면에 모두 잘 들어와. 한가지 거슬리는 것은 지도에서 위치보기 -> 바 상세 일 때 매우 잠깐동안 "바 상세에서 위치 보기를 다시 실행해주세요" 안내가 나오는 화면이 나오는데, 이것을 default로 두지 말고 페이지 이동 간에 시간이 임계값보다 오래 걸리면 나오게 하는 것이 신경 쓰이지 않고 좋을 것 같아. 다른 페이지 이동 사이사이에 로딩하는 듯한 화면이 나오는데 이것도 마찬가지로 임계값보다 오래 걸리면 나오게 하는 것이 나을 것 같아.
````

**[35] 10-18 01:06**

````text
다른 것은 모두 정상작동하는데 지도 -> 바 상세에서 매우 잠깐 동안 실제 지도가 남아서 바 상세 페이지 위에 겹쳐서 가리는 문제가 있어.
````

**[36] 10-18 01:19**

````text
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug "-PBOTTLEMAP_API_BASE_URL=https://bottlemap.o-r.kr/"                                                                                                                                       

> Task :app:compileDebugKotlin
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/ui/customer/BarLocationMapScreen.kt:442:35 Only safe (?.) or non-null asserted (!!.) calls are allowed on a nullable receiver of type 'SurfaceView?'.
e: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/ui/customer/BarLocationMapScreen.kt:447:35 Only safe (?.) or non-null asserted (!!.) calls are allowed on a nullable receiver of type 'SurfaceView?'.

> Task :app:compileDebugKotlin FAILED

[Incubating] Problems report is available at: file:///C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/build/reports/problems/problems-report.html

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':app:compileDebugKotlin' (registered by plugin 'com.android.internal.application').
> A failure occurred while executing org.jetbrains.kotlin.compilerRunner.btapi.BuildToolsApiCompilationWork
   > Kotlin compiler: UNSAFE_CALL
       Kotlin compiler error
         Only safe (?.) or non-null asserted (!!.) calls are allowed on a nullable receiver of type 'SurfaceView?'.
         Location: C:/Users/jerem/Documents/GitHub/BottleMap/swpp-2026-project-team-19/android/app/src/main/java/com/zerotoone/bottlemap/ui/customer/BarLocationMapScreen.kt line 442

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights from a Build Scan (powered by Develocity).
> Get more help at https://help.gradle.org.

BUILD FAILED in 4s
32 actionable tasks: 1 executed, 31 up-to-date
````

**[37] 10-18 01:25**

````text
모두 테스트 확인해서 정상 작동 해. pr을 작성해줘
````

#### Android Skeleton — Stabilizing Android features and verifying end-to-end integration

**[44] 10-18 21:24**

````text
# BottleMap I2 — Task 5: Nearby Bars (500m) & Kakao Map Carousel Integration

## 1. 작업 배경

BottleMap Iteration 2 Android Frontend 개발을 계속 진행합니다.

현재까지 완료한 작업:

- P13/P14 — 주류 검색 화면 및 Backend API 연동
- P24 — Bar Detail 및 메뉴 조회
- P25 + A6 — Kakao Map SDK 및 Backend 좌표 기반 지도
- P19/P20/A5 — Google/Supabase 로그인 및 Guest Session
- P31/P32 — UI State 및 Lifecycle 안정화
- P37/P38 — Android GitHub Actions CI 및 자동화 검증

이번에는 다음 두 작업을 통합하여 구현해주세요.

### A7 — 3.5시간

"Add the 'Nearby Bars' section: request user location and display available bars within 500 m as swipeable carousel cards."

### A8 — 2.5시간

"Connect the nearby-bar carousel to the map: tapping a card focuses its marker; handle denied location permission and no nearby bars."

기능 범위를 줄이지 않고 두 Task의 모든 요구사항을 구현하고 검증해주세요.

---

## 2. 최종 목표

사용자가 앱에서 Nearby Bars 기능을 실행하면:

1. 필요한 위치 권한을 요청합니다.
2. Android Location API로 현재 위치를 획득합니다.
3. 실제 Backend 데이터와 좌표를 사용하여 반경 500m 이내의 바를 확인합니다.
4. 주변 바를 가로로 스와이프할 수 있는 Carousel Card로 표시합니다.
5. 카드를 선택하면 Kakao Map에서 해당 바의 마커로 포커스합니다.
6. 필요하면 기존 Bar Detail 화면으로 이동할 수 있습니다.
7. 위치 권한 거절, 위치 획득 실패, 좌표 누락, 주변 바 없음 상황을 처리합니다.

Guest 사용자와 로그인 사용자 모두 Nearby Bars를 사용할 수 있어야 합니다.

---

## 3. Source of Truth 및 사전 분석

구현 전에 최신 GitHub Android 코드와 팀 API 계약을 확인해주세요.

특히 다음 사항을 확인합니다.

### Android

- MainScreen 및 Bottom Navigation
- 기존 Kakao Map Screen
- Marker 관리 구조
- BarDetailScreen
- 기존 Location API 코드
- 사용자 위치 권한 처리
- 기존 Compose Theme 및 Card Components
- ViewModel 및 Repository 구조
- AndroidManifest의 위치 권한

### Backend

- 바 목록 조회 API
- 주변 바 전용 API 존재 여부
- 바 ID
- 바 이름
- 위도·경도
- 주소
- 실제 데이터 제공 범위
- Pagination 및 데이터 개수 제한

반경 500m 필터링을 서버와 클라이언트 중 어디서 수행할지는 기존 API 계약과 실제 제공 데이터 범위를 기준으로 결정해주세요.

Backend가 전체 바 목록을 제공하지 않는다면 일부 데이터만 받아놓고 전체 주변 바를 탐색한 것처럼 처리하지 마세요.

Backend 스키마나 API를 임의로 변경하지 말고, 데이터 계약 문제가 있으면 명확히 보고해주세요.

---

## 4. 구현 순서

### Step 1 — 기존 코드와 API 분석

먼저 A7/A8과 관련된 기존 코드를 조사해주세요.

확인 결과로 다음을 정리합니다.

- 재사용할 컴포넌트
- 새로 작성할 컴포넌트
- 필요한 API 및 DTO
- 위치 권한 정책
- 주변 바를 표시할 화면 위치
- 수정할 파일 목록
- 테스트 전략

최신 Figma 디자인과 충돌하지 않도록 해주세요.

### Step 2 — 사용자 위치 권한 처리

Android의 현재 위치 권한을 안전하게 처리합니다.

요구사항:

- 사용자가 Nearby Bars 기능을 사용하려 할 때 권한 요청
- 정확한 위치와 대략적인 위치 권한 상태 구분
- 권한 허용
- 권한 거절
- 재요청 불가능한 상태
- 위치 서비스 비활성화
- 위치 획득 실패
- 위치 요청 중 Loading
- 앱 복귀 시 권한 상태 재확인

Guest 사용자는 로그인 없이 위치 권한만으로 기능을 사용할 수 있어야 합니다.

위치 권한을 허용하지 않아도 기존 주류 검색, 바 상세, 지도 확인 기능은 정상 동작해야 합니다.

백그라운드 위치 권한은 요구하지 않습니다.

사용자 위치를 불필요하게 영구 저장하거나 로그에 출력하지 마세요.

### Step 3 — 현재 위치 획득

기존 프로젝트에서 사용하는 Location API가 있다면 재사용해주세요.

그렇지 않다면 Android 프로젝트와 호환되는 위치 API를 선택해주세요.

다음 상황을 고려합니다.

- 정상 위치 획득
- 위치 획득 지연
- 위치 정보 없음
- 이전 위치만 존재
- 위치 서비스 비활성화
- 네트워크 또는 위치 제공자 오류
- 사용자가 권한을 철회한 경우

위치 요청은 Android Lifecycle을 고려하여 관리해주세요.

화면이 종료된 뒤 불필요하게 위치 업데이트가 지속되지 않도록 처리해주세요.

이번 요구사항에는 실시간 위치 추적이나 백그라운드 추적이 필요하지 않습니다.

### Step 4 — 500m 거리 계산 및 필터링

실제 사용자의 위치와 실제 바 좌표로 거리를 계산합니다.

거리 계산 방식은 Android의 기존 API나 Haversine Formula 등 적절한 방법을 사용해주세요.

요구사항:

- 위도/경도 순서 검증
- 잘못된 좌표 제외
- 현재 위치와 바 위치 간 거리 계산
- 500m 이하의 바만 Nearby 결과에 포함
- 경계값 500m 처리
- 거리순 정렬
- 동일 바 중복 표시 방지
- 좌표 누락 처리

Backend에서 이미 거리와 주변 바 목록을 제공한다면 기존 계약을 우선 사용하세요.

클라이언트에서 직접 계산하는 경우 전체 조회 데이터의 완전성을 확인해주세요.

하드코딩된 바 위치로 실제 검색 결과를 대체하지 마세요.

### Step 5 — Nearby Bars Carousel UI

I2 Compose 디자인 시스템을 재사용하여 가로 스와이프 가능한 카드 목록을 구현해주세요.

필수 정보:

- 바 이름
- 현재 위치로부터 거리
- 주소 또는 위치 정보
- 선택 상태
- 지도 및 상세 화면으로 이동하는 인터랙션

실제로 제공되지 않는 정보는 임의로 생성하지 마세요.

UI 요구사항:

- Horizontal Carousel
- 자연스러운 Swipe
- 선택 카드 강조
- 작은 Portrait 화면 대응
- Empty State
- Loading State
- Error / Retry State

BottleMap은 Portrait-only 앱입니다. 화면 회전을 위한 Landscape Layout은 구현하지 않습니다.

### Step 6 — Kakao Map Marker 연동

기존 A6에서 구현한 Kakao Map SDK를 재사용해주세요.

Nearby Bars 결과를 지도 마커와 연결합니다.

필수 동작:

1. Nearby Bars의 마커 표시
2. 선택된 바와 마커의 ID 일치
3. 카드 클릭 시 해당 마커로 지도 중심 이동
4. 선택한 마커의 시각적 강조
5. 카드와 지도 선택 상태 동기화
6. 바 상세 진입 후 정상 복귀
7. 불필요한 Marker 중복 생성 방지

선택 상태의 단일한 Source of Truth를 정의해주세요.

Compose State와 Kakao SDK Marker State가 서로 불일치하지 않도록 구현해주세요.

Kakao Map의 Lifecycle과 Compose 재구성을 고려해주세요.

### Step 7 — 오류 및 예외 상태

다음 상황을 처리합니다.

- 위치 권한 거절
- 대략적 위치만 허용
- 위치 서비스 비활성화
- 위치 획득 실패
- 위치 요청 Timeout
- 주변 500m 이내 바가 없음
- Backend 네트워크 오류
- 일부 바 좌표 누락
- Kakao Map SDK 로딩 실패
- 선택한 바가 지도 마커에 존재하지 않음

사용자에게 상황에 맞는 안내와 가능한 복구 동작을 제공해주세요.

권한 거절 상태에서 반복적으로 권한 요청 팝업을 띄우지 마세요.

---

## 5. UI State Management

기존 ViewModel 구조를 재사용하고 다음 상태를 고려해주세요.

- Initial
- PermissionRequired
- LoadingLocation
- LoadingBars
- Success
- Empty
- Error

기존 아키텍처와 맞지 않으면 동일한 동작을 보장하는 형태로 조정할 수 있습니다.

선택된 Bar ID는 별도로 관리하여 카드 선택과 지도 마커 포커스가 일관되게 유지되도록 합니다.

Navigation 복귀 후 사용자의 위치나 바 목록을 불필요하게 다시 가져오지 않도록 검토해주세요.

---

## 6. 자동화 테스트

Android CI가 구축되어 있으므로 새 구현에 대한 테스트를 동일 PR에 포함해주세요.

반드시 첨부된 BottleMap Testing Documentation의 정책을 따르세요.

### Unit Test

실제 위치 서비스나 Kakao Map SDK를 호출하지 않고 Fake/Test Double을 사용합니다.

검증 항목:

- 500m 미만 바 포함
- 정확히 500m인 경계 처리
- 500m 초과 바 제외
- 거리순 정렬
- 좌표 누락 제외
- 잘못된 좌표 처리
- 중복 바 처리
- Permission Denied State
- Empty State
- Error → Retry
- 선택한 바 ID 유지
- Carousel 선택과 Marker 포커스 이벤트 매핑

테스트 케이스는 Testing Documentation Section 3.1 형식에 따라 기록해주세요.

### Device/UI Test

실제 디바이스 또는 Emulator에서:

- 위치 권한 허용
- 위치 권한 거절
- Nearby Bars 표시
- Carousel Swipe
- 지도 마커 확인
- 카드 선택 후 Marker Focus
- Bar Detail 이동
- Back Navigation
- 작은 Portrait 화면

기기에서 실제로 검증하지 못한 항목은 미검증으로 표시해주세요.

---

## 7. CI 검증

이번 작업의 PR에서 다음 항목이 자동으로 통과해야 합니다.

- Android Lint
- JUnit Unit Test
- Debug APK Build

CI Workflow가 Android 변경 사항을 감지하는지 확인해주세요.

테스트가 실패하면 원인을 수정하고 재실행해주세요.

기존 CI 설정을 우회하거나 테스트를 Skip하지 마세요.

---

## 8. Definition of Done

### A7

- 현재 위치 권한 요청
- 실제 사용자 위치 획득
- 반경 500m 바 탐색
- 거리 계산 및 정렬
- Swipeable Nearby Bars Carousel
- Guest 접근
- 관련 테스트 통과

### A8

- Nearby Carousel과 Kakao Map 연결
- 카드 선택 시 해당 Marker Focus
- 지도와 선택 상태 동기화
- Bar Detail Navigation
- 위치 권한 거절 처리
- 주변 바 없음 처리
- 지도 오류 및 Back Navigation 처리
- 관련 테스트 통과

두 Task의 모든 완료 조건을 검증해야 합니다.

---

## 9. 구현 범위 제한

이번에 새로 구현하지 않을 기능:

- Google/Supabase 인증 재구현
- 주류 검색 알고리즘 변경
- Backend API/DB 변경
- AI 추출 및 매칭 변경
- 업주 메뉴 등록 기능
- Android CI Workflow 전면 재작성
- UI 디자인 시스템 전체 재설계

기존 구현을 최대한 활용해주세요.

---

## 10. 최종 결과 보고

완료 후 다음 내용을 알려주세요.

**Implementation**

- 변경 파일
- ViewModel / Repository 구조
- 위치 권한 처리
- 거리 계산 방식
- Carousel 및 Marker 연결 방식

**Backend Integration**

- 사용한 API
- 데이터 수신 범위
- 실제 바 좌표 확인
- 좌표 누락/중복 처리 방식

**Testing**

- Unit Test 결과
- 실제 위치 및 Kakao Map 검증
- Android Lint 결과
- Debug APK Build 결과
- GitHub Actions PR Check 결과

**Task Tracking**

- A7 완료 여부
- A8 완료 여부
- Commit ID
- Human/Agent 작업 시간
- 남은 이슈

**Course Documentation**

- 주요 설계 결정
- AI가 작성한 코드
- 개발자가 검토할 부분
- 실제 검증한 근거

구현 여부와 검증 여부를 구분하여 보고해주세요.

---

## 지금 시작할 작업

우선 최신 Android Repository를 확인하고 기존 Kakao Map 구현, Backend 바 목록 API, Compose Navigation 구조를 분석해주세요.

그다음 위치 권한 → 현재 위치 → 500m 탐색 → Carousel → 지도 마커 포커스 → 테스트 → CI 검증 순서로 실제 구현을 진행해주세요.

계획만 제시하고 멈추지 말고, 실제 코드 수정과 테스트까지 수행해주세요.
````

**[45] 10-18 23:04**

````text
[https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/43](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/43)

backend쪽에서 pr을 올려줬어. 이것을 검토해서 우리 구현에서 막힌 부분을 해결할 수 있는지 판단하고 가능하면 구현 완료까지 진행해줘
````

### BottleMap ! Android CI & Testing

#### BottleMap ! Android CI & Testing — Setting up GitHub Actions for Android lint, unit tests, and APK builds

**[38] 10-18 01:43**

````text
이 채팅방의 이름을 "BottleMap | Android CI & Testing" 로 해줘

[Attachment: 붙여넣은 텍스트(1).txt]

[Attachment: 붙여넣은 텍스트(2).txt]
````

**[39] 10-18 01:44**

````text
이전 input에서 첨부한 두 텍스트를 읽어
````

**[40] 10-18 02:33**

````text
지금 repo owner가 우리가 아닌 교수이기 때문에 관리자 설정은 불가능해. 너가 우려하는 부분은 우리가 충분히 인지하고 checks가 통과하지 못하면 merge 하지 않기로 합의해서 괜찮을 거야. 더 추가하거나 세분화할 ci가 없는지 검토해서 pr을 최종적으로 작성하고 testing documentation 기존 문서에서 남호진 (android)에 해당하는 부분만 우리가 지금 한 것을 반영하여 기존 양식을 무조건 지켜서 작성해줘.
````

### Android 구현 검토

#### Android 구현 검토 — Integrating the nearby-bars API and reviewing PR #41 on-device

**[46] 10-18 23:43**

````text
기존 android 구현 채팅방의 길이 제한 때문에 이 채팅방에서 android 구현을 담당할거야. 기존 채팅방의 내역을 첨부해줄게.

아래 작업을 이어서 하면돼

[https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/43](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/43)
backend쪽에서 pr을 올려줬어. 이것을 검토해서 우리 구현에서 막힌 부분을 해결할 수 있는지 판단하고 가능하면 구현 완료까지 진행해줘.

[Attachment: ChatGPT-Android Skeleton-20261018-2334.md]
````

**[47] 10-19 00:52**

````text
임시로 만든 md 파일은 main에 필요없을 것 같아.
````

**[48] 10-19 01:15**

````text
# BottleMap I2 — A12 + A13: Customer / Developer Build Variant 분리

## 1. 작업 목표

BottleMap Iteration 2의 Android Frontend 작업을 진행합니다.

이번 작업은 2026년 10월 19일 일정에 추가된 다음 두 Task를 통합 구현하는 것입니다.

### A12 — Customer Release Build

Configure customer-release Android build variant: exclude owner-only screens/features from regular distribution; retain customer search, bar detail, map, nearby bars, and login.

### A13 — Developer Release Build & Customer Entry

Configure developer-only Android build variant with owner features; remove customer/owner selection on first launch and open customer search by default in the regular build.

**목표는 기존 Android 앱을 Customer 배포용과 Developer 배포용으로 명확하게 분리하면서 기존 구현을 최대한 재사용하는 것입니다.**

이번 작업 완료 후에는 두 종류의 설치 가능한 Debug APK를 생성하고 각각의 기능 접근 범위를 검증해야 합니다.

---

## 2. 확정 요구사항

### Customer Build — 일반 배포용

일반 사용자에게 배포하는 Android 앱입니다.

다음 요구사항을 반드시 충족해야 합니다.

1. 앱 실행 시 Customer/Owner 선택 화면이 나타나지 않습니다.
2. 앱 실행 후 Customer 검색 화면으로 직접 진입합니다.
3. 로그인하지 않은 Guest 사용자도 검색 기능을 이용할 수 있습니다.
4. 기존 Google/Supabase 로그인과 세션 복원이 정상 작동합니다.
5. 주류 검색, 검색 결과, Bar Detail, Kakao Map, Nearby Bars 기능을 유지합니다.
6. Owner 등록, 메뉴 사진 업로드, 메뉴 추출 검수, 메뉴 게시 등 Owner 전용 기능은 일반 사용자가 접근할 수 없어야 합니다.
7. Owner 메뉴 또는 개발자 전용 기능으로 이동하는 Navigation 경로가 일반 배포 UI에 노출되지 않아야 합니다.
8. 기존 고객용 UI State와 오류 처리 기능이 유지되어야 합니다.

기본 검색 화면 진입과 기존 세션 복원은 충돌해서는 안 됩니다.

즉, 앱을 시작하면 검색 화면이 기본으로 표시되지만, 로그인된 사용자의 세션은 백그라운드에서 정상적으로 복원되어야 합니다.

### Developer Build — 개발자 및 시연용

개발자용 빌드는 다음 기능을 모두 유지합니다.

1. Customer 검색
2. Google/Supabase 로그인
3. Bar Detail
4. Kakao Map
5. Nearby Bars
6. 기존 Owner 기능
7. 메뉴 사진 선택 및 업로드
8. 메뉴 추출 결과 검수
9. 기존 API를 통한 메뉴 게시

Developer Build에는 기존 Owner 기능이 누락되면 안 됩니다.

Owner 기능 진입 방식은 기존 Navigation을 우선 재사용하되, 개발자 빌드에서만 접근할 수 있도록 구성해주세요.

기존 첫 실행 역할 선택 화면을 Developer Build에 유지할 필요가 있는지는 현재 구현을 검토한 뒤 결정해주세요. Customer Build에서는 반드시 제거해야 합니다.

---

## 3. 구현 전 필수 분석

먼저 최신 GitHub Android Repository와 현재 브랜치의 코드를 확인해주세요.

다음 파일과 구조를 중점적으로 조사합니다.

- Android Gradle 빌드 설정
- `android/app/build.gradle.kts` 또는 실제 모듈 빌드 파일
- `settings.gradle.kts`
- `AndroidManifest.xml`
- `MainActivity`
- `NavHost` 및 Navigation Graph
- 첫 실행 Customer/Owner 선택 화면
- Owner 관련 Screen, ViewModel, Repository
- Customer 관련 Screen 및 ViewModel
- Supabase/Google 인증 구성
- Kakao Map SDK 설정
- Android GitHub Actions Workflow
- 현재 applicationId와 앱 서명 설정

특히 다음 사항을 확인해주세요.

1. 기존 Product Flavor가 있는지
2. 기존 BuildConfig Flag가 있는지
3. Owner 기능이 Customer 코드와 어느 정도 결합되어 있는지
4. 공통 인증과 API Client를 두 빌드에서 재사용할 수 있는지
5. Google OAuth 및 Kakao 앱 등록이 applicationId에 의존하는지
6. 현재 CI가 어떤 Debug Variant를 빌드하는지

분석 결과를 바탕으로 변경 파일 목록과 구현 방식을 정리한 다음 실제 작업을 진행해주세요.

---

## 4. Step 1 — Build Variant 설계

기존 Android 프로젝트 구조에 적합하다면 **Gradle Product Flavor**를 사용하는 방식을 우선 검토해주세요.

권장 구분:

- `customer`
- `developer`

Flavor Dimension은 기존 프로젝트에 맞게 설정해주세요.

예상 빌드 예시:

- `customerDebug`
- `developerDebug`

실제 Task 명칭은 Gradle 설정에 따라 확인해주세요.

### 설계 원칙

- Customer와 Developer는 가능한 한 동일한 고객용 코드를 재사용합니다.
- Owner 기능은 Developer에서만 활성화합니다.
- 기존 코드를 대규모로 복제하지 않습니다.
- 공통 UI, Theme, Repository, API Client를 재사용합니다.
- 빌드별 차이는 최소한의 설정과 진입점으로 구분합니다.
- 장기적으로 유지보수 가능한 구조를 선택합니다.

Customer Build에서 Owner 기능을 제외하는 수준을 명확히 구분해주세요.

- UI Navigation 차단
- Owner 기능 진입점 제거
- Owner 전용 코드의 빌드 포함 여부
- 인증 및 권한 정책

단순히 화면에 보이지 않는 것과 실제 빌드에서 제외되는 것은 다릅니다.

가능하면 Developer 전용 구현을 Flavor별 Source Set으로 분리하는 방식을 검토해주세요.

다만 기존 구조상 대규모 리팩터링이 필요한 경우에는 변경 규모와 한계를 설명하고, A12의 요구사항을 충족할 수 있는 최소 변경 방식을 선택해주세요.

**보안 주의:** Customer Build에서 Owner UI를 제외하는 것만으로 Backend Owner API의 접근 제어가 완성되는 것은 아닙니다. 서버 권한 검증은 기존 Backend 계약에 따라 유지해야 하며, 이번 작업에서 Backend 인증 체계를 수정하지 않습니다.

---

## 5. Step 2 — Customer Build 초기 화면 변경

현재 앱의 첫 실행 과정에서 Customer/Owner 선택 화면이 나타나는 구조를 분석해주세요.

Customer Build에서는 해당 화면을 거치지 않고 **Customer Search Screen이 앱의 시작 Destination**이 되도록 변경합니다.

필수 요구사항:

- 앱 실행 → 검색 화면
- Guest 검색 가능
- 기존 로그인 상태 복원
- Google 로그인 접근 가능
- Customer Bottom Navigation 정상 작동
- 뒤로 가기 시 역할 선택 화면으로 돌아가지 않음
- 앱 재실행 시 역할 선택 화면이 다시 나타나지 않음
- 검색어 및 검색 화면의 기존 상태 관리 유지

필요하다면 초기 Session Check를 수행할 수 있지만, Guest 사용자가 인증을 기다려야만 검색할 수 있는 구조로 변경하지 마세요.

Splash가 기존에 구현되어 있다면 필요한 최소 수준만 유지합니다.

---

## 6. Step 3 — Owner 기능 분리

Customer Build에서 다음 요소를 확인하고 제거하거나 비활성화해주세요.

- Owner 진입 버튼
- Owner 등록 화면
- Owner 전용 Navigation
- 사진 업로드 진입 화면
- 메뉴 추출 검수 화면
- 메뉴 게시 화면
- 기타 개발자 전용 기능

Developer Build에서는 기존 Owner 기능을 유지합니다.

Owner 전용 코드가 일반 빌드에서 컴파일 대상에 남는 경우와 실제 제외되는 경우를 구분해서 보고해주세요.

Customer Build에서 Owner Route로 직접 이동하거나 Deep Link로 진입할 가능성도 확인해주세요.

Owner 기능을 제거하는 과정에서 Customer 검색, 바 상세, 지도 기능이 손상되지 않도록 해주세요.

---

## 7. Step 4 — Developer Build 유지

Developer Build에서는 기존 Customer 기능과 Owner 기능을 모두 사용할 수 있어야 합니다.

특히 다음 기존 흐름을 손상하지 마세요.

- Owner 메뉴 사진 선택
- 사진 업로드
- 메뉴 추출 요청
- 추출 결과 확인
- 메뉴 항목 검수
- 기존 API를 통한 게시

이번 작업에서는 Owner의 사진 다중 선택이나 카메라 다중 촬영 기능을 새로 구현하지 않습니다.

해당 기능은 다음 Task에서 진행합니다.

- A14: 갤러리 다중 이미지 선택
- A15: 카메라 다중 촬영

따라서 이후 두 기능을 추가할 때 Developer Build에만 반영될 수 있도록 구조를 준비해주세요.

---

## 8. Step 5 — 인증 및 외부 SDK 설정

Flavor 분리로 인해 다음 기능의 설정이 깨지지 않도록 확인해주세요.

### Google / Supabase

- 기존 OAuth 설정
- Client ID
- Redirect URI
- applicationId
- 세션 복원
- Guest 접근

### Kakao Map

- Native App Key
- Android 패키지 등록
- SDK 초기화
- 지도 렌더링

Customer와 Developer의 applicationId를 다르게 구성해야 하는지 검토해주세요.

다르게 구성한다면 각 앱의 Google/Supabase/Kakao 설정도 호환되는지 반드시 확인해야 합니다.

기존 설정이 허용하는 범위에서 가장 안전하고 단순한 방식을 선택해주세요.

두 빌드를 동일 기기에 동시에 설치할 필요가 있는지도 고려하되, 근거 없이 applicationId를 바꿔 인증 연동을 손상시키지 마세요.

비밀값을 소스 코드에 하드코딩하지 마세요.

---

## 9. Step 6 — CI 및 빌드 검증

현재 Android GitHub Actions CI가 구축되어 있습니다.

기존 CI를 확인하여 Product Flavor 추가 후에도 자동화 테스트와 빌드가 정상 작동하도록 조정해주세요.

검증 대상:

- Android Lint
- JUnit Local Unit Tests
- Customer Debug Build
- Developer Debug Build

기존 `assembleDebug` 등이 Flavor 추가로 여러 Variant를 대상으로 실행되는지 실제 Gradle Task를 확인해주세요.

필요하면 명시적인 Variant Task를 사용하도록 Workflow를 최소 수정해주세요.

단, CI 전체 구조를 재설계하지 말고 기존 Workflow를 유지해주세요.

CI에서 생성된 APK Artifact가 Customer와 Developer 중 어느 빌드인지 구분 가능해야 합니다.

새 코드와 버그 수정에 대한 테스트는 동일 PR에 포함하고, Testing Documentation의 정책을 따르세요.

---

## 10. Step 7 — 테스트 시나리오

### Customer Build

- APK 설치 및 앱 실행 성공
- Customer/Owner 선택 화면이 나타나지 않음
- 검색 화면으로 바로 진입
- Guest 검색 가능
- 검색 결과 표시
- Bar Detail 진입
- Kakao Map 정상 동작
- Nearby Bars 진입
- Google 로그인 정상 동작
- 앱 재실행 후 세션 복원
- Owner 메뉴와 진입점 없음
- Owner 전용 Route 접근 불가
- Debug Build 성공

### Developer Build

- APK 설치 및 앱 실행 성공
- Customer 기능 정상 동작
- Owner 기능 진입 가능
- 메뉴 사진 선택 가능
- 기존 추출/검수 흐름 유지
- 기존 게시 흐름 유지
- Google/Supabase 설정 정상
- Kakao Map 정상 작동
- Debug Build 성공

### 빌드 및 CI

- 두 Flavor의 Gradle Task 정상 동작
- 관련 Unit Test 통과
- Android Lint 통과
- Customer Debug APK 생성
- Developer Debug APK 생성
- GitHub Actions 필수 Check 통과
- APK Artifact 이름으로 Variant 구분 가능

실기기 검증이 어려운 경우에는 Emulator 결과와 미검증 항목을 명확하게 구분해주세요.

---

## 11. Definition of Done

### A12 완료 조건

- Customer Build Variant 구현
- Owner 전용 기능 배포 범위 분리
- 모든 기존 Customer 기능 유지
- Guest 검색 및 Google 로그인 유지
- Customer APK 빌드 성공
- Owner 기능 접근 불가 검증

### A13 완료 조건

- Developer Build Variant 구현
- 기존 Owner 기능 유지
- Customer Build의 역할 선택 화면 제거
- Customer Search를 시작 화면으로 설정
- 두 Variant의 빌드 및 Navigation 검증
- CI에서 두 Variant 검증 가능

A12와 A13 모두 충족되어야 이번 작업을 완료한 것으로 판단합니다.

---

## 12. 변경 범위 제한

이번 작업에서는 다음 기능을 새로 구현하지 않습니다.

- 갤러리 다중 사진 선택
- 카메라 다중 촬영
- AI 추출 파이프라인 수정
- Backend API 변경
- Nearby Bars 기능 재설계
- Google/Supabase 인증 재구현
- Kakao Map SDK 전면 변경
- UI 디자인 시스템 전체 개편

BottleMap은 Portrait-only 앱입니다.

기존 세로 고정 정책을 유지하고 Landscape UI는 추가하지 마세요.

---

## 13. 최종 결과 보고

작업을 완료하면 다음 형식으로 보고해주세요.

### Implementation

- 변경 파일 목록
- Product Flavor 구성
- Customer/Developer 차이
- 공통 코드 재사용 방식
- Owner 코드 분리 수준
- 초기 Navigation 변경

### Build & SDK Verification

- Customer APK 생성 결과
- Developer APK 생성 결과
- Google/Supabase 설정 검증
- Kakao Map 설정 검증
- Debug Build 명령어 및 결과

### Testing & CI

- Unit Test 결과
- Lint 결과
- GitHub Actions 실행 결과
- Customer 기능 회귀 테스트
- Developer Owner 기능 회귀 테스트

### Task Tracking

- A12 완료 여부
- A13 완료 여부
- Commit ID
- PR URL
- 실제 Human/Agent 작업 시간
- 미해결 문제

### Course Documentation

- 배포 Variant 분리 결정 및 이유
- 기존 코드 재사용 및 변경 범위
- AI가 구현에 기여한 부분
- 직접 검증한 결과
- 이후 A14/A15에서 재사용할 구조

구현 결과와 실제 테스트로 확인한 사실을 구분해서 보고해주세요.

---

## 14. 지금 시작할 작업

먼저 최신 Android GitHub Repository를 분석하고 기존 Gradle, Navigation, Owner/Customer 코드의 결합 상태를 확인해주세요.

그다음 다음 순서로 진행합니다.

1. Build Variant 설계
2. Customer/Developer Gradle 설정
3. Customer 초기 검색 화면 진입
4. Owner 기능의 Developer 전용 분리
5. Google/Supabase 및 Kakao 설정 확인
6. 두 APK 빌드
7. 자동화 테스트 및 CI 검증
8. 결과 보고

**계획만 작성하고 멈추지 말고 실제 코드 변경, 빌드, 테스트까지 수행해주세요.**

기존 Owner 기능은 삭제하지 말고 Developer Build에 보존해야 합니다.
````

**[49] 10-19 02:56**

````text
# BottleMap I2 — A14: Owner Multi-Image Gallery Selection & Extraction

## 1. 작업 배경

BottleMap Iteration 2 Android Frontend 개발을 이어서 진행합니다.

현재까지 다음 작업을 완료했습니다.

- 고객 검색, Bar Detail, Kakao Map, Nearby Bars
- Google/Supabase 인증 및 Guest Session
- Android CI 및 자동화 테스트
- A12/A13: Customer / Developer Build Variant 분리

BottleMap은 이제 두 가지 빌드로 구분됩니다.

- Customer Build: 고객 기능 전용
- Developer Build: 고객 기능과 Owner 기능 포함

이번 작업에서는 **Developer Build의 기존 Owner 사진 등록 기능을 확장**합니다.

### 공식 Task A14

"Extend developer-only owner photo registration to select multiple gallery images and submit them through the existing extraction/review flow, including validation and partial-failure handling."

- Deadline: 2026-10-19
- Planned Effort: 3h
- Owner: Hojin Nam

---

## 2. 최종 목표

기존 Owner 메뉴 등록 기능에서 사진 한 장만 선택하던 흐름을 여러 장 선택이 가능한 형태로 확장합니다.

사용자는 다음 작업을 할 수 있어야 합니다.

1. Developer Build에서 Owner 메뉴 등록 화면 진입
2. Android 사진 선택기를 통해 여러 이미지 선택
3. 선택한 사진들을 목록에서 미리보기
4. 개별 이미지 제거
5. 사진 추가 선택
6. 중복 이미지 방지
7. 선택한 사진들을 메뉴 추출에 전달
8. 여러 이미지의 추출 결과를 검수
9. 기존 메뉴 게시 흐름까지 진행

여러 사진을 한 번에 선택했다는 이유로 일부 사진이 누락되거나, 기존 추출 결과가 조용히 덮어써져서는 안 됩니다.

---

## 3. 구현 전 필수 확인

최신 GitHub Repository의 Developer Build를 먼저 분석해주세요.

특히 다음을 확인합니다.

### Android

- Developer Flavor 및 Source Set 구성
- Owner 메뉴 등록 화면
- 기존 사진 선택 방식
- Activity Result API 사용 여부
- 이미지 URI 관리 방식
- 기존 Owner ViewModel
- Owner Repository
- Upload DTO 및 API Service
- Extraction 결과 검수 화면
- 메뉴 게시 Navigation
- 기존 Owner 관련 테스트

### Backend API

- 현재 이미지 업로드 Endpoint
- 한 요청에서 허용하는 파일 수
- 지원하는 이미지 형식
- 업로드 크기 및 수량 제한
- 추출 작업 ID 및 결과 조회 방식
- 이미지별 추출 결과의 구분 가능 여부
- 복수 이미지의 메뉴 결과를 결합하는 계약
- 부분 성공 및 부분 실패 처리 방식
- 최종 메뉴 게시 방식

반드시 최신 `docs/frontend_backend_api_spec.md`와 실제 Backend 구현을 확인해주세요.

Backend 계약이 문서와 다르면 차이를 보고해주세요.

**API 필드나 다중 이미지 Endpoint를 추측해서 구현하지 마세요.**

---

## 4. 구현 순서

### Step 1 — 기존 Owner 흐름 분석

현재 단일 이미지 등록 흐름을 확인하고 재사용할 구조를 정리해주세요.

먼저 다음을 보고해주세요.

- 현재 단일 이미지 처리 구조
- 다중 이미지로 확장할 때 변경할 파일
- 실제 Backend가 지원하는 다중 이미지 처리 방식
- 기존 추출·검수 화면 재사용 가능 여부
- 예상 위험

분석 후 실제 구현을 이어서 진행해주세요.

### Step 2 — Android Photo Picker 다중 선택

기존 프로젝트와 호환되는 Android 공식 Photo Picker 또는 Activity Result API를 사용해주세요.

요구사항:

- 여러 이미지 선택
- 기존 선택 목록에 사진 추가
- 선택 취소 시 기존 목록 유지
- 중복 URI 제거
- 지원하지 않는 파일 처리
- 읽기 실패 처리
- 이미지 크기 및 형식 검증
- 기존 Android 버전과 호환성 확인

불필요하게 기기 전체 사진 접근 권한을 요청하지 마세요.

이미지 선택기의 실제 지원 범위와 프로젝트의 minSdk를 확인해주세요.

### Step 3 — 선택된 사진 목록 관리

선택된 이미지를 하나의 일관된 UI State로 관리해주세요.

필수 UI:

- 선택된 사진의 썸네일
- 총 선택 장수
- 개별 이미지 제거
- 추가 선택 버튼
- 추출 시작 버튼
- 사진이 없을 때의 안내
- 업로드 진행 상태

화면 회전은 지원하지 않습니다. BottleMap은 Portrait-only 앱입니다.

하지만 앱 백그라운드 복귀나 Activity 재생성 후 필요한 이미지 참조가 유지되는지 검토해주세요.

이미지 URI가 유효하지 않거나 접근이 불가능해진 경우 안전하게 처리해야 합니다.

### Step 4 — 여러 사진의 추출 요청

실제 Backend API 계약에 맞추어 다중 사진을 처리해주세요.

#### 경우 A: Backend가 다중 이미지 요청을 지원하는 경우

계약에 정의된 파일 목록 형식으로 업로드하고, 하나의 추출 작업으로 처리합니다.

#### 경우 B: Backend가 단일 이미지만 지원하는 경우

기존 API를 통해 이미지별 추출 요청을 수행할 수 있는지 확인합니다.

이때 다음을 고려합니다.

- 업로드 순서
- 각 이미지별 처리 상태
- 이미지별 성공/실패
- 중복 요청 방지
- 부분 실패 시 재시도
- 추출 결과의 출처 구분
- 최종 검수 결과 통합 가능 여부

단일 이미지 API를 반복 호출한다고 해서 자동으로 하나의 메뉴로 안전하게 합쳐지는 것은 아닙니다.

**기존 Backend가 여러 추출 결과를 하나의 메뉴 검수·게시 흐름으로 결합할 수 있는지 확인해야 합니다.**

지원되지 않는 결합·게시 동작을 Android에서 임의로 만들어서는 안 됩니다.

필요한 Backend 계약이 없다면 구현 가능한 범위와 차단된 범위를 명확하게 구분해서 보고해주세요.

Backend 코드는 이번 작업에서 직접 변경하지 않습니다.

### Step 5 — Extraction Review 연결

기존 Owner 추출 결과 검수 화면을 재사용해주세요.

여러 사진에서 추출된 메뉴를 확인할 때 다음을 고려합니다.

- 처리된 이미지 수
- 성공한 이미지
- 실패한 이미지
- 이미지별 추출 결과
- 중복 메뉴 항목
- 누락된 가격/용량
- 사용자가 검수해야 하는 항목
- 기존 메뉴 게시 기능

추출 성공과 최종 메뉴 게시 성공을 별개의 상태로 관리해주세요.

중복 항목을 자동으로 병합할 필요가 있다면 기존 Backend 계약과 사용자 검수 원칙을 따르세요.

### Step 6 — 부분 실패 처리

여러 이미지 중 일부만 성공하는 상황을 반드시 처리해주세요.

예:

- 3장 중 3장 성공
- 3장 중 1장 실패
- 전부 실패
- 업로드 도중 연결 끊김
- 응답 지연
- 사용자가 화면을 떠나는 경우
- 이미 업로드한 사진의 재요청

이미 성공한 이미지를 무조건 재업로드하여 중복 메뉴가 생기지 않도록 해주세요.

실패한 항목은 사용자가 알아볼 수 있도록 표시하고, 가능한 경우 해당 항목만 재시도하도록 구현해주세요.

불완전한 추출 결과가 사용자 확인 없이 게시되지 않도록 해주세요.

---

## 5. UI State 설계

기존 아키텍처에 맞추어 다음 상태를 표현해주세요.

- NoImages
- ImagesSelected
- Uploading
- Extracting
- PartialSuccess
- Success
- Error
- Reviewing
- Publishing

반드시 이 이름으로 새 클래스를 만들 필요는 없습니다.

기존 ViewModel과 UI State 구조를 재사용하되 각 사진의 상태와 전체 작업 상태를 구분할 수 있어야 합니다.

Compose 화면 안에서 네트워크 요청이나 업로드 상태를 직접 관리하지 마세요.

---

## 6. 자동화 테스트 및 CI

Testing Documentation의 기존 정책을 따르세요.

새 기능과 테스트를 동일 PR에 포함합니다.

### Unit Test

실제 Google, Supabase, Backend 및 사진 선택기 서비스를 호출하지 않는 Fake/Test Double 기반 테스트를 작성해주세요.

필수 시나리오:

- 여러 이미지 선택
- 사진 추가 선택
- 중복 사진 제거
- 개별 사진 삭제
- 선택 이미지 0장
- 지원하지 않는 파일
- URI 접근 실패
- 전체 업로드 성공
- 일부 업로드 실패
- 전체 업로드 실패
- 실패 항목 재시도
- 중복 제출 방지
- 추출 결과 검수 상태 이동

### UI/Device Verification

- Developer Build에서 Owner 진입
- 갤러리 다중 선택
- 썸네일 미리보기
- 개별 이미지 제거
- 업로드 진행 상태
- 실제 Backend 추출 연동
- 기존 검수 화면 연결
- 최종 게시 흐름
- Customer Build에 Owner 기능이 나타나지 않음

### CI

- Android Lint
- JUnit Unit Test
- Customer Debug Build
- Developer Debug Build

네 가지 검증을 실제 프로젝트 설정에 맞게 수행해주세요.

테스트를 Skip하거나 CI를 우회하지 마세요.

---

## 7. 이번 작업에서 제외할 기능

다음 작업은 지금 구현하지 않습니다.

- 카메라로 여러 사진 직접 촬영 (A15)
- Android Bottom Navigation 신규 구현
- Backend/AI 추출 알고리즘 변경
- Backend API 스키마 변경
- Customer Build에 Owner 기능 노출
- UI 디자인 시스템 전체 개편

다만 A15에서 갤러리 사진과 카메라 사진을 동일한 선택 목록으로 관리할 수 있도록 필요한 최소 구조는 준비해주세요.

---

## 8. Definition of Done

A14의 완료 조건은 다음과 같습니다.

- Developer Build에서 다중 갤러리 선택 가능
- 선택된 이미지 목록 표시
- 사진 추가 및 개별 제거
- 중복 및 유효하지 않은 이미지 처리
- 기존 API 계약에 따른 다중 이미지 추출 실행
- 이미지별 처리 결과 확인
- 부분 실패 처리 및 재시도
- 추출 결과 검수 흐름 연결
- 기존 게시 흐름 유지
- Unit Test 및 Android CI 통과
- Customer Build의 Owner 기능 제외 유지

Backend 계약상 지원되지 않아 완료하지 못한 기능은 임의로 완료 표시하지 마세요.

---

## 9. 최종 보고 형식

### Implementation

- 변경 파일 목록
- 이미지 목록 관리 방식
- Photo Picker 연동 방식
- 업로드 및 추출 처리 구조
- 기존 Review 화면 재사용 범위

### API Integration

- 실제 사용한 Endpoint
- 단일/다중 이미지 지원 여부
- 추출 작업과 결과를 연결한 방식
- 부분 실패 처리 방식
- Backend 계약상 제약

### Verification

- Unit Test 결과
- 실제 갤러리 선택 테스트
- 실제 Backend 추출 테스트
- Customer/Developer Build 결과
- CI 결과

### Task Tracking

- A14 완료 여부
- Commit ID
- PR URL
- 실제 Human/Agent 작업 시간
- 남은 이슈
- A15에서 재사용할 구현

### Course Documentation

- 주요 설계 결정
- 테스트 및 검증 근거
- AI가 작성하거나 수정한 부분
- 직접 검토해야 하는 위험

구현 완료와 실제 테스트 완료를 구분하여 보고해주세요.

---

## 지금 시작할 작업

우선 최신 Developer Build의 Owner 사진 등록 코드와 Backend 이미지 추출 API 계약을 확인해주세요.

그다음 기존 단일 이미지 흐름을 최대한 재사용하여 Photo Picker 다중 선택 → 이미지 목록 관리 → 추출 요청 → 결과 검수 → 오류 및 재시도 → 테스트 및 CI 검증 순서로 구현해주세요.

**분석만 하고 멈추지 말고 실제 코드 변경과 테스트까지 수행해주세요.**
````

**[50] 10-19 04:08**

````text
실기기에서 테스트 했는데 모두 잘 작동하는 것을 확인했어. 다만 메뉴 추출에서 1장당 약 3~4분 정도로 굉장히 오래 걸렸는데 이번 작업하면서 추출 과정이 오래걸릴만하게 한 것이 있는지 의심스러운 지점을 분석해주고 이번 작업에서 의심되는 부분이 없다면 추출 과정을 빠르게 할 수 있을만한 방법을 생각해서 의견만 줘. 절대로 추가 구현은 하지마
````

#### Android 구현 검토 — Validating real-device behavior and fixing map/search defects

**[54] 10-19 15:39**

````text
일단 실기기에서 우리가 만든 android 쪽은 정상 작동하는 것 같으니 pr을 업데이트해도 될 것 같아
````

**[55] 10-19 15:57**

````text
# BottleMap I2 — A15: Multi-Photo Camera Capture & Menu Extraction

## 1. 작업 배경 및 목표

BottleMap Iteration 2 Android Frontend 개발을 이어서 진행합니다.

이전 작업:

- A12/A13 — Customer/Developer Build Variant 분리
- A14 — Developer Build에서 갤러리 다중 사진 선택 및 메뉴 추출 연결

이번 작업은 2026년 10월 19일 일정에 추가된 **A15**입니다.

### 공식 Task A15

"Extend developer-only owner photo registration to capture multiple photos with the in-app camera, review/manage the batch, and submit it to extraction; verify camera permissions and end-to-end behavior."

- Planned Effort: 3h
- Deadline: 2026-10-19
- Owner: Hojin Nam

### 최종 목표

Developer Build의 Owner 메뉴 등록 화면에서 카메라로 메뉴판 사진을 여러 장 연속 촬영하고, 촬영한 이미지를 A14의 다중 이미지 목록에 추가한 뒤 기존 추출·검수·게시 흐름을 사용할 수 있도록 구현해주세요.

**A14의 기존 갤러리 다중 선택 기능을 새로 작성하지 말고 재사용해주세요.**

Customer Build에는 Owner 카메라 등록 기능을 포함하거나 노출하지 않습니다.

---

## 2. 이번 작업의 필수 요구사항

1. Owner 메뉴 등록 화면에서 카메라 실행
2. 메뉴판 사진 직접 촬영
3. 촬영한 사진 미리보기
4. 사진 사용 또는 재촬영 선택
5. 사진 한 장 촬영 후 추가 촬영 가능
6. 여러 장을 하나의 사진 목록에서 관리
7. 갤러리에서 선택한 사진과 카메라 사진 혼합 가능
8. 개별 사진 삭제
9. 전체 사진을 기존 메뉴 추출 흐름에 전달
10. 사진별 처리 결과와 오류 상태 확인
11. 추출 결과 검수 및 기존 게시 흐름 유지
12. 카메라 취소·권한 거절·촬영 실패·파일 접근 실패 처리

이번 작업에서 실시간 카메라 프리뷰를 제공하는 별도 커스텀 카메라 화면이 필수인 것은 아닙니다.

공식 Android Camera Intent / Activity Result API 또는 기존 프로젝트에서 이미 사용하는 CameraX를 활용하여 **앱에서 카메라를 실행해 사진을 촬영하고 결과를 Owner 등록 흐름으로 가져올 수 있으면 됩니다.**

단, 사용자는 앱에서 사진을 여러 장 연속 촬영할 수 있어야 합니다.

---

## 3. 구현 전 확인

최신 Android Repository를 먼저 확인해주세요.

### A14 코드 분석

- 다중 이미지 선택 UI
- 이미지 목록 UI State
- 사진 추가·삭제 로직
- URI 및 이미지 데이터 관리
- 파일 검증
- 업로드 및 추출 Repository
- 추출 진행률/결과 상태
- 부분 실패 및 재시도
- Review/Publish Navigation

A14에서 구축한 구조를 재사용합니다.

### 카메라 관련 분석

- 현재 AndroidManifest
- minSdk / targetSdk
- Camera 관련 기존 라이브러리
- Activity Result API 사용 여부
- FileProvider 구성 여부
- 임시 파일 저장 방식
- URI 접근 권한 관리
- Developer Flavor Source Set
- 기존 Portrait-only 설정

필요한 경우 최신 Android 공식 문서를 참조해주세요.

불필요한 카메라 라이브러리나 대규모 아키텍처 변경을 추가하지 마세요.

### Backend 확인

기존 A14에서 검증한 API 계약을 그대로 사용합니다.

- 이미지 업로드 형식
- 파일 크기/형식 제한
- 다중 이미지 처리
- 추출 작업 상태
- 부분 실패 및 재시도
- 검수와 게시

새로운 Backend Endpoint를 임의로 만들지 마세요.

---

## 4. Step 1 — Camera Capture 구현 방식 결정

현재 앱과 가장 잘 맞는 촬영 방식을 선택해주세요.

우선순위:

1. 기존에 구현된 카메라 기능 재사용
2. Android Activity Result API 기반 `TakePicture` 활용
3. 필요성이 확인된 경우에만 CameraX 사용

시스템 카메라를 이용할 경우 사진을 저장할 URI를 미리 준비하고, 촬영 성공 여부와 실제 파일 유효성을 확인해주세요.

사용자가 "앱에서 직접 촬영"한다는 요구는 앱에서 카메라를 실행해 촬영 결과를 등록하는 흐름을 의미합니다.

별도의 커스텀 카메라 UX 개발에 시간을 쓰지 않아도 됩니다.

카메라 권한은 선택한 구현 방식에 따라 필요한 경우에만 요청하세요. 시스템 카메라 Intent 방식에서 불필요한 CAMERA 권한을 추가하지 마세요.

---

## 5. Step 2 — 사진 촬영 및 추가 촬영

Owner 등록 화면에 기존 갤러리 선택 기능과 함께 카메라 촬영 진입점을 추가해주세요.

예상 UI:

- 사진 선택
- 사진 촬영
- 선택된 사진 목록
- 메뉴 추출 시작

촬영 흐름:

1. 카메라 실행
2. 사진 촬영
3. 성공 여부 검증
4. 사진 미리보기
5. 사진 사용 또는 재촬영
6. 사진 사용 시 기존 목록에 추가
7. 필요하면 카메라를 다시 실행하여 다음 사진 촬영

사진을 촬영할 때마다 이전에 선택한 이미지 목록이 초기화되어서는 안 됩니다.

촬영 실패 또는 취소 시에는 기존 목록을 유지해야 합니다.

---

## 6. Step 3 — 갤러리 사진과 카메라 사진의 통합 관리

A14에서 이미 구현한 이미지 목록 State를 최대한 재사용해주세요.

갤러리와 카메라 사진을 서로 별도의 업로드 기능으로 구현하지 마세요.

다음 동작을 지원합니다.

- 갤러리 사진 여러 장 추가
- 카메라 촬영 사진 추가
- 갤러리 + 카메라 사진 혼합
- 총 이미지 수 표시
- 썸네일 표시
- 사진 삭제
- 중복 추가 방지
- 선택된 이미지 순서 유지
- 무효한 URI 또는 파일 제거
- 추출 시작 시 동일한 처리 흐름 사용

필요하다면 이미지의 출처(`Gallery`, `Camera`)를 내부 UI Model에서 구분할 수 있지만, 기존 DTO나 Backend 필드를 임의로 변경하지 마세요.

---

## 7. Step 4 — 임시 파일 및 URI 관리

카메라 결과는 촬영 이후 실제로 읽을 수 있는 이미지여야 합니다.

다음을 고려해주세요.

- 앱 전용 저장소 또는 안전한 URI 사용
- 필요한 경우 FileProvider 활용
- 촬영 실패 시 임시 파일 정리
- 재촬영으로 사용하지 않게 된 파일 정리
- 사진 삭제 시 앱이 소유한 임시 파일 정리
- 외부 갤러리 원본은 삭제하지 않음
- 파일 크기 및 MIME Type 검증
- Activity 재생성 이후 촬영 결과 복원
- 카메라 실행 중 앱 프로세스 재생성 가능성
- 메모리 사용량과 이미지 디코딩 크기

카메라 사진을 원본 Bitmap 전체로 ViewModel 상태에 저장하지 마세요.

썸네일은 이미지 로딩 라이브러리 또는 적절한 비동기 디코딩 방식을 사용해주세요.

---

## 8. Step 5 — 기존 Extraction/Review/Publish 흐름 연결

이번 단계에서는 A14의 기존 업로드·추출 로직을 그대로 재사용해야 합니다.

카메라로 촬영한 이미지도 갤러리 이미지와 동일하게 처리합니다.

검증할 사항:

- 여러 장 촬영 후 추출
- 갤러리 + 카메라 혼합 추출
- Backend 파일 형식 계약 준수
- 사진별 업로드 상태
- 전체 추출 상태
- 부분 실패 처리
- 실패한 이미지 재시도
- 기존 Review 화면 진입
- 추출 결과 검수
- 기존 Publish 기능

A14에서 이미 구현한 기능을 복사하여 Camera 전용으로 중복 구현하지 마세요.

업로드 API의 실제 다중 이미지 지원 방식과 결과 통합 방식은 최신 Backend 계약을 따릅니다.

Backend가 지원하지 않는 동작을 Android에서 추측하여 구현하지 마세요.

---

## 9. Step 6 — 오류 및 예외 처리

최소한 다음 상황을 처리해주세요.

### Camera

- 사용자가 촬영을 취소함
- 사진을 찍지 않고 돌아옴
- 촬영 실패
- 카메라 앱이 없음
- 카메라 실행 실패
- 권한 거절(요청이 필요한 방식인 경우)
- 저장 공간 부족
- 저장 URI 접근 실패
- 촬영된 파일이 비어 있음
- 재촬영 중 기존 이미지 손실 방지

### Upload / Extraction

- 유효한 이미지가 없음
- 파일 크기 초과
- 업로드 오류
- 네트워크 오류
- 추출 오류
- 일부 이미지만 성공
- 실패 항목 재시도
- 중복 제출 방지
- 게시 오류

에러 발생 시 전체 이미지 목록이 사라지지 않아야 합니다.

---

## 10. Step 7 — 테스트

Testing Documentation의 Android 테스트 정책에 따라 신규 코드 테스트를 동일 PR에 포함해주세요.

### Unit Tests

카메라 기기 자체를 JVM 테스트에서 호출하지 않고, 추상화한 결과와 Fake/Test Double을 사용합니다.

- 촬영 성공 시 이미지 목록 추가
- 촬영 취소 시 기존 목록 유지
- 촬영 실패 시 기존 목록 유지
- 연속 촬영 시 여러 장 누적
- 갤러리와 촬영 이미지 혼합
- 사진 삭제
- 중복 이미지 추가 방지
- 유효하지 않은 파일 거절
- 이미지 목록 순서 유지
- 부분 실패 및 Retry
- 중복 추출 요청 방지

### Device / Emulator Tests

- Developer Build에서 카메라 실행
- 실제 사진 촬영
- 촬영 사진 미리보기
- 사진 재촬영
- 연속 다중 촬영
- 갤러리 사진과 혼합
- 개별 이미지 삭제
- 추출 요청 및 결과 확인
- Review/Publish 흐름
- 촬영 취소와 오류 처리
- Customer Build에서 Owner 기능 접근 불가

실제 촬영 또는 Backend 연동이 검증되지 않았다면 완료했다고 표시하지 마세요.

### Android CI

다음 Check가 통과해야 합니다.

- Android Lint
- JUnit Unit Tests
- Customer Debug APK Build
- Developer Debug APK Build

기존 CI를 우회하거나 테스트를 Skip하지 마세요.

---

## 11. Developer Build 및 Portrait-only 유지

이번 기능은 Developer Build에서만 사용할 수 있어야 합니다.

Customer Build는 기존의 고객 전용 기능만 유지해야 합니다.

- 검색
- 검색 결과
- Bar Detail
- Kakao Map
- Nearby Bars
- Google/Supabase 로그인 및 Guest Session

Owner 기능을 Customer Build에 노출하지 마세요.

BottleMap은 Portrait-only 앱입니다.

카메라 촬영 후 돌아왔을 때 방향 설정 때문에 앱이 종료되거나 Navigation 상태가 초기화되지 않도록 확인해주세요.

화면 회전을 위한 별도 Landscape UI는 작성하지 않습니다.

---

## 12. Definition of Done

다음 조건을 모두 충족해야 A15를 완료한 것으로 판단합니다.

- Developer Build에서 카메라 실행 가능
- 사진 촬영 결과를 앱에 가져올 수 있음
- 촬영한 사진 미리보기
- 사진 재촬영
- 여러 장 연속 촬영
- 기존 사진 목록에 누적
- 갤러리 사진과 카메라 사진 혼합
- 개별 이미지 삭제
- 임시 파일 및 URI 안전하게 관리
- 촬영 취소·실패 처리
- 기존 다중 이미지 추출 기능 재사용
- 실제 추출·검수·게시 흐름 확인
- Unit Test 통과
- Android CI 통과
- Customer Build의 Owner 기능 분리 유지

---

## 13. 완료 후 보고

### Implementation

- 수정·추가 파일
- 카메라 실행 방식
- 이미지 URI 및 파일 관리
- A14 코드 재사용 범위
- Developer Flavor 적용 방식

### Backend Integration

- 실제 이미지 업로드 API
- 카메라 이미지와 갤러리 이미지 처리 일치 여부
- 다중 이미지 추출 결과
- Review/Publish 연결 결과

### Testing

- Unit Test 결과
- Emulator/실기기 촬영 테스트
- 추출 및 게시 테스트
- Customer/Developer 빌드 결과
- CI 실행 결과

### Task Tracking

- A15 완료 여부
- Commit ID
- PR URL
- 실제 Human Hours / Agent Hours
- 남은 이슈
- 10/20 A11 통합 E2E 테스트에서 추가로 확인할 항목

### Course Documentation

- AI-assisted Implementation 내용
- 카메라 API 선택 근거
- 보안·권한·파일 관리 판단
- 실제 검증 근거
- 개발자가 직접 확인할 사항

실제 구현과 검증을 수행하지 않은 부분은 완료했다고 주장하지 마세요.

---

## 지금 시작할 작업

먼저 최신 Developer Build와 A14의 다중 이미지 선택·추출 코드를 확인해주세요.

그다음 다음 순서로 진행해주세요.

1. 기존 구조 분석 및 재사용 전략
2. 카메라 촬영 기능 구현
3. 사진 미리보기·재촬영·연속 촬영
4. A14 이미지 목록 통합
5. 기존 추출·검수·게시 연결
6. 예외 및 Lifecycle 처리
7. Unit Test / CI / 기기 검증
8. 결과 보고

계획만 작성하고 멈추지 말고, 실제 코드 변경과 테스트까지 수행해주세요.
````

#### Android 구현 검토 — Reviewing Android integration and improving UI/build configurations

**[62] 10-20 22:59**

````text
# BottleMap I2 — Final Frontend Refinement: Map-Based Bar Discovery & UI Polish

## 1. 작업 배경

BottleMap Iteration 2의 마지막 Android Frontend 수정 작업입니다.

이전에 세운 다른 작업 계획은 이번 요청과 무관합니다. 이번 작업에 집중해주세요.

별도의 Project Schedule 수정은 필요하지 않습니다.

이번 작업은 크게 두 부분입니다.

1. 기존 Nearby Bars 기능을 지도 중심의 바 탐색 기능으로 개선
2. 검색·바 상세·지도 화면의 작은 UI 수정 4개

모든 변경은 기존 Customer/Developer Build Variant와 Android 아키텍처를 유지하면서 구현합니다.

## 2. 브랜치 정책 — 반드시 먼저 확인

GitHub Repository:

[https://github.com/snuhcs-course/swpp-2026-project-team-19](https://github.com/snuhcs-course/swpp-2026-project-team-19)

기존 Nearby Bars 개발 브랜치:

`feature/i2-a7-a8-nearby-bars`

관련 PR:

[https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/41](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/41)

기존 PR #41은 이미 `main`에 Merge된 것으로 확인했습니다.

따라서 **최신 main에서 새로운 작업 브랜치를 생성하는 것을 우선 권장합니다.**

예시:

`fix/i2-map-discovery-final-polish`

진행 순서:

1. 현재 작업 트리의 미커밋 변경 확인
2. 현재 브랜치 및 원격 `main` 상태 확인
3. 이전 Nearby Bars 브랜치와 PR #41의 구현 참고
4. 최신 `main`에서 새 브랜치 생성
5. 기존 변경을 잃지 않고 필요한 코드만 수정

기존 브랜치에 강제로 Commit을 추가하거나 Force Push하지 마세요.

기존 작업 브랜치의 코드가 최신 `main`에 이미 반영되었는지 확인하고, 구현을 중복하지 마세요.

## 3. 핵심 요구사항: Nearby Bars → Map-Based Bar Discovery

현재 구현된 Nearby Bars는 사용자 위치에서 반경 500m 이내의 바를 조회하고, 캐러셀 또는 지도에서 확인하는 기능입니다.

하지만 원하는 UX는 단순한 주변 바 목록이 아닙니다.

**사용자가 '주변 바' 메뉴를 누르면 내 위치를 중심으로 Kakao Map이 즉시 열리고, 지도 위의 여러 바 마커를 직접 탐색하는 기능**이어야 합니다.

이 기능의 성격은 '지도에서 바 찾기'에 가깝습니다.

### 목표 사용자 흐름

1. 사용자가 기존 '주변 바' 진입점을 누릅니다.
2. 필요한 경우 위치 권한을 요청합니다.
3. 현재 위치를 획득합니다.
4. 현재 위치를 중심으로 Kakao Map을 표시합니다.
5. 지도 위에 Backend에서 조회한 바들의 마커를 표시합니다.
6. 사용자가 지도를 직접 이동·확대·축소하면서 바를 탐색합니다.
7. 마커를 선택하면 해당 바의 기본 정보를 확인할 수 있습니다.
8. 선택한 바의 Bar Detail 화면으로 이동할 수 있습니다.
9. 기존 Nearby Bars 캐러셀도 유지합니다.
10. 캐러셀의 탐색 반경은 기존 500m에서 1km로 변경합니다.

### UX 우선순위

**지도가 주 화면이고 캐러셀은 보조 UI입니다.**

기존처럼 주변 바 목록을 먼저 보여주고 사용자가 특정 카드를 선택해야 지도에서 위치를 확인할 수 있는 구조를 유지하지 마세요.

지도 자체를 사용자가 자유롭게 탐색할 수 있어야 합니다.

기존 Bar Detail에서 '지도에서 위치 보기'를 통해 들어가는 단일 바 지도 화면은 별도로 유지해주세요.

즉, 다음 두 화면 또는 진입 맥락을 구분해야 합니다.

- Map Discovery: 여러 바를 지도에서 탐색
- Bar Location: 특정 바 하나의 위치 확인

기존 Kakao Map SDK 및 Compose 코드를 가능한 한 재사용해주세요.

## 4. Backend Bar Location API — 우선 확인

지도 UX 구현 전에 반드시 최신 Backend API 계약과 현재 Android Repository 코드를 확인해주세요.

확인된 참고 계약:

`GET /api/search/nearby-bars`

요청:

- `lat`
- `lng`
- `radiusMeters`

기존 Backend PR #43에 따르면:

- `radiusMeters`의 허용 범위는 1\~3000m입니다.
- 기본값은 500m입니다.
- 응답은 서버에서 거리 기준으로 필터링되고 정렬됩니다.
- 응답에는 `barId`, `name`, `address`, `latitude`, `longitude`, `distanceMeters`, `menuUpdatedAt`이 포함됩니다.
- 바 목록은 페이지네이션 없이 제공됩니다.

관련 PR:

[https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/43](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/43)

**반드시 최신 API Specification과 실제 Backend 구현을 다시 확인해주세요.**

### 1km 캐러셀

기존 Nearby API가 해당 계약을 유지하고 있다면 다음과 같이 요청합니다.

`radiusMeters=1000`

Android에서 서버 응답에 다시 Haversine 필터를 적용하지 마세요.

서버의 거리 반올림과 포함 기준이 Android의 재계산과 달라져 경계에 있는 바가 잘못 제외될 수 있습니다.

### 지도 탐색 범위

중요한 것은 지도 탐색 범위와 캐러셀의 1km 범위를 구분하는 것입니다.

- 캐러셀: 사용자 현재 위치 기준 1km
- 지도: 사용자가 자유롭게 이동하고 살펴볼 수 있는 탐색 영역

기존 Nearby API는 중심 좌표와 반경을 입력으로 받으므로, 지도 이동 시 표시할 바 목록을 어떻게 갱신할지 결정해야 합니다.

우선 다음 방법을 검토해주세요.

1. 지도 중심 좌표를 기준으로 Nearby API 재호출
2. 현재 지도 Viewport를 덮을 수 있는 반경 계산
3. API 최대 반경 3000m 제약 확인
4. 지도 이동 종료 시 요청 수행
5. 불필요한 연속 API 요청 방지
6. 응답이 늦게 도착한 이전 요청으로 현재 마커가 덮어써지지 않도록 처리

단, API가 3000m까지만 지원한다면 더 넓은 Viewport의 모든 바를 조회할 수 있다고 가정하지 마세요.

현재 API로 완전한 지도 영역 탐색이 어려운 경우에는 지원 가능한 탐색 범위를 정확히 설명하고, Backend 변경 없이 가능한 최선의 UX를 구현해주세요.

Backend API 또는 DB 구조를 임의로 수정하지 마세요.

필요한 API 확장이 확인되면 Backend 담당자에게 전달할 사항을 정리해주세요.

## 5. 지도 UI 구현

기존 Kakao Map SDK 화면을 재사용해 새로운 지도 중심 탐색을 구현해주세요.

필수 요소:

- 사용자 현재 위치 중심으로 초기 지도 표시
- 현재 위치 표시
- Backend 좌표 기반 바 마커
- 지도 이동(Pan)
- 확대/축소(Zoom)
- 마커 선택
- 선택한 바 정보 확인
- 기존 Bar Detail Navigation
- 필요 시 현재 위치로 돌아가는 버튼
- Loading / Empty / Error / Retry

지도 이동 후에도 마커가 정상적으로 관리되어야 합니다.

같은 바에 중복 마커가 생성되지 않도록 `barId` 기반으로 관리해주세요.

마커 선택과 캐러셀 카드 선택은 가능하면 같은 선택 상태를 공유하도록 해주세요.

지도 화면이 재구성되거나 백그라운드에서 복귀해도 Kakao Map SDK Lifecycle 문제가 발생하지 않아야 합니다.

## 6. 캐러셀 유지 및 반경 1km 변경

기존 Carousel UI를 삭제하지 않습니다.

변경 사항:

- 500m → 1000m
- 실제 Backend 결과 사용
- 기존 카드 스와이프 동작 유지
- 카드 선택 시 지도 마커 포커스
- 마커 선택 시 카드 선택 상태 동기화
- 해당 바 상세 화면 진입 가능

캐러셀은 지도 전체에서 보이는 바가 아니라 **사용자 현재 위치로부터 반경 1km 이내의 바**를 보여주도록 구현해주세요.

사용자가 지도를 다른 지역으로 이동하더라도 캐러셀의 거리 기준이 암묵적으로 지도 중심으로 바뀌어서는 안 됩니다.

별도의 UX 정책이 필요하다면 명확히 구분해서 보고해주세요.

## 7. 위치 권한과 예외 처리

다음 상황을 처리해주세요.

- 정확한 위치 허용
- 대략적인 위치만 허용
- 권한 거절
- 영구 거절
- 위치 서비스 비활성화
- 위치 획득 실패
- API 오류
- 주변 1km 이내 바 없음
- 지도 영역 조회 결과 없음
- Kakao Map SDK 초기화 오류
- 잘못된 바 좌표

권한 거절 시 앱 전체 검색 기능이 차단되지 않아야 합니다.

위치 접근이 불가능한 상태에서는 기존 앱에 안전하게 복귀할 수 있도록 해주세요.

사용자의 위치 좌표를 불필요하게 저장하거나 로그에 출력하지 마세요.

---

## 8. 추가 UI 변경 사항 4개

다음 변경도 반드시 함께 처리해주세요.

### UI-1. 검색 페이지 안내 문구 삭제

검색창 바로 아래에 있는 다음 문구를 제거합니다.

"한글,English 주류명 검색"

이 문구만 삭제하고 검색창, 검색 API, 결과 UI, 검색어 상태 관리는 그대로 유지해주세요.

문구 제거 후 불필요한 여백이 남지 않도록 Spacing을 조정해주세요.

### UI-2. Bar Detail 화면 제목 변경

Bar Detail 화면 상단의 제목:

기존: `바 상세`

변경: `Bar Detail`

화면 제목만 변경하고 바 이름, 메뉴, 가격, 용량, 갱신일 및 Navigation 동작은 그대로 유지해주세요.

### UI-3. 지도 주소 클릭 시 클립보드 복사

기존 단일 바 위치 보기 화면 하단에 있는 `Bar Address` 영역을 클릭하면 주소를 클립보드에 복사할 수 있도록 구현해주세요.

요구사항:

- 실제 Backend에서 받은 주소 사용
- 주소 텍스트 또는 해당 주소 영역 클릭 가능
- Android Clipboard API 사용
- 복사 성공에 대한 사용자 피드백
- 빈 주소나 Null 주소는 복사하지 않음
- 접근성에 적합한 클릭 영역
- 기존 지도 표시와 Back Navigation 유지

주소를 클립보드에 복사할 때는 정확한 주소 원문을 사용해주세요.

복사 피드백은 기존 Compose 디자인에 맞는 Snackbar 또는 적절한 방식으로 제공해주세요.

### UI-4. 지도 안내 문구 삭제

단일 바 위치 보기 화면에서 다음 문구를 제거합니다.

"지도에서 바의 위치를 확인하세요"

해당 안내만 제거하고 Kakao Map, 마커 및 주소 표시 영역은 유지해주세요.

불필요한 여백도 정리해주세요.

---

## 9. 영향 범위와 구현 원칙

변경이 예상되는 구성 요소:

- Nearby Bars 진입 UI
- Nearby Bars ViewModel
- Nearby Repository / API Service
- Kakao Map Screen
- Marker 관리
- Nearby Carousel
- Search Screen
- Bar Detail Screen
- 단일 바 위치 보기 화면
- 관련 문자열 리소스 및 Unit Tests

실제 프로젝트의 파일 이름은 Repository 확인 후 결정해주세요.

원칙:

- 기존 아키텍처 유지
- 기존 API 계약 준수
- 불필요한 전면 리팩터링 금지
- 기존 Owner 기능 변경 금지
- Customer/Developer Build 유지
- Portrait-only 설정 유지
- Bottom Navigation 신규 구현 금지
- Backend/AI 구현 수정 금지

## 10. 테스트

### Map Discovery

- Nearby 진입 즉시 지도 표시
- 정상 권한 시 사용자 위치 중심
- Backend 좌표 기반 여러 바 마커
- 지도 이동 및 확대/축소
- 지도 이동 후 바 데이터 갱신
- 마커 중복 생성 방지
- 늦은 API 응답의 상태 덮어쓰기 방지
- 마커 선택 및 Bar Detail 이동
- 지도 → Bar Detail → 지도 복귀
- 위치 권한 거절 및 오류 처리

### Carousel 1km

- API 요청에서 `radiusMeters=1000`
- 1km 결과 표시
- 거리순 정렬 유지
- 서버 경계 포함 기준 유지
- 카드 선택 시 마커 포커스
- 마커 선택과 카드 상태 동기화
- 주변 바가 없을 때 Empty State

### UI Polish

- 검색 안내 문구 삭제
- `바 상세` → `Bar Detail`
- 주소 클릭 시 정확한 주소 복사
- 주소가 없을 때 안전한 처리
- 복사 피드백 표시
- 지도 안내 문구 삭제
- 삭제된 문구 주변 레이아웃 정상

### Regression

- Guest 검색
- 검색 결과
- Bar Detail
- 단일 바 지도
- Nearby 지도 탐색
- Google/Supabase 인증
- Customer Build
- Developer Build
- 기존 Owner 기능 손상 없음

Unit Test는 실제 Backend나 Kakao SDK를 호출하지 않는 방식으로 구성해주세요.

실제 지도 이동, 마커 렌더링, 위치 권한, 주소 복사는 Emulator 또는 실기기에서 별도 확인해주세요.

## 11. Android CI

기존 GitHub Actions를 유지하면서 다음 검증을 수행해주세요.

- Android Lint
- JUnit Unit Tests
- Customer Debug Build
- Developer Debug Build

신규 버그 수정에 대한 Regression Test를 추가하고 기존 테스트를 삭제하거나 Skip하지 마세요.

## 12. Definition of Done

이번 작업은 다음 조건을 모두 만족해야 완료로 판단합니다.

- 최신 main에서 안전한 작업 브랜치 생성
- Nearby 진입 시 지도 중심 UX로 변경
- 현재 위치 중심 Kakao Map 표시
- 지도 위 여러 바 마커 표시
- 지도 이동 및 확대/축소를 통한 바 탐색
- 마커 선택 → Bar Detail 진입
- 캐러셀 유지
- 캐러셀 반경 1km 변경
- 캐러셀·마커 선택 상태 연동
- 검색 안내 문구 삭제
- Bar Detail 영문 제목
- Bar Address 클립보드 복사
- 지도 안내 문구 삭제
- Android 테스트 및 CI 통과
- 실기기 또는 Emulator 검증
- Customer/Developer Build 정상 동작

## 13. 완료 후 결과 보고

다음 항목을 보고해주세요.

### Git

- 사용한 Branch
- Base Commit
- 변경 Commit
- PR URL
- 기존 Nearby 브랜치 재사용 여부와 판단 이유

### Implementation

- 변경 파일
- 지도 탐색 구조
- Backend API 활용
- 지도 이동 시 데이터 요청 정책
- 1km 캐러셀 구현
- UI 수정 4개 완료 여부

### Verification

- Unit Test 결과
- Android Lint 결과
- 두 Build Variant 결과
- GitHub Actions 결과
- 실제 기기/Emulator 지도 검증
- 발견된 문제

### Final Frontend Status

- 요구사항별 완료 여부
- 검증되지 않은 부분
- Backend API의 제약
- 남아 있는 사용자 확인 사항

## 지금 시작할 작업

먼저 GitHub의 기존 Nearby 구현 브랜치와 최신 main을 확인하고 새 작업 브랜치를 안전하게 생성해주세요.

그다음 Backend Bar Location API → 기존 Nearby UI → Kakao Map SDK → 지도 탐색 UX → 1km 캐러셀 → UI 수정 4개 → 테스트 및 CI 순서로 진행해주세요.

계획만 작성하지 말고 실제 코드 변경과 검증까지 완료해주세요.

I2 customer frontend demo를 이걸로 마무리하려고 해
````

**[63] 10-20 23:50**

````text
이전 답변에서 연결이 해제되었습니다. 전체 답변을 기다리는 중입니다.라고 나와서 답변을 중지했어. 해결이 되었다면 다시 답변을 진행해줘.
````

**[64] 10-21 00:33**

````text
![KakaoTalk_20261021_001453501.png](https://chatgpt.com/backend-api/estuary/content?id=file_0000000088e481ff8e68a444a0d7e721&ts=497923&p=fs&cid=1&sig=fa6c6d673f0b69bfbcc3d4778b41a41798a95477e5fdf58b74231edc8ed1f726&v=0)

의도한 것과 다른 것이 꽤 많아서 다시 추가 명세를 줄게

1. 검색 페이지에서 "내 주변 바" 텍스트 삭제
2. "주변 바" 버튼을 기능에 맞게 "지도로 보기", "지도에서 바 찾기", "매장 지도" 같은 식으로 변경. 간단하면서 의미를 바로 알 수 있게
3. 캐러셀 부분에 만약 현재 1km 내 매장이 없으면 비활성화. 현재 1km 내 매장이 없어서 정확한 확인은 불가능하나 버튼을 클릭하면 지도에서 바 찾기으로 가짐. 이것은 명확히 의도와 다르기 때문에 막아야 함. 버튼 내 텍스트도 최소화하여 비활성화 상태이면 그냥 근처에 매장이 없다는 식으로만 알려주고 1km내 매장이 있으면 그때 캐러셀 활성화하여 캐러셀 카드로 바 보여주면 됨
4. 지도에서 위치보기에서 우리가 추가한 하단 주소 복사 버튼에서 "BAR ADDRESS" 텍스트 삭제. 그리고 버튼 오른쪽 끝에 복사하기 기능을 알려주는 아이콘을 추가
5. 아래부터 지도에서 바 찾기 페이지의 구성과 성능에 대하여

업로드한 이미지는 gs25 앱에서 픽업 매장을 선택할 때 화면이다. 이를 참고해서 화면을 구성하면 좋을 것 같아. 우선 현재 우리 지도에서 바 찾기 페이지에서 쓸모 없는 텍스트와 기능이 많아서 모두 없애고 참고 이미지처럼 화면 전체를 (검색 탭과 뒤로가기 버튼만 남기고/지도에서 바 찾기 라는 페이지 제목도 없애는게 좋을 듯) 지도로 채운다. 우리는 아직 필터 기능이 없으니 필터 기능은 없어도 돼. 태그도 없어도 돼. 중요한 것은 "목록보기" 버튼으로 지도가 아닌 목록으로 바 리스트를 볼 수도 있어야 함. 이때 별도의 목록 페이지로 이동하는 것이 아니라 지도로 표시되는 부분에 오버레이로 목록이 뜨는 식으로 하면 될거 같아. 만약 매장이 없으면 근처에 매장이 없다는 식의 간단한 안내 텍스트만 표시하면 될거 같아. 이때에도 지도 일부만 가리지 말고 지도 전체를 가리는게 일관적이야. 마지막으로 내 위치로 이동하는 버튼을  참고 이미지처럼 오른쪽 하단에 조그만하게 위치 아이콘으로 표시하는 것이 화면을 가리지 않아서 좋을 듯. 바를 선택했을 때 현재는 지도 하단을 줄이고 바 디테일로 가는 버튼이 표시되는데 그러지 말고 그냥 지도 위에 오버레이하여 표시하는 것이 ui 적으로 좋을듯

기능에 대해서는 현재 지도를 이동하고 바 선택하여 바 디테일 화면으로 갔다가 다시 돌아오면 지도가 이동한 상태가 아닌 현재 내 위치로 돌아와 있는데 우리의 뒤로가기 일관성을 위해 마지막으로 이동했던 지도 viewpoint가 이어지도록 해야해
````

**[65] 10-21 01:10**

````text
두 가지만 수정해줘

1. 위치권한을 설정하지 않았을 때 매장 지도를 누르면 위치 권한에 대한 안내가 나오는데 이에 대한 모든 텍스트나 안내를 가운데 정렬로 표시
2. 현재 매장 지도 페이지에서 검색 탭을 클릭하면 검색 페이지로 가지는데 그러지 말고 매장 지도 페이지를 유지한채로 "주류"에 대한 검색이 아닌 "지도"에 대한 검색을 하도록 구현. 여기서 지도에 대한 검색이라는 것은 지하철역이나 어떤 매장 이름 등 보편적인 지도 검색 기능을 말하는 것임
````

**[66] 10-21 01:34**

````text
마지막 수정사항

1. 강남역, 서울역은 잘 되지만 우리에게 등록된 "위스키복춘"이나 "서로상" 은 검색이 안되는데 원래 그런지. 아니라면 가능하게 할 수 있는지
2. 강남역 같이 검색해서 지도가 이동했을 때 검색 장소를 바 선택했을 때 하단에 표시되는 것처럼 표시될 필요 없으니 그 기능은 삭제하고 현재처럼 마커로만 그 위치를 표시하는 것이 좋아보여
3. 쿼리에 강남역 입력 후 검색해서 이동했을 때 검색한 쿼리 없애서 검색창 비우기
4. "지도 중심 3km 내 매장만 표시됩니다." 안내는 거슬리니 삭제하고 근처에 바가 없다는 안내만 있으면 좋을 것 같아
5. 검색 결과가 없을 때 현재는 줄바꿈 없이 되는데 검색 결과가 없습니다. 하고 줄바꿈하는 것이 좋아보여. 이것은 왼쪽 정렬
6. 필요없는 외국의 지명도 검색이 되는데 이것을 막을 수 있는지?
7. 위치권한을 설정하지 않았을 때는 캐러셀에 "근처에 매장이 없습니다" 텍스트가 아닌 위치권한을 설정하라는 안내 텍스트를 표시
````

#### Android 구현 검토 — Fixing Android defects and stabilizing the app before the midterm presentation

**[68] 10-21 02:52**

````text
# Commit 74e4d59

에서 backend 쪽 담당자가 api 라이트 구현을 해줬어&#x20;

[https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/54](https://github.com/snuhcs-course/swpp-2026-project-team-19/pull/54)

pr 도 제공해줄게.

이전 답변에서의 구현 한계를 해결해줘.
````

**[69] 10-21 03:30**

````text
![Screenshot_20261021_032622_BottleMap.jpg](https://chatgpt.com/backend-api/estuary/content?id=file_000000001e4481ff8682e7f1dcb018a9&ts=497923&p=fs&cid=1&sig=cbdd4a36257b087d6c9287e5d20144cf20790237a0eec8bba80909a1d5ef5ac6&v=0)

첨부한 이미지처럼 간헐적으로 실제로 매장이 있는 영역인데 매장을 찾을 수 없는 에러가 발생해
내가 확인한 경로는 바 이름 검색해서 이동했을 때 나타나고 지도를 확대, 축소해서 다른 매장이 있는 영역까지 보거나 그 영역으로 지도를 이동해도 다른 매장도 조회가 안돼. 그리고 다른 에러로는 한 번 매장이 조회되었을 때 지도를 넓게 축소하면 원래는 확대 안내가 표시되어야 하는데 표시되지 않고 조회도 정상적으로 될 때가 있어. 둘 모두 간헐적으로 나타나는 증상이야. 이외에도 다른 증상이 나타날 수도 있지만 확인한 것은 위 두가지이고 코드를 꼼꼼히 검토해서 에러를 해결해주고 추가 에러가 있을 수 있는지도 검토해줘.
````

**[70] 10-21 03:59**

````text
![Screenshot_20261021_035303_BottleMap.jpg](https://chatgpt.com/backend-api/estuary/content?id=file_0000000071b481ffad655d6800e1dd34&ts=497923&p=fs&cid=1&sig=3ffa8013a45656af8e8e897c472d2c927e97c39e7f2691a1a93c85725c283f14&v=0)

![Screenshot_20261021_035323_BottleMap.jpg](https://chatgpt.com/backend-api/estuary/content?id=file_00000000dd1081ffa5730f1aa5f86afa&ts=497923&p=fs&cid=1&sig=314a0c9e017025568496fed372a2f73b0dde1a5d18fc7ad9de82b8981eb2aee9&v=0)

좋아 실기기에서 테스트했고 이전에 발생한 버그는 모두 해결된 것으로 보여

마지막으로 pr을 업데이트하기 전에 다음의 자잘한 수정사항을 해결해줘

1. 사진들처럼 지도 검색 바 영역 하단 테두리쪽에 약간 있는 주황색, 하얀색 부분이 왜 발생하는지 검토해서 없애줘
2. "지도를 확대하면 매장을 볼 수 있습니다." 같은 안내 메시지가 이미 매장을 선택해서 매장 정보가 하단에 나오는 상태일 때 이와 약간 겹치는 문제가 발생해서 아예 이 "지도를 확대하면 매장을 볼 수 있습니다." 같은 안내 메시지 위치를 위로 조금 올려줘
3. 지금 우리가 작업 중인 #53 pr을 스케쥴 시트에 A19로 추가했으니 pr 제목, 내용 등에 이것을 반영해서 수정할 것이 있다면 그전의 pr 과 일관성을 위해 수정해줘
````
