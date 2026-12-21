# Code mode (agent)

Code mode runs an agentic model inside a working folder: file reading/writing, commands, web search, tasks (todos), MCP tools, with approval for sensitive actions.

## Permission modes

Choose in the context panel:

| Mode | Read | Write | Commands / MCP |
|---|---|---|---|
| **Manual** | free | approval asked | approval asked |
| **Accept edits** | free | free inside folder | approval asked |
| **Plan** | free | forbidden (plan only) | forbidden |
| **Auto** | free | free | free except dangerous commands |
| **Bypass** | free | free | everything free (warning + confirmation) |

Clearly destructive commands (`rm -rf`, `git push --force`, `format`, `shutdown`…) always require approval outside Bypass.

## Agent loop: steps, resume and loops

- **Step limit**: adjustable in **Settings → General → Max agent steps** (8 to 200, default **60**; former fixed limit: 24). One step = one model call (+ requested tools).
- **Continue**: when the limit is reached (or a loop stops), a banner offers a **Continue** button that resumes the agent on the existing history without starting over.
- **Useless loops**: if the model requests exactly the same tool-call batch 3 times in a row (names + arguments compared regardless of key order), the loop stops with a "loop detected" message and the Continue button.
- **Errors**: a model failure (authentication, network…) no longer shows a misleading step-limit message; the real error is kept and the finish reason is `error`.

## Built-in tools

`list_dir`, `read_file`, `glob`, `grep`, `edit_file`, `write_file`, `run_command`, `todo_write`, `web_search`, `web_fetch`, plus MCP server tools prefixed `mcp__<server>__<tool>`. Web data is treated as untrusted.

## Checkpoints and diffs

Before each batch of writes a checkpoint is created (affected files). The side panel lets you restore an earlier state, review diffs, comment a line (the comment is sent to the agent) and follow tasks.

## Tool modes for non-agentic models

- **Native**: provider tool calls (recommended).
- **Conversation (no tools)**: project context is injected, text replies; suggested code blocks are not executed automatically.
- **Prompt tools** (experimental): the model replies with a JSON block `{"tool": "...", "input": {...}}`, executed by Confluo after validation.

## Sessions and external agents

- Each Code session is tagged `code` + working folder (`ws:…`), separate from Chat conversations.
- External agents (ACP or CLI wrapper, e.g. Rovo Dev) can be chosen in the agent selector; they create sessions tagged `agent:<id>`.
- Sending while a turn is running: the message is queued as a **steering message** and inserted at the next step.
- Stop: Stop button or `Esc`; running commands are killed. The button shows "Stopping…" until generation finishes, and text produced so far is kept (`Generation stopped.`).

## Importing free-pi / pi / Rovo Dev sessions

- **Import** button (history icon) in the **Code** mode sidebar header.
- A preview is shown before import: destination (**Code mode**), source, working folder, model, message count, tool calls and modified files. Original files are **never** modified, moved or deleted.
- Each imported session is an **independent copy** in Code mode (tag `code`, discrete "Imported · source" badge) with its working folder (`ws:`), its model, messages, tool calls/results and edits (diffs).
- Sessions imported before the fix (stored in Chat) are reclassified to Code automatically at startup, without data loss.
- Deleting an imported session does not touch the original; it is no longer offered for import and cannot be recreated.

## History deletion

- Single or bulk deletion: the conversation, its messages, its search index and its Code events are deleted in a single transaction, then the absence of leftovers is verified in the database.
- On failure, the dialog shows the exact error and a **Retry** button; for bulk deletion, remaining conversations are retried together.
- Bulk deletion is serialized in storage (`BEGIN IMMEDIATE` transaction, single write queue, WAL, 30 s timeout): no more "database is locked".
