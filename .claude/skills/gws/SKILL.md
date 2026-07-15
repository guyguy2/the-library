---
name: gws
description: "Google Workspace CLI: Gmail, Drive, Calendar, Sheets, Docs, Tasks, Contacts, Chat, and more."
metadata:
  version: 0.22.5
  openclaw:
    category: "productivity"
    requires:
      bins:
        - gws
    cliHelp: "gws --help"
---

# gws - Google Workspace CLI

> **PREREQUISITE:** Read `../gws-shared/SKILL.md` for auth, global flags, and security rules. If missing, run `gws generate-skills` to create it.

```bash
gws <service> <resource> <method> [flags]
gws schema <service.resource.method> [--resolve-refs]
```

## Services

| Service | Description |
|---------|-------------|
| `gmail` | Send, read, and manage email |
| `drive` | Manage files, folders, and shared drives |
| `calendar` | Manage calendars and events |
| `sheets` | Read and write spreadsheets |
| `docs` | Read and write Google Docs |
| `slides` | Read and write presentations |
| `tasks` | Manage task lists and tasks |
| `people` | Manage contacts and profiles |
| `chat` | Manage Chat spaces and messages |
| `forms` | Read and write Google Forms |
| `keep` | Manage Google Keep notes |
| `meet` | Manage Google Meet conferences |
| `classroom` | Manage classes, rosters, and coursework |
| `admin-reports` | Audit logs and usage reports |

## Gmail Helper Commands

| Command | Description |
|---------|-------------|
| [`+send`](../gws-gmail-send/SKILL.md) | Send an email |
| [`+triage`](../gws-gmail-triage/SKILL.md) | Show unread inbox summary (sender, subject, date) |
| [`+reply`](../gws-gmail-reply/SKILL.md) | Reply to a message (handles threading automatically) |
| [`+reply-all`](../gws-gmail-reply-all/SKILL.md) | Reply-all to a message (handles threading automatically) |
| [`+forward`](../gws-gmail-forward/SKILL.md) | Forward a message to new recipients |
| [`+read`](../gws-gmail-read/SKILL.md) | Read a message and extract its body or headers |
| [`+watch`](../gws-gmail-watch/SKILL.md) | Watch for new emails and stream them as NDJSON |

## Discovering Commands

Before calling any API method, inspect it:

```bash
# Browse a service's resources and methods
gws <service> --help

# Inspect a method's required params, types, and defaults
gws schema <service>.<resource>.<method>
```

Use `gws schema` output to build your `--params` and `--json` flags.

