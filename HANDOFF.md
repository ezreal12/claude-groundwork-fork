# 인수인계 문서 — Groundwork 저비용(Sonnet 기본) 포크 작업

**작성일:** 2026-07-08
**작성자:** RegressionWatch(project-C03-llamacpp-regression-watch) 프로젝트에서 Claude Code(오케스트레이터 세션)가 조사 후 환경만 준비함. 실제 코드 수정은 아직 하지 않음.
**대상:** 이 저장소를 이어받아 실제로 수정 작업을 할 개발자

---

## 1. 이 작업이 생기게 된 경위

### 1.1 배경
`project-C03-llamacpp-regression-watch`(RegressionWatch, 별도 SaaS 프로젝트) 저장소에서 `groundwork` 플러그인(Claude Code 마켓플레이스 플러그인, `github.com/etr/groundwork`)의 `/groundwork:just-do-it-swarming --parallel` 스킬을 여러 차례 사용해 27개 태스크를 병렬로 자동 구현시켰다. 이 스킬은 "teammate"라는 완전히 독립된 Claude Code 세션을 여러 개 동시에 띄워서, 각 teammate가 계획(Plan) → 구현(task-executor) → 검증(9개 리뷰 에이전트 + validation-fixer) → 병합까지 전체 워크플로우를 스스로 수행하게 한다.

### 1.2 문제 발견
이 방식을 반복 사용하던 중 **Claude Code 구독 크레딧이 예상보다 훨씬 빨리 소진**되는 일이 발생했다. 사용자가 "지금까지 스웜 작업에서 소네트/하이쿠 외에 오퍼스/페이블 같은 고비용 모델을 썼는지" 조사를 요청했다.

### 1.3 조사 과정과 결과
오케스트레이터 세션이 자기 자신의 tool call 기록(각 `Agent()` 호출에 명시한 `model` 파라미터)과, 로컬에 설치된 groundwork 플러그인 소스 코드(`~/.claude/plugins/cache/groundwork-marketplace/groundwork/3.0.0/`)를 직접 열어서 확인했다. 결과:

- **오케스트레이터(리드) 자신**: 사용자가 `/model` 명령으로 명시적으로 Sonnet 5로 설정 — 문제 없음.
- **검증 파이프라인 (9개 리뷰 에이전트 + validation-fixer)**: `agents/*/AGENT.md`의 frontmatter에 전부 `model: sonnet`으로 하드코딩되어 있음 — **문제 없음, 오해였음.**
- **진짜 원인 — `skills/just-do-it-swarming/SKILL.md`**: teammate를 스폰하는 지점(순차 모드 1곳, 병렬 모드 1곳, 총 실질 스폰 2곳 + 안내 문구 1곳)에 `model: "opus"`가 **하드코딩**되어 있음.
- **연쇄 효과**: teammate가 Opus로 뜨면, 그 teammate가 내부에서 다시 스폰하는
  - `agents/task-executor/AGENT.md` (`model: inherit` — 부모를 그대로 상속)
  - `Plan` 에이전트(내장 서브에이전트 타입, `plan-task` 스킬에서 스폰할 때 `model` 파라미터를 아예 지정하지 않음 → 부모 상속)

  둘 다 자동으로 Opus를 물려받는다. 즉 **태스크 1개당 teammate + Plan + task-executor, 세 겹이 Opus로 실행**되고, 검증 9개+fixer만 Sonnet이었던 것. 이게 크레딧이 빨리 닳은 핵심 원인으로 확인됨.
- **부가 발견**: `agents/researcher/AGENT.md`도 `model: opus[1m]`로 하드코딩(스웜과는 별개로, `researcher` 서브에이전트를 쓰는 다른 스킬들에서 비용 유발).
- **라이선스 확인**: `groundwork`는 **MIT 라이선스**(저작권 표시 유지 조건 외 제약 없음). 포함된 3rd-party 컴포넌트(superpowers, claude-plugins-official, impeccable)도 전부 MIT/Apache-2.0라 포크·수정·비공개 운영 모두 법적으로 문제없음. `NOTICE` 파일에 출처가 정리되어 있으니 **절대 삭제하지 말고 그대로 유지할 것.**

### 1.4 결정
RegressionWatch 프로젝트 자체의 작업 범위 밖이라 프로젝트 팀은 이 포크 작업을 직접 하지 않기로 했다. 대신, 이 작업을 맡게 될 개발자를 위해 **환경만 미리 세팅**해두기로 함 (이 저장소가 그 결과물).

---

## 2. 지금 이 저장소의 상태

- `github.com/etr/groundwork`를 그대로 클론한 것 (버전 3.0.0, 커밋 `e533827`).
- 원격 이름을 `origin` → **`upstream`**으로 변경해둠 (원본 저장소 추적용, 앞으로 upstream 업데이트를 받아올 때 사용).
- `feature/sonnet-default-swarming` 브랜치를 만들어서 체크아웃해둠. **아직 코드 수정은 전혀 하지 않았다** — 실제 수정은 이 문서를 받은 개발자의 몫.
- `git status`는 클린 상태.

```
$ git remote -v
upstream  https://github.com/etr/groundwork.git (fetch)
upstream  https://github.com/etr/groundwork.git (push)

$ git branch
* feature/sonnet-default-swarming
  main
```

---

## 3. 담당 개발자가 해야 할 작업

### 3.1 핵심 수정 대상 (우선순위 순)

| 파일 | 현재 | 변경 방향 |
|---|---|---|
| `skills/just-do-it-swarming/SKILL.md` | teammate 스폰 지점 2곳(순차/병렬 모드) + 설명 문구 1곳, 총 3곳에 `model: "opus"` 하드코딩 | `model: "sonnet"`으로 변경. 가능하면 하드코딩 대신 스킬 인자나 effort 레벨에 따라 모델을 선택하게 만들면 더 유연함 (예: 기본은 sonnet, 사용자가 `--opus`처럼 명시할 때만 opus) |
| `agents/task-executor/AGENT.md` | `model: inherit` | teammate가 sonnet이 되면 자동으로 해결되지만, 안전하게 명시적으로 `model: sonnet`으로 고정하는 것도 고려 (부모가 실수로 opus로 뜨는 경우 대비) |
| `agents/researcher/AGENT.md` | `model: opus[1m]` | 스웜 비용과는 별개 이슈지만, 같은 맥락에서 비용을 낮추고 싶다면 `model: sonnet`으로 변경 검토 (단, researcher는 원래 깊은 리서치용으로 설계되어 있어 품질 저하 트레이드오프가 있을 수 있음 — 신중히 판단) |

### 3.2 건드리지 않아도 되는 것
- `agents/architecture-alignment-checker`, `code-quality-reviewer`, `security-reviewer` 등 9개 검증 에이전트 + `validation-fixer` → 이미 `model: sonnet`, 손댈 필요 없음.
- `skills/debug`, `skills/design-architecture`, `skills/design-product`, `skills/ux-design`, `skills/create-tasks`, `skills/swarm-debug`, `skills/swarm-design-architecture` 의 "Opus 권장" 문구들 → 이건 **강제 스폰이 아니라 `AskUserQuestion`으로 사용자에게 "전환할지 물어보는" 안내일 뿐**이고 사용자가 거절(Continue)하면 그대로 진행됨. 비용 문제의 원인이 아니므로 우선순위 낮음 (원한다면 이것도 문구만 다듬어 완화 가능).

### 3.3 검증 방법
1. 수정 후, 이 fork를 로컬 `~/.claude/plugins/groundwork`에 설치(아래 4번 참고)하고 아무 테스트 프로젝트에서 `/groundwork:just-do-it-swarming --parallel`을 실행해본다.
2. teammate가 실제로 스폰될 때 사용된 모델을 확인한다 — Claude Code 세션/로그, 또는 `/context`, `/cost` 등으로 실제 사용된 모델별 토큰 소비를 대조.
3. 검증 파이프라인(9개 에이전트)은 여전히 정상 동작하는지 확인 — 이 부분은 안 건드렸으니 회귀는 없어야 함.

### 3.4 upstream 동기화 (앞으로 계속 유지보수할 경우)
```bash
git fetch upstream
git checkout main
git merge upstream/main   # 원본 업데이트 반영
git checkout feature/sonnet-default-swarming
git rebase main           # 우리 패치를 최신 위에 재적용
```
수정 지점이 3개 파일, 각 파일 몇 줄 이내라 병합 충돌 가능성은 낮은 편.

---

## 4. Private GitHub 저장소로 올리는 방법 (비영리 개인 저장소)

이 fork는 곧 **개발자 개인의 GitHub private 저장소**로 옮겨질 예정이다 (수익 없는 개인 용도). 이때 유의할 점:

### 4.1 라이선스 준수
- MIT 라이선스는 **비공개 저장소로 운영해도 문제 없음** (공개 배포 의무 없음). 다만 `LICENSE`, `NOTICE` 파일은 **절대 삭제하거나 수정하지 말고 그대로 유지**할 것 — 이게 MIT의 유일한 실질적 조건(저작권 고지 유지)이다.
- 상업적 이용이 아니고 개인 비공개 사용이므로 추가로 신경 쓸 라이선스 이슈는 없음.

### 4.2 원격 저장소 설정 순서
현재 `upstream`만 연결되어 있고 `origin`은 아직 없다. 개발자가 본인 GitHub 계정으로 private 저장소를 만든 뒤 아래처럼 연결하면 된다:

```bash
cd /home/heesu/work/groundwork-fork

# 1) GitHub에서 private 저장소를 먼저 만든다 (예: my-groundwork-fork)
#    - 웹 UI에서 만들거나, gh CLI가 설치되어 있다면:
#    gh repo create my-groundwork-fork --private --source=. --remote=origin
#    (이 환경엔 gh CLI가 설치되어 있지 않아 직접 실행은 안 됨 — 개발자가 설치 후 진행하거나 웹에서 생성)

# 2) gh 없이 웹에서 만들었다면 origin을 수동으로 추가
git remote add origin git@github.com:<개발자-github-계정>/my-groundwork-fork.git

# 3) 브랜치 푸시
git push -u origin main
git push -u origin feature/sonnet-default-swarming
```

### 4.3 push 전 최종 체크리스트
- [ ] `LICENSE`, `NOTICE` 파일이 그대로 남아있는지 확인
- [ ] 민감 정보(API 키, 개인 경로 등)가 커밋에 섞이지 않았는지 `git log -p` 또는 `git diff upstream/main`으로 확인
- [ ] private 저장소로 생성했는지 재확인 (실수로 public 생성 방지)
- [ ] README에 "이 저장소는 `etr/groundwork`의 개인 포크이며, 스웜 모드의 기본 모델을 Opus에서 Sonnet으로 낮추기 위한 목적"이라는 취지를 한 줄 추가해두면 나중에 본인도 헷갈리지 않음

---

## 5. 참고 — 실제 프로젝트에 fork를 적용하는 방법

원본 대신 이 fork를 쓰게 하려면 (RegressionWatch든 다른 프로젝트든), 둘 중 하나:

**옵션 A — 수동 설치 (가장 간단):**
```bash
rm -rf ~/.claude/plugins/cache/groundwork-marketplace/groundwork/3.0.0
git clone <fork-URL> ~/.claude/plugins/groundwork
```

**옵션 B — 커스텀 마켓플레이스로 등록:**
프로젝트의 `.claude/settings.json`에서 `extraKnownMarketplaces`가 가리키는 git URL을 fork 저장소로 바꾸고, `enabledPlugins`를 그대로 유지. 이렇게 하면 `claude plugin marketplace update` / `claude plugin update` 명령으로 fork 저장소의 업데이트를 받아올 수 있음 (현재 RegressionWatch 프로젝트가 원본을 이런 식으로 등록해서 쓰고 있음 — `.claude/settings.json` 참고).

---

## 6. 요약

| 항목 | 상태 |
|---|---|
| 원인 파악 | 완료 — `just-do-it-swarming`의 `model: "opus"` 하드코딩 3곳 + 연쇄 상속 |
| 라이선스 검토 | 완료 — MIT, 포크/비공개 운영 문제없음 |
| 저장소 클론 | 완료 — `/home/heesu/work/groundwork-fork`, upstream 연결, 작업 브랜치 생성 |
| 실제 코드 수정 | **미착수 — 이 문서를 받은 개발자가 진행** |
| Private repo로 이전 | **미착수 — 개발자가 4번 항목 따라 진행** |
