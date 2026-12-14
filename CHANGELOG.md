# 변경 기록

KP Conductor의 버전별 릴리스 노트다.
규칙은 [RELEASING.md](RELEASING.md)를 따른다.

## [0.5.2] - 2026-12-14

### 변경

- `cx lineup`은 이제 `gpt-6.3-astra`를 등급표에 있는 모델로 인식한다.
- `cx aa-refresh`는 `gpt-6-3-astra`의 지수를 함께 조회한다.
- 기본 후보 목록은 그대로다. 기본 후보가 없으면 온보딩에서 이 모델을 임시 후보로 고려한다.

## [0.5.1] - 2026-12-07

### 수정

- macOS에서 한글 폴더 경로는 셸(NFD)과 다른 도구(NFC)가 다르게 넘긴다. 이때 같은 프로젝트의 프로필과 체크포인트가 두 벌로 생기던 문제를 고쳤다. 저장 위치는 NFC로 맞춘 경로로 정한다.
- 0.5.0까지 만든 프로필과 체크포인트는 그대로 읽는다. 열린 체크포인트는 이전 위치와 새 위치를 모두 찾는다.
- 두 위치에 프로필이 모두 있으면 새 위치를 읽는다. 다만 새 프로필이 자동 생성이면 평가를 거친 이전 프로필을 읽는다.
- Linux처럼 두 철자를 다른 폴더로 다루는 시스템에서는 경로를 바꾸지 않는다.

## [0.5.0] - 2026-12-03

### 변경

- advisor 상담 기준을 넣었다. 오케스트레이터가 상담 없이 끝낼 수 없을 때만 advisor를 부른다. 자료나 테스트로 답이 정해지는 일에는 부르지 않는다.
- 모드 표와 판단 절의 advisor 횟수는 상담 기준에 맞을 때만 적용한다.
- 짧은 판단에 붙이던 advisor 1회를 기본에서 뺐다. 반복 실패와 원인 미확인 R3 상담은 모드와 관계없이 부른다.
- `cx-hard`가 본분석하는 판단에는 advisor를 붙이지 않는다. 서브에이전트는 advisor를 부르지 않고 막힌 점을 반환한다. 작업자 지시문에 이 문장을 넣는다.
- advisor 도구가 3회 한도(요청당 상한이나 작업당 예산)에 막히면 `ocx advisor consult`로 같은 질문을 보낸다. 이전에는 `cx-hard` 서브에이전트로 보냈다. CLI가 실패하면 `cx-hard`부터 넘긴다.
- `references/resources.md`에 "advisor 상담" 절을 넣었다. 상담 기준, OpenCodex 정책별 자동 상담과 예산, `contextMode`별 CLI 전송 내용, CLI 우회 절차를 담았다.
- OpenCodex advisor 정책은 `manual`을 권장한다. `adaptive`에서는 자동 상담도 작업당 예산을 쓴다. 예산이 소진되면 수동 호출이 막힌다.
- 등급표에 `gpt-6.2-astra`(frontier)와 `gpt-6.2-sol`(high)을 넣었다. `cx lineup`이 두 모델을 새 모델로 보이지 않고, `cx aa-refresh`가 두 모델의 수치를 받는다. 기본 자리 배정은 바꾸지 않았다.

### 수정

- `cx aa-refresh`가 모든 모델에서 `HTTP Error 308`로 실패하던 문제를 고쳤다. Artificial Analysis의 새 모델 주소를 쓰고, Python 3.9에서도 308 리디렉션을 따라간다. 모든 리디렉션은 https 주소로만 따라간다.
- `cx aa-refresh`가 하나도 받지 못하면 빈 CSV를 저장하지 않는다. 직전 기준 파일을 그대로 두므로 다음 비교에서 모든 모델이 삭제된 것처럼 보이지 않는다.
- 같은 날 `cx aa-refresh`를 다시 실행하면 오늘 파일 대신 그 전의 기준 파일과 비교한다. 행이 없는 기준 파일은 건너뛴다.
- `cx retro`의 "스킬 사용" 표가 `$PWD` 같은 셸 변수와 `$0.10` 같은 금액을 스킬 직접 호출로 세던 문제를 고쳤다. 현재 설치됐거나 조회 기간에 읽힌 스킬만 센다.
- `cx retro --sample`이 서브에이전트에게 보낸 지시를 사용자 요청으로 뽑던 문제를 고쳤다. 서브에이전트 세션의 글과 `[conductor-subagent]`로 시작하는 글을 표본에서 뺀다.
- `cx retro --sample`이 Codex가 요청 앞에 붙인 안내 블록까지 뽑던 문제를 고쳤다. 응답 주석과 브라우저 댓글, 첨부 파일 안내 등이 해당한다. 이제 `## My request:` 줄 뒤에 사용자가 쓴 글만 남긴다.
- 안내 블록이 붙은 요청에 `## My request:` 줄이 둘 이상이면 경계를 알 수 없다. `cx retro --sample`은 이 요청을 표본에서 뺀다.
- `cx retro --sample`은 안내 블록 뒤가 비면 응답 주석이나 브라우저 댓글을 요청으로 쓴다.
- 내장 브라우저 안내(`<in-app-browser-context>`)로 시작하는 요청이 표본에서 통째로 빠지던 문제를 고쳤다. 이제 그 뒤에 쓴 글을 뽑는다.

## [0.4.0] - 2026-11-19

### 추가

- 진입 블록에 "웹 검색 실패 대응" 절을 넣었다. 내장 `web_search`가 실패하면 Parallel, Firecrawl 순서로 같은 질의를 다시 보낸다. 모두 실패하면 실패한 질의와 오류 문구를 보고한다.
- `cx doctor`가 OpenCodex 웹 검색 사이드카 설정을 점검한다. Codex 경로와 Claude Code 경로를 따로 보인다. Anthropic 사이드카이면 경고와 전환 명령을 보인다.
- `cx status`에 웹 검색 사이드카 줄을 넣었다.
- 역할 정의(`roles.json`)에 선택 항목 `service_tier`(`default`, `fast`, `flex`)를 추가했다. `cx roles sync`가 이 값을 역할 파일에 쓴다. 전역 `service_tier`가 `fast`여도 `default`를 적은 역할은 일반 등급으로 돈다.
- README에 웹 검색 사이드카 권장 모델 절을 넣었다.

### 변경

- `cx doctor`의 역할 선언 검사가 모델과 강도에 더해 sandbox와 `service_tier`도 비교한다. 다르면 `cx roles sync` 재실행을 안내한다.
- `cx onboard propose`가 현재 역할 정의에 적힌 `service_tier`를 이어받는다.
- `cx status`의 roles 줄에 선언한 `service_tier`를 `tier=` 형식으로 보인다.

### 수정

- `cx backup`이 만든 `overlay/` 폴더가 Linux에서 `0o755` 권한으로 남던 문제를 고쳤다. 이제 백업 안의 모든 폴더가 `0o700`이다.

### 호환성 변경

- 진입 블록 문구가 바뀌어 `cx status`가 `entry: outdated`를 보인다. `cx entry install`을 다시 실행한다.


## [0.3.0] - 2026-11-17

### 추가

- 주간 회고가 스킬 감사와 부족한 스킬 제안, KP 새 버전 확인을 실행한다. 회고 절차서에 세 단계를 넣었다.
- `cx skills-audit --remote`가 원본 최신 커밋과 설치된 커밋을 비교한다. 다르면 갱신 후보(`update: available`)로 표시한다.
- `cx skills delete <대상> --yes`를 추가했다. 사용자가 승인한 스킬만 지운다. `--yes`가 없으면 계획만 보이고 멈춘다.
- 복사로 설치한 스킬은 지울 때 `<state>/backups/`에 복구용 사본을 남긴다. 링크로 설치한 스킬은 링크만 지운다.
- `cx skills-suggest`를 추가했다. 설치된 스킬이 없는 경로와 성과가 낮은 스킬을 찾아 권장 도구를 붙인다. 설치는 하지 않는다.
- `cx kp status --remote`와 `cx kp update`를 추가했다. 포함한 KP 사본을 KP 릴리스 태그에서 다시 만들어 바꾼다. 이전 사본은 백업한다.
- 저장소 관리자용 `tools/sync_kp.py`를 추가했다. KP 릴리스 태그에서 `skills/korean-protocol/`을 다시 만든다.
- `retro.apply=off`를 추가했다. 엔진을 배포받기만 하는 보조 컴퓨터의 회고를 끈다. 이때 `cx retro`는 실행을 거절한다.
- 경로 정의에 제외어(`exclude`)를 추가했다. 제외어가 요청에 있으면 그 경로를 고르지 않는다.

### 변경

- 도태한 스킬의 기본 처리는 끄기다. 삭제는 사용자가 명시 승인한 때만 한다. maintainer 모드도 같다.
- README 필요 조건에 OpenCodex 저장소 링크를 넣었다.
- 진입 블록에서 KP 버전 숫자를 뺐다. KP를 바꿔도 진입 블록은 그대로다.
- `cx maintainer install`과 `deploy`가 `cx kp update`로 올린 더 새로운 KP를 덮어쓰지 않는다.

### 수정

- 예약 회고가 스킬 감사를 건너뛸 수 있던 문제를 고쳤다. 온보딩이 만든 예약은 회고 절차서만 읽는데, 절차서에 감사 단계가 없었다.
- "플로우차트" 요청이 `차트` 키워드 때문에 데이터 분석 경로로 가던 문제를 고쳤다. 데이터 경로에 흐름도 계열 단어 3개를 제외어로 넣었다.

### 호환성 변경

- 진입 블록 문구가 바뀌어 `cx status`가 `entry: outdated`를 보인다. `cx entry install`을 다시 실행한다.
- 개인 경로 지도(`<state>/local/routing.json`)는 엔진 갱신으로 바뀌지 않는다. 데이터 경로에 같은 제외어를 직접 넣는다.

## [0.2.0] - 2026-11-17

### 추가

- 버전 규칙(RELEASING.md)과 변경 기록(CHANGELOG.md)을 추가했다.
- README에 요청 하나가 처리되는 사용 흐름 도식을 추가했다.
- `main`에 push하면 GitHub Actions가 테스트와 버전 검사를 실행한다. 둘 다 통과하면 태그와 GitHub 릴리스가 생긴다.
  테스트는 Ubuntu(Python 3.9·3.12)와 macOS에서 실행한다.
- `main` push 전에 버전과 릴리스 노트를 검사하는 pre-push 훅을 추가했다.
- `cx --version`으로 설치한 엔진 버전을 확인한다. `cx doctor`도 `engine` 줄에 버전을 보여준다.
- `cx skills off|on|list`로 스킬을 끄고 켠다. `config.toml`의 Conductor 전용 구역만 고친다.
- 엔진 관리자용 `cx maintainer status|install|deploy`를 추가했다.
- `cx maintainer install`은 HEAD 커밋의 파일만 꺼내 테스트한 뒤 이 컴퓨터에 설치한다.
- `cx maintainer deploy`는 같은 파일을 등록한 원격 컴퓨터에 설치한다.
- 설치 전 엔진 폴더는 백업한다. 설치 뒤 검사가 실패하면 이전 엔진으로 되돌린다.
- `settings.json`에 `maintainer` 항목을 추가했다. 저장소 경로와 브랜치, 배포 대상을 적는다.
- `maintainer`가 있고 `retro.apply=notify`이면 회고가 엔진 변경을 로컬 저장소에 커밋하고 설치·배포한다.
- 같은 조건에서 회고가 도태하거나 금지된 스킬을 `cx skills off`로 끈다. GitHub push는 회고가 하지 않는다.

### 변경

- `cx uninstall`이 `cx skills off`로 끈 스킬을 다시 켠다.
- 진입 블록이 평소에는 KP 전문을 읽지 않게 했다. 기본 규칙은 블록 안에 있다.
  시범 요청에서 요청마다 KP 전문을 읽어 토큰이 늘던 원인이었다.

### 수정

- KP를 `~/.agents/skills`에만 설치한 환경의 경로 오류를 고쳤다. 진입 블록과 엔진 문서가 없는 경로를 가리켰다.
  이제 `~/.codex/skills`에 KP가 없으면 `~/.agents/skills`의 KP를 쓴다.

### 호환성 변경

- 진입 블록 문구가 바뀌어 `cx status`가 `entry: outdated`를 보인다. `cx entry install`을 다시 실행한다.

## [0.1.0] - 2026-11-17

첫 공개판이다.

### 추가

- 진입 스킬 `kp-conductor`를 공개했다. 요청을 분류해 처리 방식과 맡길 역할을 정한다.
- 온보딩 스킬 `kp-conductor-onboard`를 공개했다. 환경을 탐지해 경로 지도와 역할 배정을 만든다.
- 온보딩은 사용자 승인을 받은 뒤에만 설정을 쓴다.
- 주간 회고가 작업 기록으로 개인 설정 변경을 제안한다. `retro.apply=notify`이면 일부를 바로 적용한다.
- 공급사별 한도와 소진 속도에 따라 위임을 줄인다(`settings.quota`).
- Korean Protocol v0.11.1 고정 사본과 `kp-lint` 검사를 포함했다.
- 권장 도구 목록을 추가했다. 같은 일을 하는 도구가 이미 있으면 그 도구를 쓴다.
- 개인 설정을 백업하고 복구한다.
- 진입 블록을 설치하고 제거한다.
- `cx uninstall`로 Conductor 등록을 제거한다.
