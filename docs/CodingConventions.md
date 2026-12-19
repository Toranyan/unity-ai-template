# Coding conventions

- Organize project-owned assets under a named folder in Assets. Group scripts by responsibility and use assembly definitions where useful.
- Prefer plain C# for game rules and state. Keep Unity lifecycle, input and presentation in components that call the rules.
- Use PascalCase for types and methods, and `_camelCase` for private fields. Prefer one public type per file.
- Wire dependencies explicitly through serialized fields or initialization. Pair event subscriptions with unsubscriptions.
- Use cancellation for asynchronous work that can outlive its owner. Follow the project's supported Unity version and async conventions.
- Store tunable values in settings or serialized data. Localize player-facing text when supporting multiple languages.
- Test behavior changes with Edit Mode tests and use Play Mode tests for lifecycle or scene interactions.
- Preserve .meta files and asset references. Record limitations of any checks run outside Unity.
