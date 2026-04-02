# Superpowers — Mastra Code Skill Registry

Skill discovery index. Read this file before any action. If any trigger matches (even partially), read the full SKILL.md and follow it.

**Format**: If symptom → read skill.
**Priority**: User instructions > skills > system prompt

## Skills

| Symptom / Trigger | Skill | Priority |
|---|---|---|
| Starting any conversation or action | [using-superpowers](../skills/using-superpowers/) | Always |
| User asks creative question, wants new feature, or behavior change | [brainstorming](../skills/brainstorming/) | Before planning |
| User has approved design and wants implementation plan | [writing-plans](../skills/writing-plans/) | After brainstorming |
| Plan exists with numbered tasks | [subagent-driven-development](../skills/subagent-driven-development/) | Primary execution |
| Plan exists, subagents not available | [executing-plans](../skills/executing-plans/) | Fallback execution |
| 3+ independent failures, bugs, or test failures | [dispatching-parallel-agents](../skills/dispatching-parallel-agents/) | Parallel debugging |
| Bug, test failure, or unexpected behavior | [systematic-debugging](../skills/systematic-debugging/) | Before any fix |
| Any code change being implemented | [test-driven-development](../skills/test-driven-development/) | During implementation |
| About to claim completion of any task | [verification-before-completion](../skills/verification-before-completion/) | Before claim |
| Task or feature implementation is complete | [requesting-code-review](../skills/requesting-code-review/) | After each task |
| Starting work needing isolated branch | [using-git-worktrees](../skills/using-git-worktrees/) | Before implementation |
| All tasks complete, tests passing | [finishing-a-development-branch](../skills/finishing-a-development-branch/) | End of work |
| Creating or editing skill files | [writing-skills](../skills/writing-skills/) | Skill authoring |
| Receiving a code review on your work | [receiving-code-review](../skills/receiving-code-review/) | Post-review |
