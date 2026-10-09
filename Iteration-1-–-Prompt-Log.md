# Iteration 1 – Prompt Log
Back to [[AI Collaboration Report – Iteration 1]]

Prompts are quoted exactly as sent, in the language they were sent (mostly Korean). Nothing was cleaned up or reworded.

- **Jinwoo:** every message typed into Claude Code for BottleMap, taken from the local session logs on 2026-10-09. Sessions on other projects were left out. The long work orders were drafted in a Claude chat and edited before sending; that planning chat is not copied here.
- **Haeul (Codex), Hojin (ChatGPT):** added by each member below.
- The report cites entries as J = Jinwoo, Y = Haeul, H = Hojin plus the number, e.g. J16, Y113, H3.
- Following the TA Q&A, prompts that were already deleted were not recovered. From Iteration 2 we log prompts when we send them.

---

## Claude Code sessions (Jinwoo)

Every message Jinwoo typed into Claude Code in the BottleMap workspaces, in time order, extracted from the local session logs (`~/.claude/projects/*.jsonl`). Tool results and Claude Code replies are not included. Times are KST.


### P14 Vision LLM extraction experiment — session `d5d0e9a7`

**[1] 10-04 10:23**

````text
CLAUDE.md와 ai/docs/의 문서 3개를 먼저 전부 읽어줘. 이번 작업은 P14 추출 실험이야.
아래 단계를 순서대로 진행하고, [멈춤]이 있는 곳에서는 반드시 내 확인을 받은 뒤 넘어가.

## 0단계: 이해 확인 [멈춤]
코드를 쓰기 전에 아래 형식으로만 답해줘.
1. 이 실험이 답하려는 질문 한 줄
2. 조건 A/B의 모델 ID
3. 만들 파일 5개와 각각의 역할 한 줄씩
4. 절대 하면 안 되는 것 4가지 (CLAUDE.md 기준)
5. 판정 규칙 3줄
6. 문서끼리 서로 안 맞거나 애매한 점이 있으면 목록으로. 없으면 "없음"

## 1단계: 환경 점검 [멈춤]
- Python은 conda 환경 swpp3를 써. 버전을 출력해줘
- Gemini 공식 문서에서 지금 권장하는 Python SDK, 구조화 출력(JSON 스키마) 방법, temperature 권장 사항을 확인하고 요약해줘. 확인한 문서 URL도 같이
- .env에 GEMINI_API_KEY가 있는지 "있음/없음"만 출력해. 키 값은 절대 출력하지 마
- eval/labels_v1.json의 SHA-256을 계산해서 CLAUDE.md의 값과 같은지 확인해줘
- 사진 9장의 크기와 EXIF 회전값을 표로 보여줘

## 2단계: 프롬프트 검토 [멈춤]
- ai/extract/prompt_v1.md를 작성하고 전문을 보여줘
- 가이드라인 v2.1의 규칙 중 프롬프트에 빠진 게 없는지 체크리스트로 대조해줘
  (항목 규칙, 값 규칙 표의 8개 케이스, 비위스키 목록과 "섞인 제목은 유지", "이름으로 판단 금지")
- 예시가 data/fewshot/와 가이드라인 예시에서만 왔는지 명시해줘

## 3단계: 채점기 먼저 [멈춤]
- ai/eval/score.py를 eval_plan.md대로 작성해줘
- 실제 API를 부르기 전에 테스트로 검증해:
  a) 정답을 정답과 비교하면 모든 지표가 1.0
  b) 같은 이름의 glass/bottle 두 줄이 서로 섞이지 않고 짝지어짐
  c) "글렌" ↔ "글랜" 한 글자 차이는 관대 일치에서만 짝
  d) "한글 / 영문" 병기에서 한쪽만 일치해도 짝
  e) 정답이 빈 목록인 사진에서 출력은 전부 오탐으로 집계
  f) 항목 정답률 분모에 오탐이 포함됨
- 테스트 결과를 보여줘

## 4단계: 스모크 테스트 [멈춤]
- 평가셋 사진이 아니라 data/fewshot/fewshot_78_kr_en_glass_bottle.png 1장으로, 조건 A 1회만 호출해줘
- 출력 JSON 전체, 토큰 수, 응답 시간을 보여줘
- 프롬프트를 고쳐야 하면 여기서 고쳐. 평가셋 사진으로 프롬프트를 고치는 건 금지야

## 5단계: 본 실행
- 내가 확인하면 평가셋 9장 × 3회 × 2모델 = 54회를 한 번에 실행해
- 프롬프트는 4단계에서 확정한 버전으로 고정. 실행 도중에 고치지 마
- 호출 실패는 재시도 3회까지 하고, 그래도 실패하면 기록만 남기고 계속 진행
- 결과를 보고 프롬프트를 바꾸고 싶어지면 prompt_v2로 따로 만들고, v1 결과는 그대로 둬

## 6단계: 결과 정리 [멈춤]
- ai/runs/<날짜>_summary.md 작성: 조건별 지표 표(3회 평균과 최소~최대), 사진별 항목 정답률,
  오류 유형 표와 유형별 대표 사례 2개, 판정 결과 한 줄, 사진 1장당 평균 토큰·응답 시간
- summary 전문을 보여줘

## 7단계: 커밋 [멈춤]
- feature/ai-eval-set에서 feature/ai-extract-poc 브랜치를 만들어
- 커밋 전에 git status를 보여주고 data/와 .env가 목록에 없는지 확인해줘
- 내가 확인하면 커밋하고 push. PR은 아직 만들지 마

작업 내내 ai/runs/ai_usage_log.md에 단계별로 무엇을 했고, 무엇을 검증했는지, 대략 걸린 시간을 기록해줘.
````


### P14 Vision LLM extraction experiment (continued) — session `28d7599d`

**[2] 10-04 10:34**

````text
기존 bottlemap-p14 폴더를 bottlemap-p14-v2.zip 내용으로 교체했어. CLAUDE.md와 ai/docs/ 3개를 다시 읽어줘.
네가 올린 6개 이슈는 이렇게 확정했어:
1) 사진은 영문 파일명 + data/eval_photos/photo_map.json으로 연결
2) 관대 일치 = 숫자 부분 완전 일치 + 나머지 Levenshtein ≤ 1. 테스트에 "글렌피딕12y ↔ 글렌피딕15y는 짝 아님" 케이스 추가
3) unit 정확도 지표 삭제, "잔·병 혼동 건수" 진단으로 대체 (네 제안대로)
4) 하이볼 섹션 제외
5) 프롬프트 예시는 가이드라인 텍스트만, 이미지 없음
6) 클론 위치는 Desktop/swpp-2026-project-team-19, 사진은 BOTTLEMAP_DATA_DIR로 레포 밖에서 읽기
바뀐 내용을 반영해서 0단계 답변을 다시 해주고, 1단계부터 이어가자.
````

**[3] 10-04 10:37**

````text
이어서 진행해.
````

**[4] 10-04 10:45**

````text
2단계 조사 잘 봤어. 네 제안을 기본으로 하되, 아래처럼 보강해서 확정하자.
ai/docs/experiment_p14.md와 ai/docs/eval_plan.md를 네가 직접 고치고, 고친 부분을 diff로 보여준 뒤 멈춰줘.
이제부터는 레포의 ai/docs/가 기준 문서야.

## 그대로 확정 (네 제안)
- Interactions API, store=False
- temperature는 넘기지 않음 (기본값 1.0, 기록에는 1.0)
- media_resolution 기본값 (1장당 1120토큰)
- seed 미설정
- EXIF 회전값이 있을 때만 회전 + EXIF 제거 JPEG(q95) 재인코딩, 없으면 원본 바이트. 픽셀 크기는 유지

## 보강 1: 반복 5회
temperature 1.0이라 변동이 커. 판정이 우연에 좌우되지 않게 사진당 반복을 3회에서 5회로 늘려.
판정은 5회 평균, 보고는 평균과 최소~최대.

## 보강 2: 조건 A2 추가
A(Flash-Lite, thinking minimal)와 B(Flash, thinking medium)는 thinking 수준이 달라서, 차이가 모델 때문인지 thinking 때문인지 구분이 안 돼.
조건 A2 = gemini-3.5-flash-lite + thinking medium 을 추가해. 총 9장 × 5회 × 3조건 = 135회.
eval_plan.md의 판정 규칙을 실행 전에 이렇게 바꿔:
- A ≥ 0.85 → Flash-Lite 기본값으로 계속
- A < 0.85, A2 ≥ 0.85 → Flash-Lite + thinking medium 채택 (thought 토큰 비용 기록)
- A·A2 < 0.85, B ≥ 0.85 → 모델 상향을 비용과 함께 결정
- 셋 다 < 0.85 → 리스크 R1 비상 대응 (OCR + LLM 파싱 검토)

## 보강 3: 전처리는 사진당 한 번만
호출마다 전처리하지 말고, 사진당 한 번 처리해서 $BOTTLEMAP_DATA_DIR/prepared/ 에 저장하고 모든 호출이 같은 파일을 쓰게 해.
prepared 파일의 SHA-256을 메타데이터에 남겨. 이 폴더도 사진이라 레포 밖에 둬.

## 보강 4: 메타데이터 항목
호출마다 남길 것: 조건 ID(A/A2/B), 모델 ID, SDK 버전, API 종류(Interactions), store=False, temperature(1.0), thinking 수준,
media_resolution, prepared 파일 SHA-256, 입력·출력·thought 토큰, 응답 시간, 시각, 프롬프트 버전.

## 보강 5: 분석에 추가
summary의 사진별 항목 정답률에서 빽빽한 사진(007_bokchun_01, 77항목)에 오류가 몰리면, "다음 실험 후보: media_resolution"으로 적어줘. 이번 범위에서 해상도는 바꾸지 않아.

## 보강 6: 무료 등급 기록
지금 키는 무료 등급이야. 무료 등급은 입력이 서비스 개선에 쓰일 수 있고, store=False로도 이건 막을 수 없어.
이번 실험은 그대로 진행하되, ai_usage_log.md와 summary에 "무료 등급 사용, 업주 동의 범위 관련 확인 필요"를 명시해줘.
스모크 테스트 후에는 그 토큰 수로 135회 전체를 유료 등급으로 돌렸을 때의 예상 비용도 계산해줘.

문서 diff 확인 후 3단계(프롬프트 검토)로 넘어가자.
````

**[5] 10-04 10:47**

````text
1번 동의하고, 2번은 CLAUDE.md를 직접 고치면 어떨까? 문제가 되려나
````

**[6] 10-04 10:48**

````text
진행하자.
````

**[7] 10-04 10:52**

````text
추가 3개랑 예시 다 그대로 두고 extract.py 진행해
````

**[8] 10-04 10:57**

````text
키 넣었어, 스모크 테스트 진행해
````

**[9] 10-04 11:05**

````text
그대로 두고, 무료로 하자. 메뉴판은 다른 사람들도 블로그에 찍어올리는 경우가 많아서 괜찮을 거 같고,  외래어를 임의로 고쳐서 고치면 안될게 고쳐져서 문제 일어나는게 문제있을 수 있을 거 같은데, 그건 그 때 가이드라인까지 같이 수정하는 방식으로 하면 될 거 같아. 진행하자!!
````

**[10] 10-04 12:10**

````text
1번은 혹시 그렇게 한 이유가 있는거야? 이름 속의 슬래시는 이해하는데, 그걸 앞뒤 공백으로 구별할 수 있는지는 조금 의심스러운데
````

**[11] 10-04 12:11**

````text
그래 그렇게 바꾸자.
````

**[12] 10-04 12:12**

````text
좋아. 시작하자.
````

**[13] 10-04 12:15**

````text
끝나면 채점하고 summary 보여줘
````

**[14] 10-04 13:25**

````text
300초 타임아웃은 혹시 왜 된 거야?
````

**[15] 10-04 13:30**

````text
일단 300초로 끝까지 가고 이상한 건 나중에 잡으면 될듯하네. 난 단지 토큰을 다 썼나 해서 그랬어
````

**[16] 10-04 13:37**

````text
그럼 일단 Flashlite 비교실험만 오늘 다 끝내자.
````

**[17] 10-04 13:47**

````text
gemini 토큰 사용량은 혹시 그럼 어느정도라고 감안하면 돼? 아직 남아돈다고 생각하면 되나?
````


### P17 matching (first attempt, restarted) — session `e5195277`

**[18] 10-05 20:01**

````text
BottleMap 매칭 함수(P17)를 구현해줘. Iteration 1 범위는 "정규화 + 별칭 정확 일치"까지야.

[먼저 읽을 것]
- 드라이브 iter1/backend의 BottleMap_menu_ai_matching_flow_v2.md 6~8장, 10장
  (특히 7장 정규화 규칙, 8장 정확 일치, 10장 연수·에디션 충돌)
- BottleMap_schema_guide_v2.md 6장(카탈로그), 8.4·8.6(extracted_items, resolution_candidates)
- seed 데이터: catalog_v1_draft.json, labels_v1_1.json (README 포함)
- 레포 backend/ 구조 (FastAPI + SQLAlchemy 2 + uv)
코드 쓰기 전에 무엇을 어디에 만들지 계획부터 보여줘.

[만들 것]
1. backend/app/core/normalize.py
   - normalize(text: str) -> str. 매칭 플로우 7장 규칙 그대로:
     NFKC, 앞뒤·연속 공백 정리, 영문 소문자, 불필요한 특수문자 제거,
     숫자 뒤 연수 표현 정리(12년, 12 Years Old, 12 YO, 12Y → 12), 특수 대시 통일.
   - 7장에 없는 규칙(예: "aged" 삭제)은 추가하지 마. 표기 변형은 별칭으로 처리하기로 했어.
   - 소수점은 남겨야 해 (예: "옥토모어 16.1").
2. backend/app/matching/resolve.py
   - resolve_product(item: ExtractedProduct, catalog: CatalogLookup) -> ResolutionResult
   - ExtractedProduct: product_name, brand_name, age_years, edition_name, abv (모두 nullable)
   - Candidate: product_id, rank, score, method("alias"|"embedding"|"llm"), evidence(dict)
   - ResolutionResult: status("exact_match"|"ambiguous"|"unmatched"), candidates, proposed_product_id
   - CatalogLookup은 Protocol로: 정규화된 별칭으로 상품 목록 조회, 상품 속성 조회.
     DB 모델에 직접 의존하지 마 (카탈로그 모델은 아직 없고 백엔드 담당 영역이야).
   - 동작:
     · product_name이 null → unmatched
     · normalize(product_name)이 정확히 한 상품의 별칭과 일치 + 연수·에디션 충돌 없음
       → exact_match, 후보 1개(score 1.0, method alias, evidence {"aliasExact": true, ...})
     · 여러 상품과 일치, 또는 하나지만 충돌 → ambiguous, 일치한 상품 전부
     · 일치 없음 → unmatched (브랜드 단계는 Iteration 1에서 제외)
     · 충돌 = 추출값과 상품값이 둘 다 있고 다를 때만. 한쪽이 null이면 충돌 아님.
   - 함수는 읽기 전용. DB 저장은 하지 않아.
3. seed JSON을 읽는 메모리용 CatalogLookup 구현 (테스트·평가용).
   normalized_alias는 seed에 없으니 로드할 때 normalize로 계산해.
4. 테스트 (pytest):
   - normalize: 7장 예시(" 딘스톤 12年 " → "딘스톤12"), 12Y/12년/12 Years Old, 대소문자, 대시, 소수점
   - resolve: exact_match, 여러 상품 일치, 연수 충돌, 일치 없음, product_name null
5. 평가 스크립트: labels_v1_1.json의 각 항목 raw_name(한/영 병기는 " / "로 나눠 각각)을
   resolve에 넣고, product_id 정답과 비교해서 exact_match 비율·정답률·오매칭 수를 출력.
   코냑 4개는 unmatched가 정답이야.

[지킬 것]
- backend/app/models, 마이그레이션, API 라우터는 건드리지 마 (백엔드 담당 영역).
- pytest가 없으면 dev 의존성으로만 추가하고 PR 설명에 적어줘.
- 브랜치 feature/ai-matching에서 작업하고, 끝나면 PR 초안까지 (squash merge 규칙).
- 이 작업의 AI 사용 내역을 ai/runs/ai_usage_log.md에 이어서 기록해줘.
````


### P17 matching (second attempt, restarted) — session `68471478`

**[19] 10-05 20:05**

````text
[먼저 읽을 것]
- _ref/BottleMap_menu_ai_matching_flow_v2.md 6~8장, 10장
  (특히 7장 정규화 규칙, 8장 정확 일치, 10장 연수·에디션 충돌)
- _ref/BottleMap_schema_guide_v2.md 6장(카탈로그), 8.4·8.6(extracted_items, resolution_candidates)
- ai/catalog/ 의 seed 데이터와 README (catalog_v1_draft.json, labels_v1_1.json)
- 레포 backend/ 구조 (FastAPI + SQLAlchemy 2 + uv)
코드 쓰기 전에 무엇을 어디에 만들지 계획부터 보여줘.
````


### P17 matching + seed data PR (#4, #5) — session `aec05438`

**[20] 10-05 20:11**

````text
[먼저 읽을 것]
- _ref/BottleMap_menu_ai_matching_flow_v2.md 6~8장, 10장
  (특히 7장 정규화 규칙, 8장 정확 일치, 10장 연수·에디션 충돌)
- _ref/BottleMap_schema_guide_v2.md 6장(카탈로그), 8.4·8.6(extracted_items, resolution_candidates)
- ai/catalog/ 의 seed 데이터와 README (catalog_v1_draft.json, labels_v1_1.json)
- 레포 backend/ 구조 (FastAPI + SQLAlchemy 2 + uv)
코드 쓰기 전에 무엇을 어디에 만들지 계획부터 보여줘.BottleMap 매칭 함수(P17)를 구현해줘. Iteration 1 범위는 "정규화 + 별칭 정확 일치"까지야.

[만들 것]
1. backend/app/core/normalize.py
   - normalize(text: str) -> str. 매칭 플로우 7장 규칙 그대로:
     NFKC, 앞뒤·연속 공백 정리, 영문 소문자, 불필요한 특수문자 제거,
     숫자 뒤 연수 표현 정리(12년, 12 Years Old, 12 YO, 12Y → 12), 특수 대시 통일.
   - 7장에 없는 규칙(예: "aged" 삭제)은 추가하지 마. 표기 변형은 별칭으로 처리하기로 했어.
   - 소수점은 남겨야 해 (예: "옥토모어 16.1").
2. backend/app/matching/resolve.py
   - resolve_product(item: ExtractedProduct, catalog: CatalogLookup) -> ResolutionResult
   - ExtractedProduct: product_name, brand_name, age_years, edition_name, abv (모두 nullable)
   - Candidate: product_id, rank, score, method("alias"|"embedding"|"llm"), evidence(dict)
   - ResolutionResult: status("exact_match"|"ambiguous"|"unmatched"), candidates, proposed_product_id
   - CatalogLookup은 Protocol로: 정규화된 별칭으로 상품 목록 조회, 상품 속성 조회.
     DB 모델에 직접 의존하지 마 (카탈로그 모델은 아직 없고 백엔드 담당 영역이야).
   - 동작:
     · product_name이 null → unmatched
     · normalize(product_name)이 정확히 한 상품의 별칭과 일치 + 연수·에디션 충돌 없음
       → exact_match, 후보 1개(score 1.0, method alias, evidence {"aliasExact": true, ...})
     · 여러 상품과 일치, 또는 하나지만 충돌 → ambiguous, 일치한 상품 전부
     · 일치 없음 → unmatched (브랜드 단계는 Iteration 1에서 제외)
     · 충돌 = 추출값과 상품값이 둘 다 있고 다를 때만. 한쪽이 null이면 충돌 아님.
   - 함수는 읽기 전용. DB 저장은 하지 않아.
3. seed JSON을 읽는 메모리용 CatalogLookup 구현 (테스트·평가용).
   normalized_alias는 seed에 없으니 로드할 때 normalize로 계산해.
4. 테스트 (pytest):
   - normalize: 7장 예시(" 딘스톤 12年 " → "딘스톤12"), 12Y/12년/12 Years Old, 대소문자, 대시, 소수점
   - resolve: exact_match, 여러 상품 일치, 연수 충돌, 일치 없음, product_name null
5. 평가 스크립트: labels_v1_1.json의 각 항목 raw_name(한/영 병기는 " / "로 나눠 각각)을
   resolve에 넣고, product_id 정답과 비교해서 exact_match 비율·정답률·오매칭 수를 출력.
   코냑 4개는 unmatched가 정답이야.

[지킬 것]
- backend/app/models, 마이그레이션, API 라우터는 건드리지 마 (백엔드 담당 영역).
- pytest가 없으면 dev 의존성으로만 추가하고 PR 설명에 적어줘.
- 브랜치 feature/ai-matching에서 작업하고, 끝나면 PR 초안까지 (squash merge 규칙).
- 이 작업의 AI 사용 내역을 ai/runs/ai_usage_log.md에 이어서 기록해줘.
````

**[21] 10-05 20:15**

````text
계획 좋아. 아래만 반영해서 진행해줘.

[결정]
1. uv: pip install uv로 설치하고 uv add --dev pytest로 lock까지 갱신해줘.
2. ai/catalog/는 별도 PR로 먼저 올려줘 (브랜치 feature/ai-catalog-seed).
   .gitignore의 _ref/ 추가도 그 PR에 같이 넣어줘. 그다음 feature/ai-matching 진행.

[에디션 충돌 판정 수정]
카탈로그 edition_name은 영어인데 추출값은 한글일 수 있어 (Lasanta vs 라산타).
- 추출 에디션을 정규화한 값이 상품의 edition_name(정규화) 또는 그 상품 별칭(정규화) 중
  하나에 포함되면 일치(editionExact), 어디에도 없으면 충돌(editionConflict).
- 상품에만 에디션이 있으면 충돌 아님 → exact 허용.
- 추출값에만 에디션이 있으면 exact 금지 → ambiguous (evidence에 editionOnlyInExtracted).
- 10.2를 엄격히 읽은 것과 다르다는 점을 PR 설명에 적어줘.
  이를 위해 CatalogLookup에 상품의 정규화 별칭 목록을 얻는 메서드를 추가해도 돼.

[A / B 병기 처리를 resolve_product에 추가]
- product_name 전체로 먼저 정확 일치를 찾고, 없고 " / "가 들어 있으면 나눠서 각 부분을 찾아.
- 두 부분이 같은 상품 → 그 상품으로 진행, 서로 다른 상품 → ambiguous(후보 합침),
  한쪽만 일치 → 그 결과 사용. evidence에 splitBilingual: true 기록.
- 평가 스크립트도 직접 나누지 말고 raw_name을 통째로 resolve_product에 넣게 바꿔줘.
  그래야 이 처리까지 같이 검증돼.

나머지(normalize 순서, 공백 전부 제거, 순위 규칙, 테스트 3종, 사용 로그 신규 생성)는 계획대로 좋아.
````

**[22] 10-05 20:25**

````text
gh 설치하려면 어떻게 해야해
````

**[23] 10-05 20:27**

````text
로그인까지 끝났어. 이제 PR 만들자.
````

**[24] 10-05 20:29**

````text
잠깐만. 사용 로그를 바꾸어 수정했다는게, 혹시 다른 사람걸 이야기하는 건 아닌거지? 그냥 네가 #4를 push 했다가 이제 #5가 생겼다 이런식으로 받아들이면 되는거지?
````

**[25] 10-05 20:30**

````text
#4를 squash merge하면 #5는 아래 명령으로 main 위로 옮기고 base를 main으로 바꿔야 합니다. 머지되면 알려 주세요. 제가 rebase하고 base도 바꿔 드리겠습니다. 이건 무슨 말이야?
````

**[26] 10-05 20:30**

````text
아하. 그러니까 sqaush를 하려면 반드시 #4를 먼저 머지하고 그다음 5를 머지해야 한다?
````

**[27] 10-05 20:31**

````text
근데 머지 반드시 한 명의 accept 더 있어야 하지 않나? 독자적으로 머지 가능한가?
````

**[28] 10-05 20:32**

````text
아하. 아니야. 그런 약속은 없었어. 그러면 네가 머지하고 #5 바꾸고 하는 작업까지 일괄적으로 진행하자 리뷰어는 필요없어
````

**[29] 10-05 20:34**

````text
#5도 Draft 해제하고 머지해줘. 그리고 최종 결과 보고서 만들어줘.
````


### A4 extraction module (PR #10) — session `33356de5`

**[30] 10-06 12:10**

````text
이번 작업은 P14 추출 실험 코드를 팀 레포에 올리고, 백엔드에서 호출할 수 있는 추출 함수로 정리하는 거야.
아래 단계를 순서대로 진행하고, [멈춤]에서는 반드시 내 확인을 받고 넘어가.
Python은 conda 환경 swpp3를 써.

## 참고 자료
- 이 폴더(bottlemap-p14): P14 실험 코드, CLAUDE.md, ai/docs/, ai/runs/ 결과
- 팀 레포: https://github.com/snuhcs-course/swpp-2026-project-team-19 (이 PC에 이미 클론돼 있으면 그걸 쓰고, 없으면 새로 클론)
- 레포의 backend/ 구조, 특히 backend/app/matching/ (P17, 내가 만든 코드)와 backend/pyproject.toml
- 출력 형식 기준: 드라이브의 BottleMap_menu_ai_matching_flow_v2.md 4.3장 (아래 "출력 형식"에 요약)

## 0단계: 현황 파악 [멈춤]
코드를 쓰기 전에 아래만 보고해줘.
1. 이 폴더의 실험 코드 파일 목록과 각 역할 한 줄
2. P14에서 채택한 조건(A2: Flash-Lite + thinking medium)의 정확한 모델 ID와 호출 설정
3. ai/runs/의 결과 파일 목록과 summary.md의 핵심 수치
4. 레포가 이 PC 어디에 있는지, main이 최신인지
5. git에 올리면 안 되는 것(사진, .env, API 키)이 실험 폴더 어디에 있는지

## 1단계: 설계 확인 [멈춤]
실험 출력 형식과 아래 4.3장 형식의 차이를 표로 정리하고, 어떻게 변환할지 제안해줘.
특히 이 세 가지는 꼭 짚어줘:
- 잔/병 가격(unit)을 options의 optionLabel·pourMl로 어떻게 옮길지
- 실험에서는 비위스키 섹션을 아예 빼고 추출했는데, 4.3장은 section_header·description·unknown도 lineType으로 반환하라고 함. 이 차이를 어떻게 처리할지
- 실험 프롬프트를 그대로 쓸 수 있는지, 바꿔야 한다면 무엇을

출력 형식 (4.3장):
{ "items": [ { "itemOrder", "rawText", "lineType": "product|section_header|description|unknown",
  "productName", "brandText", "ageYears", "editionName", "abv",
  "options": [ { "optionLabel", "pourMl", "priceKrw" } ], "confidence" } ] }

## 2단계: 구현
브랜치: main에서 feature/ai-extraction 생성
1. ai/extract/ 에 P14 실험 코드와 결과 요약(summary.md)을 그대로 보존 (P14 기록용)
2. backend/app/extraction/ 에 추출 모듈:
   - 함수 하나: 이미지 바이트와 MIME 타입을 받아 4.3장 형식 결과를 반환
   - 모델 ID와 thinking 설정은 하드코딩하지 말고 설정(환경변수)으로
   - API 키는 환경변수 GEMINI_API_KEY에서만 읽기
   - 응답 검증: lineType 값, 숫자 범위, 옵션 구조. 검증 실패 시 명확한 예외
   - DB에 쓰지 않음. 호출하는 쪽(해울의 P18)이 저장함
3. Gemini SDK 의존성은 backend에서 uv로 추가하고 lock 갱신
4. 테스트: Gemini 응답을 가짜(mock)로 넣은 단위 테스트. 테스트에서 실제 API를 부르지 말 것
5. 실제 API 확인은 사진 1장 × 1회만, 결과를 나한테 보여줘 [멈춤]

## 3단계: 마무리 [멈춤]
- 기존 테스트 포함 전체 pytest 통과 확인
- ai/runs/ai_usage_log.md에 이번 작업 기록 추가 (기존 형식 그대로: 도구, 사람 결정, AI가 만든 것, 검증, 문제)
- 커밋 목록에 사진·.env·키가 없는지 확인
- PR 생성 (base: main). 제목 예: "A4: Add menu extraction module from P14 (Vision LLM)"
- PR 설명에 4.3장 대비 결정 사항과 P18에서 호출하는 방법 예시를 적어줘

## 절대 하지 말 것
- 머지하지 마. PR까지만. 팀 규칙상 승인 1명 후 머지야
- 해울 영역(backend/app/api/, models/, alembic/, P18 관련 코드)은 수정하지 마
- 사진, .env, API 키를 커밋하지 마
- 태스크 번호를 근거 없이 붙이지 마. 이 작업은 A4야
````

**[31] 10-06 12:13**

````text
결정할게.
1. Python: swpp3에 uv 설치하고 uv가 관리하는 3.12로 backend/.venv 만들어 (P17 때와 같은 방식).
2. ai/runs/: summary.md뿐 아니라 run JSON, manifest, scores, run.log까지 전부 올려. 재현과 검증 근거로 필요해. 단, 커밋 전에 JSON 안에 이미지 base64나 키가 없는지 한 번 더 검사해줘.
3. ai/eval/: 포함해. score.py, test_score.py, report.py 전부.
4. ai_usage_log.md: 제안대로 main 형식에 P14 기록을 이어 붙여. 덮어쓰지 마.
5. 첫 커밋은 .gitignore 보강(루트 .env 차단)으로 하고, git status로 .env가 안 보이는지 확인해줘.
6. 브랜치는 origin/main(fb398b9)에서 feature/ai-extraction으로 따.
7. backend 모듈은 실험과 같은 호출 방식(google-genai 2.28.0, Interactions API, A2 설정)을 써서 실험 결과와 동작이 같게 해줘. 버전도 고정해.

이대로 1단계(4.3장 대비 설계)로 넘어가.
````

**[32] 10-06 13:22**

````text
결정할게.
1. 비상품 줄: 추천안대로. 이번 PR은 product만 반환하고, 4.3장과의 차이와 그 대가(검수에서 제외된 줄이 안 보임)를 PR에 명시해. 프롬프트 v2는 후속 과제로 PR에 적어둬.
2. confidence, brandText, ageYears, editionName, abv: null로 가. PR에 "현재 항상 null"이라고 눈에 띄게 적어줘.
3. 반환값: {"items": [...], "meta": {...}} 구조로. items는 4.3장 형식 그대로 두고, meta에는 모델 ID, thinking 설정, 프롬프트 해시, 토큰(입력/출력/thought), 지연시간, 재시도 횟수, 그리고 변환 전 원본 v1 출력(JSON)까지 넣어줘. P18이 raw_output으로 저장할 수 있게.
4. 재시도: 기본값은 실험 값(6회, 요청 300초, 전체 330초) 그대로 두고 환경변수로 바꿀 수 있게. PR 설명에 "최악의 경우 수 분 소요 → P18에서는 요청 안에서 동기로 부르지 말고 백그라운드 작업으로 호출해야 함"을 적어줘.

그 외에는 설계안대로 2단계 구현 진행해. 실제 API 확인(사진 1장 × 1회)에서 멈추고 결과 보여줘.
````

**[33] 10-06 13:38**

````text
좋아, 3단계로 가. 그 전에 두 가지만 확인해줘.
1. backend에서 uvicorn으로 앱을 띄워서 정상 기동하는지 확인하고 바로 꺼줘 (websockets 다운그레이드 영향 확인용).
2. git ls-files로 루트 .env.example과 backend/.env.example이 추적되고 있는지 확인해줘.

3단계 진행할 때 PR 설명에 이것들을 넣어줘:
- 이번 실제 API 확인은 프롬프트 예시 사진(fewshot_78)이라 정확도 근거가 아니고 "P14와 동작이 같다"는 확인용임. 정확도 근거는 P14 A2 결과(0.996)
- websockets 17.2 → 16.1.1 다운그레이드와 기동 확인 결과
- DB 테스트 41개는 로컬에 Postgres가 없어서 건너뜀 → 리뷰어 환경에서 확인 부탁
- 4.3장과의 차이(product만 반환, 각종 필드 null, confidence null, rawText에 가격 없음, itemOrder가 메뉴판 순서를 보장하지 않음)
- P18 호출 예시와 "백그라운드 작업으로 호출해야 함"
- 후속 과제: 프롬프트 v2(4.3 전체 반환)
리뷰어는 양해울과 남호진 둘 다 지정해줘. 둘 중 한 명만 승인하면 돼. 머지는 하지 마.
````


### A6 connect extractor to upload (PR #14) — session `7cc776e3`

**[34] 10-06 17:25**

````text
이번 작업은 A4 추출 모듈(extract_menu)을 P18 업로드 처리에 실제로 연결하는 거야.
지금 서버는 MENU_EXTRACTOR=mock만 지원해서, 업로드한 사진과 상관없이 가짜 결과가 나와.
아래 단계를 순서대로 진행하고, [멈춤]에서는 반드시 내 확인을 받고 넘어가.

## 환경
- 레포: C:\Users\user\Desktop\Bottlemap_P14\swpp-2026-project-team-19
- 먼저 git fetch 하고 origin/main(ad453b0 이후)에서 브랜치 feature/a6-gemini-extractor를 따
- backend/.venv (uv, Python 3.12)는 A4 때 만든 걸 써

## 0단계: 현황 파악 [멈춤]
코드를 쓰기 전에 아래를 읽고 보고해줘.
1. backend/app/adapters/extraction.py: MenuExtractor 규격, ExtractionResult와 ExtractedItemData 필드, ExtractionError(raw_output), parse_extraction_response, MockMenuExtractor가 결과를 채우는 방식
2. backend/app/api/deps.py: 추출기를 고르는 방식
3. 업로드 처리 쪽 서비스: 추출기를 어디서 어떻게 부르고, 결과와 raw_output을 어떻게 저장하는지, 백그라운드로 도는지
4. backend/app/extraction/ (A4): extract_menu 입력·반환({"items", "meta"}), 예외 종류
5. 연결할 때 맞춰야 하는 것을 표로:
   - ExtractionResult의 각 필드를 A4 결과의 무엇으로 채울지 (특히 approach, 모델 정보, raw_output)
   - A4 예외 4종을 adapter의 ExtractionError로 어떻게 바꿀지
   - 업로드 API가 받는 이미지 형식과 A4가 받는 형식(jpeg/png)이 같은지. 다르면 어떻게 할지
   - filename 인자를 쓸 일이 있는지

## 1단계: 구현
1. 새 파일 backend/app/adapters/gemini_extraction.py에 GeminiMenuExtractor 클래스
   - MenuExtractor 규격을 그대로 구현
   - 안에서 extract_menu(image, content_type)를 부르고, items는 parse_extraction_response에 통과시켜
   - raw_output에는 A4의 meta 전체(원본 v1 출력, 모델 ID, 토큰, 지연시간, 재시도 횟수)를 넣어
   - A4 예외는 모두 adapter의 ExtractionError로 바꾸고, 원본 출력이 있으면 raw_output에 담아
   - 기존 adapters/extraction.py는 import만 하고 수정하지 않는 걸 원칙으로 해. 꼭 바꿔야 하면 [멈춤]하고 이유를 말해줘
2. backend/app/api/deps.py: MENU_EXTRACTOR=gemini 선택지 추가
   - gemini를 골랐는데 GEMINI_API_KEY나 모델 설정이 없으면, 첫 업로드 때가 아니라 서버 시작 시점에 명확한 에러가 나게 해
   - 에러 메시지의 supported 목록도 갱신
3. backend/.env.example과 README의 환경변수 표 갱신 (기본값은 mock 그대로)

## 2단계: 테스트
1. extract_menu를 가짜로 바꾼 단위 테스트: 정상 변환, 예외 4종 변환, raw_output 보존, deps의 gemini 선택, 설정 누락 시 시작 에러
2. 테스트에서 실제 API를 부르지 마
3. 기존 테스트 포함 전체 pytest. DB 테스트가 건너뛰어지면 몇 개 건너뛰었는지 보고해줘

## 3단계: 실제 확인 [멈춤]
1. 로컬 Postgres가 있으면: MENU_EXTRACTOR=gemini로 서버를 띄우고, 실제 업로드 API로 bottlemap-p14/data/fewshot의 사진 1장을 올린 다음, 처리가 끝날 때까지 상태를 조회하고 리뷰 데이터를 받아와. 항목 수와 첫 3개 항목, 매칭 결과를 보여줘
2. Postgres가 없으면: GeminiMenuExtractor를 직접 불러서 같은 사진 1장으로 확인하고, 서버 확인은 못 했다고 명시해
3. 실제 API 호출은 사진 1장 × 1회만

## 4단계: 마무리 [멈춤]
- ai/runs/ai_usage_log.md에 이번 작업 기록 추가 (기존 형식 그대로)
- 커밋에 .env, 키, 사진이 없는지 확인
- PR 생성 (base: main). 제목: "A6: Connect the Gemini extractor to menu import processing"
- PR 설명에: 사용법(MENU_EXTRACTOR=gemini + 필요한 환경변수), 필드 매핑 표, 예외 처리, 테스트 결과(건너뛴 테스트 수 포함), 실제 확인 결과
- 리뷰어: 양해울, 남호진. 머지하지 마

## 절대 하지 말 것
- A4 추출 로직, 프롬프트, 설정값 변경
- 업로드 처리 서비스의 동작 변경, models/와 alembic/ 수정
- 기본값을 gemini로 바꾸기 (mock 유지. 테스트와 팀원 환경이 키 없이 돌아가야 해)
- 머지
````

**[35] 10-06 17:28**

````text
네 가지 다 제안대로 가.
1. main.py lifespan 추가 OK. PR 설명에 "공용 파일 변경: 서버 시작 시 추출기 설정 검사, mock일 때는 영향 없음"을 눈에 띄게 적어줘.
2. adapters/extraction.py는 import만.
3. 3단계는 GeminiMenuExtractor 직접 호출 방식으로 해. PR에 서버 경유 확인은 못 했다고 명시해줘.
4. ModelCallError는 raw_output={"attempts": n}으로.
매핑 표와 pipeline_version 이름도 제안대로 진행해. 1단계 시작해줘.
````

**[36] 10-06 17:35**

````text
좋아, 4단계 진행해. 커밋 점검 때 두 가지 추가해줘.
1. git diff origin/main --stat으로 uv.lock과 pyproject.toml이 바뀌지 않았는지 확인해. 바뀌었으면 되돌리고 알려줘. (로컬 venv가 3.14라서 확인 필요)
2. PR 설명에 넣어줘:
   - 로컬 테스트는 Python 3.14 venv에서 실행했고, DB 테스트 186개는 Postgres가 없어서 건너뜀
   - 실제 확인 사진은 가이드라인 예시 원본이라 매칭률(18/21)이 실제보다 높을 수 있음. 일반 성능 근거는 평가셋 기준 결과
   - main.py lifespan 변경은 공용 파일 변경이라는 점
PR 올리면 링크랑 PR 번호 알려줘. 머지는 하지 마.
````

**[37] 10-06 17:38**

````text
스케줄 시트에 넣을 AGENT HOURS, TOKENS 정리해줘
````

---

## Haeul (Codex, GPT-6 Sol)

### P12 catalog DB, seed data, and normalization — session `a0b3ed8c`

**[1] 10-06 01:07**

````text
eval은 나중에 ai가 추출하고 분류한 것의 정확도를 평가하기 위한 정답 파일.
ai/catalog은 내가 DB에 초기 데이터로 넣어야 할 것 맞아?
그리고 내가 dbml 파일로 DB 구조 짜놨는데, 그 구조랑 일치해?
````

**[2] 10-06 01:23**

````text
둘 다 정답인건 맞는데, 사진을 제대로 읽었냐 vs 제대로 읽고 매칭까지 했냐를 검증하는거야?
````

**[3] 10-06 01:36**

````text
지금 todo_1006에서 계획 볼 수 있는데 P12를 해야하거든. 그러면 DB에 넣어야 되는데, db 서버를 rds로 구축하고 하는게 나을까?
````

**[4] 10-06 01:38**

````text
일단 로컬에서 진행하자. 
1. 브랜치를 만들어. 브랜치에는 p12가 들어가야해(이미 만들어진 브랜치를참고해)
2. 해당 브랜치에서 뭘 할지 간략하게 step by step 요약해줘
````

**[5] 10-06 01:47**

````text
모델 작성해줘.
````

**[6] 10-06 01:49**

````text
이거는 지금 마이그레이션이 아닌 fastapi 모델을 작성한거지?
````

**[7] 10-06 01:56**

````text
scripts/에 있는 것들은 무슨 역할인지?
두 파일이 뭔지 요약해줘
````

**[8] 10-06 01:57**

````text
그러니까 지금 DB에 넣을 데이터가 준비되어있고, DB 모델과 마이그레이션까지 준비했기 때문에 일회성으로 데이터를 db에 넣는 스크립트를 만든거지?
````

**[9] 10-06 01:59**

````text
시드 스크립트 커밋은 했어. 메뉴 시드 포함 여부는 아직 팀원 논의 필요.
readme에 시드 적재 방법 추가. 로컬 PSQL 설치 방법도 간단히 적어줘.
````

**[10] 10-06 02:05**

````text
그러면 normalize 관련해서 리뷰를 좀 해볼까?
현재 normalize 규칙이 작성된 문서같은게 있어?
````

**[11] 10-06 02:09**

````text
사실 7장에서 나온 규칙은 이제 삭제해도 될 것 같아. 구체적 코드가 나왔으니까. 
normalize 코드가 추후에 수정될 것을 대비해서 다시 계산하는 로직을 미리 작성해놀을까?
(이것도 스크립트로 작성하는건가?)
````

**[12] 10-06 02:11**

````text
동의합니다. 다만 7장 전체를 지우기보다는 규칙 목록만 코드를 가리키는 문장으로 바꾸고, 원칙은 남기는 것을 권합니다.

지워도 되는 것: 권장 규칙 8개 목록. normalize.py와 test_normalize.py가 더 정확한 명세입니다.
남겨야 하는 것: 7.1의 원칙들. AI를 쓰지 않는 이유, 규칙을 바꾸면 전체 별칭을 다시 계산한다는 것, 정규화는 번역이 아니라는 것, 기본 별칭 규칙입니다. 이것들은 코드만 봐서는 알 수 없는 결정입니다.
docs/는 로컬 문서라서 원하시면 그렇게 고쳐 드리겠습니다.


-> 이렇게 해줘.


재계산 로직도 미리 만들자 P12에 포함
````


### P18 scope discussion — session `a0b3ed8c`

**[13] 10-06 02:46**

````text
너가 말하는게 맞는 것 같아. 이미지가 추출되는것은 mock으로 생략하고,,
그럼 P18에서 말하는게 이미지를 업로드하면 어디까지 되는것을 요구하는거야?
````

**[14] 10-06 02:47**

````text
현재 프론트엔드는 어디까지 되어있어?
````


### A2 test DB and read APIs — session `a0b3ed8c`

**[15] 10-06 02:56**

````text
서로상 시드가 있어야 테스트가 가능하지?
````

**[16] 10-06 02:58**

````text
테스트 DB 설정하는 것으로, 서로상 시드 사용하는 것으로(근데 이거 추가하면 다른 기능을 테스트할 때 어려움이 있나?)
````

**[17] 10-06 03:02**

````text
테스트 db에 대한 설명 readme에 적는게 좋을까?
````

**[18] 10-06 03:03**

````text
서로상 메뉴 시드  하자
````

**[19] 10-06 03:11**

````text
conftest는 뭐하는거야?
````

**[20] 10-06 03:14**

````text
조회 API를 만들기 전에, docs 내부 문서에는 어떻게 했는지, 현재 프론트는 어떻게 되어있는지 비교해줘
````

**[21] 10-06 04:03**

````text
그럼 구현하면 되겠네? 어떤 순서로 할거야?(커밋단위)
````

**[22] 10-06 04:04**

````text
1번 먼저
````

**[23] 10-06 04:11**

````text
명세에서 바꾼 부분 없지?
````

**[24] 10-06 04:13**

````text
아마 원래 명세는 그렇게 철저하게 작성된게 아니라서 모든 에러 상황을 적어놓지는 않았을거야.
````

**[25] 10-06 04:14**

````text
근데 마이크로초까지 보내줘도 프론트에서 잘 처리하면 되는거지?
````

**[26] 10-06 04:18**

````text
응 4번 시작
````

**[27] 10-06 04:25**

````text
나중에 명세를 swagger로 대체할만큼 잘 되어있을까?
````

**[28] 10-06 04:27**

````text
문서를 어떻게 가져가면 좋을까.. 결국 지금 명세는 초안이고, 그리고 github wiki도 작성해야하고(이건 현재 프로젝트 폴더와 병렬적으로 있는 .wiki 파일에 있어)

언젠가는 명세 md 파일에서 wiki 하나로 가기로 했어.
````

**[29] 10-06 04:32**

````text
위키는 한번에 반영하고싶은데, 일단 코드 자체가 명세인 것처럼 갈까? 구현된 것에 대해서는
````

**[30] 10-06 04:33**

````text
응응
````

**[31] 10-06 04:37**

````text
다 좋은데, docs/는 현재 팀에서 나혼자 관리하고 있기 때문에,, (물론 파일은 구글드라이브로 공유했어)
````

**[32] 10-06 04:38**

````text
구글 드라이브라는 말을 넣지는 말고, 그냥 명세 문서 이런 일반적인 단어 써
````


### P18 menu import API — session `a0b3ed8c`

**[33] 10-06 04:43**

````text
P18은 브랜치 어디로부터 팔까?
A2는 아직 main에 머지 안한 상황
````

**[34] 10-06 11:12**

````text
1번 먼저 해보자.
````

**[35] 10-06 11:18**

````text
나중에 추가 주석 이제 삭제해도 괜찮지 않아?
````

**[36] 10-06 11:21**

````text
2번 진행
````

**[37] 10-06 11:25**

````text
처음에 db에 적재한것들 바탕으로 매칭해주는거지?
````

**[38] 10-06 11:29**

````text
local, mock이라서 둘 다 결국 교체될 부품이지?
````

**[39] 10-06 11:30**

````text
진행해줘
````

**[40] 10-06 12:02**

````text
4번 시작
````

**[41] 10-06 12:14**

````text
이거는 ai 사용 안하는 flow인거지?
````

**[42] 10-06 12:14**

````text
응
````

**[43] 10-06 12:16**

````text
추출은 아마 진우님이 곧 메인에 머지할 예정. 매칭은 지금 ai까지는 안 쓰고 DB에 저장된 별칭 기반으로만 한다는거지?
````

**[44] 10-06 12:17**

````text
5번 진행
````

**[45] 10-06 12:57**

````text
6번에서 구현하는 것을 프론트에서 폴링으로 요청하는거지?
````

**[46] 10-06 12:59**

````text
시작하자
````

**[47] 10-06 13:44**

````text
지금 이미지는 어디에 저장돼?
````

**[48] 10-06 14:21**

````text
스크립트도 만들어야겠네
````

**[49] 10-06 14:33**

````text
응
````


### A4 extraction module review (PR #10) — session `a0b3ed8c`

**[50] 10-06 14:47**

````text
우리는 안드로이드 앱이라 아이폰은 신경안써도 돼.
1, 2, 4는 우리 코드에서 바꾸면 되는거야?
````

**[51] 10-06 15:08**

````text
test: rename extraction adapter tests
fix: accept only JPEG and PNG uploads
이거 두개는 진행해줘. 트랜젝션 해제는 무슨 뜻인지 자세히 설명해줘
````

**[52] 10-06 15:16**

````text
PR은 일단 올렸고, 이제 A4 pr 다시 리뷰해보자. 내가 읽기 쉽게 어떤 변경사항이 있었는지 정리해줘
````

**[53] 10-06 15:23**

````text
루트에 .env.example을 새로 만들었습니다. 내용은 GEMINI_API_KEY와 BOTTLEMAP_DATA_DIR(사진 폴더 위치) 두 가지입니다.

루트의 env 파일은 무슨 역할이야?
````

**[54] 10-06 15:40**

````text
BOTTLEMAP_DATA_DIR은 역할이 뭐야?
````


### A3 menu review and publishing — session `a0b3ed8c`

**[55] 10-06 15:52**

````text
이제 A3을 위한 브랜치를 main으로부터 만들자.
````

**[56] 10-06 16:03**

````text
이대로 진행하자
````

**[57] 10-06 16:07**

````text
이거는 나중에 운영자가 직접 메뉴를 추가할 때 쓰는거지?
````

**[58] 10-06 16:08**

````text
내 말은 사진을 올리고 수동 변경을 말하는 거였어.
````

**[59] 10-06 16:20**

````text
아마 프론트에서도 미리 검사하는 로직이 필요할까?
````

**[60] 10-06 16:21**

````text
프론트엔드에서 integration 할 때 P21까지 해야해?
````

**[61] 10-06 16:24**

````text
진행하자
````

**[62] 10-06 16:29**

````text
좋아 진행하자
````

**[63] 10-06 16:45**

````text
그러면 여기까지 하면 뭘 할 수 있게 된거야?
````

**[64] 10-06 16:46**

````text
그러면 운영자가 사진을 올려서 ai를 통해 메뉴가 등록되고, 사용자가 검색을 하는 것이 빠짐없이 구현된거지? (백엔드 측면에서만 보면)
````


### A5 bar list and import history — session `a0b3ed8c`

**[65] 10-06 16:55**

````text
계획 꼭 필요할까? 바로 진행 가능해?
````


### P21 deployment: AWS resources — session `a0b3ed8c`

**[66] 10-06 17:08**

````text
이제 배포를 해보자. overview가 어떻게 될까?
내 생각에는 ec2로 fastapi 서버 배포 / RDS로 DB 배포, 그리고 s3 이미지저장소
이렇게 3개로 나눌 수 있을 것 같은데 추가적으로 할게 있을까?
````

**[67] 10-06 17:11**

````text
그러면 일단 작업 순서를 정리해서 plan으로 만들자 /plan
````

**[68] 10-06 18:13**

````text
내가 role을 제대로 생성했는지 봐줘
````

**[69] 10-06 18:53**

````text
콘솔 작업 계속해보자. 하나씩 어떻게 하는지 설명해줘
````

**[70] 10-06 18:56**

````text
EC2 스토리지 기본값이 8GiB인데 20GiB로 올리는 게 맞아? 프리티어 범위와 uv 설치, 로그 공간을 생각하면 얼마가 적당해?
````

**[71] 10-06 18:57**

````text
인스턴스 생성 화면에 크레딧 사양 우리 사용량이면 어느 쪽이 맞아?
````

**[72] 10-06 18:58**

````text
EC2 인스턴스를 만들었어. 다음으로 Elastic IP 연결과 SSH 접속 확인을 어떤 순서로 하면 돼?
````


### P25 Android build check and local Gemini extraction — session `a0b3ed8c`

**[73] 10-06 19:16**

````text
안드로이드 빌드가 생각보다 오래 걸리는데, 어느 단계에서 시간이 걸리는 거야?
````

**[74] 10-06 19:27**

````text
근데 지금 하는거 android studio로 하는거랑 다른거야?
````

**[75] 10-06 19:28**

````text
근데 아직 로컬 서버에서 돌리는거라 wsl에서 하는게 더 편한가?
````

**[76] 10-06 19:29**

````text
이렇게 한번 해놓으면 나중에 코드가 변경되어도 빠르게 할 수 있어?
````

**[77] 10-06 19:44**

````text
일단 로컬에서 살짝 고쳐보자
````

**[78] 10-06 19:47**

````text
근데 지금 사진 올리면 항상 같은 응답이야?
````

**[79] 10-06 19:48**

````text
로컬에서 mock을 사용하지 않도록 변경해줘
````

**[80] 10-06 19:49**

````text
로컬 추출기를 Gemini로 바꾸려는데, P14에서 채택한 모델과 thinking level이 정확히 뭐였지? .env에 그대로 넣으려고.
````

**[81] 10-06 19:49**

````text
혹시 고객용 검색도 mock이었어?
````

**[82] 10-06 19:50**

````text
로컬 .env에 Gemini API 키를 직접 넣었어(키 값은 채팅에 올리지 않을게). 이제 Gemini 추출로 동작하는지 확인해줘.
````

**[83] 10-06 19:52**

````text
지금 프론트에서 사진 여러장 선택 가능해?
````


### P21 deployment: server, database, and HTTPS — session `a0b3ed8c`

**[84] 10-06 20:31**

````text
생성중이야 이제. 지금 바로 push 해도 되는거야?
````

**[85] 10-06 20:32**

````text
CD까지 구축해놓는건 어떨까
````

**[86] 10-06 20:36**

````text
SSH로 접속. 시크릿값 깃허브에 저장 가능. 시연기간 배포 막는거 필요없음

일단 수동 배포해볼게
````

**[87] 10-06 20:47**

````text
psql 접속이 멈추는 원인을 찾아보니 RDS에 보안 그룹이 default 하나만 붙어 있어. 이게 EC2에서 접속이 안 되는 이유일까? 어떻게 고치면 돼?
````

**[88] 10-06 20:53**

````text
Caddy의 Let's Encrypt 발급이 rate limit에 걸렸는데, certbot으로 직접 발급받으면 이 한도를 피할 수 있어? 아니면 같은 한도가 적용돼?
````

**[89] 10-06 20:55**

````text
같은 무료 도메인 서비스의 bottlemap.o-r.kr로 바꾸면 인증서 발급이 될까?
````

**[90] 10-06 21:06**

````text
bottlemap.o-r.kr 도메인은 앞으로도 계속 이걸로 가자. 굳이 한도에 대해 문서를 적을 필요는 없고 caddyfile에만 반영
Let's Encrypt 공용 도메인 한도와 대안
RDS에 default 보안 그룹만 붙는 문제
SSH "내 IP"가 바뀌는 문제
이것들도 적을 필요 없음
````

**[91] 10-06 21:22**

````text
이제 배포 자체는 다 끝난거야? 프론트쪽에서도 바로 요청 할 수 있어?
````


### P21 Gemini on the server — session `a0b3ed8c`

**[92] 10-06 21:28**

````text
Gemini 설정을 backend/.env에 넣으라고 했는데, 저장소 루트의 공통 .env에도 같은 값을 넣어야 해? 두 파일이 각각 어디에서 쓰이는지 알고 싶어.
````

**[93] 10-06 21:29**

````text
그러면 이거 지금 pr 올려서 머지하고, cicd는 따로 task로 하는게 나을까?

apk 자동 생성 / 백엔드 자동 배포 생각하고있어
````

**[94] 10-06 21:35**

````text
PR 본문의 Extraction 항목은 정확히 무엇을 말하는 거야?
````

**[95] 10-06 21:36**

````text
테스트는 api 키 사용하면 안되고 mock으로 해야할듯
````


### P23 CI and coverage — session `a0b3ed8c`

**[96] 10-06 21:44**

````text
task에 이게 있는데
Unit test the matching function and basic API behavior
이미 만든 test로 커버 되는거야?
````

**[97] 10-06 23:07**

````text
지금까지 작업한거 main 머지 완료 
P23을 조금 수정해서 자동테스트 CI 및 커버리지
새로운 태스크 만들어서 서버 CD

이렇게 하는게 좋을까?
````

**[98] 10-06 23:09**

````text
Unit test the matching function and basic API behavior
이 제목에 ci/커버리지 내용 담아줘
````

**[99] 10-06 23:38**

````text
P23부터 브랜치 만들자
````

**[100] 10-06 23:46**

````text
coverage 100으로 만드는건 불가능해?
````

**[101] 10-06 23:48**

````text
1번은 테스트를 추가하고, 기준은 98%로 올리기
````

**[102] 10-06 23:54**

````text
pr 올렸는데 실행된 github actions가 없어
````

**[103] 10-07 00:00**

````text
둘 다 진행하자
````

**[104] 10-07 00:01**

````text
근데 테스트가 통과해야 머지되게 설정은 안되는거야?
````

**[105] 10-07 00:03**

````text
CI 커버리지 표에 나오는 Stmts, Miss, Branch, BrPart 같은 숫자들이 각각 뭘 의미하고, 커버리지 퍼센트는 어떻게 계산되는지 설명해줘.
````


### A7 backend CD — session `a0b3ed8c`

**[106] 10-07 00:39**

````text
A7 해보자. 계획먼저 여기 설명해줘
````

**[107] 10-07 01:38**

````text
CD 계획에 Docker가 없는데, Docker를 쓰지 않는 이유가 뭐야? 이미지 기반 배포와 비교한 장단점도 알고 싶어.
````

**[108] 10-07 03:18**

````text
배포 job에 GitHub secrets가 안 보이는데, SSH 키 같은 값은 어디에 두는 거야? secrets를 쓰지 않는 구조야?
````

**[109] 10-07 03:19**

````text
서버의 host key는 뭘 뜻하는거야?
````

**[110] 10-07 03:26**

````text
host key 개념은 이해했어. 그럼 DEPLOY_KNOWN_HOSTS에 넣을 값은 어떻게 얻고, 그 값이 정말 우리 서버의 것인지는 어떻게 확인해?
````

**[111] 10-07 03:43**

````text
이름 변경(Backend CI/CD, 파일 backend-ci-cd.yml)
{"status":"ok","version":"713b66a"}
이거 둘 다 하고싶어
똑같이 A7로 하자..
브랜치는 새로 만들어서
````


### P25 demo database reset — session `a0b3ed8c`

**[112] 10-07 09:42**

````text
지금 시연 테스트를 위해 사진을 올리고 메뉴가 등록이 되면, 실제 시연을 위해 DB를 초기 상태로 만들어야해.
관련해서 스크립트를 만들 수 있을까? 아직 시작은 하지말고
````

**[113] 10-07 09:50**

````text
1. 없음으로 두자
2. 지우자, 초기에 DB 시드를 넣은 직후 상태여야 해
````


## Hojin (ChatGPT)

### P10 Android skeleton — clarify branch and temporary entry

**[1] 10-01 20:26**

```
현재 wireframe에는 두 flow 진입 방법이 없지만 우선 너가 말한대로 selectionscreen을 간단하게 (버튼 2개로 진입 가능하게)만 해줘. 실제로 지금 github 상에 프로젝트에 대한 commit이 없는 것이 맞으니 너의 계획대로 진행하면 되고 이때 우리가 사용할 branch는 새로 만들어야 해.
android project properties 같은 경우는 아직 생각해보지 않아서 우선 proposal과 requirements & spec 문서를 읽고 임의로 설정해서 진행해도 될것 같아
```

### P10 Android skeleton — local setup context

**[2] 10-01 21:23**

```
일단 지금까지 진행한 것을 github에서 확인했어. 우선 지금부터 내가 어떻게 해야 하는지 처음부터 차근차근 알려줘. github repo clone은 했으니 android studio에서 이 폴더(BottleMap)를 열고 그 다음부터 끝까지 자세하게 설명해줘. 참고로 지금 BottleMap 폴더는 ~.wiki 폴더만 있고 pull하지 않아서 아직 너가 commit 한 사항은 없어. 나는 windows 환경에서 앞으로 작업할거야
```

### P10 Android skeleton — narrowly scoped toolchain change

**[3] 10-01 22:51**

`````
그다음 지금 branch:
```
feature/p10-android-skeleton
```

에서 별도의 작은 commit으로 toolchain만 바꾼다.

예상 변경 파일은 정확히 이 정도다.
```
gradle/libs.versions.toml
gradle/wrapper/gradle-wrapper.properties
build.gradle.kts
app/build.gradle.kts
```

Screen이나 Navigation Kotlin file은 건드리지 않는다.

변경 후에는:
```
.\gradlew.bat --version
.\gradlew.bat clean assembleDebug
```

를 실행한다.

그 다음 네가 이미 했던 smoke test를 다시 한 번만 반복한다.
```
ModeSelection
 ├ Customer → Search → Results → Back
 └ Owner → Upload → Review → Back
```

그리고 configuration change 한 번.

전부 통과하면:
```
git status
git diff
```

로 의도하지 않은 파일이 없는지 확인한 뒤 commit한다.

예를 들면:
```
git add gradle/libs.versions.toml
git add gradle/wrapper/gradle-wrapper.properties
git add build.gradle.kts
git add app/build.gradle.kts

git commit -m "chore(android): align toolchain baseline"
git push origin feature/p10-android-skeleton
```

그 이후에야 **`feature/p10-android-skeleton → main` PR**을 만들면 된다.

이 과정을 차근차근 자세하게 설명해주고 최종적으로 전체 properties를 md 파일로 작성해줘
`````

### P22 Customer UI — backend dependency and repository layout

**[4] 10-05 23:37**

```
만약 p18 completed 이후에 작업하는 것이 나을 것 같다면 일단 대기하고 그렇지 않으면 너의 계획대로 진행해줘.
추가적으로 github code를 보았을 때 backend에 해당하는 코드는 root에 backend 폴더에 정리한 것처럼 frontend 혹은 android 같은 폴더들을 만들어서 정리도 이번에 해줘.
```

### P25 integration — local PostgreSQL setup

**[5] 10-06 19:17**

```
postgreSQL 설정을 위해 내 로컬 DB를 어떻게 확인해? 그리고 uv가 없어
```

### P25 integration — environment clarification

**[6] 10-06 19:19**

```
윈도우 기준으로 설명해줘. psql 자체가 없어
```

### P25 integration — PostgreSQL authentication failure

**[7] 10-06 20:25**

```
PostgreSQL 관리자 계정으로 접속 이것 모두 성공적으로 완료했고 `backend/.env`를 정확히 동일하게 맞추기  이것도 완료했는데 psql -U bottlemap -h localhost -p 5432 -d bottlemap 이거를 했을 때 똑같은 비밀번호를 입력했는데도 psql: error: connection to server at "localhost" (::1), port 5432 failed: 치명적오류:  사용자 "bottlemap"의 password 인증을 실패했습니다 이렇게 나와
```

