# Unity project working guide

## Git

- Before altering any project files, create and switch to a work branch from the appropriate base. Use `codex/<topic>` unless the project specifies another convention. If already on a suitable work branch, verify it and continue there.
- Keep `main` buildable and playable. Use a shared `develop` branch only if the project adopts one. Merge reviewed work into the designated target branch after the relevant Unity checks and tests pass and the merge is authorized.
- Preserve existing user changes. Commit asset `.meta` files with their assets. Exclude generated Unity caches and build outputs.
- Use imperative commit summaries. Commit or push only when requested or authorized.

## Collaboration

- Check `git status` and the current branch before editing. Coordinate branch ownership when multiple agents or people are working in the repository.
- Give each concurrent contributor a separate work branch or worktree. Coordinate shared files, especially Unity scenes, prefabs and `.meta` files.
- Preserve others' changes. Never overwrite or revert them without coordination. Communicate dependencies and merge conflicts to the other contributors.

## Session wrap-up

- Follow the handoff procedure in `docs/Process.md`. A session handoff can end with a commit and push to the current work branch when authorized. A merge is a separate decision.

## Start here

- Read `docs/Process.md` and the relevant sections of `docs/SPEC.md` before implementing a feature.
- Check `docs/FeatureStatus.md`, `docs/TODO.md` and `docs/Testing.md` for current progress and outstanding checks.
- Follow `docs/CodingConventions.md` for code and asset changes. Consult `docs/Build.md` and `docs/Art.md` when relevant.
- Read the sections needed for the task. Record decisions and keep links between documents current.

## Implementation

- Follow the feature workflow in `docs/Process.md`. Obtain design approval before implementing new designs unless the user explicitly asks to build them.
- Keep game rules testable and separate from Unity components where practical. Add tests for behavior changes.
- Preserve Unity asset GUIDs, file IDs and existing hand edits. Coordinate with the user before editing assets currently open and unsaved in Unity.
- Report which checks actually ran and record remaining Unity or device checks in `docs/Testing.md`.
- Update the spec, feature status and outstanding work when behavior or progress changes.
