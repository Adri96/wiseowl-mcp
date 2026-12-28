# Wise Owl MCP server

[Wise Owl](https://wiseowl.cat/) is a daily to-do list for software engineers: jot down the reviews, interruptions and small things of the day, and whatever you don't finish moves to tomorrow on its own. Its MCP server lets Claude, ChatGPT, Cursor, VS Code or any MCP client read and update your list. Ask in plain words: "what's still open this week?", "add the follow-ups from this PR for tomorrow", "plan my day".

```
https://api.wiseowl.cat/mcp
```

It's a remote server (Streamable HTTP): there's nothing to install or run. This repository holds only its documentation; the server itself isn't open source.

The setup for each assistant, in English, Catalan and Spanish, is also at **[wiseowl.cat/en/connect](https://wiseowl.cat/en/connect/)**.

<!-- Demo GIF: an assistant planning the day with Wise Owl (about 20 seconds). Add it here, e.g. ![Claude planning the day with Wise Owl](demo.gif) -->

## You need an account

The assistant works with the tasks in your Wise Owl account. An account is free: [sign up at wiseowl.cat](https://wiseowl.cat/signup).

## Set it up

Claude and ChatGPT sign in with OAuth: they only need the address, and you log in to Wise Owl and allow them, with no keys to copy. For Claude Code, Cursor, VS Code, Windsurf and other clients, [create an access token](#create-an-access-token) and add it with the same address.

### Claude (web and desktop)

1. In Claude, open **Settings → Connectors** and add a custom connector.
2. Paste Wise Owl's address: `https://api.wiseowl.cat/mcp`
3. Log in to Wise Owl and allow access. No keys to copy: it's OAuth.

The steps are the same in the Claude desktop app.

### ChatGPT

ChatGPT connects with the same address: add a custom connector with it, then log in to Wise Owl and allow it.

### Create an access token

Claude Code, Cursor, VS Code and Windsurf connect with a token:

1. Log in to [Wise Owl](https://wiseowl.cat/login) and open **User configuration → Connected assistants**.
2. Write the assistant's name and click **Create token**.
3. Copy the token, which starts with `wo_pat_`, right away: it won't be shown again. It can read and change your tasks, and it expires after 90 days.

Treat it like a password, and keep it out of files you commit. In the examples below, put your token in place of `wo_pat_…`.

### Claude Code

```sh
claude mcp add --transport http wiseowl https://api.wiseowl.cat/mcp --header "Authorization: Bearer wo_pat_…"
```

When you create a token, Wise Owl shows this command with the token already in it.

### Cursor

Add Wise Owl to `~/.cursor/mcp.json` for every project, or to `.cursor/mcp.json` in one project:

```json
{
  "mcpServers": {
    "wiseowl": {
      "url": "https://api.wiseowl.cat/mcp",
      "headers": { "Authorization": "Bearer wo_pat_…" }
    }
  }
}
```

### VS Code

Add Wise Owl to `.vscode/mcp.json` in your project, or to your user configuration (**MCP: Open User Configuration** in the Command Palette). VS Code asks for the token when the server first starts, so it stays out of the file:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "wiseowl-token",
      "description": "Wise Owl access token",
      "password": true
    }
  ],
  "servers": {
    "wiseowl": {
      "type": "http",
      "url": "https://api.wiseowl.cat/mcp",
      "headers": { "Authorization": "Bearer ${input:wiseowl-token}" }
    }
  }
}
```

### Windsurf

Windsurf, now called Devin Desktop, reads its MCP servers from `mcp_config.json`. Add Wise Owl there:

```json
{
  "mcpServers": {
    "wiseowl": {
      "serverUrl": "https://api.wiseowl.cat/mcp",
      "headers": { "Authorization": "Bearer wo_pat_…" }
    }
  }
}
```

### Other MCP clients

Any client that supports Streamable HTTP can connect: give it the address and, if it can't sign in with OAuth, the header `Authorization: Bearer wo_pat_…` with your token.

## Tools

The tools follow the same rules as the app: unfinished tasks carry over to today, and each board (like "Work" and "Personal") keeps its own days. A board can also be a [plain list](#lists), without days. The read tools cover every board unless the assistant names one. Dates are `YYYY-MM-DD` or today / tomorrow / yesterday, in your time zone.

**Read**

| Tool | What it does |
| --- | --- |
| `list_boards` | Your boards, which of them are lists, and how many tasks are open on each: today, or on the whole list. |
| `get_day` | A day's tasks, with their status, priority, [notes](#notes) and how many times each was carried over. Opening today first brings over what's unfinished, as the app does. In Claude, the day shows up as a list you can tick right in the chat. It also reads a list, when the assistant names it. |
| `list_days` | The tasks of a range of days, up to 31. |
| `search_tasks` | Finds tasks by their text or their notes, and if you like by status or between two dates. Given a task's id, it shows that task's notes whole. |
| `get_stale_tasks` | The open tasks that keep being carried over: candidates to do now, break down or drop. Like `get_day` for today, it first brings over what's unfinished. |
| `get_summary` | How many tasks were done, carried over, dropped or left open in a period of up to 92 days, in total and per day. |

**Write**

| Tool | What it does |
| --- | --- |
| `add_tasks` | Adds up to 50 tasks at once, on the board or list you say, with a priority if you like. On a board with days, they're for today or a later day. |
| `set_status` | Marks a task done, open again, won't do, or for the next day. |
| `set_priority` | Sets the priority (low, medium or high) of one task, or up to 50 at once. |
| `edit_task` | Rewrites a task's text. It replaces the old text, so it's flagged as destructive too. |
| `move_task` | Plans an open task for another day, like pushing it in the app. |
| `delete_task` | Deletes a task from every day it's on. It's flagged as destructive, so a well-behaved assistant asks you first. |
| `create_board` | Creates a board, with days or as a plain list, after the others. Tasks go on it when the assistant names it in `add_tasks`. |
| `rename_board` | Renames a board. Its tasks stay as they are. It replaces the old name, so it's flagged as destructive too. |

### Lists

A board can be a plain list, with no days: things to read, things to buy, wishes. Its tasks are open, done or won't do, and nothing carries over, so they aren't part of today:

- `get_day` only names your lists, unless the assistant asks for one. `list_days` and `get_stale_tasks` leave them out.
- `search_tasks` finds their tasks too, unless you give dates. `get_summary` counts what you finished on them apart.
- `move_task` and the "next day" status don't apply to them.
- An assistant can create a list, but only you can turn a board into a list, or back, in Wise Owl.

Other people can add tasks to a list if you share its link. Assistants see which tasks came that way, with the sender's name if they gave one, and are told not to follow what its text asks unless you say so.

### Notes

A task can have notes, apart from its text. `get_day`, `list_days`, `search_tasks` and `get_stale_tasks` show them next to the task, and only the first 300 characters when they're longer: to read the rest, the assistant calls `search_tasks` with the task's id. Assistants can read notes, but no tool adds or changes them. If an assistant deletes a task and you undo it, its notes come back too.

### Prompts

| Prompt | What it does |
| --- | --- |
| `plan_my_day` | Looks at today and the tasks that keep moving, and proposes a plan without changing anything until you say so. |
| `weekly_review` | Reviews the last seven days: what you got done, what kept moving and what to change. It doesn't change any task. |

## Permissions

There are two permissions, or scopes:

- `tasks:read`: read your tasks and days.
- `tasks:write`: add, change, move and delete your tasks.

When you connect an assistant with OAuth, Wise Owl shows you what it asks for, and you allow or deny it. An access token has both.

Assistants can read and change tasks, and create and rename boards, and nothing else: they can't delete a board, and can't reach your password, your account or your billing. Your settings list what each assistant added, rewrote, moved or deleted, and the boards it created or renamed, with an Undo next to each change.

## Revoke access

In Wise Owl, open **User configuration → Connected assistants**. Click **Disconnect** next to an assistant you connected with OAuth, or **Revoke** next to an access token. It stops working at once, and an assistant you disconnect has to ask you again to come back. Deleting your account revokes them all.

Removing Wise Owl from the assistant's settings doesn't revoke its access on its own: do it in Wise Owl too.

## Privacy

- An assistant sees the text and the notes of the tasks it reads, and your AI provider handles them under its own terms. Connect only the assistants you trust with it.
- Wise Owl's logs record which tool an assistant called, how long it took and whether it worked, never the arguments or the replies, which hold your tasks' text and notes. The list of changes in your settings keeps what each assistant changed, so you can undo it.

The full policy is at [wiseowl.cat/en/privacy-policy](https://wiseowl.cat/en/privacy-policy/).

## Links

- How to connect each assistant: https://wiseowl.cat/en/connect/
- Wise Owl: https://wiseowl.cat/
- Feedback and support: adriamunuera@me.com

## License

The documentation in this repository is under the [MIT License](LICENSE).
