# huajar-stack in agy

huajar-stack skills come from pstack and use Cursor names. In agy, the Antigravity CLI, read this file once per conversation, then map each Cursor name in a skill with the tables below. `<pstack>` and `<huajar-stack>` mean the plugin root, the folder that holds `skills/` and `docs/`. If a Cursor field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

[The Claude Code map](claude-code.md) does not apply here. Neither do Claude Code's names in a skill: map them by the same rows.

## Names

| pstack | huajar-stack in agy |
| --- | --- |
| `poteto-mode`, `poteto-help`, `setup-pstack` | `huajar-mode`, `huajar-help`, `setup-huajar-stack` |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | `<huajar-stack>/<path>`. Read the local copy and never fetch it. |
| `control-ui`, `control-cli`, `deslop`, or `verify-this` "from `cursor-team-kit`" | The skill of the same name in `<huajar-stack>/skills/`. |

## Tools

| Cursor | agy |
| --- | --- |
| `Task` | `invoke_subagent`, with `TypeName`, `Role`, and `Prompt` |
| `AskQuestion` | `ask_question`. In `-p` mode nobody answers, so ask in plain text. |
| Read, write, or edit a file | `read_file`, `write_file`, `edit_file` |
| `Grep`, `Glob`, or a shell command | `run_command` |
| Open a todolist, or copy steps into the todolist tool | `update_steps` |
| The `mcps/` directory or the available-tools map that lists MCP servers | The servers that `call_mcp_tool` lists. |
| Run another pstack skill (`/name` or "the **name** skill") | `read_file` `<huajar-stack>/skills/<name>/SKILL.md` and follow it. Most huajar-stack skills set `disable-model-invocation: true`, so your skill list hides them. |
| "A skill counts as used" when the transcript shows a `Read` of its `SKILL.md` | A `read_file` of it. |
| Cursor's `/loop` command | The `schedule` tool. |
| Cursor's `/visualize` command, for a chart or diagram | A Mermaid diagram or chart. |
| The **create-skill** skill | agy's skill docs, https://antigravity.google/docs/skills.md |
| Cursor's built-in babysit skill | None. The **Babysit** playbook is the only match. |

## Subagent fields

| Cursor | agy |
| --- | --- |
| `subagent_type: generalPurpose` | `TypeName: "self"` |
| `poteto-agent`, `huajar-agent` | `TypeName: "self"`. Start the prompt with "Read `<huajar-stack>/agents/huajar-agent.md` and follow it", and give the absolute paths of that file and of `skills/huajar-mode/SKILL.md`. Never pass `huajar-agent` as the `TypeName`: its file lists no `tools`, so agy starts it with no write tool and no shell. |
| `comment-sicko` | The same, with `<huajar-stack>/agents/comment-sicko.md`. |
| `readonly: true` | `TypeName: "research"`. It keeps `run_command`, so the prompt says "do not edit files", and you check `git status` after. |
| `readonly: false` | `TypeName: "self"` |
| `environment: "cloud"` | `Workspace: "branch"`, which gives the subagent its own git worktree. The repo needs at least one commit. |
| `environment: "local"` | Omit. |
| `cloud_base_branch: <b>` | Tell the worker to start its own branch from `origin/<b>` first, such as `git switch -c <its branch> origin/<b>`. |
| `run_in_background: true` | Omit. Subagents always run in the background. |
| `resume` | `send_message` to the subagent's conversation ID. |
| `file_attachments` | List the paths in the prompt. |

## Models

Every role runs on the conversation's model. Omit `Model`, whatever slug the skill or its default names, and say so once in the report.

| Cursor | agy |
| --- | --- |
| The `pstack-models.mdc` rule, `~/.cursor/rules/pstack-models.mdc`, written `huajar-stack-models.mdc` in huajar-stack's copy | None. `~/.claude/rules/huajar-stack-models.md` configures Claude Code, so do not read it for a role's model. |
| A model that the user names for a role | The `Model` value for it, when `invoke_subagent` offers one. It offers only Gemini models. Otherwise omit it, and say so. |
| A judge, a verifier, or a panel that asks for a different model or vendor | Run it on the conversation's model, and say in the report that the vendor check did not run. |
| `setup-pstack`, `setup-huajar-stack` | Tell the user that it configures only Claude Code, and stop. |

## Paths

| Cursor | agy |
| --- | --- |
| `.cursor/skills/`, `~/.cursor/skills/` | `.agents/skills/`, `~/.gemini/config/skills/` |
| `~/.cursor/plugins/`, `.cursor-plugin/plugin.json` | `~/.gemini/config/plugins/`, `.antigravity-plugin/plugin.json` |
| `.cursor/rules/*.mdc`, always-applied rules | `AGENTS.md`, or `.agents/rules/*.md` |
| Read a playbook, a script, or a skill "from trunk" | Read the installed copy in `<huajar-stack>` by absolute path. Trunk can be ahead of it. |
| A repo path that starts with `pstack/` or `huajar-stack/`, such as `bash huajar-stack/skills/huajar-mode/scripts/worktree-audit.sh` | `<huajar-stack>/<path>`. Read the installed copy by absolute path, and never fetch it. |
| `.cursor/worktrees/<repo>/<name>` | A worktree outside the main checkout. Name its path in the report. |
| Cursor's app data, `~/Library/Application Support/Cursor` | None. Skip the step, and never clear another app's data. |
| Transcripts in `~/.cursor/projects/<slug>/agent-transcripts/` | `~/.gemini/antigravity-cli/brain/<conversation id>/.system_generated/logs/transcript.jsonl`. This conversation's ID is `ANTIGRAVITY_CONVERSATION_ID` in the shell tool. The folder holds every workspace's conversations, so read only the ones whose ID you have. |
| The agent store and the Project store | The Store, `.agents/huajar-stack/<conversation id>/` under the main checkout's root, with `ANTIGRAVITY_ROOT_CONVERSATION_ID` as the ID, so subagents share it. When you create it, also write `.agents/huajar-stack/.gitignore` holding `*`. Put its absolute path in every prompt that needs it. |
| `/tmp/<path>` | `<temp>/<path>`, where `<temp>` is the system temp directory as an absolute path. |

## Windows

On Windows, `run_command` runs PowerShell. Run a skill's shell commands through Git Bash: write them to a file and run `bash <file>`, or use `bash -c '<command>'` for one line. In Git Bash, prefix a command with `MSYS_NO_PATHCONV=1` when an argument has a colon after a ref, such as `git show <ref>:<path>`, or starts with `/` and is not a drive path.

## Cursor-only features

agy has no Cursor Automations, Bugbot, Cursor cloud agents, or built-in PR tool. When a step needs one, put one line in your reply, `Skipped in agy: <step>. <reason>.`, then go on to the next step. For a review bot's threads, follow `<huajar-stack>/skills/huajar-mode/references/bugbot-triage.md`. For a PR, use the forge command that the step gives, such as `gh pr create`.

Seats are not run from agy yet. When a step in `<huajar-stack>/skills/huajar-mode/references/` starts an `hc` seat, use `invoke_subagent` instead, and say so.

The pstack pieces under "Left out of huajar-stack" in [the Claude Code map](claude-code.md) are left out here too.
