# AGENTS.md snippet — clean-code

Copy the block below into the project's `AGENTS.md` (create the file at the repo root if it does not exist). Cursor reads `AGENTS.md` as agent instructions (see https://cursor.com/docs/rules). Nested `AGENTS.md` files in subdirectories apply to that directory and its children; more specific instructions take precedence.

If the project already has an `AGENTS.md`, append this section rather than replacing the file.

```markdown
## Code rules
1. Separation of concerns: entry -> service -> repository/client -> model. Pure logic apart from I/O.
2. Every big service has one facade (module or class); callers use only the facade.
3. Nothing hard-coded: tunables in validated config (YAML, JSON, or .env); secrets in the environment.
4. Strict typing everywhere, no any. In JS without TypeScript: // @ts-check, JSDoc, and node --check.
5. In JS/React prefer functions and modules; classes only for state or DI. Composition over inheritance.
6. Strict linter + formatter + type checker, pinned versions, zero warnings, run `<check command>` before finishing. Never run unpinned npx/uvx/@latest.
7. Comments explain why; document the public API (Google style in Python).
8. No dead code and no commented-out code; deprecated code says so in its own docstring. Never edit dead code — prove it is still used first.
```

Replace `<check command>` with the project's real command, for example `npm run check` or `make check`.
