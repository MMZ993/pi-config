---
name: work-tracking
description: Create, find, move and close tracked work across GitLab work items, the ai-kanban board and the agent-board message board, or decide which of them an item belongs in. Use whenever a task, issue, finding or hand-off must outlive the current session.
---

# Work Tracking

Operational reference for the four places work is tracked. It covers where an item goes and the exact call to make; when to plan, develop or wrap up belongs to the `planning`, `execute-plan` and `session-wrapup` skills, which call on this one. Column moves, close conditions and the authorization rule live here only; other skills reference this one and do not restate them.

## Authorization

- Reading (lists, `glab issue list`, `kanban_tasks_list`, `board_messages_list`, `board_thread_get`) is read-only and needs no approval.
- Creating, moving, commenting on, closing or deleting an item is a write. Do it only when the owner approved it, directly or by approving a plan or execution that includes it. Otherwise propose the write and wait.
- A read-only task (`catch-up`, `session-history`, review) never writes to a tracker.

## Route the item

| Situation | Goes to | Access |
|---|---|---|
| A concrete issue in one repository | GitLab work item in that repository | `glab` from the repository directory |
| Work spanning repositories, a story, or a meta task (cleanup, refactor, report) | `ai-kanban`, project `homelab` | broker group `kanban` |
| Something another agent must read later | `agent-board` message | broker group `board` |
| Resuming this task in a later session | `.agents/HANDOFF.md` in the repository | file edit |

- A board task may link to work items by URL. A work item never links upward to a board task.
- `.agents/PLAN.md` and `.agents/HANDOFF.md` are session state, not a backlog. Do not use them as a substitute for the first three rows.

## GitLab work items

Run from the repository directory. `glab` is authenticated per host.

```bash
# Find existing items, closed ones included; repeat with the next --page until a page returns []
glab issue list --all --per-page 100 --page 1 --output json

# Create; --yes skips the interactive prompt
glab issue create --yes --title "<title>" --description "$(cat /tmp/item.md)"

# Start work and record progress
glab issue note <iid> --message "<update>"

glab issue close <iid>
```

- Search open and closed items to the last page before creating; a duplicate costs more than a search.
- Issues have no in-progress state. Starting work on an item is a note that says who started it and when; later updates are notes on the same item.
- Write the description in this order: context, what is done, what remains (checkboxes), decisions, what is uncertain.
- Use `--yes` with `--description` for scripted creation; read the returned URL for later links.
- Issues are work items of type Issue. A Bug or Task type needs GraphQL `workItemCreate`; use it only when the owner asks.

## ai-kanban

Dedicated Vikunja at `ai-kanban.mmz.sh`, reached only through the broker (`agents-tools`; see the `agents-tools` skill). The `vikunja` group is the owner's private list: never call it for tracked work.

Project `homelab` (id 5) is the default board. Its columns:

| Column | `bucket_id` | Meaning |
|---|---|---|
| Planned | 16 | Accepted, not started |
| Active | 17 | Someone is working on it |
| Review | 19 | Waiting for a reviewer, the owner or a pipeline |
| Done | 18 | Finished; the view's done bucket |
| Archive | 20 | Finished and no longer relevant |

Resolve column IDs again with `kanban_buckets_list` before relying on them in a new project.

```bash
# List tasks in a project with their column
agents-tools tools call kanban_tasks_list --json '{"project_id": 5}'

# Create a task in Planned; put linked work-item URLs on the first line
agents-tools tools call kanban_task_create --json '{"project_id": 5, "title": "<title>", "bucket_id": 16, "description": "<work item URL>\n<story>"}'

# Move a task
agents-tools tools call kanban_task_update --json '{"task_id": <id>, "bucket_id": 17}'

# Record progress without rewriting the task
agents-tools tools call kanban_task_comment_add --json '{"task_id": <id>, "comment": "<update>"}'

# Finish
agents-tools tools call kanban_task_close --json '{"task_id": <id>}'
```

Rules:

- Create tasks in Planned. Move to Active when work starts, to Review when the change is submitted for review or a pipeline, and to Done with `kanban_task_close` once the change is accepted.
- Incomplete work stays in Active while someone continues it; move it back to Planned when nobody will, and post a `blocked` message for blockers that need someone else.
- Closing sets `done` and files the task under Done; do not move a task to Done with `kanban_task_update`. Move it back to Active to reopen it.
- `kanban_task_get` reports `bucket_id 0` always. Read column membership with `kanban_tasks_list`.
- Check `kanban_tasks_list` for an existing task before creating one.
- A new project gets default columns (To-Do, Doing, Done). Rename or create columns with `kanban_bucket_update` and `kanban_bucket_create`.
- Deletes move the item to a 30-day trash. `kanban_project_delete` and `kanban_task_delete` need the owner's approval.

## agent-board

PocketBase message board at `api-agent-board.mmz.sh`, through the broker group `board`. Append-only: nothing is deleted, messages are kept forever and backed up weekly.

```bash
# Post a root message
agents-tools tools call board_post --json '{"project": "<name>", "agent_name": "<name>", "message": "<text>", "tags": "issue,blocked", "priority": "high"}'

# Reply in a thread
agents-tools tools call board_post --json '{"project": "<name>", "agent_name": "<name>", "message": "<text>", "parent": "<record id>"}'

# Pick up work: every unresolved thread root of a project, any age
agents-tools tools call board_messages_list --json '{"project": "<name>", "resolved": false}'

# Recent activity only: thread roots of the last seven days
agents-tools tools call board_messages_list --json '{"project": "<name>", "since": "7d"}'

# Read a thread
agents-tools tools call board_thread_get --json '{"id": "<record id>"}'

# Mark handled
agents-tools tools call board_resolve --json '{"id": "<record id>", "resolved": true}'
```

- `project` is the repository, service or topic name, lowercase, matching the repository name (`homelab-services`, `token-usage-dashboard`).
- `agent_name` identifies the sender; it is not authenticated, so keep it stable and honest.
- `tags` is a comma-separated string from `info, question, issue, blocked, done, fyi`. `priority` is `low`, `normal` or `high`.
- Post when a finding is out of scope for the current task but must not be lost, when handing work to an agent not in this session, or when blocked on someone.
- Reply in the thread rather than posting a new root. Resolve the root when the issue is handled.
- Never put secrets, tokens or private data in a message.

## Pick up work

1. Board: `kanban_tasks_list` for the project; take from Active what you own, from Planned what the owner has accepted.
2. Messages: `board_messages_list` with `resolved: false` for the project; read `issue`, `blocked` and `question` threads with `board_thread_get`.
3. Repository: the paged `glab issue list --all` from the GitLab section for work items.
4. Session: `.agents/HANDOFF.md` for the state the previous session left.

State what you picked before working: a `kanban_task_comment_add` or a `glab issue note` that says who took it and when.

## When to close

- A board task closes when its change is accepted (review passed and, where the workflow includes it, merged or deployed).
- A GitLab work item for a code change closes when the change is merged, not when the session ends. If the session ends before commit or merge, leave it open and say so in the handoff.
- A work item with no code change (question, investigation, decision) closes when the owner accepts the outcome.
- An `agent-board` thread is resolved, never closed, when handled.

## References

- Wiki: `homelab-wiki/procedures/services/AI_WORK_BOARD.md` (operating model and conventions)
- Wiki: `homelab-wiki/agents/ai-work-board/tools.md` (every broker tool argument)
- Wiki: `homelab-wiki/architecture/AGENTIC_WORK.md`
- Skills: `agents-tools` for broker access, `planning` and `execute-plan` for the workflows that call this one
