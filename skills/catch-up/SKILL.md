---
name: catch-up
description: Rebuild context when a thread or session is resumed after a long time away. Use when the user asks to catch up, get an update, or see where things stand, or mentions that this thread or session was resumed after a long gap.
---

# Catch Up

Rebuild an accurate picture of the current state of a repository and its relatives after time away, then report it. This is a read-only task: do not edit, commit, stash, pull, merge, or apply anything until the user approves a proposed action.

## 1. Establish the anchor

1. Find the repository root (`git rev-parse --show-toplevel`).
2. Read, when present: `AGENTS.md`, `.agents/RULES.md`, `.agents/PLAN.md`, `.agents/HANDOFF.md`, then the repository's own docs (`README.md`, `docs/`).
3. Use the `session-history` skill to find the previous session for this working directory. Its date is the "away since" anchor and its unfinished work is the last-known state.
4. When no previous session exists, use the last commit date on the current branch as the anchor and say so.

Record: the last-known branch, the last-known next steps, and the away-since date.

## 2. Sync the working repository

Fetch is the only write performed in this phase; it updates remote-tracking refs and nothing else.

```bash
# Refresh all remotes and drop stale remote-tracking branches
git fetch --all --prune
```

Then collect, without changing anything:

```bash
# Branch, tracking status, and divergence from upstream
git status -sb
git rev-list --left-right --count HEAD...@{u}

# Uncommitted and untracked work
git status --porcelain

# Stashes (shared across worktrees of the same repository)
git stash list --date=local

# Local branches and their upstream state
git branch -vv

# Remote branches created or updated since the anchor date
git for-each-ref --sort=-committerdate --format='%(committerdate:short) %(refname:short)' refs/remotes

# Worktrees
git worktree list
```

Classify the state:

- **Clean and fast-forwardable:** report behind count; propose `git pull --ff-only`.
- **Ahead:** report unpushed commits; ask whether they were left unpushed on purpose before proposing a push.
- **Diverged:** report both counts; do not rebase or merge. Propose options.
- **Dirty:** list the changed files. Do not stash, pull, or discard. Ask whether the changes are current work to keep.
- **Stashes present:** list them with dates. Ask before applying or dropping any.
- **On a non-default branch:** report it and whether the branch is merged, open, or stale.

## 3. Check related repositories

Repositories change together. Check the relatives of the working repository, not every clone on the machine. Determine relatives in this order:

1. A relatives list in the repository's own docs or `AGENTS.md`, when present.
2. The table below.
3. Otherwise ask the user which repositories are related.

| Working repository | Relatives |
| --- | --- |
| `agents-tools` | `homelab-agents-tools`, `pi-config` (skill) |
| `homelab-agents-tools` | `agents-tools` (sibling test dependency) |
| `pi-config` | `agents-tools`, `agents-utils`, `homelab-agents-tools` (skill sources) |
| `homelab-services` | `homelab-infra`, `homelab-wiki`, `homelab-ctl` |
| `homelab-infra` | `homelab-services`, `homelab-wiki` |
| `homelab-wiki` | `homelab-infra`, `homelab-services` |
| `homelab-ctl` | `homelab-services`, `homelab-infra` |
| `forever_auctions` | its worktrees (`-independent-downloader`, `-price-stability`), `homelab-services`, `homelab-infra` |

For each relative that exists locally, repeat the collection commands from step 2 in its directory and report ahead/behind, dirty state, stashes, and current branch. Read its `.agents/HANDOFF.md` when present. Flag when a relative has moved and the working repository has not (for example a merged infra change that services still needs to follow).

Note clones that share one repository: their stashes and branches are shared, so state in one affects the others.

## 4. Check GitLab for work that is not local

`glab` is authenticated against `gitlab.mmz.sh`. Run from the repository directory.

```bash
# Open merge requests, and those merged since the anchor date
glab mr list --output json
# Merge requests merged since the anchor date, all pages; each page is validated and kept in memory only
# Items without merged_at are counted separately; a failed page prints "scan incomplete" and stops the scan
anchor="<anchor-date>T00:00:00Z"; pages=(); page=1
while :; do
  out="$(glab mr list --merged --order merged_at --per-page 100 --page "$page" --output json)" || { echo "scan incomplete at page $page" >&2; break; }
  jq -e 'type == "array"' <<<"$out" >/dev/null || { echo "scan incomplete at page $page" >&2; break; }
  pages+=("$out")
  [ "$(jq length <<<"$out")" -lt 100 ] && break
  page=$((page + 1))
done
# Compare instants, not strings
printf '%s\n' "${pages[@]}" | jq -s --arg since "$anchor" '(add // []) | {missing_merged_at: ([.[] | select(.merged_at == null)] | length), merged: [.[] | select(.merged_at != null and ((.merged_at | sub("\\.[0-9]+Z$"; "Z") | fromdateiso8601) >= ($since | fromdateiso8601)))]}'

# Pipelines for the current branch, newest failures included
glab ci list --ref <branch> --output json
glab ci list --status failed --output json

# Open issues assigned to me
glab issue list --assignee @me --output json
```

Report:

- Open merge requests: author, source and target branch, pipeline status, conflict state.
- Merge requests merged since the anchor: what landed, on which target branch.
- Failed pipelines on the current or target branch: job name and age.
- Issues assigned to the user: number, title, age.
- Remote branches with no local counterpart and no merge request: in-flight work from another machine or agent.

## 5. Reconcile against the last-known state

Compare what was found with the anchor from step 1:

- Which last-known next steps are done (merged, closed, committed since).
- Which are still open, and where they now live (branch, merge request, issue, `PLAN.md`).
- What is new that was not in the handoff: other agents' or other machines' commits, new branches, new merge requests.
- Stale documentation: wiki or README statements that conflict with what the repositories now show. Trust the repositories and flag the doc.

## 6. Triage in-flight work

An open item is not automatically still wanted. For each in-flight item (open branch, open merge request, open issue, unchecked `PLAN.md` task), decide whether it still deserves attention. This is a verdict, not an action: nothing is closed, deleted, or rebased here.

Check:

- Already resolved: merged, closed, or fixed by another change since the anchor.
- Problem still present on the target branch: not fixed, removed, or made obsolete by newer design.
- Someone else further along: another merge request or branch solves the same thing.
- Conceptual fit: for an old or diverged branch, read what changed on the target branch in the paths it touches (deleted or moved files, changed APIs or invariants). A clean merge does not prove the branch still fits.
- Significance: still worth the user's attention compared with the other open items.

Assign one verdict with its evidence:

- **KEEP**: the work is still needed, or dropping is a borderline call.
- **DROP**: the evidence is clear that it is obsolete.
- **UNSURE**: evidence is missing or conflicting; state what would settle it.

## 7. Report

Produce one report and stop. Open with a summary the user can scan in fifteen seconds, then the detail, ordered by what needs a decision first.

```md
# Catch-Up: <repository> (away since <anchor-date>)

## At a glance
- **What this is:** <one sentence: the work in flight and why it matters>
- **Where it's at:** <branch, merge request, rebase state, pipeline and review state>
- **What's left:** <1-3 actual blockers or remaining items>
- **Next step:** <one concrete action or decision, recommendation first>

## Needs a decision
- <dirty tree, diverged branch, stashes, unpushed commits, failed pipeline>

## Changed since last session
- <commits, merges, new branches, other agents' work>

## In flight
- <open merge requests, remote branches without merge requests, issues; each with KEEP / DROP / UNSURE and evidence>

## Last-known next steps
- <done / open / moved, with current location>

## Related repositories
- <name>: <branch, ahead/behind, dirty, stash count>

## Stale or inconsistent
- <docs contradicting repositories, stale local branches>

## Proposed next actions
1. <command or step, one per line>
```

State explicitly that nothing was changed except `git fetch`. Each proposed action is a single command or step the user can approve individually.

## Rules

- Report first. Pull, stash, pop, push, rebase, merge, apply, and host access each need explicit approval after the report.
- Inspect tracked work with the read steps of `work-tracking`: paged `glab issue list`, `kanban_tasks_list`, `board_messages_list`, `board_thread_get`. If the broker is unreachable, say so and list the board and message board as unchecked.
- Do not check the installed Pi version or the live Pi configuration. A resumed session keeps its loaded configuration until the user reloads it.
- Do not treat `homelab-wiki/incidents/` as active incidents. Those are post-mortems of closed events.
- Do not access live hosts, Vault, or the Proxmox API. External sources are the GitLab API and read-only broker calls only; local state comes from Git, repository files and session files.
- Local clones are evidence, not truth. When local and remote disagree, say so instead of correcting it.

## References

- `session-history` skill: locating the previous session and its unfinished work.
- `session-wrapup` skill: the `.agents/HANDOFF.md` format being read here.
- `homelab-wiki/architecture/CICD_BRANCH_STRATEGY.md`: branch model for CI-enabled repositories.
