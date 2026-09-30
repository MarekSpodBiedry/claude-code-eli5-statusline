# claude-code-eli5-statusline

My Claude Code setup: a custom status line and an "ELI5" output style.

## Status line

`statusline-command.sh` shows one line with: folder name, git branch, a 20-block context bar (green to red), 5-hour rate limit with reset time, session cost, lines added/removed, tokens in/out, model and effort level.

Needs `bash` and `python` (or `python3` / `py`) on your PATH. No `jq`.

Install:

1. Copy `statusline-command.sh` to `~/.claude/`
2. Add this to `~/.claude/settings.json`:

```json
"statusLine": {
  "type": "command",
  "command": "bash ~/.claude/statusline-command.sh"
}
```

Things you may want to change:
- The reset time uses `TZ="Etc/GMT-2"`. Set your own time zone.
- The last segment is my tag, `MSB`. Change it or remove it.

## ELI5 output style

`output-styles/ELI5.md` makes Claude talk in small words and short sentences: what it did, did it work, what you do next.

Install:

1. Copy `output-styles/ELI5.md` to `~/.claude/output-styles/`
2. Pick it with `/output-style`, or add `"outputStyle": "ELI5"` to `~/.claude/settings.json`
