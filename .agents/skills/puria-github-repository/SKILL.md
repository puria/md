---
name: puria-github-repository
description: Puria GitHub repository administration doctrine for repository bootstrap, merge settings, rulesets, branch protection, permissions, and safe gh API mutation. Use when creating repositories or managing GitHub repository-level settings.
---

# Puria GitHub Repository Management

Read `../../../PURIA.md` first.

This skill manages repository-level GitHub settings. It does not manage implementation issues or project boards; use `../puria-github-delivery/SKILL.md` for delivery tracking.

## Required References

For repository bootstrap or protection work, read completely:

- [`../../../.puria/operations/REPOSITORY_BOOTSTRAP.md`](../../../.puria/operations/REPOSITORY_BOOTSTRAP.md)
- [`../../../.puria/operations/BRANCH_PROTECTION.md`](../../../.puria/operations/BRANCH_PROTECTION.md)
- [`../../../.puria/agents/GITHUB_OPERATOR.md`](../../../.puria/agents/GITHUB_OPERATOR.md)

## Authorization Boundary

GitHub inspection is allowed when credentials permit it.

GitHub mutation requires explicit human authorization. Repository administration permission does not itself grant authorization.

Before mutation, report:

- target owner/repository
- current and default branches
- current merge settings
- current protection or ruleset status
- exact planned changes
- exact commands
- required permissions
- rollback or manual recovery path

Default to dry-run. Do not mutate while approval is ambiguous.

## New Repository Order

For every new repository, before implementation tracking or substantial implementation:

1. inspect repository and permissions
2. prepare repository-bootstrap dry run
3. obtain mutation approval
4. run canonical bootstrap script
5. verify merge settings
6. verify default-branch ruleset or protection
7. only then prepare project tracking and implementation tasks

Canonical script:

```sh
.puria/scripts/repo_settings_init.sh OWNER/REPO
```

Inside target repository:

```sh
.puria/scripts/repo_settings_init.sh
```

Requirements:

- `gh` CLI
- authenticated `gh` session
- repository administration permission

For later project operations, required scopes may be refreshed with:

```sh
gh auth refresh -s repo -s project
```

Do not assume scopes or administration rights.

## Required Repository Settings

Configure:

- squash merge enabled
- merge commits disabled
- rebase merge disabled
- automatic head-branch deletion after merge
- pull-request branch update button enabled
- default branch protected by branch protection or ruleset
- pull-request-only changes to `main`
- at least one required approval
- resolved conversations before merge
- force pushes blocked
- branch deletion blocked
- administrator inclusion where supported
- direct push restriction where practical

## Required Agent Behavior

For substantial work, agents MUST:

1. avoid direct commits to `main`
2. use one approved work branch per delivery slice
3. prepare one pull request per phase
4. use pull request as human review boundary
5. wait for human review or explicit approval before merge

Agents MUST NOT merge pull requests unless explicitly authorized.

Emergency direct changes to `main` require explicit human instruction and recorded reason.

## Verification

After approved bootstrap, verify settings:

```sh
gh repo view OWNER/REPO \
  --json allowMergeCommit,allowRebaseMerge,allowSquashMerge,deleteBranchOnMerge \
  --jq .
```

Verify ruleset:

```sh
gh api /repos/OWNER/REPO/rulesets \
  --jq '.[] | select(.name == "protect-default-branch") | {id, name, target, enforcement}'
```

Verify active default-branch rules:

```sh
DEFAULT_BRANCH="$(gh repo view OWNER/REPO --json defaultBranchRef --jq '.defaultBranchRef.name')"
gh api /repos/OWNER/REPO/rules/branches/$DEFAULT_BRANCH \
  --jq '.[] | {type}'
```

## Failure Behavior

If protection cannot be configured:

→ STOP

→ report reason and missing permission

→ do not create implementation issues

→ ask human to grant permission, configure settings manually, or explicitly accept risk

No substantial implementation should start until protection is active or human explicitly accepts risk.

## Completion Report

Report:

- repository and default branch
- inspected settings
- mutations made
- verification results
- failures
- manual follow-up
