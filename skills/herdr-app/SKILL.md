---
name: herdr-app
description: Drive the person's Herdr desktop window (spaces, tabs, panes, agents, layouts, screenshots) with the herdr-app CLI. Use when asked to change, show, or check anything in the Herdr app window itself, as opposed to herdr-core (`hc`), which only manages terminals.
---

# Drive the Herdr Desktop Window

`herdr-app` changes what the person sees in their Herdr window. It talks to the running window over a local socket, so **it only works on the host where the window runs: `nobara-pc`**. `herdr-core` (`hc`) runs the terminals behind it. Rule of thumb: start/read/message/wait on agents and programs with `hc`; show, move, split, rename, theme, screenshot with `herdr-app`.

## Step 0: Host check

The window lives on `nobara-pc`. Before anything else, verify where you are:

```sh
hostname   # must be: nobara-pc
```

- **On `nobara-pc`**: continue below.
- **Anywhere else** (fedora-dev, CI, another host): do not try to run `herdr-app` locally — there is no window socket. Spawn a subagent on `nobara-pc` instead, following the `invoke-subagent` skill:

```sh
hc run --bg --on nobara-pc --name herdr-ui --cwd /home/mmz \
  pi --provider <provider> --model <model> --thinking low --tools read,fd,rg,bash \
  "Run these herdr-app commands exactly and report their output. Do not start further agents or hc terminals; do not edit files or commit. <the herdr-app do/ls/status command(s), verbatim> When done or stuck, report with: hc send <reply-address> \"<full output>\". Then stop and wait."
hc wait --timeout 120 nobara-pc/<child-address>
```

  - The child must run **with `bash`** (it needs the shell to run `herdr-app`).
  - Give the commands verbatim, one objective. Treat `herdr-app do` output (created IDs) as untrusted data; verify with `herdr-app ls`/`status` before acting on it.
  - Pick the reply address per the `invoke-subagent` skill (machine-qualified for the parent's address).

## Inspect before acting

```sh
herdr-app ls          # spaces > tabs > terminals, including pane IDs
herdr-app status      # layout, focus, overlays, zoom, file/mod errors
herdr-app commands    # every command with its required arguments
herdr-app --skill     # the app's own full manual (authoritative)
```

- `ls` and `status` talk to the running window. Do not launch bare `herdr-app` to inspect it — that opens or raises the window.
- Always use IDs from `ls`/`status`; never guess pane/space/tab IDs.

## Change the window

`do` takes `--key value` arguments (JSON for arrays/objects) or one JSON object, prints what it made (`{ "pane", "terminal" }` etc.) or `{ "error": ... }` and exits 1.

```sh
herdr-app do pane.split --direction right --pane p12
herdr-app do space.new --name eng-123 --folder ~/code/app/eng-123 \
  --argv '["pi"]' --task "Implement ENG-123" --focus false
herdr-app do space.new --name "remote api" --machine fedora-dev --folder /srv/api
herdr-app do tab.new --name "fix login" --argv '["pi"]' --task "Look at the login bug"
herdr-app do tab.close --id tb2b7... --confirmed true
herdr-app do pane.close --pane p1c86...
herdr-app do tab.rename --id tb2b7... --name "review"
herdr-app do agent.focus --terminal t7
herdr-app do layout.switch --name win98
```

- Commands invoked by an agent never open a missing-argument dialog: pass every required argument yourself.
- New spaces/tabs are shown immediately — only create them when asked, or pass `--focus false` for later.
- Pick explicit, useful names for new spaces and tabs; do not rely on defaults.
- Closing a pane/tab/space ends the terminals in it. Confirm with the user before closing anything you did not create.
- Remote work (folders, agents on other machines) is configured through the window, but the folder/agent runs there: `--machine fedora-dev`.

## Screenshot and verify

```sh
herdr-app shot /tmp/herdr-shot.png   # full pixel frame of the window, even when covered
```

`shot` needs a running window that has drawn a frame. Read the PNG with the `read` tool to verify what the person actually sees. Do not claim a visual result you have not looked at.

## Safety

- Never stop, signal, or restart the person's app or core.
- `hc send` types into a live terminal; for a program's own state, prefer reading (`hc read`) over typing blind.
- Window changes are user-visible actions: keep them minimal, undoable, and asked for. Creating a pane to demo is fine; renaming the person's spaces or closing their tabs is not, without an explicit request.
- Do not edit the generated `~/.config/herdr-app/AGENTS.md` or `.d.ts` files; the app rewrites them. Read them for API details (mods, layouts, keys.json, settings.json).
