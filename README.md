<img src="assets/logo.svg" alt="huajar-stack logo" width="80">

# huajar-stack

huajar-stack is a Claude Code plugin that runs each task to a check. You give it a goal and a check that can pass or fail. Its mode, huajar-mode, picks the playbook that fits the task, runs the steps with skills and subagents, and reports with the evidence. When a task fans out, it gives each parallel worker its own worktree. A role written as an agy or codex entry runs that CLI as a seat in the Herdr app.

## Install

```sh
claude plugin marketplace add huajar/huajar-stack
claude plugin install huajar-stack@huajar-stack
```

Then, in a Claude Code session, pick the model and reasoning effort for each role:

```text
/huajar-stack:setup-huajar-stack
```

### In agy

huajar-stack also installs in agy, the Antigravity CLI:

```sh
agy plugin install https://github.com/huajar/huajar-stack
```

Then type `/huajar-mode` with the goal and the check. Every role runs on the conversation's model there, and agy and codex seats run only from Claude Code.

## Use

Start each task with the mode, the goal, and the check:

```text
/huajar-stack:huajar-mode the export drops rows with empty names. fix it. done when the new test passes and the export of fixtures/users.csv has 120 rows.
```

When you can't tell which skill fits, ask `/huajar-stack:huajar-help`. It answers with a prompt to send and the file the answer came from.

[The guide](docs/guide/README.md) covers the rest in ten short pages.

## Requirements

Claude Code or agy. Some playbooks also call these tools:

- [Bun](https://bun.com/docs/installation), for `watch-pr`
- [jq](https://jqlang.org/download/), for `worktree-audit.sh`
- `gh`, the GitHub CLI, for both
- the Herdr app, with `hc` on `PATH`, for agy and codex seats, and on Windows to drive a CLI or TUI. Open the session in a Herdr app terminal, and the mode starts, watches, and cleans up each seat there.

## For agents

- Read [AGENTS.md](AGENTS.md) before you change this repo.
- Read [the map](docs/harness/claude-code.md) before you follow a skill. Skills taken from pstack use Cursor names, and the map gives the Claude Code name for each. The plugin's hooks print it into the session when a huajar-stack skill starts there. In agy, read [the agy map](docs/harness/agy.md) instead.
- Use the words in [CONTEXT.md](CONTEXT.md).

## Repository layout

```text
skills/huajar-mode/           the mode, its playbooks, its references, and its scripts
skills/<name>/                every other skill: situational skills, principles, setup, and help
agents/                       huajar-agent, which every delegate runs as, and comment-sicko
hooks/                        prints the map when a huajar-stack skill starts
rules/                        tells agy to read its map
.antigravity-plugin/          the agy manifest
docs/harness/claude-code.md   the map
docs/harness/agy.md           the map for agy
docs/guide/                   the guide
.github/                      CI, the check that keeps files taken from pstack in line with it, the Cursor path check, and the hook test
```

## Credits

huajar-stack builds on [pstack](https://github.com/cursor/plugins/tree/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack) by Lauren Tan ([@poteto](https://x.com/poteto)), and follows it at a pinned commit, `9e278fe`. It runs its agy and codex seats on the Herdr app and its `hc` CLI. Files taken from pstack and its companion plugin cursor-team-kit keep their MIT notices in [LICENSE](LICENSE).
