---
name: onboard
description: >-
  Brief the reader on a repository's layout, build, tests, and which
  doc owns which facts. Use when the user runs /onboard or asks to
  onboard, get oriented, or learn the codebase. Stop at the map.
disable-model-invocation: true
---

# Onboard

Read the repo and answer in the order below. Quote paths. Do not configure, install, build, or launch anything.

1. Read the README through the point where it says what the project is and how to build it.
2. Read `AGENTS.md` or `CONTRIBUTING.md` if present. Read the build file and the CI workflow.
3. Find the rule or doc that says which file owns which facts (a docs-sync rule, an ownership table, or the docs index).

Report, in this order:

- What the project does, in the repo's words.
- Where the sources, tests, and docs live.
- The build command and the test command, as written. Mark each `unverified` if you did not run it. If the docs call a command planned, keep that label.
- Which doc owns which facts, as a list of pointers. Do not copy tables into the answer.
- Commit, handoff, and "do not edit" rules, named by file.
- Traps the standing notes already list. Name each trap in one line. The owning doc keeps the numbers.
- The other skills or slash commands this repo defines.

Stop there. Open one further doc only if asked.
