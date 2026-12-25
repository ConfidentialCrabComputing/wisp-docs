---
sidebar_label: Tools
description: Every tool the agent has, what it does, and whether it runs on its own or asks first.
---

# Tools

The agent acts through tools. Each tool has a default decision: `allow` runs it, `ask` waits
for a person. A Rule changes the default, and [Permissions](./permissions.md) explains how.
This page lists the tool names, so you can write a Rule without looking them up first.

`wisp permissions get` shows the tools you are likely to write a Rule for, with the
decision that applies now. It leaves out the agent's own mechanics: `memory_*`,
`preference_*`, `diagnostics_read`, `skill_*`, `spawn_agent`, and a connector's
`list_resources`, `read_resource`, `list_prompts` and `get_prompt`. A Rule for any of them
still works.

## Files

The file tools work in the Session's folder: its Project, or, for a Session without a
Project, a folder of its own under `~/Wisp`.

| Tool | What it does | Default |
| --- | --- | --- |
| `fs_read` | reads a text file; a PDF, `.docx`, `.xlsx` or `.pptx` is turned into text | `allow` |
| `fs_read_media` | shows the agent an image: PNG, JPEG, GIF or WebP | `allow` |
| `fs_list` | lists files and folders | `allow` |
| `fs_glob` | finds files by name pattern | `allow` |
| `fs_grep` | searches file contents | `allow` |
| `fs_write` | creates or overwrites a file | `ask` |
| `fs_edit` | replaces exact text in a file | `ask` |
| `deliver_file` | sends you a file from the folder, attached after the answer; see [Voice and files](./voice-and-files.md) | `allow` |
| `generate_image` | makes a picture from a description and saves it in the folder as a JPEG; see [Pictures the agent makes](./voice-and-files.md#pictures-the-agent-makes) | `allow` |

How far they reach follows the [sandbox](./sandbox.md) switch:

- **Sandbox on:** a path outside the folder is refused.
- **Sandbox off**, the default: a path outside the folder is allowed, but every such call
  asks, on a card that names where it lands, whatever the Rules say. Under `wisp run` it is
  refused.

`generate_image` is the exception: its path must stay inside the folder whatever the switch,
and a path outside it is refused, never asked.

Either way some paths are always refused: Wisp's data directory (`~/.wisp`), the Project's
own `.wisp/` (except `.wisp/mcp.json`, which can be read), `.env` files (`.env.example`,
`.env.sample` and `.env.template` excepted), `/etc`, and the secrets in your home folder,
such as `~/.ssh`, `~/.aws`, `~/.gnupg`, `~/.npmrc`, `~/.gitconfig`, shell history and the
macOS Keychain.

## Shell

| Tool | What it does | Default |
| --- | --- | --- |
| `bash_run` | runs a shell command, in a [sandbox](./sandbox.md) | `ask` |
| `task_output` | reads what a background command wrote since the agent last read it | `allow` |
| `task_stop` | stops a background command | `allow` |
| `task_list` | lists the conversation's background commands | `allow` |

Read [`bash_run`](./permissions.md#bash_run) before you allow it: the
[sandbox](./sandbox.md) is off by default, and once on it keeps a command inside its folder,
but its network is on. By default a command stops after 30 seconds (`bashTimeout`) and
its output is cut at 100,000 characters (`bashMaxOutput`); the agent can set either for one
command.

The agent can also start a command in the background (a dev server, a watcher, a long build)
and go on working. The command still asks like any `bash_run`. It keeps running after the
turn ends, with no time limit unless the agent sets one, and stops when you stop it, when
the conversation is deleted, or when Wisp quits. A conversation runs at most 8 at once
(`backgroundTasksMax`). The task tools reach only that conversation's own background
commands, so they don't ask. A run nobody watches over (a scheduled job, a `policy` Run)
cannot start one.

## Schedules

The agent can make a [scheduled job](./schedules.md) from a chat: "every weekday at nine,
summarise my inbox".

| Tool | What it does | Default |
| --- | --- | --- |
| `schedule_create` | creates a job | `ask` |
| `schedule_update` | changes a job | `ask` |
| `schedule_delete` | deletes a job | `ask` |
| `schedule_list` | lists the jobs | `allow` |
| `schedule_pause` | pauses a job | `allow` |

These tools differ from the rest in two ways:

- **They are offered only to a Run a person can answer.** A Run in the `policy` mode, which
  is the default for `wisp run` and `/v1`, and every Run a job fires, does not see them at
  all, whatever the Rules say.
- **Creating, changing or deleting a job asks every time.** A Rule or a Project bypass that
  says `allow` is still an `ask` for these three. A `deny` is still a `deny`.

A Run from a chat sees only that chat's jobs.

## Skills

| Tool | What it does | Default |
| --- | --- | --- |
| `skill_invoke` | runs a [Skill](./skills.md) by name | `allow` |
| `skill_fs_read` | reads a file of a Skill | `allow` |
| `skill_fs_list` | lists Skills, or the files of one | `allow` |
| `skill_fs_write` | creates or changes a file of a Skill | `allow` |
| `skill_fs_delete` | deletes a file of a Skill, or the whole Skill | `ask` |

:::warning[The agent writes Skills without asking]
`skill_fs_write` defaults to `allow`. The agent can create or change a Skill in
`~/.wisp/skills/<name>/`, which every Project sees, or in the Project's
`.settings/skills/<name>/`, and no one is asked. A Skill it writes there is offered to later
Runs too. Built-in Skills cannot be changed. To be asked first:

```sh
wisp permissions set skill_fs_write ask
```

:::

## Memory and other agent tools

| Tool | What it does | Default |
| --- | --- | --- |
| `memory_store` | saves a memory, tied to this Session or kept for good | `allow` |
| `memory_recall` | finds memories by text, tag or type | `allow` |
| `memory_update` | changes a memory | `allow` |
| `memory_delete` | deletes a memory | `allow` |
| `memory_get_all` | reads every memory, with no filter | `ask` |
| `preference_get` | reads a stored preference of the user | `allow` |
| `preference_set` | stores a preference of the user | `allow` |
| `spawn_agent` | starts a subagent for part of the task | `allow` |
| `agent_output` | reads what a background subagent has written so far, or its conclusion | `allow` |
| `agent_stop` | stops a background subagent | `allow` |
| `agent_list` | lists the conversation's background subagents | `allow` |
| `diagnostics_read` | reads the Runtime's recent errors and warnings | `allow` |
| `recording_list` | lists meeting recordings | `allow` |
| `recording_read` | reads a recording's transcript | `allow` |
| `recording_search` | searches recordings for a topic | `allow` |
| `recording_delete` | deletes a recording and its transcript | `ask` |

The agent also remembers on its own. After each turn in which it stored nothing itself, the
Runtime asks the model what in the turn is worth keeping and saves that. Before each turn
it adds the memories and preferences that look relevant and points the agent at recordings
that do. A memory the agent marks `project` stays with the chat's Project: only that
Project's chats see it. One marked `project` in a chat with no Project is seen by chats with no
Project. A `global` one is seen by every chat. Both stay until they are deleted, also when the
chat that saved them is.

The Memory setting, in the app's **Settings → General** or with `PUT /v1/settings/memory`,
holds for every chat and applies at once, in a reply already under way too:

| Mode | What happens |
| --- | --- |
| **Shared** (`shared`, the default) | as above: `global` memories and preferences reach every chat, `project` ones their Project's |
| **This project only** (`project`) | a chat in a Project saves and recalls only that Project's memories, its earlier ones included; a chat with no Project only its own, which are deleted with it. Neither sees global memory or preferences; the preference tools answer that they are unavailable |
| **Off** (`off`) | nothing is recalled or saved, on its own or by a tool: each memory and preference tool answers that the user turned Memory off |

Switching modes deletes nothing. Back on **Shared**, the shared memories are recalled again,
and the memories a chat with no Project kept for itself stay its own; when that chat is opened
in a Project, they become the Project's.

## Subagents

`spawn_agent` hands part of a task to a subagent, which works on it with its own tools and answers
with what it found. Wisp picks one of the subagents you have, or makes a general one for the job:

| Subagent | What it does | Tools |
| --- | --- | --- |
| **Explore** (`explore`) | finds and explains the files and code relevant to a question | the read tools and `bash_run` |
| **Plan** (`plan`) | writes a step-by-step plan, with the files to change and the risks | the read tools and `bash_run` |
| **Researcher** (`researcher`) | researches a question on the web and in your files, with sources | the read tools, `bash_run` and the connectors |
| **Reviewer** (`reviewer`) | reviews code or a change and ranks what it finds | the read tools and `bash_run` |
| **Coder** (`coder`) | makes code changes and runs the build and tests | every tool |
| general | anything none of them fits | every tool, or the ones Wisp lists |

In the app, **Subagents** on the right of a chat lists them. You can change any of them: its name,
the description Wisp reads to decide when to use it, its model (the chat's, or one of its own), its
prompt and its tools. **New agent** adds your own, and **Delete** deletes one of yours. A built-in
is never deleted: **Disable** turns it off, so Wisp stops offering it, and **Enable** turns it back on.
**Reset** brings a built-in back as it shipped, turned on, with none of your changes.
They are the same in every chat. Type `@` in a message to name one, and Wisp hands it that part of
the task. Scripts reach the same list on [`/v1/subagents`](reference.md#routes).

You can also talk to one. The sidebar's **Agents** section lists every subagent you have turned on;
click one to open your chat with it. Each subagent has one chat that keeps going: click it again
tomorrow and you are back in the same conversation, and the agent's row shows when it has answered
something you have not read yet. Its **+** adds a subagent, and its settings button opens the
Subagents panel.

For a task of its own, start a fresh chat instead: **New Chat** asks who the chat is with, **Wisp only**
or one of your subagents. A fresh chat with a subagent sits in **Recent chats** with your other chats,
and you can have as many as you like.

Either way the chat works like a new chat with Wisp outside a Project, with a folder of its own, but
the subagent answers with its own prompt instead of Wisp's, still under your rules, with its own tools,
and on its own model if it has one. Wisp itself is built in and cannot be changed. Turning a built-in
off keeps its chats for when you turn it back on; deleting one of yours turns its chats into ordinary
chats with Wisp.

A subagent never starts another subagent and never asks you a question. Its tool calls go through the
same Rules as the agent's own. It has no step or time limit by default; `subagentTimeoutMs` in the
[configuration](./reference.md#configuration) sets a time limit.

The agent can also start a subagent in the background and go on working, or end its turn,
while it runs. A background subagent cannot use any tool that would ask you first: such a
call is refused and the subagent is told so, because once the turn is over there is no chat
to show the question in. It stops when you stop it, when the conversation is deleted, or when
Wisp quits. A conversation runs at most 4 at once (`backgroundAgentsMax`). The agent tools
reach only that conversation's own subagents, so they don't ask. A run nobody watches over
(a scheduled job, a `policy` Run) cannot start one.

In the app, a conversation's background commands and subagents gather in a **Background**
chip above the message box, with how many there are and a dot while one still runs. Click it
to list them: each opens in a side panel, where you can follow what it does, and running ones
can be stopped from the list.

Deleting a conversation that still has background commands or subagents running asks first,
and stops them if you go ahead.

## Connector tools

Each [connector](./connectors.md) adds its own tools, named `mcp__<connector>__<tool>`. Every
one of them defaults to `ask`, whatever the server says about it.

A connector whose server offers resources or prompts also gets four tools that default to
`allow`:

- `mcp__<connector>__list_resources`
- `mcp__<connector>__read_resource`
- `mcp__<connector>__list_prompts`
- `mcp__<connector>__get_prompt`

`wisp permissions get --connector <name>` lists one connector's tools.

### How the agent reaches them

Connector tools are not in the agent's own tool list, so that dozens of them do not crowd
its context. The agent gets a short catalog of them and two tools to use it:

- **`mcp_search`** finds connector tools by what they do and returns each one's arguments.
- **`mcp_call`** runs one connector tool by its name.

So in Wisp Desktop and in the audit log you may see the agent search before it acts. The
first call of a tool whose arguments the agent has not read yet is not run: it gets the
tool's arguments back and calls again. That refused call is expected and changes nothing.

Rules, approval cards and the audit log still use the connector tool's own name,
`mcp__<connector>__<tool>`, never `mcp_call`. The web tools of `wisp_proxy` are the
exception: they are in the agent's own list and called directly.

A subagent or a `fork` Skill that is given a list of tools reaches connectors only when
the list names `mcp_call` or `mcp_search`; then it can use every connector tool its Project
enables. With no list, it gets them as the agent does.

## Web search and fetch

The agent reaches the web through the Wisp proxy's own connector, `wisp_proxy`. It needs no
`wisp connectors add` and no `enable`, and `wisp connectors list` does not show it. Its tools:

| Tool | What it does | Default |
| --- | --- | --- |
| `mcp__wisp_proxy__brave_search` | searches the web | `ask` |
| `mcp__wisp_proxy__fetch_url` | fetches a page as text | `ask` |
| `mcp__wisp_proxy__curl` | sends any HTTP request, `POST` and `DELETE` among them | `ask` |

Like every connector tool they ask, so under `wisp run` the agent cannot search the web
until a Rule allows it. Allow the two that read:

```sh
wisp permissions set mcp__wisp_proxy__brave_search allow
wisp permissions set mcp__wisp_proxy__fetch_url allow
```

:::warning
`wisp permissions allow-connector wisp_proxy` allows `mcp__wisp_proxy__curl` as well, and
that lets the agent send data to any address. Allow the tools one by one unless you mean it.
:::

`mcp__wisp_proxy__brave_search` is there only when the proxy has search set up.
`wisp permissions get --connector wisp_proxy` shows what your proxy offers.
