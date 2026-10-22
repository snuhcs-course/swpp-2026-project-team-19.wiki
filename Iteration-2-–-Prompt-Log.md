# Iteration 2 – Prompt Log
Back to [[AI Collaboration Report – Iteration 2]]

Prompts are quoted exactly as sent, in the language they were sent (mostly Korean). Nothing was cleaned up or reworded.

- **Jinwoo:** prompts for BottleMap work from 2026-10-10 to 2026-10-21, in time order, from two tools:
  - **Claude Code:** every message Jinwoo typed, exported with the course Session Exporter (16 sessions started in the BottleMap workspace). Tool results, agent replies and background-task notices are not included.
  - **Claude chat (claude.ai):** used for planning, experiment design, result interpretation and drafting the Claude Code work orders. Only chats whose output went into the project are included; course tutorials and slide-only reviews are not. Acknowledgements ("됐어", "완료"), success logs, scheduling remarks, computer-use navigation, empty or attachment-only messages and Claude Code output pasted into the chat are left out. Error messages and failure logs are kept.
  - Many long Claude Code prompts are work orders drafted in a Claude chat and then edited and sent; both sides are listed.
- **Haeul, Hojin:** added by each member below.
- The report cites entries as J = Jinwoo, Y = Haeul, H = Hojin plus the number, e.g. J12.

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

### AI CI (PR #51), matching rules in menu import (PR #52), Design and Testing Documentation — Claude chat `9ecc04b8` (10-20 ~ 10-21)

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

---

## Haeul

[Prompts, verbatim, with date]

## Hojin

[Prompts, verbatim, with date]
