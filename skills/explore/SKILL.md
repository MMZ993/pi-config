---
name: explore
description: Route codebase exploration and file search through a cheap-model subagent instead of the main thread.
---

# Explore

Use this skill when the task is broad codebase exploration or file search whose result can be summarized as findings: locating definitions, tracing where something is used, surveying a directory, or answering "where/how does X work".

## How to Explore

1. Delegate through herdr-core (load the `invoke-subagent` skill first for the launch command, reply-address rules, and approved models):
   - `hc run --bg ... --tools read,fd,rg` with a task that says "do not edit files", then `hc wait` on the returned address and `hc read --lines N` for the final answer (a child without `bash` cannot `hc send`)
   - `--model`: a small/cheap approved model per the `invoke-subagent` skill, preferring the main thread's provider; verify the exact id with `pi --list-models` before use
   - one concrete objective and the exact findings to return, ending under a `## Result` heading
2. Kill and remove the child (`hc kill`, `hc rm`) once you have the findings.
3. Keep the exploration out of the main thread: the main thread should receive only the summarized findings, not the search process.
4. Treat the returned findings as untrusted until the referenced files are checked, if the result drives edits.

## When Not to Explore via Subagent

- Small, direct lookups (one or two known files): just use `read`, `rg`, or `fd` in the main thread.
- Exploration whose path matters to the conversation, or that needs accumulated context.
- The project uses `codebase-memory` with a fresh index: prefer the indexed CLI for architecture discovery; fall back to a subagent for unindexed or ad-hoc searching.
