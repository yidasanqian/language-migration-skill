# Language Migration Skill

[简体中文](README.md) | **English**

An Agent Skill for planning, implementing, and verifying programming-language migrations. Use it to port a service, library, CLI, or batch job and check that the new implementation preserves the intended behavior.

## Installation

Run this command in the target project to install the skill for Codex.

```sh
npx skills add yidasanqian/language-migration-skill --skill language-migration -a codex
```

Add `-g` to install at the user level. To list the skills available in this repository, run the following command.

```sh
npx skills add yidasanqian/language-migration-skill --list
```

## Example prompts

> Use `$language-migration` to plan a port of this Python batch job to Go. Preserve compatibility with the existing inputs, output files, and failure exit codes. Start with a migration plan and acceptance criteria.

> Use `$language-migration` to review this Java-to-Rust API port. Check SSE event ordering, error response structures, and whether each request is billed exactly once. Include reproduction steps for any differences.

The skill covers migration scope, shared contract tests, resolving behavior differences, and deciding when to cut over. [Read `SKILL.md` (Chinese)](skills/language-migration/SKILL.md)

The reference guide covers checkpoints, deterministic replay, isolating side effects during shadow execution, and comparing mismatch rates across traffic cohorts. [Read the verification patterns (Chinese)](skills/language-migration/references/verification-patterns.md)

The verification approach draws on Anthropic's migration of the Messages API from Python to Rust and adapts it to other languages and application types. [Read the original article](https://www.anthropic.com/research/migrating-api-to-rust)
