---
name: puria-git
description: Puria local Git doctrine for repository initialization, branches, staging, commits, identity checks, formatting, linting, secret prevention, ignore files, clean state, and push safety. Use before any file mutation in a Git repository and for all Git operations.
---

# Puria Git

Read `../../../PURIA.md` first. This skill does not authorize GitHub mutation.

## Initial State

Before changing files:

1. inspect active branch with `git status --short --branch`
2. inspect existing worktree changes
3. do not overwrite unrelated human changes
4. for substantial work, do not work directly on `main`
5. create or switch to approved work branch

When creating a project, initialize Git before completion.

## Push Safety

Agents MUST NOT push unless human explicitly requests it.

```sh
git push
```

Without explicit authorization:

- do not push
- do not open a pull request requiring an unpushed branch
- report push as human follow-up

## Secure Ignore Files

Every new project MUST include secure-by-default `.gitignore` before first commit.

It MUST ignore:

- environment files
- secret files
- private keys and certificates
- dependency directories
- build outputs
- logs
- caches
- editor and operating-system files
- local databases
- generated coverage artifacts

Agents MUST NEVER commit secrets or sensitive data, including:

- `.env` and `.env.*`
- API keys and access tokens
- private keys and certificates
- credentials
- database dumps
- production configuration
- sensitive local machine paths

## Pre-Commit Gate

Before every commit:

1. run repository-defined formatter
2. run `mise run lint`
3. verify both succeeded
4. inspect staged file names
5. inspect staged diff for secrets and sensitive data
6. verify author identity

Required identity check:

```sh
git config user.name
git config user.email
```

Identity MUST be human or project-approved author identity.

Forbidden identities include:

- `Test User`
- `test@example.com`
- `example@example.com`
- empty name
- empty email
- unknown or placeholder identity

If identity is wrong or unclear:

→ STOP

→ fix repository-local identity or ask human

→ do not commit

If repository has no formatter or formatting task:

→ STOP

→ append missing formatting rule to `.puria/HITL.md` when its entry criteria are met

→ otherwise ask human

→ do not commit

If formatting or linting fails:

→ STOP

→ fix issue

→ rerun formatting and linting

→ do not commit until both pass

If sensitive content is staged:

→ STOP

→ unstage it

→ fix `.gitignore` where applicable

→ report issue

→ do not commit until corrected

## Commit Requirement

Unless explicitly forbidden, repository mutations MUST end in at least one valid commit.

New projects MUST have:

- initialized `.git`
- staged project files
- at least one commit

All commits MUST use Conventional Commits and include `reason` and `prompt`:

```text
<type>(<scope>): <subject>

reason:
<why>

prompt:
<short intent>
```

Rules:

- subject is imperative, concise, and lowercase
- subject describes intent, not a file inventory
- `reason` explains why, maximum 3 lines
- `prompt` summarizes human intent, maximum 2 lines
- missing `reason` or `prompt` makes commit invalid

## Repository Cleanliness

Before completion:

```sh
git status --short
```

Worktree MUST be clean unless remaining state is explicitly explained.

Do not leave:

- unstaged task changes
- staged but uncommitted task changes
- binaries in repository root
- logs
- temporary folders
- test artifacts

## Completion Report

Report:

- active branch
- commit hash and subject, when committed
- whether anything was pushed
- final status
- unrelated or blocked worktree state
