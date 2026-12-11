---
name: no-git-mutations
description: >-
  Keep git state unchanged for the session while file edits stay
  allowed. Use when the user says no git mutations, asks to explore or
  edit without committing, or invokes /no-git-mutations.
disable-model-invocation: true
---

# No git mutations

This constraint stays on for the rest of the session, including after other skills. It lifts when the user asks for a git write, and only for the write they asked for.

On the turn it is invoked, say in one line that git writes are off and that working-tree edits stay allowed. Then continue the task.

## Allowed

Read-only inspection: `git status`, `git diff`, `git log`, `git show`, `git blame`, `git rev-parse`, `git branch --show-current`, `git ls-files` with no flags that write.

Creating, editing, and deleting working-tree files is allowed when the task asks for it. Tests and formatters are allowed.

A commit message may be printed in a fenced block labeled as not committed.

## Forbidden

Any command that writes the index, refs, config, stash, or a remote:

- `git add`, `git commit`, `git commit --amend`, `git restore`, `git checkout`, `git switch`, `git reset`, `git revert`, `git clean`, `git rm`, `git mv`
- `git merge`, `git rebase`, `git cherry-pick`, `git stash`
- creating, renaming, or deleting a branch or tag
- `git pull`, `git push`, `git fetch`
- `git config`, and any hook skip (`--no-verify`)
- `gh` commands that open, edit, or merge a pull request
- edits under `.git/`, and submodule updates that write a commit

Do not stage one file, commit work in progress, or stash to get a clean tree. Do not tell the user to run one of these so the write happens outside the session. A commit skill attached alongside this one does not lift the constraint.

If a later step needs a git write, stop that step and say the constraint is still on.
