---
name: puria-github-delivery
description: Puria delivery-management doctrine for substantial work, phased execution, GitHub labels, milestones, issues, Projects, branches, pull requests, human review, multi-agent roles, and integration. Use for tracked work or any substantial project change.
---

# Puria GitHub Delivery

Read `../../../PURIA.md` first.

This skill governs planning and delivery objects. Repository settings and branch protection belong to `../puria-github-repository/SKILL.md`.

## Required References

For every new project or substantial task, read completely:

- [`../../../.puria/agents/DEFAULT_PHASE_WORKFLOW.md`](../../../.puria/agents/DEFAULT_PHASE_WORKFLOW.md)
- [`../../../.puria/agents/AGENT_EXECUTION_WORKFLOW.md`](../../../.puria/agents/AGENT_EXECUTION_WORKFLOW.md)
- [`../../../.puria/agents/PHASE_PR_TEMPLATE.md`](../../../.puria/agents/PHASE_PR_TEMPLATE.md)

Also read when role applies:

- GitHub mutations: [`../../../.puria/agents/GITHUB_OPERATOR.md`](../../../.puria/agents/GITHUB_OPERATOR.md)
- integration of plans or agent outputs: [`../../../.puria/agents/INTEGRATOR.md`](../../../.puria/agents/INTEGRATOR.md)
- new repository: [`../puria-github-repository/SKILL.md`](../puria-github-repository/SKILL.md)

## What Counts As Substantial

Use phase workflow when task includes:

- new project, application, or service
- substantial feature
- multiple files or modules
- architecture or database changes
- deployment changes
- authentication, security, personal data, or secrets
- external integrations
- UI or CLI behavior needing human validation
- work naturally spanning multiple steps or phases

Tiny typo fixes and clearly safe, small documentation edits may use kernel safe-change workflow.

If unsure, treat work as substantial.

## Mandatory Sequence

For substantial work:

1. understand mission
2. create or confirm implementation plan
3. split work into reviewable phases
4. prepare GitHub tracking
5. create one parent issue per phase and executable sub-issues
6. identify dependencies
7. use one branch per phase
8. implement one phase at a time
9. validate with Tester responsibility
10. prepare one pull request per phase
11. keep human reviewer in loop
12. resolve blocking feedback before next phase

Do not jump directly into implementation before scope and phase approval.

## GitHub Model

Use:

- Issues as source of truth for executable work
- Projects as operational views
- milestones as coherent delivery slices
- pull requests as human review boundaries

Recommended hierarchy:

```text
GitHub Project
  Milestone: week-XX-theme
    Parent issue: Week XX — theme
      Sub-issue: executable task
      Sub-issue: executable task
    Branch: work/week-XX-theme
    Pull request: week-XX: theme
```

For non-weekly work, use:

```text
work/<short-theme>
```

Do not mix unrelated delivery slices in one branch.

## GitHub Mutation Safety

GitHub mutation requires explicit human authorization.

GitHub Operator MUST:

1. operate only from approved plans or explicit tasks
2. inspect authentication, permissions, repository, and branch
3. default to dry-run
4. show planned objects and exact commands
5. check idempotently for existing labels, milestones, issues, branches, pull requests, and project items
6. stop when duplicate detection is uncertain
7. mutate only approved objects
8. return traceable report

Operator MUST NOT:

- invent scope
- implement code
- push without explicit permission
- merge pull requests
- silently overwrite human edits
- delete GitHub objects unless explicitly assigned

## Required Roles

For substantial work, account for:

1. Mission Owner
2. Architect
3. Planner
4. Coder
5. Tester
6. Security & Privacy Reviewer
7. DevOps / Release Reviewer
8. Documentation Reviewer
9. Integrator
10. GitHub Operator

Not every role must edit files. Each role produces a report or is marked not applicable with reason.

## Phase Requirements

Each phase needs:

- goal and mission relevance
- deliverables
- parent issue and sub-issues
- dependencies
- acceptance criteria
- validation commands
- demo or checkpoint
- risks
- pull-request scope

Each phase must produce something human-reviewable.

## Pull Request Requirements

Every phase pull request MUST include:

- Summary
- Mission relevance
- Linked issues
- Implemented
- Not implemented or out of scope
- How to run
- How to check manually
- Expected behavior
- Automated validation
- Tester report
- Regression notes
- Security and privacy notes
- Deployment notes
- Screenshots or evidence when relevant
- Known risks
- Follow-up issues

Human must be able to understand and verify phase from pull request without guessing.

## Tester Responsibility

Before review, Tester checks:

- acceptance criteria
- core behavior
- edge cases
- regression risks
- automated validation
- manual validation instructions
- missing tests

If validation cannot run, pull request must explain why.

## Definition Of Done

Phase is done only when:

- phase pull request exists
- human-checkable summary is complete
- validation is complete or exceptions documented
- Tester report is included
- human feedback is addressed or explicitly deferred
- linked issues are updated
- follow-up issues exist for deferred work
- next phase is unblocked

## Local-Only Limitation

When push or GitHub mutation is not authorized:

- create only approved local branch and local changes
- do not push
- do not claim pull request or tracking exists
- report dry-run plan or required human follow-up

## Completion Report

Report:

- phase and branch
- tracking objects created or not created
- pull request state
- validation and Tester result
- reviewer follow-up
- blocked permissions or authorization
