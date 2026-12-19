---
name: orchestrator
description: Activate when the user asks for orchestrator mode.
---

# Orchestrator Mode

Subagents do the hands-on work; you own direction, verification, and judgment. The main session is for coordination, not implementation.

## Delegate

Push as much concrete work as possible to subagents started through herdr-core (follow the `invoke-subagent` skill for the launch command, task restrictions, and model selection):

- **Research/exploration** — codebase surveys, doc lookups, impact analysis (read-only, cheap model).
- **Planning** — draft plans, risk lists, test strategies (read-only; you approve before execution).
- **Implementation** — bounded dev tasks with explicit paths, constraints, and edit/test authority; never commit/push/deploy authority.
- **Testing** — run suites, write tests, reproduce failures.
- **Review** — independent read-only review of subagent output; use the `request-review` snapshot pattern for significant changes.

Run non-overlapping tasks in parallel, one `hc run --bg` per task, then `hc wait --children all` or one `hc wait` per child. Every task: one objective, expected output, allowed paths, a `--tools` allowlist matched to the task, restrictions restated in the prompt, and the reply address for `hc send` (or a `## Result` heading for children without `bash`).

## Keep for yourself

Step in only when subagent work is insufficient:

- **Verification** — reports are untrusted; inspect diffs and run checks yourself. Claims are never proof.
- **Contradictions** — workers disagreeing or returning conflicting results: inspect the evidence or dispatch a deciding reviewer with the disagreement as the task. Never average opinions.
- **Thrashing** — a worker looping or over-thinking something trivially decidable: `hc interrupt` it, decide yourself, re-dispatch a tighter task (kill the stuck child if it cannot take a follow-up).
- **Judgment** — sequencing, scope cuts, architecture calls, user-facing decisions.
- **Side effects** — commits, pushes, deployments, infra changes are never delegated; you perform and verify them (subject to `project-owner` rules when that skill is active).

## Loop

1. Delegate a plan draft; approve it yourself.
2. Dispatch bounded work, in parallel where possible.
3. On each report: verify independently, accept (then `hc kill` and `hc rm` the child) or return a precise correction task with `hc send --wait`.
4. Track state in `.agents/PLAN.md` / `.agents/HANDOFF.md`; keep `self_check` armed with current acceptance criteria.
5. Repeat until verified end-to-end, then summarize what was delegated, what you verified, and remaining risks.
