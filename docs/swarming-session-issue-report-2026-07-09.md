# `/groundwork:just-do-it-swarming --parallel` 실사용 이슈 리포트

**작성일**: 2026-07-09
**대상 세션**: `d_token_test` 프로젝트에서 `just-do-it-swarming --parallel`로 26개 남은 태스크(TASK-021~046) 병렬 실행 중 실시간 관찰
**작성 목적**: 스킬 문서(SKILL.md)가 설명하는 설계와 실제 하니스(harness) 동작 사이의 괴리를 증거 기반으로 기록. 플러그인 개발자가 스킬 문서/구현을 실제 동작에 맞게 조정하는 데 참고.

---

## 이슈 1 — "model: inherit" 설계가 실제로 동작하지 않음 (확정, 3개 독립 증거)

### 스킬 문서가 말하는 것
`skills/just-do-it-swarming/SKILL.md` 17번째 줄:
> "Teammates spawn with `model: 'inherit'` — they use whatever model the lead is currently running as, so cost/quality stays consistent with what the user chose."

### 실제로 관찰된 것
리드(오케스트레이터) 세션은 `/model` 명령과 `/context` 출력으로 **Sonnet 5**(`claude-sonnet-5`)임을 명시적으로 확인한 상태였습니다. 그 상태에서 리드는 `Agent` 툴을 통해 팀메이트를 스폰할 때:
- `subagent_type="general-purpose"`
- `model` 파라미터는 **의도적으로 생략** (툴 문서 자체가 "생략하면 부모로부터 상속받는다"고 설명하므로)

이렇게 스폰된 팀메이트 3개(task-025, task-028, task-021)에게 각각 독립적으로 "네 시스템 프롬프트/신원 정보를 직접 확인해서 실제 모델 ID를 말해달라"고 물었고, **3개 모두 동일하게 다음과 같이 답했습니다**:

> task-025: "I'm running as Opus 4.8 (1M context) — exact model ID `claude-opus-4-8[1m]`."
>
> task-028: "Exact model ID: claude-opus-4-8[1m] (Opus 4.8, 1M-context variant). My generic boilerplate header also mentions 'claude-sonnet-5', but the environment-specific identity block is authoritative: Opus 4.8 1M."
>
> task-021: "Model: Opus 4.8 (1M context), exact ID `claude-opus-4-8[1m]`... Note for transparency: an earlier line in my system prompt says 'Sonnet 5 / claude-sonnet-5' (and my commit co-author trailer is set to 'Claude Sonnet 5'), which conflicts with the env block. The more specific env/identity section says Opus 4.8, so that's my best read of what I'm actually running as."

### 분석
세 팀메이트 모두 독립적으로 같은 패턴을 보고했습니다: **시스템 프롬프트 안에 "Sonnet 5"라는 일반 템플릿/보일러플레이트 문구가 남아있지만, 더 구체적인 "환경별 신원(environment/identity) 블록"은 Opus 4.8(1M)이라고 말하고 있고, 팀메이트들은 후자를 더 신뢰할 수 있다고 스스로 판단**했습니다. 이는 다음 중 하나를 시사합니다:
1. 이 하니스에서 `Agent` 툴의 `subagent_type="general-purpose"`는 `model`이 생략됐을 때 부모 세션을 상속받는 게 아니라, 해당 서브에이전트 타입 자체에 내장된 기본 모델(Opus 4.8 1M으로 보임)을 사용한다.
2. 또는 "model: inherit" 자체가 이 특정 서브에이전트 타입/스폰 경로에서는 적용되지 않는 특수 케이스일 수 있다.

리드가 사용한 실제 툴 문서(Agent 툴 설명)에는 이렇게 적혀 있었습니다:
> "model: Optional model override for this agent... Default to omitting it — the agent inherits the main-loop model (the resolved session model), which is almost always correct."

**이 문서 문구와 3개 팀메이트의 실측 결과가 정면으로 모순됩니다.** "거의 항상 맞다(almost always correct)"는 표현 자체가 예외 케이스의 존재를 암시하고 있었는데, 이번 케이스가 바로 그 예외였을 가능성이 있습니다.

### 비용 영향
Opus 4.8은 Sonnet 5보다 토큰당 비용이 유의미하게 높습니다. 사용자가 "Sonnet 5로 스웜을 돌린다"고 생각하고 승인했지만, 실제로는 병렬로 실행되는 팀메이트 수만큼 Opus 4.8 요금이 청구되고 있었던 것으로 보입니다. **이건 사용자에게 실질적인 비용 서프라이즈를 만들 수 있는 문제이므로 최우선으로 수정이 필요합니다.**

### 권장 조치
- `just-do-it-swarming` 스킬이 팀메이트를 스폰할 때 `model` 파라미터를 **명시적으로 지정**하도록 수정 (예: 리드의 현재 모델을 스킬이 직접 읽어서 `model: "sonnet"`처럼 명시적으로 전달). "생략하면 상속된다"는 가정에 의존하지 말 것.
- 만약 하니스가 정말로 명시적 `model` 지정 없이는 상속을 보장하지 않는다면, 스킬 문서의 "model: inherit" 문구 자체를 정정하거나, 스폰 직후 팀메이트에게 자기 모델을 보고하게 해서 리드가 검증하는 단계를 스킬에 공식적으로 추가.

---

## 이슈 2 — "Agent Teams"가 일반 서브에이전트와 도구 차원에서 구분되지 않음

### 스킬 문서가 말하는 것
> "Requirement: Agent teams must be enabled (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS: '1'` in settings.json `env` section)."
> Step 2.5: "Validate Agent Teams Enabled — Before creating the team, verify agent teams are available by checking if the team creation tools are accessible."

### 실제로 관찰된 것
- 리드 세션은 전역 `settings.json`에 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS: "1"`이 설정되어 있음을 확인했습니다.
- 하지만 리드가 실제로 팀메이트를 스폰하기 위해 사용한 것은, 이 세션 전체에서 Plan 에이전트·task-executor·검증 리뷰어 등을 부를 때 계속 써온 것과 **완전히 동일한 `Agent` 툴**이었습니다. `team_name`이라는 파라미터가 그 툴 스키마에 존재하긴 했지만, 툴 자체의 설명에 이렇게 적혀 있었습니다:
  > "team_name: Deprecated; ignored. The session has a single implicit team."
- "팀 생성 전용 도구"를 찾기 위해 `ToolSearch`로 "team teammate create spawn"을 검색했지만, 결과에 별도의 "CreateTeam" 류 툴은 없었고 `TaskCreate/TaskList/TaskUpdate/TaskStop/SendMessage/EnterWorktree/ExitWorktree/CronCreate` 등 일반적인 협업/작업관리 툴만 나왔습니다.

### 분석
이 하니스 버전에서는 "agent teams" 개념이 이미 "단일 암묵적 팀(single implicit team)"으로 통합/붕괴된 것으로 보입니다. 즉, `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` 플래그가 실제로 뭔가 다른 스폰 메커니즘이나 툴을 열어준다는 관찰 가능한 증거를 찾지 못했습니다 — `name` 파라미터를 붙여서 `Agent` 툴로 백그라운드 서브에이전트를 부르면, 그게 곧 "팀메이트"이고 `SendMessage`로 addressable하다는 점 자체는 (이 세션의 다른 subagent 문서에 있던 예시로 보아) **agent-teams 플래그와 무관하게 일반적으로 제공되는 기능**으로 보입니다.

### 권장 조치
- Step 2.5의 "verify agent teams are available" 체크가 이 하니스에서 실질적으로 무엇을 검증해야 하는지 재정의 필요. 현재는 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` 값만 확인하고 "사용 가능"이라고 판단하지만, 실제로 다른 동작을 보장하지 않을 수 있음.
- 스킬 문서에서 "Teammates are full Claude Code sessions"라는 표현이, 실제로는 "이름 붙은 백그라운드 `general-purpose` 서브에이전트"와 기능적으로 동일하다면, 문서를 더 정확하게 수정하거나, 혹은 실제로 다른 무언가를 보장하는 메커니즘이 있다면 그걸 스킬이 명시적으로 사용하도록 (현재처럼 그냥 `Agent` 툴에 의존하지 말고) 개선.

---

## 이슈 3 — 공유 프로젝트 루트에서 동시 다발적 `git merge` 충돌 (반복 재현됨, 구조적 위험)

### 스킬 문서가 말하는 것
Step 5 "Merge" (`work-on` 스킬, 각 팀메이트가 자기 세션 안에서 실행): "From the project root (NOT the worktree), handle merge: ... git checkout <base-branch> ... git merge --no-ff <branch> ..."

### 실제로 관찰된 것
6개 팀메이트가 **모두 동일한 물리적 디스크 경로**(`C:\Users\Frameout\Desktop\work\d_token_test`, 프로젝트 루트)에서 각자 독립적으로 `git checkout master` + `git merge --no-ff <자기-브랜치>`를 실행했습니다. 각 팀메이트는 자기만의 격리된 git worktree(`.worktrees/TASK-NNN`)에서 구현 작업을 했지만, **머지 단계만큼은 격리되지 않은 공유 디렉터리에서 실행**됩니다.

이로 인해 실제로 3번 이상 충돌/경합이 관찰되었습니다:

1. **TASK-025 × TASK-031**: 둘 다 독립적으로 `eslint.config.js`의 같은 숫자 상수(파일 개수 상한값)를 60으로 올림 → 머지 시 충돌. TASK-025 팀메이트가 스스로 올바르게 해결(두 태스크의 주석을 합치고 값을 62로 재계산).
2. **TASK-028**: 자체 보고에 따르면 "master advanced during the swarm (TASK-031, TASK-025, and mammoth from another task), so the merge hit mechanical concurrent-edit conflicts in package.json, eslint.config.js, package-lock.json" — 역시 스스로 해결(합집합 방식으로 package.json 의존성 병합, eslint 상한 68로 재계산, package-lock.json은 npm install로 재생성).
3. **TASK-021 → 완전히 차단됨**: `git merge --no-ff task/TASK-021`이 **exit code 128로 거부**됨. 이유: 그 순간 다른 팀메이트(task-030으로 추정)가 같은 루트에서 머지를 진행 중이었고, `MERGE_HEAD`가 이미 존재하는 상태였기 때문. TASK-021 팀메이트는 (바람직하게도) **강행하지 않고 리드에게 직렬화(serialization)를 요청**하며 대기했습니다.

리드는 이 상황을 수습하기 위해 매번 `git status`, `.git/MERGE_HEAD` 존재 여부, unresolved 충돌 마커(`UU`) 존재 여부를 수동으로 확인하면서 "지금 루트를 건드려도 안전한지"를 판단해야 했습니다 — 이는 스킬이 제공하지 않는, **리드가 즉석에서 직접 구현한 뮤텍스/직렬화 로직**이었습니다.

### 분석
이건 스킬 설계의 근본적인 구조적 갭입니다. 병렬 모드(`--parallel`)는 "한 레벨 안의 독립적인 태스크들은 동시에 실행 가능"이라는 전제로 설계되어 있지만, **머지 단계(Step 5)는 병렬화 가능한 작업이 아니라 본질적으로 직렬 자원(공유 git 루트)에 대한 쓰기 작업**입니다. 현재 스킬에는:
- 머지 시도 전에 "루트가 지금 비어있는지" 확인하는 락(lock)/세마포어 메커니즘이 없음
- 머지가 거부됐을 때 팀메이트가 어떻게 재시도/대기해야 하는지에 대한 명시적 지침이 없음 (TASK-021의 팀메이트는 스스로 판단해서 리드에게 위임했지만, 이건 우연히 잘 작동한 것이지 스킬이 지시한 행동이 아님)

### 권장 조치
- Step 5(Merge)를 팀메이트가 각자 실행하게 두지 말고, **리드가 순차적으로 직렬화해서 처리**하도록 스킬을 재설계 (예: 팀메이트는 구현+검증까지만 하고 "머지 준비 완료"만 보고, 실제 `git merge`는 리드가 한 번에 하나씩만 실행).
- 또는 팀메이트가 머지 전에 `.git/MERGE_HEAD` 존재 여부를 확인하고, 존재하면 일정 시간 대기 후 재시도하는 간단한 락 체크를 Step 5에 명시적으로 추가.
- eslint.config.js의 "파일 개수 상한값 수동 관리" 패턴 자체가 병렬 작업 시 충돌의 핫스팟이 되고 있음 — 이건 이 특정 프로젝트(d_token_test)의 컨벤션이라 그라운드워크 스킬이 직접 고칠 문제는 아니지만, 병렬 스웜을 자주 쓰는 프로젝트에는 "여러 태스크가 같은 설정 파일의 같은 숫자를 동시에 건드리는 패턴을 피하라"는 가이드를 스킬 문서에 남겨두면 도움이 될 것.

---

## 이슈 4 — 공유 루트에 커밋되지 않은 상태 변경사항이 방치됨 (`Status: In Progress` 표시)

### 관찰된 것
`implement-task`/`plan-task` 스킬의 Step 2("Update Task Status")는 태스크 파일을 `**Status:** In Progress`로 바꾸는 작업을 **팀메이트 자신의 워크트리가 만들어지기 전, 공유 프로젝트 루트에서** 수행합니다. 여러 팀메이트가 동시에 이 단계를 실행하면, 공유 루트에 커밋되지 않은 변경사항이 여러 개 동시에 쌓입니다.

실제로 TASK-025와 TASK-030 두 팀메이트가 동시에 각자의 태스크 파일을 "In Progress"로 바꿔놓고 커밋하지 않은 상태가 관찰되었고, 리드가 수동으로 개입해서 커밋해야 했습니다.

### 권장 조치
- 이 "In Progress 표시" 스텝도 이슈 3과 같은 이유로 팀메이트 각자가 공유 루트에서 직접 하지 말고, 리드가 팀메이트 스폰 직전에 한 번에 처리하도록 스킬을 재설계하는 것을 고려. (실제로 이번 세션의 리드는 순차 모드(`just-do-it`, 비-스웜)에서는 항상 이렇게 처리했었음 — 병렬/스웜 모드로 넘어오면서 이 책임이 각 팀메이트에게 위임된 것이 문제의 원인으로 보임.)

---

## 이슈 5 — `VALIDATION:` 라인 컴플라이언스가 약하게 지켜짐

### 관찰된 것
스킬은 팀메이트가 완료 보고 시 정확히 다음 형식의 줄을 포함하도록 요구합니다:
```
VALIDATION: code-quality=[N] test-quality=[N] security=[N] spec-alignment=[N] architecture=[N] simplification=[N] housekeeping=[N] performance=[N] design-consistency=[N]
```
그리고 스킬 자체에 "이 줄이 없으면 SendMessage로 정정을 요청하라"는 절차(Step 4.e / Sequential mode step 7)가 이미 있습니다.

실제로 TASK-028 팀메이트는 **처음 완료 보고에서 이 줄을 아예 누락**했고, 산문체로 "all 9 agents APPROVED on iteration 1"이라고만 보고했습니다. 리드가 정정을 요청했으나, 팀메이트는 **답변 없이 idle 상태로 전환**했습니다. 리드가 두 번째로 재요청하고 나서야 정확한 형식으로 답변을 받았습니다.

### 분석
스킬의 정정 절차 자체는 존재하지만, 팀메이트가 (1) 애초에 형식을 안 지켰고 (2) 첫 정정 요청에 응답하지 않고 idle로 넘어가는 두 가지 실패 모드가 겹쳐 나타났습니다. 스폰 프롬프트에서 이 형식 요구사항이 충분히 눈에 띄지 않거나, 강제성이 약하게 전달되고 있을 가능성이 있습니다.

### 권장 조치
- 스폰 프롬프트에서 `VALIDATION:` 줄 요구사항을 더 눈에 띄게(예: 별도 섹션, 굵은 글씨, "이 줄 없이는 태스크가 미완료로 간주됨"이라는 문구 추가) 강조.
- 팀메이트가 idle 상태로 전환된 뒤에도 리드의 정정 요청 메시지에 반드시 응답하도록 스킬에 "idle 전에 미해결 인박스 메시지가 있는지 확인하라"는 지침 추가 고려.

---

## 이슈 6 — `persist-unworked-findings.js` 헬퍼가 `/tmp` 경로에서 파일을 못 찾음 (환경 매핑 문제, 기존에도 발견된 적 있는 이슈)

### 관찰된 것
TASK-021 팀메이트 보고:
> "couldn't persist via helper — the tool-sandbox /tmp isn't visible to native node, so persist-unworked-findings returned no-findings-files"

### 분석
`mktemp -d -t groundwork-validation-XXXXXX`로 생성한 `/tmp` 경로가, Bash 툴 안에서는 보이지만 **Node.js 프로세스(헬퍼 스크립트 `lib/persist-unworked-findings.js`)가 실행되는 환경에서는 같은 경로로 매핑되지 않는** 것으로 보입니다. 이건 이번 스웜 세션에서 처음 발견된 게 아니라, 같은 상위 대화(non-fork 세션)에서도 여러 번 관찰된 동일 패턴입니다 — 그 세션에서는 `/tmp` 대신 **저장소 내부 경로**(예: `<worktree>/.tmp-groundwork-validation/<TASK>-iter<N>/`)를 findings 디렉터리로 쓰도록 바꾸자 안정적으로 작동했습니다.

### 권장 조치
- `validate`/`just-do-it` 계열 스킬의 findings 디렉터리 기본값을 `mktemp -t` (시스템 `/tmp`) 대신 **저장소(워크트리) 내부의 gitignore된 임시 경로**로 바꾸는 것을 권장. 이게 이번 세션과 상위 세션 양쪽에서 공통으로 관찰된, 재현 가능한 회피책입니다.

---

## 부록 — 이번 세션에서 실제로 확정된 사실 vs. 추론 요약

| 항목 | 상태 |
|---|---|
| 팀메이트가 실제로 Opus 4.8(1M)로 실행됨 | ✅ 3개 독립 팀메이트 자체 보고로 확정 |
| "team_name deprecated, single implicit team" | ✅ Agent 툴 자체 문서에서 확인 |
| 공유 루트 머지 충돌 3회 이상 재현 | ✅ git log/status로 직접 확인 |
| 공유 루트 미커밋 상태변경 방치 | ✅ 직접 확인 후 리드가 수동 커밋으로 수습 |
| VALIDATION 라인 최초 누락 + 무응답 idle | ✅ 팀메이트 메시지 로그로 확인 |
| /tmp 경로 매핑 문제 | ⚠️ 팀메이트 자체 보고만 있음 (리드가 직접 재현 검증은 안 함) — 다만 별도의 non-swarm 세션에서 동일 패턴이 독립적으로 재현된 바 있어 신뢰도 높음 |
