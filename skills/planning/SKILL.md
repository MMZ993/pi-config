---
name: planning
description: Plan complex, ambiguous, or multistep implementation work before execution, including dependencies and approval.
---

# Planning

<context>
- Load and follow `application-development`.
- Read `.agents/PRD.md`, `.agents/RULES.md`, and `.agents/HANDOFF.md` when present.
- Inspect open work items and board tasks with `work-tracking`; do not create a tracker for this workflow.
- Inspect relevant code, dependencies, established patterns, and test conventions. Route broad exploration through `explore` and `codebase-memory` when practical; directly inspect the specific files the plan will change.
- Use `ctx7` when a library, framework, API, syntax, or version decision requires current documentation.
</context>

<planning>
- Derive work from approved requirements, carry-over context, and open work items and board tasks when applicable.
- If scope is unclear, ask one focused question before planning.
- If `.agents/PLAN.md` contains unchecked tasks, carry them into the new plan or record them as carry-over in `## Notes` rather than silently dropping them.
- For each task that needs one, link the existing work item or board task, or name the item to create per `work-tracking`. Do not write to a tracker before the plan is approved.
- Each task must be a coherent unit that can reasonably complete in one session. Split tasks that affect more than three unrelated areas or require more than four distinct implementation steps.
- Order tasks by dependency, with foundational work first. Independent tasks may run concurrently.
- For each task, identify the intended behavior, likely affected modules or files, established patterns to follow, and the relevant test or verification command and expected outcome.
- Make every task executable by a fresh session with no planning context: name full repo-relative paths, embed the context a new session needs, and define non-obvious terms. Specify contracts, not implementation bodies.
- For significant unknowns, plan an explicit de-risking or prototyping task first, with criteria for promoting or discarding its result.
- For asynchronous dependencies, record pending workers, CI jobs, or external responses, what proves their completion, and when to check again or report a blocker. Submission is not completion.
</planning>

<output>
Write or update `.agents/PLAN.md` using this structure; name the item to create where it does not exist yet, and omit interfaces for config or documentation-only changes:

```md
# Session Plan — <date>

## Goal
<one sentence>

## Tasks
- [ ] <implementation-level task> (<work item or board task URL, or `create: <item title>` when tracked>)
  - Behavior: <expected observable outcome; reference PRD requirement IDs when they exist>
  - Scope: <full repo-relative paths and established patterns>
  - Interfaces: <new or changed signatures, types, or data shapes>
  - Verification: <command and expected observable outcome>

## Decision Log
- <decision> — <rationale> (<date>)

## Notes
<constraints, decisions, risks, dependencies, and carry-over context>
```

For significant or multi-session plans, load `invoke-subagent` and request an independent review from a subagent started with `hc run --bg`, using a top-tier approved model and a read-only task (allow `bash` only for read-only tracker inspection, stated in the prompt). Review against the PRD, RULES, affected code, and existing backlog; address Critical and Important findings and present the revised plan. Skip review for small or single-session plans.

Present the final plan and obtain user approval before execution. After approval, process the plan's `create:` entries with `work-tracking` and replace each with the returned URL before `/dev` begins. Linked existing items are updated during execution per `work-tracking`.
</output>
