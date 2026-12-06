# Finding dead code

Tools give candidates, not proof. Confirm every candidate before deleting it.

**Never edit dead code.** If the code you were about to change looks unused, stop, tell the user, and put it in the audit report. Do not "fix", type, or document it.

## Tools by language

Pin every tool (lockfile, exact dependency, or a version suffix on the command). Never run unpinned `npx`, `uvx`, or `@latest` — that is a supply-chain risk. Prefer a tool already in the project.

| Language | Tool | How to run (pin the version) |
|---|---|---|
| Python | vulture | Add a pinned vulture, then `vulture src/ --min-confidence 80` |
| Python | ruff (unused imports and variables, commented-out code) | `ruff check --select F401,F841,ERA001 .` (pinned ruff) |
| TypeScript / JS | knip (unused files, exports, dependencies) | Add a pinned knip, then `knip`. Skip on a no-dependency app. |
| TypeScript | tsc (unused locals) | `tsc --noEmit --noUnusedLocals --noUnusedParameters` (pinned typescript) |
| Go | staticcheck (U1000 unused) | pinned `staticcheck ./...` |
| Go | deadcode | pin a version of `golang.org/x/tools/cmd/deadcode`, not `@latest` |
| Rust | compiler and clippy | `cargo clippy -- -W dead_code` |
| Any | coverage from the test suite | code never executed by tests is a candidate, not proof |

## Proving something is unused

1. Search for every reference to the name: `git grep -n "name"` (also check string forms, for example route names, task names, event names, template tags).
2. Check dynamic use: registries, plugin loaders, `getattr`, `import()`, reflection, dependency injection, serializers, admin registrations, URL configs, cron and queue configs, feature flag configs.
3. Check the public surface: exported package APIs, HTTP routes called by other services or apps, CLI commands, database migrations (never delete applied migrations).
4. Check git history for why it exists: `git log -S "name" --oneline`.
5. If still unsure, mark it "check with the owner" in the report instead of deleting.

## Old versions of a replaced feature

Look for pairs like `login` and `login_v2`, `old_`, `legacy_`, `_backup`, `deprecated` folders, and two routes or handlers doing the same job. Find which one is wired to the entry points; the other is dead (or needs a deprecation docstring if it must stay).

## Commented-out code

Search for blocks of commented lines that parse as code (ruff `ERA001` in Python; a regex such as `^\s*(//|#)\s*(def|function|class|return|if|for|const|let|import)\b` elsewhere). Delete them; git keeps the history.
