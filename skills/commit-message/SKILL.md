---
name: commit-message
description: >-
  Draft a Conventional Commits message with a 72-character line limit
  from the current diff. Use when the user runs /commit-message or asks
  for a commit message without committing.
disable-model-invocation: true
---

# Commit message

Print the message. Do not change git state.

If the repo has a commit rule, follow it when it disagrees with the form below.

## Form

Conventional Commits. The subject and every body line are at most 72 characters. Count them.

```
type(scope): imperative summary

Why the change was made. One fact per line, wrapped at 72.
```

- `type` is `feat`, `fix`, `docs`, `test`, `build`, `ci`, `refactor`, or `chore`.
- `scope` is optional, lowercase, and taken from the repo's vocabulary when it has one.
- The summary is imperative, lowercase, and has no trailing period.
- A blank line, then a body that says why. Omit the body when the summary is the whole story.

## Steps

1. Run read-only, in parallel: `git status`, `git diff` (staged and unstaged), and `git log -8 --format='%s%n%b%n---'`.
2. Draft from the staged diff when the index has changes. Otherwise draft from the unstaged diff. If the user named paths, use only those paths.
3. Count every line before answering.
4. Reply with the message in one fenced block. If there is nothing to describe, say so.

Do not stage, restore, commit, amend, push, or update git config. The commit skill is what creates the commit.
