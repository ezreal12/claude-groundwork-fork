---
description: Review a GitHub PR using multi-agent verification. Usage /groundwork:review-pr [PR number or URL]. Pass --no-interactive to skip all prompts and auto-publish.
argument-hint: "[PR number or URL] [--no-interactive]"
allowed-tools: ["Skill"]
---

Invoke `Skill(skill="groundwork:review-pr")`, passing "$ARGUMENTS" as the user's arguments/context and follow its instructions exactly. Do not answer or take any action without invoking it first.
