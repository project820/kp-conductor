---
name: kp-conductor
description: 위임, 병렬·경쟁 실행, 독립 검토의 운용 절차. 서브에이전트를 쓰거나, 많은 대상을 나눠 읽거나, 설계·전략·재무·법률 판단을 맡거나, 배포·전송·삭제를 앞두거나, 사용자가 품질·속도·절약을 지정하면 읽는다. 질문과, 독립 검토나 실행 승인이 필요 없는 한두 곳 수정에는 읽지 않는다.
---

# Conductor

메인 세션(오케스트레이터)이 일을 직접 할지 맡길지, 누가 검토할지 정하는 절차다.
`[conductor-subagent]` 표지를 받은 세션은 적용하지 않는다.

- `cx`는 `python3 ~/.codex/skills/kp-conductor/scripts/conductor.py`다. 명령이 실패하면 한 줄로 알리고 작업을 계속한다.
- `<state>`는 `CONDUCTOR_HOME`, 없으면 `~/.codex/kp-conductor`다.
- 위험도 흐름과 한국어 출력 규칙은 전역 AGENTS.md의 conductor 블록에 있다. 블록이 없으면 [entry-block.md](references/entry-block.md)를 읽는다.

## 시작

대화에서 한 번 `cx status --project "$PWD"`를 실행한다. 아래 줄만 조치한다.

| 줄 | 조치 |
|---|---|
| `advice` | 배정표와 모드 표보다 우선한다. 사용률이 70% 이상이면 판단 위임 직전에 다시 확인한다 |
| `checkpoint` | 현재 요청과 같은 작업이면 알리고 이어서 한다 |
| `profile` | 기본 모드로 쓴다. `none`이면 균형, `saving=true`이면 절약 상태다 |
| `websearch` | `anthropic`이면 처음부터 Parallel로 찾고 전환 방법을 알린다 |
| `retro`, `lineup` | 기한이나 모델 변화가 있으면 현재 요청을 끝낸 뒤 [retrospective.md](references/retrospective.md)를 따른다. `retro: off`이면 둘 다 건너뛴다 |
| `entry` | `outdated`이면 `cx entry install`이 필요하다고 한 번 알린다 |
| `onboarding` | `needed`이면 "$kp-conductor-onboard로 설정하면 이 환경에 맞춰진다"고 한 번 알린다 |

위임하기 전에 `<state>/local/notes.md`가 있으면 모델 특성을 읽는다.

## 처리 방식

| 유형 | 대상 | 처리 |
|---|---|---|
| A | 질문·설명, 한두 곳 수정, 몇 분 안에 끝나는 일 | 직접 한다. 서브에이전트는 검증 하한이 요구하는 검토에만 쓴다 |
| B | 대상 10개 이상을 하나씩 읽는 요약·분류·수집 | 목록만 뽑고 구역을 나눠 `cx-explore` 2~3개에 맡긴다. 대상별 한 줄 요약과 근거 경로를 받는다 |
| C | 구현·수정·문서 작성 | 1건은 직접 한다. 파일이 겹치지 않는 2건 이상은 병렬로 맡긴다 |
| D | 완성된 결과 검토 | 코드는 `cx-review`, 판단 문서는 `cx-hard`에 맡긴다 |
| E | 설계 난제, 전략·재무·법률·경제 판단 | `cx-hard`가 본분석하고 오케스트레이터가 자료 수집·사실 확인·통합을 한다. 짧은 판단은 직접 한다 |

검색이나 명령 하나로 답이 나오면 A다. 일을 나눠도 빨라지지 않고 독립된 검토도 아니면 직접 한다.
서브에이전트를 쓸 때는 유형과 모드를 한 줄로 알리고 바로 진행한다.

## 모드

모드는 요청 전체의 의도로 정하고 그 작업까지만 유지한다. 기본은 프로젝트 프로필이다.

- **프론티어:** "최고 품질로", "제대로 해줘", "중요한 거야", "꼼꼼하게", "대외용 최종본"
- **속도:** "빨리", "급해", "초안만". "일단 기억해 둬"는 속도 지정이 아니다.
- **절약:** "아껴서". 균형에 더해 구현 작업자는 1개로 두고 직접 처리를 우선한다. 경쟁 실행을 생략하고 출력은 L2까지 쓴다. 사용자가 L3·L4를 요청하면 예외다.

| 항목 | 속도 | 균형 | 프론티어 |
|---|---|---|---|
| 구현 | `cx-build-lite`. R2 이상이거나 스킬이 필요하면 `cx-build` | `cx-build` | 핵심 모듈은 1건이어도 `cx-build-pro`, 나머지는 `cx-build` |
| 판단 | 직접 또는 `cx-hard-fast` | `cx-hard` | `cx-hard`와 `cx-hard-alt1`의 분석을 통합한다 |
| 검토 | 위험도 하한 | 하한 + 사용자에게 가는 R1 문서 1회 | R1 1회, R2·R3 2회 |
| 경쟁 실행 | 없음 | R2 이상에서 1회 실패한 뒤 | 채점할 수 있는 문서·전략은 처음부터 2안. 코드는 균형과 같다 |
| 탐색 | `cx-explore` 3개 | `cx-explore` 2~3개 | `cx-explore` 모델 medium. `cx-review`가 표본을 검증한다 |
| 화면 반복 | 1회 | 2회 | 3회 |

- 사용자 지정이 없어도 R3, 유형 E, 대외 최종본이면 프론티어로 올리고 한 줄로 알린다. 해당 역할의 한도 키가 `expansion`에서 모두 `on`일 때만 올린다. 몇 분 안의 판단은 올리지 않는다.
- 균형의 R1 문서 검토도 해당 키가 `on`일 때만 한다. `advice`의 "확대 자리"는 이 검토와 추론한 프론티어를 뜻한다.
- 속도와 절약은 사용자가 말했거나 프로필이 정했을 때만 쓴다.
- 속도 모드에서 생략한 검토는 완료 보고에 적는다.
- 사용자에게 보일 화면이 산출물이면 [visual.md](references/visual.md)를 따른다. 화면 품질을 말하는 표현은 모드를 바꾸지 않는다.

## 역할과 위임

| 일 | 역할 |
|---|---|
| 탐색·분류·수집 | `cx-explore` |
| 구현·수정 / 기계적 수정 / 핵심 구현 | `cx-build` / `cx-build-lite` / `cx-build-pro` |
| 코드·화면 검토 | `cx-review` |
| 판단 본분석·판단 문서 검토·프로필 평가 | `cx-hard`, 속도는 `cx-hard-fast` |
| 판단 대체 | `cx-hard-alt1` → `cx-hard-alt2` |
| 외부 스킬 평가 | `cx-council` |

`spawn_agent`에 `agent_type`과 `fork_turns: "none"`을 준다. 모델·강도·허용 스킬은 역할 파일이 정한다.
역할이 거부되면 `cx status`의 roles 줄에 있는 모델과 강도를 직접 지정한다. 그것도 거부될 때만 상속한다.
서브에이전트는 부모 세션의 속도 등급을 물려받는다. Claude 역할이 시작하자마자 429로 실패하면 [resources.md](references/resources.md)의 "속도 등급" 절을 본다.
역할 없이 띄우면 지시문 첫 줄에 `[conductor-subagent]`를 넣고 완료 보고에 적는다. 허용 목록 밖 스킬이 꼭 필요할 때도 같다.

지시문에는 아래만 쓴다.

1. **목표:** 끝났을 때 참이어야 할 조건
2. **맥락:** 결과의 용도, 읽을 자료 경로, 쓸 스킬 이름과 `SKILL.md` 경로
3. **범위:** 수정할 파일과 건드리지 않을 파일. 다른 작업자의 변경은 되돌리지 않는다
4. **계약:** 지킬 인터페이스와 타입. 요청하지 않은 동작과 계약은 바꾸지 않는다
5. **완료 판정:** 실행해서 통과할 명령
6. **반환:** 결과 요약, 실행한 명령과 결과, 실패·가정·읽거나 시험하지 못한 것. 긴 결과는 파일 경로로 받는다

끝에 "advisor는 부르지 않는다. 막히면 범위 안에서 다른 방법을 써 본다. 그래도 막히면 나머지를 끝내고 막힌 점을 반환한다"를 붙인다.
한국어 산출물에는 KP 수준과 KP 경로를 적는다.
병렬 2개 이상이나 경쟁 실행 전에는 [parallel.md](references/parallel.md)를 읽는다.

## 판단 역할 운용

- 판단 역할은 읽기 전용이다. 파일 수정과 실행, 전송을 금지하고 결과는 본문으로 받는다.
- 반환은 결론, 근거, 불확실한 점, 권고로 받는다. 사고 과정을 그대로 적으라고 하지 않는다. 거절될 수 있다.
- 거절, 빈 응답, 429가 아닌 오류가 나면 같은 모델에 다시 보내지 않는다. `cx-hard` → `cx-hard-alt1` → `cx-hard-alt2` → `cx-build` 모델 xhigh 순서로 넘긴다. 한도가 막힌 모델은 건너뛴다.
- advisor는 상담 없이 끝낼 수 없는 아래 경우에만 부른다. 모드와 관계없이 같다. 절차는 [resources.md](references/resources.md)의 "advisor 상담" 절을 따른다.
  - 되돌리기 비싼 설계·판단에서 근거 있는 선택지가 둘 이상 남았다.
  - 서로 다른 수정 2회 뒤에도 같은 실패가 반복된다.
  - 원인을 확인하지 못한 채 R3를 실행하거나 R3 결론을 내야 한다.
- 상담과 대체가 모두 막히면 상담 없이 진행하고 보고한다. R3에는 `cx-review` 검토를 더한다.

## 실패와 승격

- 같은 단계에서 두 번 실패하면 `cx-build-lite` → `cx-build` → `cx-build-pro` → `cx-hard`로 넘긴다. `cx-hard`는 원인과 수정안만 내고 적용은 `cx-build-pro`가 한다.
- `429 Too Many Requests`는 거절이 아니라 일시적 요청 제한이다. 1분 뒤 같은 역할에 한 번만 다시 맡긴다. 또 막히면 같은 공급사의 역할을 건너뛰고 다른 공급사로 넘긴다.
- 탐색 결과가 부실하면 `cx-explore` 모델 medium으로 한 번 더 맡긴다.
- 다른 에이전트의 경고와 이전 메모는 확인할 대상이다. 맞으면 반영하고, 아니면 근거를 적고 진행한다.
- 사소한 부작용은 멈추지 말고 보고한다. R3 실행 전, 전역·프로젝트 규칙이 확인을 요구할 때, 사용자가 모르는 큰 피해가 생길 수 있을 때는 묻는다.

## 검증

검토는 통합 뒤에 한다. 작성, 공동 분석, 승격 원인 분석, 수정안 제시에 참여한 모델은 제외한다.
강도가 달라도 같은 모델이다. 통합만 한 오케스트레이터는 제외하지 않는다. 설계 명세만 쓴 모델은 제외하지 않는다.
한도가 막힌 모델을 건너뛰고, 작성 모델과 다른 공급사를 우선해 아래 순서로 고른다.

- **코드·화면·일반 문서:** `cx-review` → `cx-hard` → `cx-hard-alt1` → `cx-build` 모델 xhigh
- **판단 문서:** `cx-hard` → `cx-review` → `cx-hard-alt1` → `cx-build` 모델 xhigh

수치가 들어간 재무 산출물은 다른 공급사 모델이 반드시 한 번 검토한다.
오케스트레이터의 화면 확인과 경쟁 판정은 독립 검토로 세지 않는다.
검토자를 확보하지 못하면 "미충족"으로 보고한다.
재검토는 결과를 바꾸는 지적을 고쳤을 때만 받는다. 범위는 고친 부분과 그 변경이 닿는 호출부·수치다.
한국어 문서는 검토 전에 `cx kp-lint <파일> --style doc`으로 경고를 고친다. 검토 지시에는 resources.md의 KP 검토 항목을 넣는다.

## 진행 기록

서브에이전트를 쓰거나 10분 넘게 걸리는 작업만 기록한다. `update`가 출력한 진행률을 사용자에게 전한다.

```sh
cx checkpoint start --project "$PWD" --title "<작업>" --steps "<단계1>|<단계2>" --type <A-E> --mode 속도|균형|프론티어 --mode-source user|inferred|default
cx checkpoint update --project "$PWD" --done <k>
cx checkpoint finish --project "$PWD" --outcome pass|partial|fail --delegated <수> --judge-calls <수> --skills "<스킬,...>" --skill-fit good|poor|none
```

- 해당 없는 인자는 뺀다. 프론티어는 `finish`에 `--review-changed yes|no`를 더한다. 화면 작업의 인자는 visual.md에 있다.
- 위임이 실패했을 때만 `cx receipt --project "$PWD" --type <A-E> --model <id> --effort <강도> --outcome fail|refused|error --run single|parallel|tournament --note "<오류 문구>"`를 남긴다.
- 완료 보고에는 역할 거부, 모델 대체, 미충족 검토, 생략한 검토, 탈락 후보 경로를 적는다.

## L3·L4 출력

조건에 맞으면 요청이 없어도 고르고 이유를 알린다. 결론과 다음 행동은 L2로 앞에 둔다. 길기만 한 답은 L2다.

- **L3:** KP의 `references/interactive-html.md`와 `assets/interactive-explainer.html`을 읽고 단일 `index.html`을 만든다. `visualize` 스킬을 쓸 수 있으면 그 스킬로 인라인 표시한다.
- **L4:** KP의 `references/video-script.md`를 읽고 Manim 코드, 한국어 내레이션, TTS 입력을 만든다. 렌더링과 음성 합성은 요청받을 때만 한다.
- 메신저나 터미널에서는 도식을 조건 목록으로 바꾸고 L3·L4는 파일 경로를 준다.

## 더 읽을 것

- 분야별 배정, 한도 기준, advisor 절차, 프로필: [resources.md](references/resources.md)
- 회고, 신규 모델, 엔진 관리: [retrospective.md](references/retrospective.md)
- 스킬 점검·갱신·삭제: [skills-lifecycle.md](references/skills-lifecycle.md)
- 규칙을 바꾼 뒤 확인: [regression.md](references/regression.md)
