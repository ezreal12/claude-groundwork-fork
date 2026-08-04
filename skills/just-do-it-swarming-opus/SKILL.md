---
name: just-do-it-swarming-opus
description: Execute all remaining tasks using agent teams for context isolation. Each task runs in its own session. Usage /groundwork:just-do-it-swarming-opus [--parallel]
allowed-tools: ["Read", "Edit", "Write", "Bash", "Glob", "Grep", "Task", "AskUserQuestion", "Skill"]
---

# Swarming Batch Task Execution

Executes all remaining tasks using **agent teams** for context isolation. Each task runs in a separate teammate session with its own context window. Teammates are full Claude Code sessions that can spawn subagents (Plan, task-executor, up to 11 validators), solving the context accumulation problem of inline batch execution.

**When to use this vs `/groundwork:just-do-it`:**
- Use **this** (`/groundwork:just-do-it-swarming`) for large batches (>5 tasks) where context accumulation is a concern
- Use **`/groundwork:just-do-it`** for small batches or when agent teams are not available

**Requirement:** Agent teams must be enabled (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS: "1"` in settings.json `env` section).

**Model:** Teammates spawn with `model: "opus"` — this is the Opus-pinned variant of just-do-it-swarming, so every teammate runs on Opus (1M context) regardless of the lead's own model.

## Pre-flight: Model Recommendation

**Your current effort level is `{{effort_level}}`.**

This is the **Opus-pinned** variant of `just-do-it-swarming` — it always runs on Opus (1M context) at high effort, and its spawned teammates are explicitly pinned to Opus too (see Model note above).

Skip this step silently if effort is `high`, `xhigh`, or `max` (the scale is `low` < `medium` < `high` < `xhigh` < `max`, so `xhigh` and `max` are already above `high`) AND you are Opus (1M context).
If effort is `low` or `medium` (i.e. below `high`), you MUST show the recommendation prompt — regardless of model.
If you are not Opus (1M context), you MUST show the recommendation prompt - regardless of effort level.

Otherwise → use `AskUserQuestion`:

```json
{
  "questions": [{
    "question": "Do you want to switch? Team orchestration with worktree coordination across agents benefits from consistent reasoning.\n\nTo switch: cancel, run `/model opus[1m]` and `/effort high`, then re-invoke this skill.",
    "header": "Recommended: Opus (1M context) at high effort",
    "options": [
      { "label": "Continue" },
      { "label": "Cancel — I'll switch first" }
    ],
    "multiSelect": false
  }]
}
```

If the user selects "Cancel — I'll switch first": output the switching commands above and stop. Do not proceed with the skill.

## Pre-flight: Reviewer Scope & Pass Threshold

Every teammate spawned in this batch run delegates validation to `validate-opus` (via the embedded `work-on-opus` workflow loaded in Step 2.7), which supports running fewer than all 11 reviewers and a quorum-based pass rule instead of unanimous approval. Resolve `reviewer_count` (N) and `quorum_choice` (전원/70%/과반수/custom) here, **ONCE for the whole batch** — every teammate spawned in Step 3 reuses the same values via `GROUNDWORK_REVIEWER_COUNT`/`GROUNDWORK_QUORUM_CHOICE`, so `validate-opus` never has to ask inside a teammate (teammates run with `GROUNDWORK_BATCH_MODE=true`, where `AskUserQuestion` is skipped).

Ask via `AskUserQuestion`:

```json
{
  "questions": [
    {
      "question": "이 배치 실행에서 태스크마다 코드 변경을 몇 명의 검수관 관점으로 확인할까요? 많을수록 놓치는 문제가 줄지만 비용/시간이 늘어납니다.",
      "header": "검수관 배치 수",
      "options": [
        { "label": "11명 (전체)", "description": "품질/보안/테스트/스펙정합성/아키텍처정합성/단순화/하우스키핑/성능/디자인일관성/클라우드인프라/컨벤션 — 모든 관점 확인" },
        { "label": "6명 (핵심)", "description": "code-quality-reviewer / security-reviewer / test-quality-reviewer / spec-alignment-checker / architecture-alignment-checker / code-simplifier만 확인" },
        { "label": "3명 (최소)", "description": "code-quality-reviewer / security-reviewer / test-quality-reviewer만 확인" }
      ],
      "multiSelect": false
    },
    {
      "question": "배치된 검수관 중 몇 명이 승인해야 통과로 처리할까요? 전원 합격이 아니면, 반대한 소수의 지적은 기록만 남기고 병합을 진행합니다.",
      "header": "통과 기준",
      "options": [
        { "label": "전원 합격 (가장 엄격, 기존과 동일)", "description": "K = N. 1명이라도 반대하면 재검수 라운드가 돕니다." },
        { "label": "약 70% 합격", "description": "K = 올림(0.7 × N). 대다수가 동의하면 통과, 소수 의견은 기록만." },
        { "label": "과반수 합격 (가장 느슨)", "description": "K = 내림(N ÷ 2) + 1. 재검수 라운드가 가장 적게 발생." }
      ],
      "multiSelect": false
    }
  ]
}
```

Resolve `reviewer_count` from the first answer and `quorum_choice` from the second. Carry both forward to every teammate spawn in Step 3.

## Workflow

### Step 0: Resolve Project Context

**Before loading tasks, ensure project context is resolved:**

1. **Monorepo check:** Does `.groundwork.yml` exist at the repo root?
   - If yes → Is `{{project_name}}` non-empty?
     - If empty → Invoke `Skill(skill="groundwork:select-project")` to select a project, then restart this skill.
     - If set → Project is `{{project_name}}`, specs at `{{specs_dir}}/`.
   - If no → Continue (single-project repo).
2. **CWD mismatch check (monorepo only):**
   - Skip if not in monorepo mode or if the project was just selected in item 1 above.
   - If CWD is the repo root → fine, proceed.
   - Check which project's path CWD falls inside (compare against all projects in `.groundwork.yml`).
   - If CWD is inside the selected project's path → fine, proceed.
   - If CWD is inside a different project's path → warn via `AskUserQuestion`:
     > "You're working from `<cwd>` (inside **[cwd-project]**), but the selected Groundwork project is **[selected-project]** (`[selected-project-path]/`). What would you like to do?"
     > - "Switch to [cwd-project]"
     > - "Stay with [selected-project]"
     If the user switches, invoke `Skill(skill="groundwork:select-project")`.
   - If CWD doesn't match any project → proceed without warning (shared directory).
3. Proceed with the resolved project context. All `{{specs_dir}}/` paths will resolve to the correct location.

### Step 1: Load and Analyze Tasks

1. Read the tasks file to find all tasks:
   - Single file: `{{specs_dir}}/tasks.md`
   - Directory: `{{specs_dir}}/tasks/` (aggregated in sorted order)

2. Parse all tasks and extract:
   - Task ID (e.g., `TASK-001`)
   - Title
   - Status (`Not Started`, `In Progress`, `Complete`, `Blocked`)
   - Dependencies (`Blocked by:` field)

3. Build dependency graph and calculate execution order:
   - Topological sort respecting dependencies
   - Blocked tasks cannot execute until dependencies complete

**Detection:** Check for file first (takes precedence), then directory.

### Step 2: Present Summary and Confirm

Present a summary to the user:

## Swarming Batch Execution Summary

**Mode:** Agent Teams (swarming)
**Total tasks:** X
**Already complete:** Y
**Remaining:** Z

### Context Isolation

Each task runs in a **separate teammate session** with its own context window:
- Teammates are full Claude Code sessions with the complete system prompt
- Each teammate can spawn subagents (Plan, task-executor, 9 validation agents)
- Context is fully isolated between tasks — no accumulation in the lead's conversation
- Changes merged after each task completes

### Worktree Isolation

Each task also executes in an isolated git worktree:
- Branch: `task/TASK-NNN` created from current HEAD
- Working directory: `.worktrees/TASK-NNN`
- Changes merged automatically after each task completes successfully
- Worktrees cleaned up after successful merge

### Execution Order
1. TASK-NNN: [Title]
2. TASK-NNN: [Title]
...

### Blocked Tasks (will execute after dependencies complete)
- TASK-NNN: [Title] (blocked by TASK-XXX)

**Ask for confirmation before proceeding.**

If user declines, stop and suggest alternatives:
- `/groundwork:just-do-it` for inline execution (no agent teams required)
- `/groundwork:work-on N` to work on a specific task
- `/groundwork:work-on-next-task` to work on just the next available task

### Step 2.5: Validate Agent Teams Enabled

Verify agent teams are available by checking whether `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` is set to `1` in `.claude/settings.json` (project or user scope) or in the environment. This flag is the actual gate for the feature — as of Claude Code v2.1.178+, spawning a teammate needs no separate setup step (no `TeamCreate`/`TeamDelete` tools exist anymore); the first `Agent` call with a `name` parameter automatically joins the session's one implicit team.

**If agent teams are not enabled:**

> "Agent teams are required for swarming mode but are not enabled. To enable them, add this to your settings.json:
>
> ```json
> {
>   "env": {
>     "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
>   }
> }
> ```
>
> Alternatively, use `/groundwork:just-do-it` for inline batch execution (no agent teams required)."

Stop here if not enabled.

### Step 2.7: Load Execute-Task Workflow

Before spawning any teammates, load the work-on skill content so it can be embedded in each teammate's prompt:

1. **Find the skill file:** Use Glob to find `**/work-on-opus/SKILL.md` within the groundwork plugin directory.
2. **Read the file:** Use the Read tool to read the entire file.
3. **Extract the body:** Skip the YAML frontmatter (the `---` delimited block at the top of the file) and keep everything after it. This is the work-on workflow content.
4. **Store as `EXECUTE_TASK_WORKFLOW`:** Hold this content for use in the teammate spawn prompts below.

**CRITICAL: Embed the workflow VERBATIM.** Do not summarize, condense, rewrite, or adapt the workflow text. The teammate needs the full, unmodified workflow to follow it step-by-step. Summarization loses gate conditions (e.g. mandatory validation before merge) that prevent broken tasks from being merged.

### Step 3: Spawn Teammates and Execute

Determine execution mode from the user's argument or request:
- **Sequential (default):** One task at a time, each in its own teammate session. Clean context per task.
- **Parallel (if `--parallel` argument or user requests it):** Independent tasks execute simultaneously in separate teammates.

#### Sequential Mode (Default)

For each remaining task in dependency order, spawn a teammate directly via the `Agent` tool with a `name` parameter (e.g. `name: "TASK-NNN"`) — no separate team-creation step is needed; the session's implicit team is created automatically on first spawn:

1. **Read the task section** from `{{specs_dir}}/tasks.md` (or aggregated from `{{specs_dir}}/tasks/`) to extract the full task definition (goal, action items, acceptance criteria, dependencies).

2. **Announce start:** "Starting TASK-NNN: [Title] (teammate session)"

3. **Update task status** to `**Status:** In Progress` in the tasks file.

4. **Spawn a teammate** with `model: "opus"` to execute the task. The teammate's spawn prompt must include:

   **Field order below is deliberate — the identical block (opening line + full workflow) comes first, then run-constant fields, then per-task fields last. This lets prompt-prefix caching reuse the identical leading portion across every teammate spawned in this run, instead of the previous field order which put per-task text first and defeated caching for the ~300-line embedded workflow that followed it.**

   ```
   You are executing a single task as part of an automated batch run.

   EXECUTE-TASK WORKFLOW:
   [EXECUTE_TASK_WORKFLOW loaded in Step 2.7]

   GROUNDWORK_BATCH_MODE=true — do NOT use AskUserQuestion. Proceed automatically.
   GROUNDWORK_REVIEWER_COUNT=[reviewer_count resolved in Pre-flight]
   GROUNDWORK_QUORUM_CHOICE=[quorum_choice resolved in Pre-flight]

   PROJECT ROOT: [absolute path to project root]
   SPECS DIR: {{specs_dir}}

   TASK IDENTIFIER: TASK-NNN
   TASK TITLE: [Title]

   TASK DEFINITION:
   [Full task section from tasks file: goal, action items, acceptance criteria, dependencies]

   INSTRUCTIONS:
   1. Follow the EXECUTE-TASK WORKFLOW above starting from Step 1 (Parse Task Identifier).
      - Skip Step 0 (context already resolved by the lead).
      - Skip the embedded workflow's own "Pre-flight: Reviewer Scope & Pass Threshold" step — GROUNDWORK_REVIEWER_COUNT/GROUNDWORK_QUORUM_CHOICE above already satisfy its Step A (inherited values).
      - TASK IDENTIFIER and TASK DEFINITION are provided above — use them directly.
      - GROUNDWORK_BATCH_MODE is true — auto-proceed all confirmations.
   2. When all the steps of the workflow are complete, report:
      - Success: "TASK-NNN: SUCCESS — [one-line summary]"
        Include validation results per agent:
        VALIDATION: code-quality=[N] test-quality=[N] security=[N] spec-alignment=[N] architecture=[N] simplification=[N] housekeeping=[N] performance=[N] design-consistency=[N]
        (where [N] is the number of iterations each agent required to pass)
        Also include the evidence path your embedded work-on workflow reported:
        EVIDENCE: <evidence_dir>
      - Failure: "TASK-NNN: FAILURE — [one-line reason]"
        If an evidence path was reported before the failure, include it:
        EVIDENCE: <evidence_dir-or-omit-if-none>
   ```

5. **Actively supervise until the teammate completes.** Teammate messages are supposed to be delivered to the lead automatically, but this is not reliable in practice — do not passively wait on it. Instead, force a check-in with `/loop`:

   a. Immediately after spawning, invoke:
      ```
      /loop 10m Check on TASK-NNN's teammate: read the shared task list and team status. If the teammate looks stalled, crashed, or silent (no progress since the last check), send it a SendMessage nudge asking for a status update and investigate (e.g. check its worktree for signs of life). Report a one-line status. If the teammate has now reported SUCCESS or FAILURE, call CronDelete on this loop's job ID to stop it, then hand off to the lead's normal workflow to collect and verify the result — do not run another iteration.
      ```
      Note the job ID Claude Code confirms when it schedules the loop.
   b. Every 10 minutes the loop fires in this same session and repeats the check above. Between fires, continue as normal — this is a background check-in, not a blocking wait.
   c. **Stop condition (required):** as soon as the teammate has reported completion (`SUCCESS` or `FAILURE`), or you otherwise confirm it is dead/unrecoverable, call `CronDelete` with the loop's job ID to cancel the recurring check. This loop is scoped to one teammate — never let it keep firing once that teammate is resolved.
   d. Once the loop is stopped and the teammate's result is in hand, proceed to step 6.

6. **Collect result** from the teammate's completion message.

7. **Verify workflow compliance:** Parse the teammate's completion message for validation evidence.
   - Look for the `VALIDATION:` line with per-agent iteration counts (e.g., `code-quality=2 test-quality=1 ...`).
   - If the validation line is **present**: proceed to step 8.
   - If the validation line is **missing**: send the teammate a correction via `SendMessage`:
     > "Your completion report is missing the VALIDATION line with per-agent iteration counts. Run the validation loop (Step 7.5 of the work-on workflow) and report back with:
     > VALIDATION: code-quality=[N] test-quality=[N] security=[N] spec-alignment=[N] architecture=[N] simplification=[N] housekeeping=[N] performance=[N] design-consistency=[N]"
   - Wait for the teammate to respond and re-collect the result.
   - If the teammate's second response still lacks the validation line: mark the task as failed with reason "Teammate did not complete validation".

8. **Update task status:**
   - Success → `**Status:** Complete` in the tasks file
   - Failure → STOP immediately (see failure handling below)

9. **Shut down the teammate** before spawning the next one. This ensures each task gets a completely clean context.

10. **Log result:** "Completed TASK-NNN: [Title] — [one-line summary]"

**On Failure:** Report the failed task, reason, tasks completed this session, and tasks remaining. Note that the failed task's worktree is preserved at `.worktrees/TASK-NNN` for investigation. The team is cleaned up automatically when the session ends; no manual action is needed.

#### Parallel Mode (`--parallel`)

1. **Build dependency groups:** Partition tasks into levels based on the dependency graph. Level 0 = tasks with no dependencies. Level 1 = tasks whose dependencies are all in Level 0. Etc.

2. **Process one level at a time:**

   For each dependency level:

   a. Determine the independent tasks in this level that are not yet complete.

   b. **Cap concurrency:** Spawn at most **5 teammates** simultaneously (to control token cost). If more tasks than the cap, queue the rest.

   c. **Spawn teammates** for each task in the level, each with `model: "opus"` and the same spawn prompt as sequential mode.

   d. **Actively supervise the whole level until every teammate in it completes.** Teammate messages are supposed to be delivered to the lead automatically, but this is not reliable in practice — do not passively wait on it. Instead, force a check-in with `/loop` across the whole batch of teammates spawned in step c:

      i. Immediately after spawning all teammates for this level, invoke:
         ```
         /loop 10m Check on every teammate in this level (TASK-NNN, TASK-MMM, ...): read the shared task list and team status for each one. For any teammate that looks stalled, crashed, or silent (no progress since the last check), send it a SendMessage nudge asking for a status update and investigate (e.g. check its worktree for signs of life). Report a one-line status per teammate. If every teammate in this level has now reported SUCCESS or FAILURE, call CronDelete on this loop's job ID to stop it, then hand off to the lead's normal workflow to collect and verify results — do not run another iteration.
         ```
         Note the job ID Claude Code confirms when it schedules the loop.
      ii. Every 10 minutes the loop fires in this same session and re-checks the entire level. Between fires, continue as normal — this is a background check-in, not a blocking wait.
      iii. If any task in the level fails, stop spawning new teammates for this level, but let already-running teammates keep going — the loop keeps checking them each fire until they too report a result.
      iv. **Stop condition (required):** as soon as every teammate in this level has reported completion (`SUCCESS` or `FAILURE`), or is confirmed dead/unrecoverable, call `CronDelete` with the loop's job ID to cancel the recurring check. This loop is scoped to the current level — never let it keep firing once the whole level is resolved.
      v. Once the loop is stopped and every teammate's result is in hand, proceed to step e.

   e. **Verify workflow compliance** for each teammate before shutting it down:
      - Parse the teammate's completion message for the `VALIDATION:` line with per-agent iteration counts.
      - If **present**: update task status to Complete.
      - If **missing**: send the teammate a correction via `SendMessage`:
        > "Your completion report is missing the VALIDATION line with per-agent iteration counts. Run the validation loop (Step 7.5 of the work-on workflow) and report back with:
        > VALIDATION: code-quality=[N] test-quality=[N] security=[N] spec-alignment=[N] architecture=[N] simplification=[N] housekeeping=[N] performance=[N] design-consistency=[N]"
      - Wait for the teammate to respond and re-check.
      - If the teammate's second response still lacks the validation line: mark the task as failed with reason "Teammate did not complete validation".

   f. **Shut down all teammates** in this level before proceeding to the next.

3. **Continue to next dependency level** only after all tasks in the current level are complete.

**On Failure in Parallel Mode:** Report the failed task(s). If multiple tasks in the same level fail, report all of them. Stop processing further levels. The team is cleaned up automatically when the session ends; no manual action is needed.

### Step 4: Completion Report

Report the following (team cleanup is automatic on session end — no explicit action needed here):

```markdown
## Swarming Batch Execution Complete

**Mode:** Agent Teams (swarming)

**Session Summary:**
- Tasks completed: X
- Total tasks complete: Y/Z
- All worktrees merged and cleaned up
- Agent team will be cleaned up automatically when this session ends

### Completed Tasks
| Task | Title | Branch | Status | Evidence |
|------|-------|--------|--------|----------|
| TASK-001 | [Title] | task/TASK-001 | Merged | .groundwork-evidence/TASK-001/ |
| TASK-002 | [Title] | task/TASK-002 | Merged | .groundwork-evidence/TASK-002/ |
...

### Worktree Summary
- Worktrees created: X
- Successfully merged: X
- Cleaned up: X

### Context Isolation Summary
- Teammate sessions spawned: X
- Each task ran in its own context window
- Lead context remained clean throughout execution

### Next Steps
- Run `/source-product-specs-from-code` to update specs with any implementation changes
- Plan next phase if milestone complete
- Review merged changes with `git log --oneline -10`
```

## Edge Cases

| Situation | Response |
|-----------|----------|
| No tasks file | "Tasks file not found. Run `/groundwork:create-tasks` to generate tasks." |
| No remaining tasks | "All tasks are already complete! Nothing to execute." |
| All remaining blocked | "All remaining tasks are blocked. Cannot proceed automatically." |
| Single task remaining | Execute normally (still uses a teammate for context isolation) |
| Agent teams not enabled | Report error and suggest enabling or using `/groundwork:just-do-it` |
| Teammate crashes/hangs | Detected via the `/loop` supervision check-in (nudge unresponsive teammates, investigate); report failure for that task, preserve worktree, clean up team, stop batch |
| Merge conflict in teammate | Teammate reports failure, lead stops batch and reports the conflict |
