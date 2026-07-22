# 인수인계 — `just-do-it-swarming` 계열 스킬의 "팀 생성" 전제가 깨짐 (2026-07-22)

**작성 경위:** `frameout_windows_simple_chat_agnet` 프로젝트(별도 저장소)의 `desktop-ui` 서브프로젝트에서 새 기능(PICK) 태스크를 `/groundwork:just-do-it-swarming-sonnet --parallel`로 실행하려다가, 스킬의 "Step 2.5: Validate Agent Teams Enabled"가 요구하는 "팀 생성 도구가 접근 가능한지 확인"이 불가능하다는 걸 발견했다. `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`은 이미 켜져 있었는데도 그랬다. 조사 결과, 스킬이 전제하는 "팀 생성/삭제" 절차 자체가 Claude Code 쪽에서 없어졌다는 게 원인으로 확인됐다.

**관련 기존 문서:** `docs/swarming-session-handoff-2026-07-09.md`가 같은 증상의 일부를 이미 관찰해뒀었다 — "agent teams 관련 전용 툴은 이 하니스에 안 보임... `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` 플래그가 뭘 다르게 하는지 관찰 못 함"이라고 적혀 있다. 이 문서는 그 관찰을 완결짓는 후속 조사다 — 그때는 "왜 그런지" 몰랐지만, 이번엔 공식 문서에서 정확한 원인(아래 2번)을 확인했다.

---

## 1. TL;DR

- Claude Code가 6월 15일 릴리스(v2.1.178 이전 버전들 대비)에서 에이전트 팀을 만들던 방식 자체를 바꿨다. **`TeamCreate`/`TeamDelete` 툴이 완전히 삭제**됐다.
- 지금은 별도 "팀 생성" 단계가 없다. `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`이 켜진 상태에서 **`name` 파라미터를 지정해서 `Agent` 툴을 호출하는 순간, 그 세션에 이미 존재하는 "암묵적 팀(implicit team)"에 자동으로 팀메이트가 스폰**된다. 팀 자체는 세션 하나당 하나씩 자동으로 따라오고, 이름도 세션 ID에서 자동으로 뽑힌다.
- **`skills/just-do-it-swarming/SKILL.md`와 그 파생 변형(`-sonnet`, `-opus`) 3개 파일**이 옛날 방식(팀 생성 도구 존재 전제)을 가정하고 쓰여 있어서, 지금 하니스에서 실행하면 Step 2.5에서 막힌다.
- `skills/swarm-debug*`, `skills/swarm-design-architecture*`는 조사해봤는데 **이 문제의 영향을 받지 않는다** — "team creation"을 전제하는 문구가 없다.

---

## 2. 근본 원인 — 정확히 뭐가 바뀌었나

### 2.1 공식 문서 확인 내용

Claude Code 공식 문서(`https://code.claude.com/docs/en/agent-teams`)에 다음과 같이 명시되어 있다(원문 인용):

> "This page describes agent teams as of v2.1.178. With `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` set, spawning a teammate no longer needs a setup step, and cleanup happens automatically when the session exits. Before v2.1.178, you asked Claude to create and name a team first, and Claude used the `TeamCreate` and `TeamDelete` tools to set it up and remove it. **Both tools no longer exist.** The `team_name` input on the Agent tool is accepted but ignored..."

정리하면:

| | 예전 (v2.1.178 이전) | 지금 (v2.1.178 이후) |
|---|---|---|
| 팀 생성 | `TeamCreate` 툴을 명시적으로 호출 | 없음 — 첫 팀메이트 스폰 시 자동 생성 |
| 팀 이름 | 사용자/에이전트가 직접 지정 | 세션 ID에서 자동 파생 (`session-<세션ID 앞 8자리>`), 지정 불가 |
| 팀 삭제/정리 | `TeamCreate`를 호출했으면 `TeamDelete`로 명시적 정리 | 세션 종료 시 자동 정리, 별도 호출 불필요 |
| 팀메이트 스폰 방법 | (팀 생성 후) 팀 안에 스폰 | `Agent` 툴에 `name` 파라미터만 지정해서 호출하면 끝 |
| 세션당 팀 개수 | — | 정확히 1개 (One team per session, 추가 불가) |

### 2.2 하니스 자체에서도 확인되는 증거

오늘 이 문제를 조사한 세션에서, 실제로 갖고 있는 `Agent` 툴의 파라미터 스키마 자체에 이렇게 적혀 있었다:

> `"team_name": {"description": "Deprecated; ignored. The session has a single implicit team.", "type": "string"}`

이게 바로 07-09 문서가 관찰했던 "Agent 툴 자체 설명에 'team_name: Deprecated; ignored'라고 적혀 있어서..."의 정체다. 그때는 이게 뭘 의미하는지 결론을 못 냈는데, 지금 공식 문서와 대조해보니 정확히 "팀은 세션당 하나씩 이미 암묵적으로 존재하니 이 파라미터 자체가 무의미하다"는 뜻이었다.

또한 `TaskCreate`/`TaskList`/`TaskUpdate` 같은 관련 툴 이름이 `TeamCreate` 관련 문서에 언급되지만 실제로는 런타임에 없다는 보고도 있다(`https://github.com/anthropics/claude-code/issues/23816`) — 이건 Anthropic 쪽에서도 아직 문서·구현 정합성이 완전히 정리되지 않았을 가능성을 시사하니, 향후 재확인이 필요할 수 있다.

### 2.3 그래서 실제로 팀메이트를 스폰하려면 지금 어떻게 해야 하나

```
Agent({
  name: "TASK-035",              // 이 이름으로 SendMessage/TaskStop에서 참조 가능해짐
  description: "...",
  prompt: "...",                  // 기존 스킬의 스폰 프롬프트 내용 그대로
  model: "sonnet"                 // 명시적으로 지정 (아래 3.3 문제와도 연결됨)
})
```

`subagent_type`을 지정하지 않거나 `"fork"`가 아닌 값을 주면 새 에이전트로 스폰되고, `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`이 켜진 상태에서 `name`이 지정되면 이게 곧 "팀메이트"가 된다 — 별도의 "팀을 먼저 만드는" 호출이 없어도 된다.

---

## 3. 영향받는 파일과 정확한 수정 지점

### 3.1 대상 파일 3개 (전부 동일한 문제, 동일한 구조)

- `skills/just-do-it-swarming/SKILL.md`
- `skills/just-do-it-swarming-sonnet/SKILL.md`
- `skills/just-do-it-swarming-opus/SKILL.md`

세 파일 다 `-sonnet`/`-opus` 접미사에 따른 모델 고정 여부만 다르고 구조는 동일하다. 아래 라인 번호는 각 파일 기준(세 파일이 거의 같은 라인 번호대에 위치, 파일별로 1~2줄 오차).

### 3.2 수정 지점 ① — Step 2.5의 확인 로직 자체가 틀림

**현재 (예: `just-do-it-swarming-sonnet/SKILL.md` 133번째 줄 근방):**
```markdown
### Step 2.5: Validate Agent Teams Enabled

Before creating the team, verify agent teams are available by checking if the team creation tools are accessible.
```

**문제:** "team creation tools"가 접근 가능한지 확인하라고 하는데, 그런 도구 자체가 이제 없다. 이 지시를 문자 그대로 따르면 항상 "없다"는 결론이 나서 아래 "Agent teams not enabled" 에러 분기로 잘못 빠진다 — **실제로는 팀 기능이 정상 동작하는 상태인데도 오작동한다.**

**권장 수정:**
```markdown
### Step 2.5: Validate Agent Teams Enabled

Verify agent teams are available by checking whether `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` is set to `1` in `.claude/settings.json` (project or user scope) or in the environment. This flag is the actual gate for the feature — as of Claude Code v2.1.178+, spawning a teammate needs no separate setup step (no `TeamCreate`/`TeamDelete` tools exist anymore); the first `Agent` call with a `name` parameter automatically joins the session's one implicit team.
```

### 3.3 수정 지점 ② — Step 3 제목과 Sequential Mode 서두가 "팀을 만든다"고 서술함

**현재 (160/168번째 줄 근방):**
```markdown
### Step 3: Create Team and Execute
...
#### Sequential Mode (Default)

Create an agent team. Then for each remaining task in dependency order:
```

**문제:** "Create Team"이라는 제목과 "Create an agent team."이라는 문장 둘 다, 이제는 존재하지 않는 명시적 생성 단계를 전제로 한다. 그대로 두면 다음 실행 세션(또는 이 스킬을 읽는 에이전트)이 없는 툴을 찾다가 오늘 이 프로젝트 세션이 겪은 것과 같은 혼란을 반복한다.

**권장 수정:**
```markdown
### Step 3: Spawn Teammates and Execute
...
#### Sequential Mode (Default)

For each remaining task in dependency order, spawn a teammate directly via the `Agent` tool with a `name` parameter (e.g. `name: "TASK-NNN"`) — no separate team-creation step is needed; the session's implicit team is created automatically on first spawn:
```

### 3.4 수정 지점 ③ — Step 4 완료 보고에서 "정리"를 수동 작업처럼 서술함

**현재 (287/298번째 줄 근방):**
```markdown
### Step 4: Completion Report

Clean up the agent team, then report:
```
그리고 보고 템플릿 안에:
```markdown
### Context Isolation Summary
...
- Agent team cleaned up
```

**문제:** "정리한 다음 보고하라"는 표현이 마치 명시적으로 정리 동작(예전의 `TeamDelete`에 해당하는 뭔가)을 수행해야 하는 것처럼 읽힌다. 지금은 **세션이 끝나면 자동으로 정리**되므로, 이 스텝에서 별도로 할 일이 없다.

**권장 수정:**
```markdown
### Step 4: Completion Report

Report the following (team cleanup is automatic on session end — no explicit action needed here):
```
그리고 보고 템플릿의 해당 줄은:
```markdown
- Agent team will be cleaned up automatically when this session ends
```
정도로 표현을 바꾸는 게 정확하다.

### 3.5 확인해봤지만 영향받지 않는 파일

- `skills/swarm-debug/SKILL.md`, `skills/swarm-debug-sonnet/SKILL.md`, `skills/swarm-debug-opus/SKILL.md` — "Create one teammate per hypothesis"라는 문구가 있지만, 이건 "가설마다 팀메이트를 하나씩 만들어라"라는 일반적인 지시일 뿐 `TeamCreate` 툴을 전제한 게 아니다. 수정 불필요.
- `skills/swarm-design-architecture/SKILL.md`와 그 변형들 — team creation 관련 문구 자체가 없음. 수정 불필요.

---

## 4. 별개로 남아있는, 아직 미해결인 관련 이슈 (이 문서가 새로 만든 문제는 아님)

`docs/swarming-session-handoff-2026-07-09.md`가 보고한 다음 항목들은 이번 조사와는 별개의, 여전히 열려있는 이슈다 — 참고로 남겨둔다:

1. **팀메이트 스폰 시 `model`을 생략하면 리드 모델을 상속하는 게 아니라 Opus로 뜬다는 보고** (3회 재현 확인됨, 07-09 문서). `HANDOFF.md`(07-08)가 스킬 안의 `model: "opus"` 하드코딩 3곳을 고치라고 이미 지시했었는데, 07-09 세션에서 그 수정과는 무관하게 "`model` 파라미터 자체를 생략했을 때"도 여전히 Opus로 뜨는 걸 발견한 것으로 보인다 — 즉 **스폰할 때마다 항상 `model`을 명시적으로 지정하는 것**이 지금 시점에서 가장 안전하다. 이번 문서의 3.2/3.3 권장 수정안에도 이미 `model: "sonnet"`을 명시하는 예시를 넣어뒀다.
2. **공유 루트에서의 git merge 경합** (07-09 문서) — Step 5 머지를 팀메이트가 각자 실행하지 말고 리드가 직렬화해서 처리하는 구조로 바꾸는 게 근본 해결책이라고 이미 지적되어 있음. 이번 조사에서는 다루지 않음.
3. **VALIDATION 라인 누락 시 팀메이트가 무응답으로 idle 전환** (07-09 문서) — 스폰 프롬프트에서 더 강하게 명시 필요.

---

## 5. 검증 방법

1. 이번 문서의 수정안대로 3개 파일을 고친 뒤, `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`이 켜진 아무 테스트 프로젝트에서 `/groundwork:just-do-it-swarming-sonnet --parallel`을 실제로 실행해본다.
2. Step 2.5에서 더 이상 "Agent teams not enabled" 오탐이 뜨지 않는지 확인한다.
3. `Agent(name=..., model="sonnet", ...)`로 스폰된 팀메이트가 실제로 `SendMessage(to: "<name>", ...)`로 메시지를 받을 수 있는지(= 진짜 팀메이트로 등록됐는지, 그냥 백그라운드 서브에이전트가 아닌지) 확인한다.
4. 스폰된 팀메이트가 실제로 어떤 모델로 뜨는지 자기 신원을 물어봐서 확인한다(07-09 문서의 "확인 방법"과 동일한 절차) — `model` 파라미터를 명시했는데도 다른 모델이 뜨면 위 4번 항목의 이슈가 재발한 것이니 별도로 에스컬레이션한다.

---

## 6. 참고 문서 (URL)

- Claude Code 공식 문서 — Orchestrate teams of Claude Code sessions: https://code.claude.com/docs/en/agent-teams (이 문서의 2.1절 인용 출처, "v2.1.178" 버전 기준 설명과 `TeamCreate`/`TeamDelete` 제거 사실 명시)
- Claude Code 공식 문서 — Changelog: https://code.claude.com/docs/en/changelog
- GitHub Issue — `TaskCreate`, `TaskList`, `TaskUpdate` tools referenced in `TeamCreate` docs but not available at runtime (anthropics/claude-code #23816): https://github.com/anthropics/claude-code/issues/23816
- (참고용, 정확도 미검증 2차 자료) Claude Code Agent Teams 관련 서드파티 요약 글: https://alexop.dev/posts/from-tasks-to-swarms-agent-teams-in-claude-code/ , https://blog.imseankim.com/claude-code-team-mode-multi-agent-orchestration-march-2026/
- 이 저장소 내부 관련 문서: `docs/swarming-session-handoff-2026-07-09.md`, `docs/swarming-session-issue-report-2026-07-09.md`, `HANDOFF.md`(2026-07-08, 모델 비용 이슈 최초 조사)
