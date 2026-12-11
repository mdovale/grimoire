# Grimoire

Portable agent skills. One directory under `skills/` is one task. Attach the skills a task needs; do not load the library as standing rules.

A skill stands alone. Someone may install only that directory. Do not require a sibling skill to be present.

When a skill here and a skill or rule in the repo being edited disagree, the repo being edited wins.

Adding, renaming, or removing a skill updates the catalog in `README.md` in the same change. Keep each `SKILL.md` to the steps the agent would not already take. Put a long reference beside it only when the main file would stop being the procedure.

Do not copy a project procedure into this repo. Unreal protocol, cuRF plug-in tracks, GeoNeMo workflows, and the F# grammar loop stay in those repos. Extract the rule that still holds on another codebase.

Commit only when asked. Conventional Commits, every line at most 72 characters.
