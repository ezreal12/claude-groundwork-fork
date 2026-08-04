---
name: build-unplanned-opus
description: Build a feature from description with worktree isolation and TDD. Usage /groundwork:build-unplanned-opus "Add user login"
argument-hint: "[feature-description]"
allowed-tools: ["Read", "Edit", "Write", "Bash", "Glob", "Grep", "Task", "Skill", "AskUserQuestion"]
---

# Build Unplanned Feature

Thin orchestrator for ad-hoc feature development without existing task definitions. Delegates to `plan-task-opus` (blurb mode), `implement-task-opus`, and `validate-opus`.

## Token Discipline

This skill orchestrates long multi-agent workflows. Every turn re-reads the full context window, so unnecessary turns are expensive.

1. **No narration turns.** Do not output text-only turns like "Let me understand your feature" or "Now I'll dispatch implementation." Combine text with a tool call in the same turn, or skip the text entirely.
2. **Batch tool calls.** When multiple tool calls are independent, issue them all in one turn.
3. **No waiting updates.** Do not output "Waiting for results..." turns. Wait silently until results arrive.
4. **Keep context lean.** Do not read file contents you won't use directly. Pass file paths to subagents and let them read in their own context windows.

## Pre-flight: Model Recommendation

**Your current effort level is `{{effort_level}}`.**

This is the **Opus-pinned** variant of `build-unplanned` — it always runs on Opus (1M context) at high effort.

Skip this step silently if effort is `high`, `xhigh`, or `max` (the scale is `low` < `medium` < `high` < `xhigh` < `max`, so `xhigh` and `max` are already above `high`) AND you are Opus (1M context).
If effort is `low` or `medium` (i.e. below `high`), you MUST show the recommendation prompt — regardless of model.
If you are not Opus (1M context), you MUST show the recommendation prompt - regardless of effort level.

Otherwise → use `AskUserQuestion`:

```json
{
  "questions": [{
    "question": "Do you want to switch? Feature development benefits from consistent multi-domain reasoning.\n\nTo switch: cancel, run `/model opus[1m]` and `/effort high`, then re-invoke this skill.",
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

This skill delegates the actual review to `validate-opus` in Step 4, which supports running fewer than all 11 reviewers and a quorum-based pass rule instead of unanimous approval. Resolve `reviewer_count` (N) and `quorum_choice` (전원/70%/과반수/custom) here so they can be forwarded — do not let `validate-opus` ask separately.

**Step A — inherited:** If `reviewer_count`/`quorum_choice` were already provided by the caller, use those and skip the rest of this section.

**Step B — batch mode, nothing inherited:** If session context contains `GROUNDWORK_BATCH_MODE=true` and nothing was inherited, set `reviewer_count=11`, `quorum_choice=전원 합격` (unchanged default). Do not ask.

**Step C — interactive, nothing inherited:** Otherwise, ask via `AskUserQuestion`:

```json
{
  "questions": [
    {
      "question": "이 기능의 코드 변경을 몇 명의 검수관 관점으로 확인할까요? 많을수록 놓치는 문제가 줄지만 비용/시간이 늘어납니다.",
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

Resolve `reviewer_count` from the first answer and `quorum_choice` from the second. Carry both into Step 4 below and pass them to `validate-opus`.

## Step 0: Resolve Project Context

1. **Monorepo check:** Does `.groundwork.yml` exist at the repo root?
   - If yes → Is `{{project_name}}` non-empty?
     - If empty → Invoke `Skill(skill="groundwork:select-project")` to select a project, then restart this skill.
     - If set → Project is `{{project_name}}`, specs at `{{specs_dir}}/`.
   - If no → Continue (single-project repo).
2. **CWD mismatch check (monorepo only):**
   - Skip if not in monorepo mode or if the project was just selected above.
   - If CWD is the repo root → fine, proceed.
   - Check which project's path CWD falls inside (compare against all projects in `.groundwork.yml`).
   - If CWD is inside the selected project's path → fine, proceed.
   - If CWD is inside a different project's path → warn via `AskUserQuestion`:
     > "You're working from `<cwd>` (inside **[cwd-project]**), but the selected Groundwork project is **[selected-project]** (`[selected-project-path]/`). What would you like to do?"
     > - "Switch to [cwd-project]"
     > - "Stay with [selected-project]"
     If the user switches, invoke `Skill(skill="groundwork:select-project")`.
   - If CWD doesn't match any project → proceed without warning (shared directory).
3. Proceed with the resolved project context.

## Step 1: Parse Feature Description

- **Argument provided:** Use the argument text as the feature blurb.
- **No argument:** Use `AskUserQuestion` to ask:
  > "What feature would you like to build? Describe it briefly."

## Step 2: Plan → `plan-task-opus`

Call `Skill(skill="groundwork:plan-task-opus")` with the blurb from Step 1 in the conversation context. Do NOT pass a task_id — this triggers blurb/feature mode in plan-task-opus, which will:
- Load existing specs (if any)
- Call `understanding-feature-requests` for requirement clarification
- Generate a `FEATURE-<slug>` identifier
- Spawn a Plan agent and persist the plan

**Parse the output:**
- `RESULT: PLANNED | plan_file_path=<path> | identifier=<id> | branch_prefix=<prefix>` → Save `plan_file_path`, `identifier`, `branch_prefix`. Proceed.
- `RESULT: FAILURE | ...` → Report the failure to the user and stop.

### Step 2.5: Confirm Start

Use `AskUserQuestion`:

> "[identifier] — plan ready. Proceed to implementation?"
> - Option 1: "Yes, begin implementation"
> - Option 2: "Stop here — I'll review the plan first"

**If "Stop here":** Print the plan file path and stop:

    Plan saved to: <plan_file_path>
    
    To resume implementation later:
    /groundwork:implement-task-opus <plan_file_path>

## Step 3: Implement → `implement-task-opus`

Call `Skill(skill="groundwork:implement-task-opus")` with `plan_file_path` in the conversation context. Do NOT pass a task_id.

**Parse the output:**
- `RESULT: IMPLEMENTED | worktree_path=<path> | branch=<branch> | base_branch=<bb> | evidence_dir=<dir>` → Save values, including `evidence_dir`. Proceed.
- `RESULT: FAILURE | <reason> | evidence_dir=<dir-or-empty>` → Report failure to the user and stop (include `evidence_dir` if non-empty).

### Step 3.5: Optional Context Clear Pause

Use `AskUserQuestion`:

> "Implementation complete for [identifier]. Validation runs reviewer agents next and can compound context. Clear context before validation?"
> - Option 1: "Continue to validation now"
> - Option 2: "Stop here — I'll clear and resume manually"

**If "Continue to validation now":** Proceed to Step 4.

**If "Stop here":** Print resume instructions and STOP:

    ## Paused before validation

    Implementation is committed in:
    - **Worktree:** `<worktree_path>`
    - **Branch:** `<branch>`
    - **Base branch:** `<base_branch>`
    - **Evidence:** `<evidence_dir>`

    To resume validation in a clean context:

    1. Run `/clear` to clear Claude Code context
    2. `cd <worktree_path>`
    3. Run `/groundwork:validate-opus`

    After validation passes, merge manually from the project root:

        cd <project_root>
        git checkout <base_branch>
        git merge --no-ff <branch>
        git worktree remove <worktree_path>
        git branch -d <branch>

## Step 4: Validate

1. `cd` into the worktree path from Step 3
2. Call: `Skill(skill="groundwork:validate-opus")`, passing `reviewer_count` and `quorum_choice` resolved in the Pre-flight step above in context, so it does not ask again.
3. The validate-opus skill will run up to 11 verification agents in parallel (capped to `reviewer_count`) and fix issues autonomously until quorum is reached.

**After validate completes:**
- All agents approved → Proceed to Step 5
- Validation failed → Report failure and worktree location for investigation, stop
- Stuck on recurring issue → Report the stuck finding and stop

## Step 5: Merge Decision

**From the project root** (NOT the worktree), handle merge:

Use `AskUserQuestion` to ask:

> "Implementation and validation complete for [identifier]. Would you like me to merge this into [base-branch] now?"
> - Option 1: "Yes, merge now"
> - Option 2: "No, I'll merge manually later"

**Wait for user response before proceeding.**

**If merging:**

1. Ensure you are in the project root (cd out of worktree if needed)
2. Checkout base branch: `git checkout <base-branch>`
3. Merge: `git merge --no-ff <branch> -m "Merge <branch>: [Feature Title]"`
4. If success: Remove worktree and delete branch:
   ```bash
   git worktree remove .worktrees/<identifier>
   git branch -d <branch>
   ```
5. If conflicts: Report conflicts and keep worktree for manual resolution

**If not merging or conflicts occurred:**

```markdown
## Implementation Complete in Worktree

**Location:** .worktrees/<identifier>
**Branch:** feature/<identifier>

When ready to merge:
```bash
git checkout [base-branch]
git merge --no-ff <branch>
git worktree remove .worktrees/<identifier>
git branch -d <branch>
```

To continue working:
```bash
cd .worktrees/<identifier>
```
```

## Step 6: Report

Output implementation summary:

```markdown
## Feature Complete: [identifier]

**What was done:**
- [summary]

**Validation:** Passed ([N] iteration(s))

**Worktree status:** [Merged to <branch> | Pending at .worktrees/<identifier>]

**Evidence:** `<evidence_dir>`
```

Output the final result line:

```
RESULT: SUCCESS | [one-line summary] | evidence=<evidence_dir>
```

---

## Reference

### Branch Naming

This skill uses `feature/` prefix (not `task/`) to distinguish ad-hoc features from planned tasks:
- Planned tasks: `task/TASK-NNN`
- Ad-hoc features: `feature/FEATURE-<slug>`

### Standalone Usage

This skill is designed for standalone use when:
- No product specs exist
- No task definitions exist
- Quick prototyping is needed
- Ad-hoc feature requests come in

For planned work with existing specs, use `groundwork:work-on-opus` instead.
