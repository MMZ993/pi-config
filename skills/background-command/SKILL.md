---
name: background-command
description: Run a slow shell command (build, test suite, CI watch, install, deploy script) in a herdr-core (`hc`) terminal so the session stays reachable, then collect its exit code and output. Use instead of blocking the shell tool.
---

# Run a Background Command

The shell tool holds the session until the command ends: no `hc` messages, no child reports, nothing else gets done. Anything that may take more than a few seconds goes into an hc terminal instead. Verified on `hc 0.1.23`.

## Preconditions

- Running inside an hc terminal: `test "$HC_TERMINAL_ID"`. If unset, say so and stop.
- `hc --help` and `hc run --help` for the installed syntax. Never run bare `hc`; it attaches a TUI.
- Keep short commands in the shell tool. hc is for work that would otherwise block.

## Start

```bash
hc run --bg --name <name> --cwd <absolute-path> [--on <machine>] [--rm] [--no-notify] -- <command> [args...]
hc run --bg --name <name> ... sh -c "<shell pipeline>"
```

- Always `--bg`. Without it the whole output streams into the tool call and you block anyway.
- One quoted string is a shell command (`hc run --bg "cd app && npm test"`); several arguments are a program with arguments. Use `--` before a command that has its own flags.
- `--cwd` must be an absolute path; `~` is not expanded and fails with `spawn_failed`.
- The command returns at once with the address. Use that exact address: `t7` locally, `fedora-dev/t7` remotely. Names resolve only on the machine that owns them.
- `--name` is 1-32 chars of `a-z 0-9 - _`, unique among live terminals.
- Plain programs report no status (`status: null`); `hc wait` on them waits for exit.

Flags that change the record's lifetime:

- Default: the record stays after exit until `hc rm`, so you can read the output. Exit produces a note in your input.
- `--no-notify`: no exit note; use it only when you will `hc wait` anyway.
- `--rm`: removes the record right after exit once a waiting parent has the exit code. **Do not use `--rm` for commands that may finish before you call `hc wait`: the record is removed and the exit code is lost** (`wait` then returns `not_found`). Use it only together with `--no-notify` and only for commands known to run longer than your next step.
- A terminal started from your terminal ends with your program by default (`die_with_parent: true`). `--outlive-parent` only when the user wants it to survive.

## Wait

Never `sleep` or poll. One `hc wait` per tool call.

```bash
hc wait --timeout <seconds> <addr>              # until it exits; returns exit_code
hc wait --output <text> --timeout <s> <addr>    # for servers: until it prints text after the wait started
hc wait --children any                          # next child of yours to finish
```

- Read `reason`: `exit` carries `exit_code`; `output` means the text matched (the program keeps running); `timeout` (default 180 s) is a check-in, not a failure, so wait again in a new tool call; `message` means an `hc send` report to you ended it early and arrives as your next input.
- `run` itself has a 180 s default timeout when used without `--bg`, after which it prints the address and exits 124 while the program keeps running. Do not launch a duplicate; wait on that address.
- If `run` reports a registry save failure, check `hc ls --all` before retrying; the program may already have run.

## Read Output and Clean Up

```bash
hc read --lines <N> <addr>      # screen plus up to N lines of history; text by default
hc read --json --lines <N> <addr>   # {text, complete, how}
hc get <addr> --json            # state, exit_code, reason, cwd
hc kill <addr>; hc rm <addr>    # stop a running job, then remove its record
```

- Read after exit: the output is complete then. While a program is still running you get the screen only, marked incomplete.
- `hc rm` on a finished terminal discards its output; read first.
- Kill and remove only terminals you started; `hc ls` includes the user's other live work.
- For a server (`bun dev`, a port listener): `hc wait --output <ready-text>`, then `hc kill` when done.

## Remote Machines

```bash
hc run --bg --on <machine> --cwd /srv/app -- cargo build --release
hc wait --timeout 900 <machine>/t7
hc read --lines 100 <machine>/t7
```

Use the full `<machine>/tN` address from the launch response. For a short command whose output you need and that will not block, `hc exec --on <machine> [--cwd <dir>] -- <cmd>` runs it with no terminal and prints exactly what it wrote (60 s default, 600 s maximum). Use `hc file read|write|edit --on <machine> <path>` for remote files instead of shell redirection.

## Examples

```bash
# test suite
hc run --bg --name tests --cwd /home/mmz/projects/app -- npm test
hc wait --timeout 600 tests            # exit_code
hc read --lines 80 tests; hc rm tests

# build with known long duration, result only
hc run --bg --rm --no-notify --name build --cwd /home/mmz/projects/app -- cargo build --release
hc wait --timeout 900 build            # exit code; the record is removed after this

# dev server until it prints its banner
hc run --bg --name web --cwd /home/mmz/projects/app -- bun dev
hc wait --output "Local:" --timeout 60 web
# ... later
hc kill web; hc rm web

# CI watch on a remote machine
hc run --bg --on vps --no-notify --name ci -- gh run watch 123 --exit-status
hc wait --timeout 900 vps/t7
```

## Rules

- Do not run destructive or infrastructure-changing commands in the background to avoid confirmation; the confirmation rules are the same as in the shell tool.
- Verify observable results (exit code, output, endpoint), not only that the job ended.
- Never `hc server stop` or restart the user's core; it affects every terminal.
