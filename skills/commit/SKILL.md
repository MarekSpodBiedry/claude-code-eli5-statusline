---
name: commit
description: Stage and commit the current working-directory changes with a well-written commit message that matches the repository's existing convention. This skill is invoked explicitly via /commit — do not trigger it automatically when the user merely mentions committing, asks what changed, or asks for a commit message without asking you to commit.
---

# Commit

Make one good commit out of whatever is currently uncommitted.

The point of this skill is that a commit message written without reading the diff is
useless — "update files", "fix stuff". A message written after actually reading the
diff tells a future reader what changed and, when it isn't obvious, why. That's the
whole job.

## Steps

### 1. Look at what changed

Run these together in one call:

```bash
git status
git diff
git diff --staged
git log -n 4
```

`git diff` shows unstaged work, `git diff --staged` shows what's already staged. Read
both — the user may have staged part of their work on purpose.

If the diff is huge, `git diff --stat` first to get the shape of it, then read the
diffs of the files that carry the actual change. Don't skip reading entirely; the
message quality depends on it.

### 2. Understand it

Before writing anything, answer for yourself: what does this change *do*, from the
point of view of someone reading the log six months from now? Not "edited
`auth.ts`" — that's visible in the diff. Something like "logins now survive a page
refresh".

If several unrelated things changed at once, say so to the user and ask whether they
want one commit or several. Don't silently mash unrelated work into one commit — that
makes the history hard to bisect and revert later.

### 3. Match the repo's convention

That's what `git log -n 4` was for. Copy whatever the last few commits do:

- Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`,
  `perf:`, `style:`, `build:`, `ci:`), with or without a scope like `feat(auth):`
- Ticket prefixes (`ABC-123: ...`)
- Plain sentences with no prefix at all
- A specific language — if the log is in Polish, write in Polish

If the last 4 commits disagree with each other, or the repo has only one commit and
no pattern to copy, default to Conventional Commits.

If the repo has a `CLAUDE.md`, `CONTRIBUTING.md`, or `.gitmessage` that states a
convention, that wins over what the log happens to show.

### 4. Write the message

Subject line: imperative mood ("add", not "added" or "adds"), under ~72 characters,
no trailing period. It should complete the sentence "this commit will ___".

Add a body only when the *why* isn't obvious from the subject and diff — a
workaround, a non-obvious tradeoff, a bug it fixes, a decision someone might
otherwise undo. Blank line after the subject, wrap around 72 columns. Most commits
don't need a body, and padding one out with a restatement of the diff is noise.

**Examples:**

```
feat(auth): keep sessions alive across page refresh
```

```
fix: don't crash when the config file is missing

Falling back to defaults instead of throwing means a fresh clone runs
without setup, which is what the README already promised.
```

### 5. Commit

Never use a heredoc (`<<'EOF'`) for the message. In Git Bash on Windows it breaks
on quotes, apostrophes and non-ASCII characters (e.g. Polish letters).

- A one-line message with no quotes: pass it with `-m`.

  ```bash
  git add -A && git commit -m "feat(auth): keep sessions alive across page refresh"
  ```

- Anything else (a body, quotes, non-ASCII): first save the message to a file in
  the scratchpad with the Write tool, then commit from that file with `-F`.

  ```bash
  git add -A && git commit -F <scratchpad>/commit-msg.txt
  ```

Use `git add -A` only when everything uncommitted belongs in this commit. If the user
had already staged a subset, respect that — commit without `git add`.

Then run `git status` to confirm it landed, and tell the user the subject line you
used.

## Boundaries

- Never `git push` unless the user asks. Committing is local and easy to undo;
  pushing isn't.
- Never amend, rebase, reset, or drop stashes here. This skill only adds a commit.
  The one exception is `/commit amend`: only when the user typed that, fold the
  changes into the last commit with `git commit --amend` (keep or rewrite the
  message to fit the combined change). Amending needs the context of what that
  commit was for, so it never happens on a plain `/commit`. Before amending, check
  that the last commit is not pushed: `git branch -r --contains HEAD` must print
  nothing. If it prints a branch, the commit is pushed: stop and ask.
- Don't add `Co-Authored-By` or tool-attribution footers unless the repo's own log
  already shows them.
- If a pre-commit hook rejects the commit, show the user the real error output and
  ask how to proceed. Don't retry with `--no-verify` — the hook exists for a reason.
- If there's nothing to commit, just say so. Don't invent an empty commit.
