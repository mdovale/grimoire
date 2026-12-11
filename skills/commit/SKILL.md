---
name: commit
description: >-
  Write a Conventional Commits message with a 72-character line limit
  and create the commit. Use when the user runs /commit, attaches this
  skill, or asks to commit the current changes. For a message with no
  git changes, use commit-message.
disable-model-invocation: true
---

# Commit

Create the commit. Do not push.

If the repo has a commit rule (`.cursor/rules/*commit*`, `CONTRIBUTING.md`, or a project skill), follow that rule when it disagrees with the form below.

## Form

Conventional Commits. Every line, subject and body, is at most 72 characters. Count the characters. Wrap a line that would pass 72.

```
type(scope): imperative summary

Why the change was made. One fact per line, wrapped at 72.
```

- `type` is `feat`, `fix`, `docs`, `test`, `build`, `ci`, `refactor`, or `chore`.
- `scope` is optional and lowercase. Use the repo's vocabulary when it has one.
- The summary is imperative, lowercase, and has no trailing period.
- A blank line separates the summary from the body. The body says why. Omit the body when the summary is the whole story.
- Leave a URL, path, or identifier unbroken on its own line when wrapping it would be worse.

## Steps

1. Run in parallel: `git status`, `git diff` (staged and unstaged), and `git log -8 --format='%s%n%b%n---'`.
2. Draft the message from that diff. Count every line before committing.
3. Stage the files that belong in this commit. Leave secrets out (`.env`, credentials, keys). If the user named one of those files, warn and leave it unstaged. Leave unrelated dirty paths unstaged.
4. Commit with the message in a HEREDOC:

```bash
git commit -m "$(cat <<'EOF'
type(scope): summary

Why, wrapped at 72 characters.

EOF
)"
```

5. Run `git status` and show the subject you used.

Do not update git config. Do not skip hooks. Do not amend. Do not push. If there is nothing to commit, say so and do not create an empty commit. If a hook rejects the commit, fix the problem and create a new commit.
