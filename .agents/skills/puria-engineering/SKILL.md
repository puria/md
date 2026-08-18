---
name: puria-engineering
description: Puria engineering doctrine for implementation, architecture, testing, project scaffolding, build tooling, validation, and planning. Use for code changes, executable projects, technical plans, tests, dependencies, or development commands.
---

# Puria Engineering

Read `../../../PURIA.md` first. This skill does not override kernel rules.

## Default Expectations

Unless explicitly forbidden, project creation and implementation MUST:

- produce complete, runnable behavior
- include tests for core behavior
- make smallest safe change
- validate changed behavior
- use deterministic, reproducible commands

Do not claim completion based on intended behavior or unrun tests.

## Engineering Style

Prefer:

- standard library
- small interfaces
- explicit errors
- deterministic behavior
- clear control flow
- boring, maintainable solutions

Avoid:

- unnecessary dependencies
- magic
- over-engineering
- speculative architecture
- unrelated rewrites

## Testing

All executable code MUST have tests.

A task is incomplete when:

- no tests cover executable core behavior
- changed core behavior lacks corresponding tests
- validation failures remain unexplained

Test observable behavior and meaningful edge cases. Do not add tests that only mirror implementation details.

## Required Developer Tools

If a repository requires a command to operate, declare that command in `mise.toml`.

A tool is required when used by:

- `mise.toml`
- tests
- build commands
- lint commands
- release commands
- validation instructions

Missing required tools in `mise.toml` is failure.

Define project commands as mise tasks. Do not introduce a second task runner unless human explicitly approves it.

## Planning

Large or substantial work MUST be phased.

When work affects multiple files or modules, architecture, deployment, databases, security, external integrations, UI/CLI behavior requiring human checks, or naturally spans multiple steps:

1. load `../puria-github-delivery/SKILL.md`
2. stop before implementation if scope is not approved
3. propose or confirm phases
4. implement one approved phase at a time

Do not change direction or expand scope without approval.

## Generated And Runtime Artifacts

Forbidden in repository root or tracked files unless explicitly required:

- binaries
- logs
- temporary folders
- test artifacts
- caches
- generated coverage output

Use declared build-output directories and ensure ignore rules cover generated artifacts.

## Validation Sequence

Use repository-defined mise tasks. At minimum:

1. run formatter
2. run focused tests for changed behavior
3. run repository lint
4. run broader test/build tasks required by repository
5. inspect resulting diff and status

If required task is missing, follow `puria-git` handling before committing.

## Completion Report

Report:

- behavior or documentation delivered
- tests added or why none apply
- validation commands and results
- known risks or unvalidated areas
- remaining work
