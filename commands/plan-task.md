---
description: Plans a task or feature - loads context, optionally clarifies requirements, spawns Plan agent, persists plan to .groundwork-plans/
argument-hint: "[task-number-or-description]"
allowed-tools: ["Skill"]
---

Invoke `Skill(skill="groundwork:plan-task")`, passing "$ARGUMENTS" as the user's arguments/context and follow its instructions exactly. Do not answer or take any action without invoking it first.
