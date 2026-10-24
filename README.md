# clean-code skill for Claude Code

Rules that keep a codebase cheap and safe to work on with AI agents, packaged as a
[Claude Code](https://claude.com/claude-code) skill. By [@sina_codes](https://www.instagram.com/sina_codes/).

An agent starts every session from zero and copies the patterns it sees. In a messy codebase it reads
many files for a small change, burns tokens and still guesses. Dead code is worse: the agent cannot
tell it is dead and keeps updating it. Clean once, and stop paying for the mess in every session.

## The rules

Rules 1, 7 and 8 are the three from the reel; the others keep a project clean from day one.

1. **Separation of concerns.** Entry, service, repository/client and model layers, pure logic apart from I/O, enforced by a tool.
2. **A facade in front of every big service.** Callers use one typed class; internals stay private and replaceable.
3. **Nothing hard-coded.** Every tunable lives in validated YAML config; secrets are `${ENV}` references.
4. **Strict typing.** The strictest mode of the language, no `any`.
5. **Classes over loose functions.** Small single-purpose classes, dependencies through the constructor.
6. **Strict linting and formatting.** `ruff` + `mypy --strict` for Python, and strict setups for TypeScript, Go, Rust, Java, Kotlin, C#, Swift, PHP, Ruby, C/C++, Dart and more, zero warnings.
7. **Correct comments, a docstring on every function.** Google style in Python. Comments explain why.
8. **No dead code and no commented-out code.** Old code stays only with a reason written in its own docstring.

## What the skill does

- **While coding:** Claude follows the rules in every change, checks that code is still used before
  touching it, updates docstrings it affects, and removes what the change made obsolete.
- **Audit and clean up:** ask "clean up this codebase" or "find dead code". Claude maps the project,
  finds dead code, hard-coded values, missing types, layer violations and lint gaps with real tools
  plus search, proves each dead code item is unused, shows you a report, then fixes in small batches
  with the checks and tests passing after each.
- **New projects:** sets up the layers, the YAML config loader, strict tooling and one check command.
- **Keeps it clean:** adds a short version of the rules to your `CLAUDE.md` or `AGENTS.md`.

## Install

**As a plugin** (inside Claude Code):

```
/plugin marketplace add SinaFtpAi/clean-code-skill
/plugin install clean-code@clean-code-skill
```

**By hand:** copy `skills/clean-code/` into `~/.claude/skills/` (all projects) or into your project's
`.claude/skills/` (one project).

```bash
git clone https://github.com/SinaFtpAi/clean-code-skill.git
cp -r clean-code-skill/skills/clean-code ~/.claude/skills/
```

Then just work as usual, or ask: `clean up this codebase with the clean-code skill`.

## Files

```
skills/clean-code/SKILL.md              the rules and the workflow Claude follows
skills/clean-code/references/docstrings.md   docstring examples per language
skills/clean-code/references/dead-code.md    tools and how to prove code is unused
skills/clean-code/references/architecture.md layers, enforcing them, the facade pattern per language
skills/clean-code/references/config.md       YAML config, typed loaders, secrets, finding hard-coded values
skills/clean-code/references/typing-and-linting.md  strict lint, format and type setups per language
.claude-plugin/                          plugin and marketplace manifests
```

## License

MIT, see [LICENSE](LICENSE).
