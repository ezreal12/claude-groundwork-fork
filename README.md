# Groundwork

> **Fork note:** 이 저장소는 [etr/groundwork](https://github.com/etr/groundwork)의 개인 포크(`ezreal12/claude-groundwork-fork`)입니다. 원본의 스킬·에이전트·훅·설치 스크립트와 라이선스 고지(`LICENSE`, `NOTICE`) 및 하단 Attribution을 그대로 유지합니다. 이 포크의 주요 변경점은 다음과 같습니다.
>
> - 에이전트와 swarming 스킬의 하드코딩된 모델 지정을 제거하고 호출자 모델을 상속(`model: "inherit"`)하도록 변경
> - 모델에 민감한 22개 스킬에 `-opus` / `-sonnet` 고정 변형 추가
> - `just-do-it-swarming`의 teammate 대기를 `/loop` 기반 능동 감독으로 교체
> - `commands/` 슬래시 자동완성 stub 추가 및 로컬 marketplace manifest(`.claude-plugin/marketplace.json`) 추가
> - `validate` 등 에이전트 중심 스킬에 reviewer 수(`reviewer_count`)와 quorum 설정 추가

Last updated: 2026-12-20

Claude Code용 스킬·에이전트·훅 모음으로, 기획·설계·TDD·디버깅·검증·배포까지의 개발 워크플로우를 스킬로 제공하는 플러그인입니다.

## 주요 기능

- **스킬 라이브러리** — `skills/` 아래 40개 기본 스킬과 모델 고정 변형(`-opus`, `-sonnet`) 44개, 총 84개 스킬 디렉터리. 모든 기능이 스킬로 제공되며 `/groundwork:<name>` 슬래시 명령 또는 스킬 도구로 호출합니다.
- **에이전트** — 코드 품질, 보안, 테스트 품질, 스펙/아키텍처 정합성 등 검증 에이전트 18개.
- **슬래시 자동완성 stub** — `commands/`에 35개 명령 파일이 있어 각 스킬을 슬래시 자동완성에 노출합니다.
- **훅** — `SessionStart`, `PostToolUse`, `SubagentStop`, `PreCompact` 이벤트 자동화(`hooks/hooks.json`).
- **모노레포 지원** — `.groundwork.yml`로 여러 프로젝트의 스펙·태스크를 분리 관리.
- **멀티 타깃 설치** — `install-skills.sh`로 Codex CLI, OpenCode, Kiro, Pi에 스킬/에이전트를 내보내기 설치.

## 설치 및 사용법

### Claude Code (marketplace)

이 저장소의 marketplace를 등록하고 플러그인을 설치합니다.

```bash
claude plugin marketplace add https://github.com/ezreal12/claude-groundwork-fork
claude plugin install groundwork
```

업데이트:

```bash
claude plugin marketplace update groundwork-fork
claude plugin update groundwork
```

### 수동 설치

```bash
git clone https://github.com/ezreal12/claude-groundwork-fork.git ~/.claude/plugins/groundwork
```

업데이트 확인은 아래 명령으로 직접 수행할 수 있습니다.

```bash
cd ~/.claude/plugins/groundwork && git pull
```

### 설치 확인

Claude Code를 재시작하거나 새 세션을 시작한 뒤 `/groundwork:`를 입력하면 groundwork 스킬이 표시됩니다. `/groundwork:groundwork-check`로 플러그인 설치를 검증할 수 있습니다.

### 기타 AI 코딩 도구 (실험적)

> **경고:** Claude Code 이외 플랫폼 설치는 실험적입니다. 스킬과 에이전트는 자동 변환되지만 훅, 슬래시 명령, 스킬 체이닝 등 일부 기능은 동일하게 동작하지 않을 수 있습니다.

저장소를 클론한 뒤 `install-skills.sh`를 실행합니다.

```bash
git clone https://github.com/ezreal12/claude-groundwork-fork.git
cd claude-groundwork-fork
```

전역 설치(모든 프로젝트):

```bash
./install-skills.sh --codex --global
```

현재 프로젝트에만 설치:

```bash
./install-skills.sh --opencode --project
```

여러 대상 동시 설치:

```bash
./install-skills.sh --codex --opencode --kiro --global
```

| 대상 | 플래그 | 설명 |
|------|--------|------|
| Codex CLI | `--codex` | 에이전트가 `review-` 접두사의 스킬로 설치됨 |
| OpenCode | `--opencode` | 에이전트가 독립 에이전트 파일로 설치됨 |
| Kiro | `--kiro` | JSON 설정 + 프롬프트 파일 쌍으로 설치됨 |
| Pi | `--pi` | `review-` 접두사 스킬 + `pi-extension/` TypeScript 확장 설치 |
| Claude Code | `--claude-code` | marketplace 설치를 권장(변환 불필요) |

#### 설치 옵션

| 옵션 | 설명 |
|------|------|
| `--global` | 사용자 전역 설정 디렉터리에 설치 |
| `--project` | 현재 프로젝트 디렉터리에 설치 |
| `--force` | 기존 파일 덮어쓰기 |
| `--dry-run` | 변경 없이 작업 미리보기 |
| `--skills-only` | 스킬만 설치(에이전트 제외) |
| `--source DIR` | Groundwork 소스 디렉터리 지정(기본: 자동 감지) |
| `--allow-manual-claude-code-install` | Claude Code 수동 파일 복사 설치 허용 |

#### 설치되는 항목

- **스킬** — `groundwork-` 접두사로 설치됨. OpenCode에서는 스킬 의존성이 부록 섹션으로 인라인됨.
- **에이전트** — 각 도구의 네이티브 형식으로 설치됨.
- **훅** — 자동 설치되지 않음. 도구별 수동 설정 필요.
- **슬래시 호출** — Claude Code 외 도구에서는 해당 없음. 스킬 이름으로 직접 발견됨.

### 빠른 시작

그린필드 프로젝트 전체 흐름:

```
/groundwork:design-product           # 요구사항 정의 (EARS 형식 PRD)
/groundwork:design-architecture      # 기술 설계 및 결정 기록
/groundwork:ux-design                # 디자인 시스템 수립 (UI 프로젝트)
/groundwork:create-tasks             # 구현 태스크 생성
/groundwork:work-on-next-task        # TDD로 다음 태스크 실행
```

빠른 기능 구현(계획 생략):

```
/groundwork:build-unplanned Add user avatar upload with image resizing
```

모노레포:

```
/groundwork:setup-repo               # 모노레포 감지, .groundwork.yml 생성
/groundwork:select-project           # 작업할 프로젝트 선택
/groundwork:design-product           # 선택한 프로젝트의 요구사항 정의
```

기존 코드베이스 분석:

```
/groundwork:design-product           # 코드베이스를 분석해 PRD 제안
```

### 테스트 및 플러그인 검증

```bash
bash tests/run-tests.sh
node lib/validate-plugin.js
```

`tests/run-tests.sh`는 `tests/*.test.js`의 Node 테스트(외부 의존성 없는 `assert` 기반)를 실행합니다.

## 스킬

모든 Groundwork 기능은 스킬입니다. 사용자 대면 스킬은 `/groundwork:<name>`으로 호출하며, 일부는 모델이 관련 상황에서 자동 호출합니다. 다른 스킬이 내부적으로만 사용하는 라이브러리 스킬도 있습니다.

모델 민감도가 높은 22개 스킬은 `-opus`, `-sonnet` 접미사가 붙은 고정 모델 변형을 함께 제공합니다. 예: `/groundwork:just-do-it-swarming-sonnet`, `/groundwork:debug-opus`.

### Planning

| 스킬 | 인자 | 설명 |
|------|------|------|
| `/groundwork:design-product` | `[product-name]` | EARS 요구사항으로 PRD 생성/수정 |
| `/groundwork:design-architecture` | `[feature-name]` | 결정 기록 포함 기술 아키텍처 설계 |
| `/groundwork:swarm-design-architecture` | `[feature-name]` | 에이전트 팀 기반 병렬 적대적 아키텍처 설계 |
| `/groundwork:ux-design` | `[product-name]` | 파운데이션·브랜드·UX 패턴 포함 디자인 시스템 수립 |
| `/groundwork:create-tasks` | `[filter]` | PRD + 아키텍처에서 구현 태스크 생성 |
| `/groundwork:setup-repo` | — | 단일 프로젝트/모노레포 감지 및 저장소 설정 |

### Design & Engineering

| 스킬 | 설명 |
|------|------|
| `/groundwork:domain-modeling` | 프로젝트 도메인 용어집 작성·유지 |
| `/groundwork:design-it-twice` | 2~3개 대안 인터페이스 설계를 생성·비교 |
| `/groundwork:doubt-driven-development` | 고위험 변경 전 접근법을 적대적으로 반박 검토 |
| `/groundwork:vertical-slice` | 기능 플래그 뒤의 얇은 종단간 슬라이스로 작업 구조화 |

### Implementation

| 스킬 | 인자 | 설명 |
|------|------|------|
| `/groundwork:work-on` | `[task-number]` | 워크트리 격리와 TDD로 특정 태스크 실행 |
| `/groundwork:work-on-next-task` | — | 다음 미차단 태스크를 자동 실행 |
| `/groundwork:plan-task` | `[task-number-or-description]` | 구현 없이 태스크 계획 수립 |
| `/groundwork:implement-task` | `[task-number-or-plan-path]` | 저장된 계획으로 태스크 구현 |
| `/groundwork:just-do-it` | — | 남은 모든 태스크를 의존성 순서로 일괄 실행 |
| `/groundwork:just-do-it-swarming` | `[--parallel]` | 에이전트 팀으로 태스크별 세션 격리 실행 |
| `/groundwork:build-unplanned` | `[description]` | 설명만으로 기능 구현(태스크 정의 불필요) |
| `/groundwork:select-project` | `[project-name]` | 모노레포에서 프로젝트 전환 |

### Debugging

| 스킬 | 인자 | 설명 |
|------|------|------|
| `/groundwork:debug` | `[bug description]` | 체계적 5단계 디버깅 워크플로우 |
| `/groundwork:swarm-debug` | `[bug description]` | 에이전트 팀 기반 병렬 가설 조사 |

### Verification & Review

| 스킬 | 인자 | 설명 |
|------|------|------|
| `/groundwork:validate` | — | 현재 변경에 대해 멀티 에이전트 검증 및 수정 루프 실행 |
| `/groundwork:check-specs-alignment` | `[context]` | 코드와 PRD/아키텍처 정합성 감사 |
| `/groundwork:review-pr` | `[PR# or URL] [--no-interactive]` | 멀티 에이전트 PR 리뷰 및 GitHub 인라인 코멘트 (`gh` 필요) |

`validate`와 `review-pr`은 `reviewer_count`(리뷰어 수)와 quorum 설정으로 전체/일부 리뷰어와 통과 기준을 조정할 수 있습니다.

### Shipping

| 스킬 | 설명 |
|------|------|
| `/groundwork:instrument-observability` | 구조화 로깅, RED 메트릭, trace span, 증상 기반 알림 추가 |
| `/groundwork:staged-rollout` | 기능 플래그, 모니터링 기간, 롤백 계획으로 단계적 배포 |
| `/groundwork:ship` | 관측성 + 단계적 배포 + 최종 go/no-go 게이트 |

### Synchronization

| 스킬 | 인자 | 설명 |
|------|------|------|
| `/groundwork:source-product-specs-from-code` | `[files...]` | 구현 변경을 PRD에 반영 |
| `/groundwork:source-architecture-from-code` | `[files...]` | 새 아키텍처 결정을 아키텍처 문서에 반영 |
| `/groundwork:source-ux-design-from-code` | `[files...]` | 토큰/패턴 변경을 디자인 시스템에 반영 |
| `/groundwork:split-specs` | — | 단일 파일 PRD를 디렉터리 형식으로 분리 |
| `/groundwork:split-architecture` | — | 단일 파일 아키텍처 문서를 디렉터리 형식으로 분리 |

### Utility

| 스킬 | 인자 | 설명 |
|------|------|------|
| `/groundwork:handoff` | `[focus]` | 컨텍스트·상태·다음 목표를 담은 인수인계 문서 생성 |
| `/groundwork:skills` | — | 사용 가능한 Groundwork 스킬 목록 |
| `/groundwork:groundwork-check` | — | 플러그인 설치 검증 |
| `/groundwork:groundwork-help` | — | 전체 스킬 빠른 참고 |

### 주요 워크플로우

- **그린필드:** `design-product` → `design-architecture` → `ux-design` → `create-tasks` → `work-on-next-task` 반복 → 필요 시 `source-product-specs-from-code` / `source-architecture-from-code`
- **기능 추가:** `design-product` → `design-architecture` → `create-tasks` → `work-on-next-task` → 동기화 스킬
- **계획 후 구현:** `plan-task 4` → (계획 검토) → `implement-task 4`. `.groundwork-plans/`에 계획이 저장됩니다.
- **디버깅:** `debug` — Observe → Hypothesize → Predict → Test → Conclude. 근본 원인 확인 전 수정하지 않습니다.
- **배치 실행:** `just-do-it`은 메인 대화에서 태스크를 순차 처리합니다. 큰 배치(>5 태스크)는 `just-do-it-swarming`으로 태스크별 teammate 세션을 띄워 컨텍스트 누적을 피합니다. `--parallel`은 의존성 레벨별로 독립 태스크를 동시 실행(최대 5개)합니다.
- **Swarm 디버깅:** `swarm-debug`는 가설별 teammate가 병렬 조사합니다.
- **검증:** `validate` / `check-specs-alignment`
- **PR 리뷰:** `review-pr 42` (CI/배치용 `--no-interactive`)

`just-do-it-swarming`, `swarm-debug`, `swarm-design-architecture`의 에이전트 팀 기능은 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` 활성화가 필요합니다.

```json
// settings.json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

이 포크에서 `just-do-it-swarming`은 teammate 완료를 수동 대기하지 않고 `/loop 10m ...` 체크인으로 능동 감독합니다.

## 모노레포 지원

`/groundwork:setup-repo`가 workspace 설정이나 `apps/`, `packages/`, `services/` 디렉터리 같은 모노레포 패턴을 감지해 구조를 확인한 뒤 루트에 `.groundwork.yml`을 생성합니다.

```yaml
version: 1
projects:
  web-app:
    path: apps/web-app
  api-server:
    path: services/api
  shared-lib:
    path: packages/shared
```

`/groundwork:select-project`(또는 `/groundwork:select-project api-server`)로 활성 프로젝트를 전환하며 선택은 세션 간 유지됩니다.

- 스펙은 프로젝트별 `<project-path>/specs/`에 저장됩니다.
- 프로젝트 선택은 루트의 `.groundwork.local`(gitignored)에 저장됩니다.
- 환경 변수: `GROUNDWORK_PROJECT`, `GROUNDWORK_PROJECT_ROOT`

## 저장소 구조

```
claude-groundwork-fork/
├── .claude-plugin/
│   ├── plugin.json          # 플러그인 manifest
│   └── marketplace.json     # 이 포크용 로컬 marketplace manifest
├── skills/                  # 기본 스킬 40개 + -opus/-sonnet 변형 44개 (총 84개)
├── commands/                # 슬래시 자동완성 stub 35개
├── agents/                  # 서브에이전트 정의 18개
├── hooks/                   # SessionStart, PostToolUse, SubagentStop, PreCompact 훅
├── lib/                     # JavaScript 유틸리티 및 테스트
├── references/              # 스킬/에이전트가 로드하는 참조 문서와 체크리스트
├── docs/                    # 사용자·기여자 문서
├── tests/                   # Node 테스트 스위트 (tests/run-tests.sh)
├── pi-extension/            # Pi 설치 시 복사되는 TypeScript 확장
├── install-skills.sh        # 멀티 타깃 내보내기 설치 스크립트
├── install-config.txt       # 내보내기 예외(drop/rename) 목록
├── CLAUDE.md                # 저장소 작업 가이드
├── HANDOFF.md               # 포크 배경 및 초기 인수인계 문서
├── LICENSE                  # MIT
└── NOTICE                   # 서드파티 고지
```

## 에이전트

에이전트는 `validate`, `task-validation-loop`, `review-pr` 같은 스킬이 호출하는 검증/실행 서브프로세스입니다.

### 구현 검증 (11개)

`code-quality-reviewer`, `conventions-reviewer`, `test-quality-reviewer`, `security-reviewer`, `spec-alignment-checker`, `architecture-alignment-checker`, `code-simplifier`, `housekeeper`, `performance-reviewer`, `cloud-infrastructure-reviewer`, `design-consistency-checker`

### 태스크 검증 (3개)

`prd-task-alignment-checker`, `architecture-task-alignment-checker`, `design-task-alignment-checker`

### 그 외

- 아키텍처 검증: `prd-architecture-checker`
- 태스크 실행: `task-executor`
- 검증 수정: `validation-fixer`
- 리서치: `researcher`

## 훅

| 훅 | 이벤트 | 설명 |
|----|--------|------|
| Session Start | `SessionStart` | 프로젝트 상태 감지, 스킬 컨텍스트 로드, 업데이트 확인(1일 1회) |
| Commit Alignment | `PostToolUse` (`Bash`) | `git commit` 후 스펙/태스크 정합성 검증 |
| Template Vars | `PostToolUse` (`Skill`) | 스킬 로드 후 `{{...}}` 템플릿 변수 해석 |
| Agent Output | `SubagentStop` | 에이전트 출력 형식 검증 |
| Pre-Compact | `PreCompact` | 컨텍스트 압축 전 스킬 상태 보존 |

## 요구사항 및 주의사항

- **필수:** `node`, `python3`, `git`
- **선택:** `gh` (GitHub CLI, PR 워크플로우용)
- **훅/설치 스크립트:** `bash` 3.2+ 및 BSD `sed` 호환 (macOS 기본 환경 기준)
- **Windows:** Unix 계열 셸이 필요합니다. WSL(권장) 또는 Git Bash에서 실행하세요. `.sh` 스크립트는 PowerShell/CMD에서 직접 동작하지 않습니다. 줄바꿈 문제 시 `git config --global core.autocrlf input`.
- Claude Code 이외 대상 설치는 실험적이며 훅은 자동 설치되지 않습니다.
- OpenCode에서는 복잡한 멀티 스킬 워크플로우의 대화형 동작이 제한될 수 있고, Claude Code 외에서는 업데이트 확인이 제공되지 않습니다.
- 업데이트 확인을 끄려면 `GROUNDWORK_SKIP_UPDATE_CHECK=1`을 설정합니다. 훅 디버그는 `GROUNDWORK_DEBUG=1`(기본 0)입니다.
- `LICENSE`와 `NOTICE`는 포크에서도 삭제·수정하지 않고 유지합니다.

## Attribution

원본 Groundwork README의 고지를 보존합니다.

- **Superpowers** — [superpowers](https://github.com/obra/superpowers) by Jesse Vincent
  - `using-groundwork` 스킬은 [using-superpowers skill](https://github.com/obra/superpowers/blob/main/skills/executing-plans/SKILL.md) 기반
  - 일반 플러그인 구조와 패턴을 이 프로젝트에서 학습
- **Official Claude Plugins** — [claude-plugins-official](https://github.com/anthropics/claude-plugins-official) by Anthropic
  - claude-md-management plugin
- **Impeccable** — [impeccable](https://github.com/pbakaus/impeccable) by Paul Bakaus ([impeccable.style](https://impeccable.style))
  - License: Apache 2.0 (Anthropic의 [frontend-design skill](https://github.com/anthropics/skills/tree/main/skills/frontend-design) 기반)
  - 디자인 시스템 스킬의 color & contrast, interaction design, motion design, spatial design, typography, UX writing 참조 가이드가 Impeccable의 도메인별 참조 파일에서 파생
  - `design-consistency-checker` 에이전트의 interaction quality, UX writing quality, 확장 접근성 검사가 이 참조에서 파생
- **Research Methodology** — [get-shit-done](https://github.com/glittercowboy/get-shit-done) by glittercowboy
  - `researcher` 에이전트의 "Training as Hypothesis" 지침이 이 프로젝트의 리서치 방법론에서 파생

서드파티 구성요소의 전체 고지는 [NOTICE](NOTICE)를 참고하세요.

## License

MIT License — 자세한 내용은 [LICENSE](LICENSE)를 참고하세요.
