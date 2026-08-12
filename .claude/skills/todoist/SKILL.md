---
name: todoist
version: 3.1.7
description: >
  Invoke this skill for any request involving the user's Todoist tasks, to-do list,
  or projects. Handles: adding tasks with due dates/priorities/projects, completing
  or checking off tasks, viewing today's or upcoming tasks, reviewing recently
  completed work, moving tasks to different projects, creating new projects, and
  setting priorities (p1-p4). Also invoke for natural-language task management
  queries ("what's on my plate today?", "what did I finish this week?", "mark that
  done") -- these require the td CLI to pull live Todoist data and cannot be
  answered without it.
---

# Todoist CLI (td)

## Behavioral guidelines

- Default to human-readable output for single-item views; use `--json` when
  you need to process or filter results programmatically (e.g., counting, sorting)
- Before deleting or completing a task matched by fuzzy name, show what was matched
  and confirm if the match seems ambiguous
- Prefer `id:xxx` references when operating on a specific item found via a
  previous list command, to avoid accidental fuzzy-match errors
- For multi-step workflows (e.g., "move all p1 tasks from Inbox to Work"),
  list first, confirm the set, then act

## Quick Reference

- `td today` - Tasks due today and overdue
- `td inbox` - Inbox tasks
- `td upcoming` - Tasks due in next N days
- `td completed` - Recently completed tasks
- `td task add "content"` - Add a task
- `td task list` - List tasks with filters
- `td task complete <ref>` - Complete a task
- `td task reschedule <ref> [date]` - Reschedule a task (preserves recurrence)
- `td task quickadd|qa "text"` - Quick add via natural language (subcommand form of `td add`)
- `td project list` - List projects
- `td project archived` - List archived projects
- `td project health <ref>` - Project health status and recommendations
- `td project progress <ref>` - Project completion progress
- `td project join <id>` - Join a shared project
- `td project reorder <ref> --before/--after/--position` - Reorder personal project among siblings
- `td label list` - List labels
- `td section list "Work"` - List sections in project
- `td section reorder <ref> --project <ref> --before/--after/--position` - Reorder a section
- `td filter list/view` - Manage and use saved filters
- `td workspace list` - List workspaces
- `td workspace use <ref>` - Set default workspace (omit ref in other commands when set)
- `td folder list` - List workspace folders
- `td activity` - Activity logs
- `td notification list` - Notifications
- `td reminder add` - Task reminders
- `td stats` - Productivity stats
- `td config view` - View CLI configuration
- `td settings view` - User settings
- `td completion install` - Install shell completions
- `td view <url>` - View supported Todoist entities/pages by URL
- `td update` - Self-update the CLI to the latest version
- `td changelog` - Show recent changelog entries
- `td doctor` - Diagnose CLI setup and environment issues
- `td hc search "query"` - Search Todoist Help Center articles
- `td attachment view <url>` - View/download a file attachment
- `td auth login/token/status/logout` - Manage authentication
- `td apps list/view` - List and view registered Todoist developer apps
- `td backup list/download` - Manage backups
- `td billing subscription/plan/prices/pricing` - View billing and subscription info (requires `--additional-scopes=billing`)
- `td skill install/update/uninstall/list` - Manage coding agent skill integrations
- `td template export-file/export-url/create/import-file/import-id` - Manage project templates
- `td accounts list/use/current/remove` - Manage stored Todoist accounts (multi-user; `td user` is an alias)

## Output Formats

All list commands support:
- `--json` - JSON output (essential fields)
- `--ndjson` - Newline-delimited JSON (streaming)
- `--full` - Include all fields in JSON
- `--raw` - Disable markdown rendering

## Shared List Options

Most list commands also support:
- `--limit <n>` - Limit number of results
- `--all` - Fetch all results (no limit)
- `--cursor <cursor>` - Continue from pagination cursor
- `--show-urls` - Show web app URLs for each item

## Global Options

- `--no-spinner` - Disable loading animations
- `--progress-jsonl [path]` - Machine-readable progress events (JSONL to stderr or file)
- `-v, --verbose` - Verbose output to stderr (repeat: -v info, -vv detail, -vvv debug, -vvvv trace)
- `-q, --quiet` - Suppress success messages (create commands still print the ID)
- `--accessible` - Add text labels to color-coded output (due:/deadline:/~ prefixes, ★ for favorites). Also: `TD_ACCESSIBLE=1`
- `--user <ref>` - Run as a specific stored account (id or email); see `td accounts list`

## References

Tasks, projects, labels, and filters can be referenced by:
- Name (fuzzy matched within context)
- `id:xxx` - Explicit ID
- Todoist URL - Paste directly from the web app (e.g., `https://app.todoist.com/app/task/buy-milk-8Jx4mVr72kPn3QwB` or `https://app.todoist.com/app/project/work-2pN7vKx49mRq6YhT`)

## Priority Mapping

- p1 = Highest priority (API value 4)
- p2 = High priority (API value 3)
- p3 = Medium priority (API value 2)
- p4 = Lowest priority (API value 1, default)

## Commands

### Today
```bash
td today                             # Due today + overdue
td today --json                      # JSON output
td today --workspace "Work"          # Filter to workspace
td today --personal                  # Personal projects only
td today --any-assignee              # Include tasks assigned to others
```

### Inbox
```bash
td inbox                             # Inbox tasks
td inbox --priority p1               # Filter by priority
td inbox --due today                 # Filter by due date
```

### Upcoming
```bash
td upcoming                          # Next 7 days
td upcoming 14                       # Next 14 days
td upcoming --workspace "Work"       # Filter to workspace
td upcoming --personal               # Personal projects only
td upcoming --any-assignee           # Include tasks assigned to others
```

### Completed
```bash
td completed                         # Completed today
td completed --since 2024-01-01 --until 2024-01-31
td completed --project "Work"        # Filter by project
td completed --search "meeting notes"  # Search completed tasks by query
td completed list                    # Same as `td completed` (explicit subcommand form)
```

### Quick Add (human shorthand)
```bash
td add "Buy milk tomorrow p1 #Shopping"   # Natural language quick-add
td add "Call dentist next Monday #Health" # Date, project, priority parsed automatically

# Also available as a task subcommand:
td task quickadd "Buy milk tomorrow p1 #Shopping"   # Same as td add
td task qa "Buy milk tomorrow p1 #Shopping"         # Alias
td task quickadd --stdin                             # Read from stdin
td task quickadd "Buy milk tomorrow" --dry-run       # Preview without creating
```
Use `td add` or `td task quickadd` when the user provides a natural-language task string. Use `td task add` (below) when constructing tasks programmatically with explicit flags — it's more reliable for agents.

### Task Management
```bash
# List with filters
td task list --project "Work"
td task list --label "urgent" --priority p1
td task list --due today
td task list --filter "today | overdue"
td task list --assignee me              # me or id:xxx (email not supported here)
td task list --unassigned
td task list --workspace "Work"
td task list --personal
td task list --parent "Parent task"

# View, complete, uncomplete
td task view "task name"
td task view "task name" --include-children  # List direct subtasks, flag which have their own
td task complete "task name"
td task complete id:123456
td task complete "task name" --forever  # Stop recurrence
td task uncomplete id:123456            # Reopen completed task

# Add tasks
td task add "New task" --due "tomorrow" --priority p2
td task add "Task" --deadline "2024-03-01" --project "Work"
td task add "Task" --duration 1h --section "Planning" --project "Work"
td task add "Task" --labels "urgent,review" --parent "Parent task"
td task add "Task" --description "Details here" --assignee me
echo "Details here" | td task add "Task" --stdin      # Read description from stdin
td task add "Task" --json                             # Output created task as JSON

# Update
td task update "task name" --content "New title"
td task update "task name" --due "next week"
td task update "task name" --priority p1
td task update "task name" --no-due                   # remove due date
td task update "task name" --labels "urgent,review"   # replaces existing labels
td task update "task name" --no-labels                # remove all labels
td task update "task name" --description "More details"
td task update "task name" --deadline "2024-06-01"
td task update "task name" --no-deadline              # remove deadline
td task update "task name" --duration 2h
td task update "task name" --assignee "john@example.com"  # name, email, id:xxx, or "me"
td task update "task name" --unassign
td task update "task name" --order 0                  # move to top (0 = top)
td task update "task name" --uncompletable            # mark as non-completable
td task update "task name" --completable              # revert to completable
td task update "task name" --dry-run                  # preview without executing
td task update "task name" --json                     # output updated task as JSON

# Move
td task move "task name" --project "Personal"
td task move "task name" --section "In Progress"
td task move "task name" --parent "Parent task"
td task move "task name" --no-parent          # Move to project root
td task move "task name" --no-section         # Remove from section

# Reschedule (preserves recurrence)
td task reschedule "task name" "next Monday"
td task reschedule id:123456 "2024-06-01"
td task reschedule "task name" --dry-run      # Preview without executing

# Delete and browse
td task delete "task name" --yes
td task browse "task name"                    # Open in browser
```

### Projects
```bash
td project list
td project list --personal                    # Personal projects only
td project view "Project Name"
td project view "Project Name" --include-children  # List direct sub-projects, flag which have their own
td project collaborators "Project Name"
td project create --name "New Project" --color "blue"
td project create --name "New Project" --parent "Parent Project" --view-style board
td project create --name "New Project" --description "Notes" --json
td project update "Project Name" --favorite
td project update "Project Name" --no-favorite
td project update "Project Name" --folder "Engineering"      # workspace projects only
td project update "Project Name" --no-folder
td project update "Project Name" --parent "Parent Project"   # re-nest under a personal parent project
td project update "Project Name" --no-parent                 # move to top level
td project archive "Project Name"
td project unarchive "Project Name"
td project delete "Project Name" --yes
td project browse "Project Name"              # Open in browser
td project move "Project Name" --to-workspace "Acme"
td project move "Project Name" --to-workspace "Acme" --folder "Engineering"
td project move "Project Name" --to-workspace "Acme" --visibility team
td project move "Project Name" --to-personal
# move requires --yes to confirm (without it, shows a dry-run preview)

td project archived                           # List archived projects
td project archived-count                     # Count archived projects
td project permissions "Project Name"         # Show permission mappings by role
td project reorder "Roadmap" --before "Marketing"  # Reorder personal project among siblings
td project reorder "Roadmap" --after "Marketing"
td project reorder "Roadmap" --position 0
td project join <id>                          # Join a shared project by ID
td project join <id> --dry-run               # Preview without joining
td project share "Project Name" alice@example.com             # Invite collaborator
td project share "Project Name" alice@example.com --role guest --auto-invite
td project share "Project Name" alice@example.com --message "Join us"
td project progress "Project Name"            # Show completion progress
td project progress "Project Name" --json
td project health "Project Name"              # Show health status and recommendations
td project health "Project Name" --json
td project health-context "Project Name"      # Detailed metrics and task breakdown
td project activity-stats "Project Name"      # Show activity statistics
td project analyze-health "Project Name"      # Trigger new health analysis
```

### Labels
```bash
td label list                                 # Lists personal + shared labels
td label view "urgent"                        # View label details and tasks
td label view "team-review"                   # Works for shared labels too
td label create --name "urgent" --color "red"
td label create --name "urgent" --color "red" --favorite
td label update "urgent" --color "orange"
td label update "urgent" --favorite
td label update "urgent" --no-favorite
td label delete "urgent" --yes
td label browse "urgent"                      # Open in browser
td label rename-shared "oldname" --name "newname"  # Rename a shared label
td label remove-shared "oldname" --yes              # Remove a shared label
```

Note: Shared labels (from collaborative projects) appear in `list` and can be viewed, but cannot be deleted/updated via the standard label commands since they have no ID. Use `rename-shared`/`remove-shared` instead.

### Comments
```bash
td comment list --task "task name"
td comment list --project "Project Name" -P   # Project comments
td comment add --task "task name" --content "Comment text"
td comment add --task "task name" --content "See attached" --file ./report.pdf
td comment add --task "task name" --file ./report.pdf --file-name "Report.pdf"
echo "Comment text" | td comment add --task "task name" --stdin
td comment view id:123                        # View full comment
td comment update id:123 --content "Updated text"
td comment delete id:123 --yes
td comment browse id:123                      # Open in browser
```

### Sections
```bash
td section list "Work"                        # List sections in project (or --project "Work")
td section list --project "Work"              # Same, using named flag
td section create --project "Work" --name "In Progress"
td section create --project "Work" --name "In Progress" --description "WIP items"
td section update id:123 --name "Done"
td section reorder "Review" --project "Work" --before "Done"
td section reorder "Review" --project "Work" --after "In Progress"
td section reorder --section "Review" --project "Work" --position 0 --dry-run
td section archive id:123
td section unarchive id:123
td section delete id:123 --yes
td section browse id:123                      # Open in browser
```

### Filters
```bash
td filter list
td filter create --name "Urgent work" --query "p1 & #Work"
td filter create --name "Urgent work" --query "p1 & #Work" --color "red" --favorite
td filter view "Urgent work"                  # Show tasks matching filter (alias: show)
td filter update "Urgent work" --query "p1 & #Work & today"
td filter update "Urgent work" --favorite
td filter update "Urgent work" --no-favorite
td filter delete "Urgent work" --yes
td filter browse "Urgent work"                # Open in browser
```

### Workspaces
```bash
td workspace list
td workspace view "Workspace Name"
td workspace create --name "Acme"
td workspace create --name "Acme" --link-sharing --guest-access --domain "acme.com"
td workspace update "Acme" --description "Acme Inc." --dry-run
td workspace update "Acme" --no-link-sharing --no-guest-access
td workspace update "Acme" --domain-discovery --restrict-email-domains
td workspace update "Acme" --collapsed                       # collapse in UI
td workspace delete "Old WS" --yes
td workspace projects "Workspace Name"        # or --workspace "Workspace Name"
td workspace users "Workspace Name" --role ADMIN,MEMBER  # or --workspace "..."
td workspace user-tasks "Acme" --user alice@example.com
td workspace activity "Workspace Name"        # members activity (assigned/overdue)
td workspace insights "Workspace Name"        # health and progress insights
td workspace use "Workspace Name"             # set default workspace
td workspace use --clear                      # clear default workspace
```

### Folders
```bash
td folder list "Workspace Name"              # List folders in a workspace
td folder view "Engineering"                 # View folder details and contained projects
td folder create "Acme" --name "Engineering" # Create a folder in a workspace
td folder create "Acme" --name "Engineering" --child-order 0
td folder update "Engineering" --name "Eng"  # Rename/update a folder
td folder delete "Engineering" --workspace "Acme" --yes
```

### Activity
```bash
td activity                                   # Recent activity
td activity --since 2024-01-01 --until 2024-01-31
td activity --type task --event completed
td activity --project "Work"
td activity --by me
```

### Notifications
```bash
td notification list
td notification list --unread
td notification list --read
td notification list --type "item_assign"
td notification list --limit 20 --offset 10
td notification view id:123
td notification read --all --yes              # Mark all as read
td notification accept id:123                 # Accept share invitation
td notification reject id:123                 # Reject share invitation
td notification unread id:123                 # Mark notification as unread
```

### Reminders
```bash
td reminder list "task name"                  # or --task "task name"
td reminder add "task name" --before 30m      # or --task "task name" --before 30m
td reminder add "task name" --at "2024-01-15 10:00"
td reminder add "task name" --before 30m --urgent  # iOS full-screen alarm
td reminder add "task name" --before 30m --no-urgent
td reminder update id:123 --before 1h
td reminder delete id:123 --yes
td reminder get id:123                        # Get a single time-based reminder by ID

# Location-based reminders
td reminder location add "task name"          # Add a location reminder
td reminder location update id:123
td reminder location delete id:123
td reminder location get id:123
```

### Stats
```bash
td stats                                      # View karma and productivity
td stats --json
td stats goals --daily 10 --weekly 50
td stats vacation --on                        # Enable vacation mode
td stats vacation --off                       # Disable vacation mode
```

### Config
```bash
td config view                               # Show CLI config (token masked)
td config view --json                        # Raw JSON, token masked
td config view --show-token                  # Include full token
```

### Settings
```bash
td settings view
td settings view --json
td settings update --timezone "America/New_York"
td settings update --time-format 24 --date-format intl
td settings update --start-day monday --next-week monday
td settings update --theme dark --start-page today
td settings update --auto-reminder 30
td settings update --reminder-push on --reminder-desktop off --reminder-email off
td settings update --completed-sound-desktop on --completed-sound-mobile off
td settings themes                            # List available themes
```

### Shell Completions
```bash
td completion install                         # Install tab completions (prompts for shell)
td completion install bash                    # Install for specific shell
td completion install zsh
td completion install fish
td completion uninstall                       # Remove completions
```

### View (URL Router)
```bash
td view <todoist-url>                          # Auto-route to appropriate view by URL type
td view https://app.todoist.com/app/task/buy-milk-abc123
td view https://app.todoist.com/app/project/work-def456
td view https://app.todoist.com/app/label/urgent-ghi789
td view https://app.todoist.com/app/filter/work-tasks-jkl012
td view https://app.todoist.com/app/today
td view https://app.todoist.com/app/upcoming
td view <url> --json                           # JSON output for entity views
td view <url> --limit 25 --ndjson              # Passthrough list options where supported
```

### Update
```bash
td update                                    # Update CLI to latest version
td update --check                            # Check for updates without installing
td update --channel                          # Show current update channel
td update switch --pre-release                # Switch to pre-release channel
td update switch --stable                     # Switch back to stable channel
```

### Changelog
```bash
td changelog                                 # Show last 5 versions
td changelog --count 10                      # Show last N versions
```

### Doctor
```bash
td doctor                                    # Diagnose setup and environment issues
td doctor --json                             # JSON diagnostic output
td doctor --offline                          # Skip network checks
```

### Help Center (hc)
```bash
td hc locales                                # List supported Help Center locales
td hc locales --json
td hc locale --set-default pt-br            # Set default Help Center locale
td hc search "notifications"                 # Search Help Center articles
td hc search "reminders" --locale pt-br --json
td hc view id:360000269065                   # View article by id:N, raw ID, or URL
td hc view https://get.todoist.help/hc/en-us/articles/360000269065
```

### Attachments
```bash
td attachment view <url>                     # View or download a file attachment by URL
```

### Auth
```bash
td auth login                                # Authenticate via OAuth
td auth login --read-only                    # Request read-only scopes
td auth login --no-browser-open              # Print auth URL instead of opening browser
td auth login --additional-scopes=app-management,backups
td auth login --callback-port 8080           # Override the local OAuth callback port
td auth login --credential-store plaintext   # Store credential as plaintext instead of system keychain
td auth token <token>                        # Save API token directly
td auth token <token> --credential-store plaintext
td auth token view                           # Print stored API token to stdout (for scripts/agents)
td auth status                               # Show current auth status
td auth logout                               # Remove saved token
```

### Apps
```bash
td apps list                                 # List registered Todoist developer apps
td apps list --json
td apps view "App Name"                      # View app details by name
td apps view id:9909                         # View by id:N or raw numeric id
td apps view id:9909 --include-secrets       # Reveal sensitive values (client id, secret, etc.)
td apps update id:9909 --name "My Renamed App" --description "New blurb"
td apps update id:9909 --add-oauth-redirect https://example.com/callback
td apps update id:9909 --remove-oauth-redirect https://example.com/callback --yes
td apps update id:9909 --set-webhook-url https://example.com/webhook
td apps delete id:9909 --yes                 # Delete a registered app
```
Note: requires `td auth login --app-management` scope.

### Billing
```bash
td billing                                   # Show subscription overview
td billing subscription                      # Current subscription status and plan
td billing subscription --json
td billing plan                              # Pro plan and billing details
td billing prices                            # Available Pro and Teams prices
td billing pricing                           # Current and legacy pricing by version
td billing pricing --formatted
```
Note: requires `td auth login --additional-scopes=billing`

### Backup
```bash
td backup list                               # List available backups
td backup list --json
td backup download                           # Download latest backup
td backup download "2024-01-15_12:00" --output-file backup.zip
```

### Skill (coding agent integrations)
```bash
td skill list                                # List supported agents and install status
td skill install                             # Install skill for current agent (auto-detected)
td skill install claude-code                 # Install for specific agent
td skill update                              # Update installed skill to latest
td skill uninstall                           # Uninstall skill for current agent
```

### Accounts (multi-account)
```bash
td accounts list                             # List all stored Todoist accounts
td accounts use scott@doist.com              # Set default account
td accounts default scott@doist.com          # Alias for td accounts use
td accounts current                          # Show active account
td accounts remove old@example.com           # Remove stored account
td --user other@example.com task list        # One-off account override
# Note: td user is an alias for td accounts
```

### Template
```bash
td template export-file "Project Name"       # Export project as CSV template file
td template export-file "Project Name" --relative-dates --output ./template.csv
td template export-url "Project Name"        # Export project as shareable template URL
td template create --name "New Project" --file ./template.csv
td template import-file "Project Name" --file ./template.csv
td template import-id "Project Name" --template-id 12345 --locale en
```

## Examples

### Daily workflow
```bash
td today --json | jq '.results | length'      # Count today's tasks
td inbox --limit 5                             # Quick inbox check
td upcoming                                    # What's coming this week
td completed                                   # What I finished today
```

### Filter by multiple criteria
```bash
td task list --project "Work" --label "urgent" --priority p1
td task list --filter "today & #Work"
td task list --workspace "Work" --due today
```

### Complete tasks efficiently
```bash
td task complete "Review PR"
td task complete id:123456789
td task uncomplete id:123456789                # Reopen if needed
```
