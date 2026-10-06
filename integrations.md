# Glimpse CLI integrations

The `glimpse` command exposes Glimpse to external tools: Raycast extensions,
macOS Shortcuts, Finder Quick Actions, and shell scripts. Read commands work
with no app running; commands that change state or transcribe talk to the
running app (most launch it if needed). The full reference is on the [CLI](CLI) page.

Install the CLI from **Glimpse → Settings → About → Command line → Install CLI**
(creates `~/.local/bin/glimpse`). It needs an active license; the trial doesn't include it.

## Output and exit codes

Add `--json` to any command for machine-readable output (`{"ok":true,…}`; errors
go to stderr as `{"ok":false,"error":…}`).

| Exit | Meaning |
|------|---------|
| 0 | Success |
| 1 | User error (bad args, file/item not found, not licensed) |
| 2 | App required but not running / failed to launch |
| 3 | Job failed |
| 4 | Cancelled or `--wait` timed out |

## Recipe mapping

| Action | Command |
|--------|---------|
| Finder → Transcribe to text | `glimpse transcribe "$@"` |
| Finder → Transcribe to Library | `glimpse library import "$@" --open` |
| Shortcut → Copy last dictation | `glimpse history last` |
| Shortcut → Add dictionary word | `glimpse dictionary add "$1"` |
| Raycast → Search history | `glimpse history search "$1" --limit 20 --json` |
| Raycast → Switch model | `glimpse model set "$1"` |
| Raycast → Start or finish a recording | `glimpse record start`, `glimpse record finish --json` |
| Open Glimpse history | `glimpse open history` |

## Command reference

Run `glimpse <command> --help` for full options.

- `glimpse transcribe <file>… [--output|--output-dir|--suffix|--stdout|--language|--model|--local|--cleanup|--no-cleanup|--json]`
- `glimpse library import | status | list | export`
- `glimpse record status | start | pause | resume | bookmark | finish`
- `glimpse history last | list | search | get | stats`
- `glimpse dictionary list | add | remove`
- `glimpse replacements list | add | remove`
- `glimpse model list | set`
- `glimpse models list | install | delete`
- `glimpse status`
- `glimpse open [settings|home|history|dictionary|personalization|library|record|models] [--tab models|about|account]`
- `glimpse api status | start | stop`
- `glimpse serve`
