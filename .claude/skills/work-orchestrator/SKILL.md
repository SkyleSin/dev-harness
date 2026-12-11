---
name: work-orchestrator
description: workplace 의 대상 폴더(예 apps/service-a, tools/service-b)를 지정한 기능 추가·변경·리팩터링 요청을 설계-구현-테스트-회귀-리뷰 단계를 사용자 결정에 따라 반복(라운드)하며 처리한다. 초기 실행뿐 아니라 "이어서", "리뷰만 다시", "테스트만 다시", "구현부터 다시", "설계 다시", "설계 바꾸자", "regression skip 으로 다시", "부분 수정" 같은 재실행 요청도 처리한다. 자연어 예) "apps/service-a 에 X 추가해줘", "service-b 의 Y 리팩터링", "리뷰만 다시 실행". 대상 폴더의 코드 변경이면 한 줄·문구·docstring 수정처럼 작은 요청도 이 스킬을 거치며 직접 편집하지 않는다. 동작을 바꾸지 않는 작은 수정은 설계·리뷰를 생략하는 간단 경로로 처리한다. 하네스 자체를 고치는 요청은 harness-lab 이 맡는다.
---

# work-orchestrator

## 목적

대상 폴더 하나에 대한 한 작업 주제를 처리한다. 프로젝트 지식을 로드하고, 설계 → 구현 → targeted 테스트 → 회귀 → 리뷰 단계를 서브에이전트로 한 단계씩 호출한다. 단계는 한 번에 끝나는 직선이 아니다. 사용자의 결정이나 리뷰 결과에 따라 설계로 돌아가 다시 구현하는 일이 흔하므로, **실행(run) 하나가 작업 주제 하나이고 그 안에 라운드(round)가 여러 번 쌓인다.** 도메인 지식은 이 스킬이 아니라 `knowledge/docs/{대상}/` 에 있다.

## 실행 모드

**Subagent 순차 파이프라인.** `Agent` 도구로 `work-architect`, `work-implementer`, `work-tester`, `work-reviewer` 를 한 번에 하나씩 호출하고 단계 사이는 `RUN_DIR` 의 파일로 넘긴다. `TeamCreate`, `Task*`, `SendMessage` 는 쓰지 않는다. `Agent` 도구가 보이지 않으면 우회하지 말고 사용자에게 보고하고 멈춘다.

서브에이전트는 사용자에게 직접 질문할 수 없다. 질문·승인(Gate)은 이 스킬이 중계한다. 실행 폴더가 있으면 `decisions.md` 항목으로 등록하고 채팅에는 짧은 안내만 쓴다 (양식: `.claude/docs/runs.md` '결정과 승인 기록'). 사용자에게 쓰는 모든 글은 `.claude/rules/user-communication.md` 를 따른다: 결론 먼저, 완전한 문장, 내부 용어 풀이, 배경 → 선택지 → 권장안 → 결과 순서.

## 경로 규약

| 이름 | 값 |
| --- | --- |
| `TARGET` | 대상 폴더, workplace 기준 (예 `apps/service-a`) |
| `TARGET_SLUG` | `/` → `-` (예 `apps-service-a`) |
| `RUN_DIR` | `knowledge/runs/{YYYYMMDD}-{TARGET_SLUG}-{slug}/` (파일 지도와 양식: `.claude/docs/runs.md`). 한 작업 주제당 하나 |
| `ROUND` / `ROUND_DIR` | 라운드 번호 `rN` 과 그 폴더 `{RUN_DIR}/rounds/rN/`. 라운드는 설계가 새로 시작될 때 만든다. 라운드별 단계 산출물(`01`~`05`, `design.md`)이 여기에 쌓인다 |
| 프로젝트 지식 | `knowledge/docs/{TARGET}/overview.md`, `rules.md` (자세한 규약은 `project-context-loader`) |
| baseline | `knowledge/baselines/{TARGET_SLUG}/failures.txt`, `inventory.txt` |
| 커밋 규칙 | `.claude/rules/commit.md` |

## 진입 확인

진입 확인은 실행 폴더가 생기기 전이므로 채팅으로 묻는다. 이때도 `user-communication.md` 의 문체를 따른다.

1. **대상 폴더**: 요청에서 `TARGET` 을 뽑는다. 없거나 애매하면 임의로 고르지 않고 사용자에게 묻는다. 폴더 존재를 확인한다. 요청이 여러 대상에 걸치면 대상별로 따로 실행하자고 안내한다.
2. **프로젝트 지식**: `knowledge/` 가 없으면 workplace `README.md` 의 셋업 절차를 안내하고 멈춘다. `knowledge/docs/{TARGET}/overview.md` 가 없으면 파이프라인을 시작하지 않고 "이 대상은 하네스에 등록되지 않았습니다. `project-onboarding` 을 먼저 실행하시겠어요?" 로 안내한다.
3. **regression_mode**: 요청에서 `regression skip`, `no regression`, `quick` 마커를 찾으면 `skip`, 아니면 `full`.
4. **기존 실행**: `knowledge/runs/` 에서 같은 `TARGET_SLUG` 의 실행 폴더와 `status.md` 를 찾는다.
   - 마무리(`final.md`)가 없는 실행이 있고 요청이 같은 작업 주제의 연장이면 "이어서(같은 실행에 새 라운드나 단계 추가) / 새 실행" 중 확인한다. 주제가 다르면 새 실행이다.
   - 재실행 키워드를 해당 단계로 매핑한다 (아래 '다음 단계 정하기' 표).
   - 없으면 새 실행.
   - 2026-12-11 이전에 만든 실행은 라운드 없이 `RUN_DIR` 바로 아래에 `01`~`05` 파일이 있다. 이런 실행을 이어가면 `ROUND_DIR` 을 `RUN_DIR` 로 두고 옛 형식 그대로 진행한다.

## 실행 폴더와 status.md

새 실행이면 `RUN_DIR` 과 첫 라운드 폴더 `rounds/r1/` 을 만들고 `00-input.md`(대상, 요청 요약, 제약, `regression_mode`)와 `status.md` 를 저장한다. `00-input.md` 는 60줄 이하로 짧게 쓰고 긴 자료는 경로만 적는다. 이후 요청이 바뀌거나 늘면 `00-input.md` 맨 아래에 날짜와 함께 한 줄씩 덧붙인다.

`status.md` 는 맨 위에 현재 위치를, 그 아래에 라운드별 단계 표를 둔다. 라운드가 늘면 표를 아래로 추가하고 이전 라운드 표는 고치지 않는다.

```md
mode: subagent
target: {TARGET}
regression_mode: full | skip
path: full | light
created: {YYYY-MM-DD HH:MM}
current: r2 / T02 implement / 대기: 사용자 (decisions.md 의 [승인] r2 설계)

## r1 (시작 사유: 최초 요청)

| step | owner | status | output | updated | note |
| --- | --- | --- | --- | --- | --- |
| T01 design | work-architect | done | rounds/r1/01-design.md, design.md |  |  |
| Gate1 | 사용자 | done |  |  |  |
| T02 implement | work-implementer | done | rounds/r1/02-implementation.md |  |  |
| T03 test | work-tester | done | rounds/r1/03-tests.md |  |  |
| T04 regression | work-tester | skipped | rounds/r1/04-regression.md |  | 이 라운드는 리뷰 전에 설계 변경 |
| T05 review | work-reviewer | skipped | rounds/r1/05-review.md |  |  |
| Gate2 | orchestrator | skipped |  |  |  |

## r2 (시작 사유: r1 구현 중 ○○ 결정으로 설계 변경, decisions.md 항목 제목)

(같은 표)

## 마무리

| T06 integrate | orchestrator | pending | final.md, improvement-log.md |  |  |
```

- 라운드 표의 행은 한 라운드에서 일어난 것만 `done` 으로 두고, 건너뛴 단계는 `skipped` 와 사유를 적는다. 한 라운드 안에서 단계를 다시 하면(재작업) 해당 행의 note 에 횟수를 적는다.
- status 값: `pending` / `in_progress` / `done` / `blocked`(사유를 note 에 필수) / `skipped`. 각 단계 호출 직전에 `in_progress`, 직후에 결과를 반영해 갱신한다. 이때 `updated` 와 note 까지 채워 `in_progress` 행이 남지 않게 하고, `current` 줄도 함께 갱신한다. 승인·결정으로 상태가 바뀌면 산출물 안의 앞선 "보류·대기" 서술도 함께 고쳐 모순이 남지 않게 한다.
- 이전 라운드 폴더의 파일은 고치지 않는다. 바뀐 것은 새 라운드 파일에 쓴다.

## 라운드

**라운드는 설계 하나와 그 설계로 진행한 단계들의 묶음이다.** 다음 경우에 새 라운드를 시작한다.

- 사용자 결정이나 리뷰 결과로 설계 자체가 바뀔 때 (사용자가 "설계 바꾸자", "다시 설계" 라고 하거나, 결정이 승인된 설계와 맞지 않을 때)
- 구현·테스트 중 설계 가정이 틀린 것이 드러나 architect 가 다시 설계해야 할 때
- 이미 리뷰까지 끝났거나 마무리 전인 실행에 같은 주제의 요구가 추가될 때

시작 절차: ① `rounds/r{N+1}/` 을 만든다. ② `status.md` 에 라운드 표와 시작 사유(어떤 결정이나 요청 때문인지)를 추가한다. ③ architect(T01)를 `ROUND_DIR` 과 시작 사유와 함께 호출한다. architect 는 직전 라운드의 설계와 산출물을 읽고 '이전 라운드 대비 변경' 표가 있는 새 설계를 쓴다. ④ 새 `[승인]` 항목(`[승인] r{N+1} 설계(design.md, 날짜 기준)를 승인하시겠습니까?`)을 등록하고 Gate 1 을 받는다. 이전 라운드의 승인 항목은 그대로 둔다.

같은 라운드 안에서 설계가 사소하게 고쳐지는 정도(문구, 결정 하나의 반영으로 파일 목록이 그대로인 경우)는 새 라운드 없이 architect 를 다시 불러 `01-design.md` 와 `design.md` 를 고치고 같은 `[승인]` 항목을 다시 받는다. 판단이 애매하면 새 라운드로 한다.

## 다음 단계 정하기

단계는 고정된 순서로 흘러가지 않는다. 각 단계가 끝나거나 사용자가 결정을 내릴 때마다 orchestrator 가 현재 상태를 한두 문장으로 알리고 다음 단계를 정한다. 사용자가 직접 지정하면 그것을 따르고, 지정이 없으면 아래 기본값을 제안한다.

| 지금 상태 | 기본 제안 | 사용자가 고를 수 있는 다른 길 |
| --- | --- | --- |
| 설계(T01) 끝, 결정 항목 남음 | 결정 답을 기다림 | 설계 수정 요청 → 같은 라운드에서 architect 재호출 |
| 설계 승인(Gate 1) 완료 | 구현(T02) | 승인 설계로 코드 없이 멈춤 |
| 구현(T02) 끝 | 테스트(T03) | 코드를 보고 결정 → 설계 변경(새 라운드), 구현 수정(T02 재호출) |
| 테스트(T03) 통과 | 회귀(T04) | 회귀 skip 후 리뷰, 구현·설계로 되돌아가기 |
| 회귀(T04) 끝 | 리뷰(T05) | 설계로 되돌아가기 |
| 리뷰 pass (Gate 2) | 사용자에게 "마무리할지, 더 진행할지" 묻기 | 새 요구 → 새 라운드. 마무리 → T06 |
| 리뷰 fail (Gate 2) | 실패 유형별 라우팅 (Gate 2 절) | 결정 항목으로 방향 선택 |

사용자 표현을 단계로 옮기는 규칙은 아래와 같다. 재실행하는 단계와 그 뒤 단계의 행은 `pending` 으로 되돌리고 이유를 note 에 남긴다.

| 사용자 표현 | 처리 |
| --- | --- |
| "이어서" | `status.md` 의 `current` 에서 이어간다 |
| "설계 다시", "설계 바꾸자" | 새 라운드 시작 (위 '라운드' 절) |
| "구현부터 다시" | 현재 라운드의 T02 부터 |
| "리뷰만 다시" | 현재 라운드의 T05 (앞 산출물 재사용) |
| "테스트만 다시" | 현재 라운드의 T03 → T04 → T05 |
| "regression skip 으로 다시" | `regression_mode` 만 바꿔 T04 재실행 |
| "마무리", "끝" | T06 |
| "다른 대상 X" / 주제가 다른 새 요청 | 새 `RUN_DIR` 로 새 실행 (기존 실행 폴더는 그대로 둔다) |

## 한 라운드의 단계

| 단계 | 담당 | 입력 | 출력 (`ROUND_DIR` 기준) | 선행 | 완료 기준 |
| --- | --- | --- | --- | --- | --- |
| T00 | orchestrator | 사용자 요청 | `RUN_DIR` 의 `00-input.md`, `status.md` (실행당 한 번) | 없음 | 대상, 요약, regression_mode 정리 |
| T01 | work-architect | `00-input.md`, `decisions.md`, 프로젝트 지식, (r2 이상) 이전 라운드 산출물 | `01-design.md`, `design.md`, `RUN_DIR` 의 `decisions.md` | T00 | 브리프 완결, `design.md` 가 정본과 일치, 미확정 항목이 `decisions.md` 에 등록 |
| **Gate 1** | 사용자 | `design.md`, `decisions.md` | 승인 / 수정 | T01 | 이 라운드 설계에 대한 명시적 승인 표현 |
| T02 | work-implementer | `01-design.md` (해당 단계 절) | 코드 diff, `02-implementation.md` | Gate 1 | 브리프 항목 100% + lint/type pass |
| T03 | work-tester | `01`, `02` | 테스트 파일, `03-tests.md` | T02 | targeted 실행 완료 |
| T04 | work-tester | `00`, `03` | `04-regression.md` (+ `RUN_DIR` 의 baseline 제안) | T03 통과 | 전체 회귀 또는 skip 완료 |
| T05 | work-reviewer | `01`~`04` | `05-review.md` | T04 | 항목별 근거 있는 판정 |
| **Gate 2** | orchestrator | `05-review.md` | pass → 다음 단계 정하기 / fail → 재작업 | T05 | 재작업 라우팅 확정 |
| T06 | orchestrator | 모든 라운드 산출물 | `RUN_DIR` 의 `final.md`, `improvement-log.md` | 사용자의 마무리 요청 | 커밋 메시지 초안 + 남은 위험 |

선행은 기본 순서일 뿐이다. 이 라운드에서 건너뛴 단계는 `skipped` 로 둔다. 단, T02 는 이 라운드 설계의 Gate 1 승인 없이 시작하지 않는다.

## 에이전트 호출 규약

`Agent` 도구를 `subagent_type` = 해당 에이전트 이름으로 호출한다. 프롬프트에는 아래를 모두 넣는다. 에이전트는 이 대화를 보지 못한다.

```
TARGET: {TARGET}
TARGET_SLUG: {TARGET_SLUG}
RUN_DIR: {RUN_DIR}
ROUND_DIR: {ROUND_DIR}      (경로는 `RUN_DIR` 기준 상대가 아닌 전체 경로)
라운드 시작 사유: {r2 이상의 T01 일 때만}
단계: {T01 | T02 | T03 | T04 | T05}
읽을 파일: {입력 파일 경로 목록}
쓸 파일: {출력 파일 경로}
regression_mode: {full | skip}      (tester 만)
제약: {사용자가 준 제약, 재작업이면 05-review.md 의 지시}
반환: 에이전트 파일의 '반환 형식' 으로 10줄 이내
```

`읽을 파일` 에 `01-design.md` 를 넣을 때 설계에 '단계별 읽기 범위' 표가 있으면 해당 단계의 절(공통 절 포함)만 읽도록 프롬프트에 적는다.

호출 후:

1. 쓸 파일이 실제로 생겼는지 확인한다. 없으면 `blocked` 로 기록하고 사용자에게 보고한다.
2. 반환값이 `blocked` 이거나 질문이 있으면 `status.md` 에 사유를 적고, 반환문을 그대로 붙이지 않고 배경·선택지·권장안·결과를 풀어 써서 `decisions.md` 에 `[결정]` 항목으로 등록한 뒤 채팅에는 등록 안내만 한다. 브리프 모순은 architect 를 다시 호출한다.
   - 에이전트가 `blocked` 가 아니라 "결정 필요"(결정을 받으면 이어갈 수 있는 질문)를 돌려주면 같은 방식으로 `decisions.md` 에 등록하거나, 설계 범위 안이면 직접 정해 같은 단계를 다시 호출한다. 이 재호출은 Gate 2 의 재작업 횟수에 세지 않고, 무슨 결정을 했는지 `status.md` note 에 남긴다.
3. 단계 결과는 무엇이 끝났고 무엇을 확인했으며 다음에 무엇을 하는지를 완전한 문장으로 풀어 보고하고, `status.md` 를 갱신한 뒤 다음 단계로 간다. 에이전트 반환문을 그대로 옮기지 않는다.

## Gate

### Gate 1 (설계 승인)

라운드마다 한 번 받는다. 이 라운드의 설계가 승인되기 전에는 이 라운드의 T02 로 가지 않는다.

1. `decisions.md` 의 `[ ]` 항목이 몇 건인지 알린다.
2. `design.md`(읽기용 요약)가 있고 `01-design.md` 와 맞는지 확인한다. 없거나 어긋나면 architect 를 다시 불러 새로 쓰게 한다. 맞으면 `decisions.md` 끝에 `[승인] r{N} 설계(design.md, {날짜} 기준)를 승인하시겠습니까?` 항목을 등록하고, 채팅에는 `design.md` 의 핵심을 풀어 쓴 짧은 안내와 "`decisions.md` 에서 답해 주세요" 만 쓴다. 이 항목의 `->` 줄에 승인 표현이 없으면 T02 로 가지 않는다. 채팅으로 "승인"이라고 답하면 `->` 줄에 옮겨 적고 `[x]` 로 바꾼다.
3. 사용자가 `decisions.md` 에 단 질문(`  ->`)에 Claude 답(`  - `)이 없으면 먼저 답한다. 사용자 답이 달린 항목은 해결 여부를 판단해 `[x]` / `[ ]` 를 갱신한다 (`[x]` = 해결됨, 판단은 Claude).
4. 결정이 설계를 바꾸면 architect 를 다시 호출한다.
5. 요청이 바뀌거나 결정으로 설계가 바뀌면 `00-input.md` 에 변경 사실을 한 줄 남기고 처리를 고른다.
   - 승인 전(아직 구현 전): 같은 라운드에서 architect 를 다시 호출해 `01-design.md` 와 `design.md` 를 새 기준으로 쓰게 하고 `[승인]` 항목을 새로 받는다. 기존 항목에는 "요청 변경으로 무효" 를 적어 `[ ]` 로 둔다. 폐기된 설계 서술이 남지 않게 한다.
   - 구현이 시작된 뒤(이 라운드의 T02 이후): 새 라운드를 시작한다. 이전 라운드의 승인 항목과 산출물은 그대로 남긴다.

### Gate 2 (리뷰 판정)

- **pass** → 마무리로 바로 가지 않는다. 결과를 알리고 "마무리할지, 더 진행할지" 를 묻는다 ('다음 단계 정하기' 표).
- **fail** → 실패 유형으로 라우팅한다.

| 유형 | 재작업 | 이후 |
| --- | --- | --- |
| 코드 이슈, 회귀 | implementer (T02) | T03 → T04 → T05 |
| 테스트 이슈 | tester (T03) | T04 → T05 |
| 브리프 애매, 설계 변경이 필요한 지적 | `decisions.md` 에 `[결정]` 항목으로 확인 후 설계 변경이 필요하면 새 라운드의 architect (T01) | 새 라운드의 Gate 1 부터 |

- 같은 라운드 안의 재작업은 **대상별 최대 1회**. 새 라운드가 시작되면 횟수는 처음부터 센다. 같은 대상이 같은 라운드에서 두 번째로 fail 이거나, 새 라운드에서도 같은 지적이 되풀이되면 현재 상태, 실패 근거, 선택지를 `decisions.md` 에 `[결정]` 항목으로 등록하고 답을 받는다. 리뷰어의 "사용자 재확인 요청"도 같은 방식으로 등록한다.
- targeted 테스트가 실패하면 T04 를 건너뛰고(`skipped`) T05 로 보내 실패 분류를 받는다.
- 회귀 skip 인데 위험 경고가 있으면 `decisions.md` 에 `[결정]` 항목을 등록하고, 사용자 답 없이 확정하지 않는다.

## T06 마무리

사용자가 마무리를 요청(또는 Gate 2 pass 뒤 "마무리" 로 답)했을 때만 한다. 중간 라운드에서는 하지 않는다. 마무리 시점의 코드와 마지막 라운드의 리뷰를 기준으로 쓰되, 라운드별 요지(어떤 결정으로 설계가 바뀌었는지)를 `final.md` 에 한 표로 남긴다.

- `final.md`: 요청 요약, 라운드별 요지 표, 변경 파일 목록(전체 라운드 합산), 테스트·회귀 결과, 남은 위험, **커밋 메시지 초안**(`.claude/rules/commit.md` 형식: 제목 + 본문 한두 줄, 결과물만), 프로젝트 규칙 문서의 '배포 노트 항목' 중 해당 사항, **커밋이 필요한 저장소**(코드 저장소의 변경, `knowledge/` 의 `runs/` · baseline · 승인된 문서 변경). `baseline-proposal/` 이 있으면 `decisions.md` 에 "baseline 을 `knowledge/baselines/` 로 옮기겠습니까?" `[승인]` 항목을 등록하고(제안 내용의 노드 수와 실패 건수를 풀어 쓴다), `final.md` 에는 그 항목이 남은 일이라고 적는다. 승인되면 옮기고 `final.md` 의 낡은 대기 서술을 고친다.
- `improvement-log.md`: 프로젝트 지식 문서 갱신 후보(모든 라운드 `02-implementation.md` 의 '지식 문서 반영 후보' 포함), 하네스 개선 아이디어, 이번 실행의 특이점. 문서 반영은 후보로만 남긴다. 사실 갱신은 사용자가 커밋을 요청할 때 `commit` 스킬이 반영하고, 의미 판단 후보는 사용자 승인을 받아 따로 한다.
- 커밋·푸시·PR·배포는 하지 않는다. 커밋은 사용자가 요청할 때 `commit.md` 에 따라 한다.

## 간단 경로 (light)

동작을 바꾸지 않는 작은 수정에 설계 브리프·설계 승인·리뷰까지 돌리는 것은 과하다. 아래 조건을 **모두** 만족하면 설계와 리뷰를 생략하고, 구현과 테스트·회귀는 그대로 한다. 직접 편집하지 않는다는 원칙은 같다.

**조건:** ① 동작을 바꾸지 않는 수정(죽은 코드 삭제, 문구·docstring, 이름 변경, 포맷) ② 한 파일 안에서 끝나고 바뀌는 줄이 20줄 안팎 이하 ③ 마이그레이션, 외부 계약(API 형식, 다른 서비스와 맞물린 값), 공개 인터페이스를 건드리지 않음. 파일이 회귀 위험 신호 경로여도 변경의 성격이 조건에 맞으면 가능하다. 하나라도 애매하면 전체 경로로 간다.

**판정과 알림:** 진입 확인 뒤 실행 폴더를 만들기 전에 orchestrator 가 조건을 확인한다. 만족하면 채팅으로 근거와 함께 "간단 경로로 처리합니다. 전체 경로를 원하시면 말씀해 주세요" 라고 알리고 진행한다 (`user-communication.md` 문체). 사용자가 전체 경로를 원하면 그대로 따른다.

**진행:**
1. `00-input.md` 에 요청, 변경 대상 파일과 범위, 동작이 바뀌지 않는다는 근거를 쓰고 `status.md` 에 `path: light` 로 기록한다. 이 경로는 라운드 없이 `RUN_DIR` 에 단계 표 하나만 둔다. 이 요청 자체가 승인이므로 T01·Gate 1·T05·Gate 2 행은 `skipped`(note: light) 로 둔다.
2. implementer(T02)를 호출한다. 프롬프트에 "설계 브리프는 없다. `00-input.md` 의 변경 내용이 브리프다" 라고 적는다.
3. tester(T03·T04)를 호출한다. targeted 테스트와 전체 회귀는 전체 경로와 같다. 최초 baseline 제안이 생기면 `[승인]` 항목 절차를 따른다.
4. orchestrator 가 변경 내용(`git diff`)을 요청과 대조한다: 요청한 변경만 있는지, 한 파일이고 20줄 안팎 이하인지, 테스트·회귀 결과가 통과인지.
5. `light.md` 를 쓴다: 요청, 바뀐 파일과 줄, 테스트·회귀 결과, 4번 확인 결과, 커밋 메시지 초안(`commit.md` 형식), 커밋이 필요한 저장소. `final.md`, `improvement-log.md` 는 만들지 않는다. 지식 문서 반영 후보가 생겼으면 `light.md` 에 적는다.

**전체 경로로 올리는 경우:** 구현 중 조건을 벗어나는 것이 드러나거나(동작이 바뀜, 파일이 늘어남, 줄 수 초과) 테스트·회귀가 실패하면 멈춘다. 왜 올리는지를 풀어서 알리고, `status.md` 의 `path` 를 `full` 로 바꾸고 note 에 사유를 남긴 뒤 `rounds/r1/` 을 만들어 T01(architect)부터 전체 경로로 진행한다. 기존 변경은 설계에 반영시킨다.

## 하지 않는 일

- 외부 push, PR 생성, 배포.
- 승인 없는 baseline 변경, 승인 없는 코드 커밋.
- 사용자 승인 없이 `knowledge/docs/` 나 하네스 파일(`.claude/agents`, `.claude/skills`, `.claude/rules`, `.claude/docs`)을 수정하기. 실행 결과는 `RUN_DIR` 과 baseline 에만 쓴다.
- 서브에이전트 대신 직접 코드를 고치기 (메인 대화에서는 조율만 한다).
- 사용자 확인 없이 라운드를 건너뛰거나 이전 라운드 산출물을 고치기.
- 도구가 없다는 이유로 방식을 몰래 바꾸기. 바꿔야 하면 사용자에게 보고하고 `status.md` 의 `mode` 에 반영한다.

## 확장 자리 (지금은 만들지 않음)

읽기 전용 검증자 `work-ruler` 를 T02 와 동시에 `Agent` 도구 백그라운드로 호출해 규약 위반을 `RUN_DIR` 의 파일로 쓰게 할 수 있다. 쓰기 충돌이 없는 읽기 전용 역할만 병렬로 둔다. 기계가 판정할 수 있는 규칙은 hook 으로 걸고 판단이 필요한 규칙만 ruler 가 맡는다.
