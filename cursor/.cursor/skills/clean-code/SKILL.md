---
name: clean-code
description: "Audit or clean a codebase so it stays cheap for AI agents: layered structure, a facade on big services, validated config (YAML, JSON, or .env), strict typing, public-API docs, lint/format/typecheck, and no dead code. Use when asked to audit, clean up, find dead code, add linting or types, remove hard-coded values, set up a new project, or make a repo agent-friendly."
---

# Clean code for agents

An agent starts every session from zero. It does not remember why the code looks the way it does; it reads what is there and copies the patterns it sees. A messy codebase makes it read many files for a small change, burn tokens, and still guess. Dead code is worse: the agent cannot tell it is dead, so it keeps updating code that no longer runs. Cleaning once is cheaper than paying for the mess in every session.

This skill is the on-demand playbook (audit, cleanup, new-project setup). Day-to-day writing is covered by the always-on Cursor rule `.cursor/rules/clean-code.mdc`. When a project already has its own conventions, keep them and apply these rules inside them; never reorganise a whole codebase in one change.

Do not add heavy tooling (TypeScript, zod, knip, YAML parsers, ruff) to a small or no-dependency app just to satisfy these rules. Use what the repo already has, and prefer the light path below.

## Rule 1: separation of concerns

- One module, class or function has one responsibility. If you need "and" to describe it, split it.
- Code is layered, and each layer only talks to the one below it:
  `entry (API handler, CLI, UI, job) -> service (business logic) -> repository / client (data, external APIs) -> model`.
  No business logic in handlers or views, no queries or HTTP calls outside repositories and clients, no framework objects (requests, ORM rows) leaking into the domain logic.
- In a frontend app, pages and components are the entry/UI layer; hooks or service modules hold business logic; `api/` or client modules talk to the network; `types/` holds models. Local UI state can stay in the component; domain rules should not.
- Pure logic (calculations, parsing, formatting, rules) sits apart from I/O, so it can be tested without a database or network.
- Shared helpers live in one obvious place. Never copy a helper into a second file; import it.
- Folder and file names say what is inside, so the right file is found without opening ten others.
- Enforce the layers with a tool where the language has one and the project already uses a linter (import-linter for Python, dependency-cruiser or eslint-plugin-boundaries for TypeScript, ArchUnit for Java/Kotlin). See [references/architecture.md](references/architecture.md).

## Rule 2: a facade in front of every big service

- A service or subsystem with more than a few modules (payments, auth, search, notifications, an external API) exposes ONE facade. That can be a class or a module (`payments/index.ts`, `payments/__init__.py`). The rest of the code calls only the facade; its internals stay private to its package.
- The facade's methods are named after use cases (`chargeOrder`, `refund`), not after internal steps. It takes and returns plain typed objects (types, DTOs), never internal or vendor types.
- Collaborators are passed in (constructor or factory parameters) so tests can pass fakes and a vendor can be swapped without touching callers.
- When a module grows big, add the facade first, move callers onto it, then refactor behind it.
- Small apps do not need a facade for every folder. See [references/architecture.md](references/architecture.md).

## Rule 3: nothing hard-coded, everything in validated config

- No magic numbers or strings in logic: limits, timeouts, retry counts, URLs, feature flags, model names, prices, paths, thresholds and copy that may change all live in config.
- Config may be YAML, JSON, or `.env` (or TOML). Pick what the stack already uses; do not force YAML or add a parser the project does not need.
- Config is loaded ONCE, validated against a typed schema (pydantic, zod, or a small custom validator) at startup, and passed in as typed objects. A missing or wrong value fails at startup, not in the middle of a request.
- Secrets never go in committed config or code. Reference them as environment variables (`${ENV_VAR}` or `process.env`). Only the config loader reads the environment. Commit `.env.example` with placeholders only.
- Values prefixed `VITE_` or `NEXT_PUBLIC_` are shipped to the browser; they are not secrets.
- Real constants (math constants, protocol values, enum members) are named constants, not config.
- See [references/config.md](references/config.md).

## Rule 4: strict typing

- Type every public function signature, attribute and return value. Use the strictest mode the language offers (`mypy --strict` or pyright strict, TypeScript `strict: true`, no implicit any).
- No `any` / `Any` / `interface{}` / `Object` escape hatches. If one is truly needed, keep it at the boundary with a comment explaining why, and convert to a real type right away.
- Model data with types, not untyped dicts: dataclasses or pydantic models, TypeScript types and (if present) zod schemas, structs, records, enums for fixed sets of values.
- Validate untyped input (HTTP bodies, files, env, LLM output) at the boundary and turn it into typed objects once.
- **JavaScript without TypeScript:** add `// @ts-check` at the top of the file, type the public API with JSDoc, and run `node --check` on edited files for syntax. If TypeScript is already a pinned devDependency, also run `tsc --checkJs --noEmit`. Do not add TypeScript just to satisfy this rule.
- See [references/typing-and-linting.md](references/typing-and-linting.md).

## Rule 5: functions and classes

- In JavaScript and React, prefer functions and modules. Use a class only when it holds state over time or needs constructor-style dependency injection. React components and hooks stay as functions.
- In Python and similar, group logic into small classes with one responsibility: services, repositories, clients, validators. State and collaborators come in through the constructor.
- Use free functions where the framework requires them (route handlers, entry points, hooks, React function components) or for a truly stateless helper, and keep them thin.
- Composition over inheritance; inheritance only for a real "is a" relationship, never just to share code.

## Rule 6: strict linting and formatting

- Every project has a linter, a formatter and a type checker configured in the repo, strict, with zero warnings, and one command that runs them all (`make check`, `npm run check`, `just check`). If the project has no dependencies, start with `node --check` (and `// @ts-check`) rather than installing a toolchain.
- Keep the project's existing tools and make them stricter; do not swap them without a reason. Language starting points: [references/typing-and-linting.md](references/typing-and-linting.md).
- **Pin tool versions** in `package.json`, `pyproject.toml`, or a lockfile. Never run unpinned `npx`, `uvx`, or `@latest` — that is a supply-chain risk. If you need a tool, add it at a pinned version first, then run it.
- No unexplained ignores. Every `noqa`, `eslint-disable`, `#[allow]` or `@Suppress` has a reason next to it.
- Run the check before you say a change is done, and fix what it reports.

## Rule 7: comments are correct; document the public API

- Document exported/public modules, classes and functions. Skip obvious private helpers. In Python use Google style (`Args:`, `Returns:`, `Raises:`). In other languages use the native format with the same sections (TSDoc/JSDoc, GoDoc, KDoc, Javadoc, rustdoc, XML docs). See [references/docstrings.md](references/docstrings.md).
- A docstring says what the code does, what it takes and returns, and what can fail. It does not retell the code line by line.
- Comments explain WHY (a constraint, a workaround, a decision), never WHAT the next line does.
- A wrong comment is worse than none. When you change code, update every comment and docstring that describes it in the same change.
- Mark deprecated code where the agent will see it: in the docstring of the thing itself.

## Rule 8: no dead code, no commented-out code

- Delete code that nothing calls: unused functions, classes, files, routes, flags, config keys, toggles that are always on or off, and old versions of something that was replaced.
- Delete commented-out code. Git keeps the history.
- Keep old code only with a real reason (a public API clients still call during a migration). Then it says so in its own docstring: deprecated, since when, what replaces it, when it goes.
- When you replace something, remove the old version in the same change. Never leave two live-looking versions of the same feature. See [references/dead-code.md](references/dead-code.md).

## When writing or changing code

1. Before editing, check that the code you are about to touch is still used (callers, routes, imports, config references, dynamic use). **Never update dead code**; tell the user it looks dead instead.
2. Put the change in the right layer, behind the right facade when one is needed (rules 1 and 2), typed (rules 4 and 5).
3. Any value that could change goes into validated config (rule 3).
4. Add or update public-API docs and comments for everything you touched (rule 7).
5. Remove whatever your change made obsolete (rule 8).
6. Run the project's lint, format, type check and tests (rule 6). Fix everything.
7. In your summary, list problems you noticed but did not fix (dead code, hard-coded values, missing types).

## When setting up a new project

Create from the start: the folder layout with layers, a config file (YAML, JSON, or `.env`) plus a typed/validated loader, the linter, formatter and type checker in strict mode with pinned versions, one `check` command, a test runner, and the short form below in `AGENTS.md`. If this package's Cursor rules are not already in the repo, copy `.cursor/rules/clean-code*.mdc` and `.cursor/skills/clean-code/` into the project.

## When asked to audit or clean up a codebase

Work in small, reviewable steps; never one giant rewrite.

1. **Map it.** Top-level structure, entry points (routes, CLI commands, jobs, exports), the big services, the config files, the lint and test commands. Run the checks and tests once so you know the starting state.
2. **Find problems** per rule: dead code ([references/dead-code.md](references/dead-code.md)), hard-coded values (search for literals in logic: URLs, numbers, model names), missing types, layer violations, big modules without a facade, missing public-API docs, linter gaps. For every dead code candidate, prove it is unused.
3. **Report before changing.** A table: problem, location, rule, evidence, risk (safe / check with the owner), suggested fix. Wait for the user's go-ahead unless they already asked you to fix.
4. **Fix in batches,** in this order: add the strict tooling if the project needs it and agrees to the dependency (so later batches are checked), delete dead code, move hard-coded values to config, add types, add facades and fix layers, fix public docs and comments. One commit or PR per batch, checks and tests passing after each one.
5. **Leave it clean:** add the short form below to `AGENTS.md`. The Cursor rules in this package already keep the core rules always on.

## Short form for AGENTS.md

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
