# Process

## Document ownership

| Document | Purpose |
|---|---|
| SPEC.md | Game behavior, experience, constraints and design decisions |
| design/ | Screen and visual mockups linked from the spec |
| FeatureStatus.md | Approval, implementation and verification status |
| TODO.md | Prioritized remaining work and estimates |
| Testing.md | Checks requiring Unity, devices or external services |
| versions or milestone plans | Goals, scope, estimates and open decisions |
| Build.md and Art.md | How to build the game and produce assets |
| CodingConventions.md | Code organization and implementation conventions |

## Feature workflow

1. Create or verify a work branch before editing.
2. Draft the spec and mark unresolved decisions as draft.
3. Obtain design approval. Create and approve a mockup when the feature has a visual component.
4. Implement the approved design, add automated tests and run available checks.
5. Record checks that require the Unity Editor, target devices or services.
6. Verify in Unity and on relevant devices. Update the feature status with evidence.

New designs require approval before implementation unless the user explicitly requests building them. Large features may have dedicated specs linked from the main spec.

## Changes and bugs

Start design changes with the spec and update affected mockups. Record bugs in TODO.md or fix them directly. Update the spec when the intended behavior changes. Tuning within an approved range can proceed without a new design review.

## Session wrap-up

Update the spec, status, TODO and pending checks as needed. Summarize completed work, remaining checks and the next session's starting point. Commit and push the work branch when authorized. A session handoff can stop there, with work still in progress.

## Merging

Merge only when authorized and the relevant Unity and automated checks pass. Use the target branch designated for the project or task, which may be `develop`, `main` or another integration branch. Confirm the target if it is unclear. Keep `main` buildable and playable.
