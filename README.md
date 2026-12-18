# Grimoire

Portable skills for agents. Each directory under `skills/` is one task. Attach the ones the task needs.

A skill in the repo you are editing wins when it disagrees with a skill here. The Unreal bridge, the radar plug-in, the geospatial workflows, and the F# grammar loop stay in those repos.

## Attach one

Symlink the skill into the project that should see it:

```bash
mkdir -p .cursor/skills
ln -s /Users/mdovale/Work/grimoire/skills/handoff .cursor/skills/handoff
```

Name it in the task (`/handoff`, `/cuda`) when you want it for one session. Skills here do not auto-invoke.

## Catalog

| Skill | Attach it when |
| --- | --- |
| `onboard` | You need the map of a repo and nothing changed yet |
| `handoff` | The session ends, the context is full, or someone else will continue |
| `parent-subagents` | A large task should split across a parent and sub-agents |
| `verify` | You are about to call a change done |
| `commit` | The user asked for a commit |
| `commit-message` | The user asked for the message only |
| `small-commits` | The work should land as a series of focused commits |
| `no-git-mutations` | The session may edit files and must not write git state |
| `doc-drift` | You need a read-only check that living docs still match the code |
| `explain` | You are writing docs, comments, or README prose |
| `contract` | A signature, flag, printed line, file format, or wire layout changes |
| `bugfix` | Something is wrong and should be reproduced before it is patched |
| `test` | A behavior needs a test that locks it |
| `diff-review` | A diff needs a review and no edits |
| `c-cpp` | The edit is C, C++, or CMake |
| `python` | The edit is Python |
| `cuda` | The edit is a kernel or a GPU path |
| `numerics` | A formula, unit, tolerance, or second implementation is in play |
| `analysis` | A dataset, notebook, plot, or statistic has to answer a question |
| `benchmark` | A speed claim needs a measurement |

Typical sets:

- End a session: `handoff`, and `verify` if you are stating what passed.
- Large build with sub-agents: `parent-subagents`. Add `handoff` when the brief lives in the repo, and `small-commits` when the user asked for the series.
- Edit or review with git left untouched: `no-git-mutations`.
- Land a feature: `small-commits` or `commit`, plus `test`, plus `explain` when a doc moves.
- Wrong number: `bugfix` and `numerics`. Add `cuda` or `python` for the language.
- New GPU path: `cuda`, `numerics`, `test`. Add `benchmark` only when timing is the question.
- Notebook: `analysis`. Add `numerics` when the statistic has a definition to protect.

## Taken from existing work

These are the portable rules. The project copies still have the paths, the commands, and the tables.

| Skill | Comes from |
| --- | --- |
| `handoff` | ueshm handoff, SpecKit handoff documents, Glass current-handoff |
| `parent-subagents` | A long port on one trunk: parallel reads, one writer, a probe, a measurable done check |
| `onboard` | ueshm onboard |
| `commit`, `commit-message` | ueshm commit skills, GravNav commit messages |
| `no-git-mutations` | GravNav and SpecKit no-git-mutations commands |
| `small-commits` | ueshm small commits |
| `doc-drift` | ueshm doc drift and the docs-sync ownership table |
| `verify` | ueshm "ctest does not start Unreal", Glass definition of done |
| `bugfix` | SpecKit rule against hiding a numerical discrepancy |
| `c-cpp` | ueshm C++ notes, cuRF guidance on `auto` |
| `python` | SpecKit type annotations and NumPy docstrings |
| `cuda`, `numerics` | cuRF reference-from-the-original rule, Glass CPU fp64 check, MatX trusted-path tests |
| `analysis`, `explain` | SpecKit explanatory prose, Glass rule that public docs stay free of agent tooling |
| `contract` | ueshm layout changes that ship both sides, GravNav public-API updates |
| `test` | Glass rule against loosening a tolerance, the tree-sitter one-failure discipline |
| `benchmark` | Glass benchmark artifact rule |
| `diff-review` | The review those rules imply, which none of the repos had as a skill |

## Left out on purpose

| Area | Why it is not a skill here |
| --- | --- |
| Unreal, shared-memory protocol | ueshm already has the commands, the traps, and the owning docs |
| Radar plug-ins | `curf-plugin` is the procedure, including tracks that do not generalize |
| Geospatial discovery, change detection, maritime packs | GeoNeMo skills are product workflows |
| F# grammar TDD | Tied to that parser's corpus and scripts |
| VHDL, the static sites | No repeated agent procedure to extract |
| License headers, dependency boards | Organization policy in the repo that has it |
| Multi-agent autorun | GravNav's phase runner stays in that repo. The portable split is `parent-subagents` |
| Security review, PR split, CI diagnosis, editor automation | Covered by Cursor's own skills |

Worth adding later, after the workflow has shown up in more than one repo: shell-script changes (`shell-utils`), packaging a library, and a second GPU backend beside CUDA (Metal shows up in Glass, and it does not have a portable procedure yet).
