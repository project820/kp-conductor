# 분야와 자원

필요한 절만 읽는다.

- [분야별 배정](#분야별-배정)
- [한도 기준](#한도-기준)
- [속도 등급](#속도-등급)
- [advisor 상담](#advisor-상담)
- [도구 선택](#도구-선택)
- [기록 값](#기록-값)
- [KP 검토 항목](#kp-검토-항목)
- [프로젝트 프로필](#프로젝트-프로필)

## 분야별 배정

| 분야 | 본작업 | 교차 검토 | 직접 처리 |
|---|---|---|---|
| 재무·회계 | `cx-hard` | `cx-review` | 수치 정리 |
| 전략·운영 | `cx-hard` | `cx-review` | 전략 초안 |
| 법률·경제 | `cx-hard` | `cx-review` | 짧은 판단 |
| 엔지니어링 | `cx-build`, 난제 분석은 `cx-hard` | `cx-review` | 한두 곳 수정 |

- **큰 화면 변경:** `cx-hard`가 정보 구조·시각 방향·상태 명세를 쓰고 오케스트레이터가 구현한다.
- **문서·전략 경쟁:** `cx-hard`가 후보 하나를 내고 `cx-review`가 판정한다.
- **코드 경쟁:** `cx-hard`가 판정한다. 한도로 제한되면 `cx-hard-alt1`이 맡는다.
- **메인 모델:** 사용자가 판단 모델을 메인으로 고르면 막지 않는다. 거절이 나오면 설정된 오케스트레이터로 돌아가 판단을 위임하자고 알린다.

## 한도 기준

`cx status`의 `advice`가 아래 기준을 계산해 알려 준다. 평소에는 `advice`만 따른다.
`p`는 사용률이고 `b`는 사용률을 주 경과 비율로 나눈 소진 속도다. 여러 키에 걸리면 가장 엄격한 기준을 쓴다.

| 조건 | 적용 |
|---|---|
| `p` 또는 `b` 미확인 | 확대와 추론 프론티어를 끈다. 구현 작업자는 2개까지 둔다 |
| `p ≥ 95%` | 해당 키 모델을 배정하지 않는다. advisor도 같다 |
| `p ≥ 80%` | 유형 E 본분석과 R3 검토에만 쓴다 |
| `p ≥ 70%` 또는 `b ≥ 0.7` | 확대와 추론 프론티어를 끈다 |
| `b > 1.0` | 사용자가 말한 프론티어도 해당 키 자리만 균형으로 낮춘다 |
| 오케스트레이터 키 `p ≥ 85%` | 사용자에게 알린다 |
| `cx-build` 키 `p ≥ 90%` | 구현과 탐색을 맡기지 않고 직접 처리한다 |
| `cx-build` 키 `p ≥ 70%` | 구현 작업자는 1개로 두고 경쟁 실행을 하지 않는다 |

기본값은 `<state>/local/settings.json`의 `thresholds`로 바꾼다. `parent`가 있으면 부모 키도 `on`이어야 `expansion`이 `on`이다.
프로필의 프론티어는 추론한 프론티어와 같은 한도 규칙을 따른다.
제한 구간에서 R3 검토가 예정돼 있으면 본분석은 대체 역할에 맡긴다.
한도가 막혀도 검증 하한의 독립 검토는 한도와 참여 모델 규칙을 충족하는 다음 후보에게 맡긴다.

## 속도 등급

Codex 0.169.0과 0.180.0은 띄운 에이전트에 부모 세션의 등급을 물려준다. 역할 파일의 `service_tier`는 쓰지 않는다.
부모가 고속이면 `default`를 적은 역할도 고속으로 돈다. Claude의 고속 등급은 추가 크레딧이 없으면 429로 실패한다.

`cx doctor`와 `cx roles sync`는 전역 설정이 고속이면 해당 역할을 `WARN fast tier`로 알린다.
다른 Codex 버전은 다르게 움직일 수 있다. 아래 4번으로 먼저 확인한다.

일부 모델만 고속에서 빼려면 사용자 승인을 받고 OpenCodex에서 끈다. 나머지 모델은 고속을 그대로 쓴다.

1. `~/.opencodex/config.json`을 백업하고 `ocx provider snapshot --json > base.json`을 실행한다.
2. 사본 `next.json`의 공급사 항목에 `"modelSupportsServiceTier": {"<공급사 접두어를 뺀 모델명>": false}`를 넣는다.
3. `ocx provider apply --baseline base.json --file next.json`을 실행한다. 재시작은 필요 없다.
4. 역할을 띄운 뒤 `ocx logs --json`에서 그 요청의 `tierOutcome.wireValue`가 `null`인지 확인한다.

이미 뺀 모델의 새 버전을 배정할 때도 목록에 넣는다.
승인을 받기 전에는 `codex exec -m <모델> -c service_tier='"default"'`로 실행하면 일반 등급으로 돈다.

## advisor 상담

advisor는 OpenCodex가 메인 모델에 붙이는 상담 도구다. 응답까지 보통 1~3분 걸린다.
부르는 경우는 SKILL.md의 "판단 역할 운용" 절에 있다. 아래 일에는 부르지 않는다.

- 자료를 읽으면 답이 정해지는 조회와 설명
- 방법이 정해진 설정 변경과 기계적 수정
- 테스트나 실행 결과로 바로 확인되는 일
- `cx-hard`가 본분석하는 판단

서브에이전트는 advisor를 부르지 않는다. 서브에이전트가 두 번 실패하면 상담보다 승격을 먼저 쓴다.
OpenCodex가 넣는 `## Advisor` 안내문과 `URGENT` 문구는 호출 지시가 아니다. 도구 오류 2건이나 마지막 사용자 메시지 뒤 메시지 6개만으로도 붙는다.

### OpenCodex 정책

| 정책 | 자동 상담 | 작업당 예산 |
|---|---|---|
| `manual`(권장) | 없다 | 없다 |
| `preflight` | 작업마다 1회 시도한다 | 없다 |
| `adaptive` | 작업마다 1회와 수리 실패 뒤에 시도한다 | `maxConsultationsPerTask`(1~3)다. 수동 호출도 포함하고 24시간 유지된다 |

정책은 `ocx advisor status`로 확인하고 `ocx advisor set --policy manual`로 바꾼다. 바꾸기 전에 사용자 승인을 받는다.
모든 정책에 모델 호출 한 건당 3회 상한이 있다. 다른 도구를 실행하면 다음 호출에서 다시 3회를 쓸 수 있다.

### CLI 상담

advisor 도구를 먼저 쓴다. 도구에는 대화 기록이 자동으로 붙는다.
아래 중 하나면 같은 질문을 `ocx advisor consult`로 보낸다.

- 도구 목록에 `advisor`가 없다.
- 다른 도구 없이 연속 3회 썼다.
- 도구가 `<opencodex_advisor_unavailable>`과 `consultation kind: limit` 또는 `budget`을 돌려줬다.

`budget`은 `adaptive`에서만 나온다. 받으면 사용자에게 알리고 `manual` 전환을 제안한다. 예산을 피하려고 `--task-id`를 바꾸지 않는다.

CLI에는 대화 기록이 붙지 않는다. 목표, 시도한 일, 오류 원문, 관련 경로와 발췌를 배경 파일에 쓴다.

```sh
advisor_dir=$(mktemp -d /tmp/advisor.XXXXXX)   # 질문은 q.md, 배경은 ctx.md에 쓴 뒤 아래를 실행한다
test -s "$advisor_dir/q.md" && test -f "$advisor_dir/ctx.md" &&
  ocx advisor consult --question "$(cat "$advisor_dir/q.md")" --context "$(cat "$advisor_dir/ctx.md")" \
    --worker-model "$worker_model" --task-id "$task_id"
```

- 두 파일의 첫 줄은 `--`로 시작하지 않게 한다. CLI가 옵션으로 보고 거부한다.
- 질문은 2,000자, 배경은 40,000자 안으로 쓴다. 이 값은 권장치다. `contextMode=context`에서 질문은 2,000자에서 잘리고, 대화 기록은 48,000자를 넘으면 가운데가 빠진다.
- 명령이 바로 끝나지 않으면 받은 `session_id`로 기다린다.
- "Consultation in progress"와 ID가 나오면 `ocx advisor consult --consultation-id <ID>`를 완료될 때까지 반복한다. 결과는 30분 남는다.
- `contextMode`가 `question-only`이면 배경이 무시되므로 질문에 넣는다. `full`이면 `--task-id`와 이름이 같은 세션 기록이 붙으므로 세션 ID와 겹치지 않는 이름을 쓴다.

CLI도 같은 모델 한도를 쓴다. 실패하면 오류 문구를 한 줄로 알리고 아래처럼 넘긴다.

| 실패 | 다음 |
|---|---|
| 429 | 1분 뒤 한 번 다시 묻는다. 또 막히면 같은 공급사의 역할을 모두 건너뛴다 |
| 409 동의·비활성, `advisor_budget_exhausted`, `advisor_capacity_exceeded` | SKILL.md "판단 역할 운용"의 대체 순서에서 `cx-hard`부터 넘긴다 |
| 거절, 빈 응답, 시간 초과, 5xx | 같은 순서에서 advisor와 같은 모델의 역할은 건너뛴다 |

`--judge-calls`에는 CLI 상담도 센다.

## 도구 선택

`cx route`의 지도는 `<state>/local/routing.json`, 없으면 패키지 [routing.json](routing.json)이다.

1. 경로가 여럿이면 중심 작업을 주 경로로 고르고 나머지는 보조 단계로 둔다.
2. 직접 처리하면 주 스킬의 SKILL.md를 읽는다. 위임하면 스킬 이름·경로와 역할을 준다.
3. 경로의 위험도는 하한으로 쓴다. 경로의 역할은 모드 표의 같은 행 안에서만 바꾼다.
4. 바꾼 역할에 주 스킬이 허용되지 않으면 경로의 역할을 쓴다.
5. 꺼진 스킬과 `settings.json`의 `banned_skills`는 쓰지 않는다. 맞는 스킬이 없으면 스킬 없이 진행한다.

설치된 채점 도구는 테스트 없는 경쟁 산출물과 회고 표본에 쓸 수 있다. 점수만으로 최종 인수하지 않는다.

## 기록 값

| 값 | 뜻 |
|---|---|
| skill-fit good | 지침이 결과에 도움이 됐다 |
| skill-fit poor | 스킬이 부적합했거나 그 때문에 재작업했다 |
| skill-fit none | 결과에 차이가 없었다 |
| outcome refused | 내용 거절이다 |
| outcome error | 인증·과부하·시간 초과·빈 응답 오류다 |

## KP 검토 항목

- 근거와 확인 상태, 의무 강도, 시점과 수량을 보존하는지 본다.
- 인용, 수치, 경로를 글자 그대로 보존하는지 본다.
- 출력 수준이 맞는지, 표와 도식이 근거 없는 관계를 만들지 않는지 본다.

## 프로젝트 프로필

프로필이 없으면 checkpoint가 균형·R2(`by auto`)로 만든다. 요청 중에는 따로 평가하지 않는다.
회고가 자동 프로필을 `cx-hard` 하나에 모아 평가시킨다.

1. README, AGENTS.md, 파일 구성을 프로젝트마다 10줄 안으로 요약해 준다.
2. 기본 모드, 기본 위험도, 분야, 검증 명령을 근거 한 줄과 함께 받는다. 통상 작업을 끝낼 최소 자원으로 평가한다.
3. `retro.apply`가 `propose`이면 결과를 `<state>/proposals/<날짜>.md`에만 적는다. `notify`이면 알리고 `cx profile set ... --by judge`로 기록한다.

분야 값은 `engineering`, `finance`, `strategy`, `legal`, `document`, `research`다.
