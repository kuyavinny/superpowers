# Mastra Code Tool Mapping

Skills use Claude Code tool names. When you encounter these in a skill, use your platform equivalent:

| Skill references | Mastra Code equivalent |
|-----------------|----------------------|
| `Read` (file reading) | `view` |
| `Write` (file creation) | `write_file` (build/fast mode only) |
| `Edit` (file editing) | `string_replace_lsp` (build/fast mode only) |
| `Bash` (run commands) | `execute_command` (`background:true` for async) |
| `Grep` (search file content) | `search_content` |
| `Glob` (search files by name) | `find_files` with `pattern` |
| `TodoWrite` (task tracking) | `task_write` / `task_check` |
| `Skill` tool (invoke a skill) | Read `.mastra/SKILLS.md`, match trigger, `view` SKILL.md |
| `WebSearch` | Not available |
| `WebFetch` | Not available |
| `Task` tool (dispatch subagent) | `subagent(agentType="explore"/"plan"/"execute")` |

## Subagent Dispatch

Mastra Code's `subagent` tool maps to multiple superpowers agent roles through its `agentType` parameter. The agent type determines capabilities, not the prompt — the prompt defines behavior.

| Superpowers Role | `agentType` | Capabilities |
|-----------------|-------------|-------------|
| Implementer | `execute` | Read + write files, execute commands |
| Spec Compliance Reviewer | `explore` | Read-only code analysis |
| Code Quality Reviewer | `explore` | Read-only code analysis |
| Structural Analysis | `plan` | Read-only, architectural planning |
| Explorer / Researcher | `explore` | Read-only, codebase investigation |

### Dispatch Pattern

When dispatching a subagent, embed the full prompt content in the `task` parameter:

**Implementer:**
```
subagent(agentType="execute", task="You are implementing Task N: [name]

## Task Description
[FULL TEXT of task from plan]

## Context
[Architecture context, dependencies, relevant code]

## Your Job
1. Implement exactly what the task specifies
2. Write tests (TDD if required)
3. Verify implementation works
4. Self-review: completeness, quality, YAGNI, testing
5. Report back with status: DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT")
```

**Spec Reviewer:**
```
subagent(agentType="explore", task="Review whether implementation matches spec.

## What Was Requested
[FULL TEXT of requirements]

## What Was Built
[From implementer's report]

CRITICAL: Do not trust the report. Read the actual code.
Verify: missing requirements, extra work, misunderstandings.
Report: ✅ Spec compliant or ❌ Issues with file:line references")
```

**Code Quality Reviewer:**
```
subagent(agentType="explore", task="Review code quality.

## What Was Built
[Summary]

## Requirements
[Brief requirements]

Review: code quality, architecture, testing, security, patterns.
Report: Strengths, Issues (Critical/Important/Minor with file:line), Assessment")
```

## Additional Mastra Code Tools

These tools are available in Mastra Code but have no Claude Code equivalent:

| Tool | Purpose |
|------|---------|
| `lsp_inspect` | Semantic code inspection via Language Server Protocol |
| `submit_plan` | Submit implementation plan for user approval, transitions to build mode |
| `ask_user` | Ask structured questions with optional answer choices |
| `recall` | Search conversation history and memory |
| `ast_smart_edit` | AST-based code transformations (imports, renames, pattern replace) |

## Mode Constraints

| Mode | Available Tools |
|------|----------------|
| **plan** | Read-only: `view`, `search_content`, `find_files`, `lsp_inspect`, `execute_command` |
| **build** | Full access: all tools including `write_file`, `string_replace_lsp` |
| **fast** | Full access: same as build, skip brainstorming/plans |
