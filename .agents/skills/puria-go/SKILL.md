---
name: puria-go
description: Puria Go-project doctrine for required skeleton, pinned Go toolchain, mise tasks, go fix, tests, builds, and GitHub Actions CI. Use when creating or modifying Go projects, Go source, Go tests, Go tooling, or Go CI.
---

# Puria Go

Read `../../../PURIA.md`, `../puria-engineering/SKILL.md`, and `../puria-git/SKILL.md` first.

## Required Project Skeleton

Every Go project MUST include:

```text
go.mod
mise.toml
.github/workflows/ci.yml
main.go
main_test.go
```

Missing required file is failure.

## Toolchain

Every Go project MUST use Go 1.26 series.

`go.mod` MUST declare:

```go.mod
go 1.26
```

`mise.toml` MUST declare:

```toml
[tools]
go = "1.26.2"
node = "latest"
```

Declare every required command and tool in `mise.toml`.

Do not create `Taskfile.yml`.

Do not add this entry:

```toml
task = "latest"
```

## Required Mise Tasks

`mise.toml` MUST include:

```toml
[tasks.test]
run = "go test ./..."

[tasks.fix]
run = "go fix ./..."

[tasks.format]
run = "gofmt -w ."

[tasks.lint]
depends = ["lint:design"]

[tasks."lint:design"]
run = "if [ -f .puria/design/DESIGN.md ]; then npx --yes @google/design.md lint .puria/design/DESIGN.md; fi"

[tasks.run]
run = "go run ."

[tasks.build]
run = "go build -o bin/starter ."
```

Then:

```sh
mise tasks
```

MUST show required commands.

If `mise run lint:design` cannot run, task configuration is incomplete.

## Go Fix

Run:

```sh
go fix ./...
```

Use repository task when available:

```sh
mise run fix
```

Review generated changes. Do not discard valid fixes merely to preserve previous diff shape.

Before commit, formatter and lint requirements from `puria-git` still apply.

## Testing

All executable Go behavior MUST have tests covering core behavior.

At minimum:

```sh
mise run test
```

Add focused tests for changed behavior and meaningful error paths.

## Build

Build through repository task:

```sh
mise run build
```

Build output belongs under `bin/`, never repository root. `bin/` must be ignored unless repository explicitly tracks release assets.

## GitHub Actions

Every Go project MUST include `.github/workflows/ci.yml`.

Workflow MUST run repository mise tasks and `go fix ./...` before lint, test, and build:

```yaml
name: ci

on:
  pull_request:
  push:
    branches:
      - main

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: jdx/mise-action@v2

      - run: mise run fix
      - run: git diff --exit-code
      - run: mise run lint
      - run: mise run test
      - run: mise run build
```

If `go fix ./...` modifies files in CI:

→ workflow MUST fail

→ update branch with generated fixes

→ rerun validation

## Completion Checklist

- required skeleton exists
- Go version is pinned
- required tools and tasks are declared
- `mise tasks` lists commands
- fix and format produce no uncommitted result
- lint passes
- tests pass
- build passes
- CI uses mise tasks in required order
