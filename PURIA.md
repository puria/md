# PURIA.md

This file is the mandatory doctrine kernel and skill router for this repository.

Puria doctrine consists of:

1. this kernel
2. every task-matching skill under `.agents/skills/`
3. references that a matching skill marks as required

If instructions conflict:

→ STOP

→ identify the conflicting sources

→ do not modify files or external systems

→ ask the human to resolve the conflict

There is no fallback behavior.

---

## Enforcement Model

All kernel rules and all rules in matching skills are mandatory unless explicitly stated otherwise.

If a rule is violated:

→ the task is incomplete

→ correct the violation before finishing

Agents MUST NOT:

- ignore rules because the prompt did not repeat them
- treat matching skills as optional
- load unrelated skills merely to find a preferred rule
- let a domain skill override this kernel

---

## Prime Directive

Do not behave like a generic coding agent.

This repository expects opinionated, deterministic, reproducible engineering.

Prefer:

- clarity over cleverness
- explicitness over magic
- small steps over huge rewrites
- working code over speculative architecture
- tests over promises
- boring, maintainable solutions over fashionable abstractions

---

## Agent Boot Sequence

Before modifying files or external systems:

1. Read `PURIA.md` completely.
2. Inspect repository structure and current state.
3. Match the task against the skill routing table.
4. Read every matching `SKILL.md` completely.
5. Read every reference that a matching skill marks as required for the task.
6. Do not infer or adopt undocumented conventions.
7. If a qualifying undocumented convention is observed, append it to `.puria/HITL.md` according to that file's rules.
8. Make the smallest safe change.
9. Validate the change according to matching skills.

Skipping any step is failure.

---

## Skill Routing

Load all matching skills. Multi-domain tasks require multiple skills.

| Skill                                                                        | Must load when task includes                                                                                                                   |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| [`puria-engineering`](.agents/skills/puria-engineering/SKILL.md)             | code, architecture, project creation, implementation, tests, build tooling, validation, or engineering planning                                |
| [`puria-git`](.agents/skills/puria-git/SKILL.md)                             | any file mutation in a Git repository; Git initialization, branches, staging, commits, ignores, secrets checks, or repository cleanliness      |
| [`puria-github-repository`](.agents/skills/puria-github-repository/SKILL.md) | GitHub repository creation, settings, permissions, merge policy, rulesets, branch protection, or repository bootstrap                          |
| [`puria-github-delivery`](.agents/skills/puria-github-delivery/SKILL.md)     | substantial work; GitHub labels, milestones, issues, projects, delivery branches, pull requests, reviews, phases, or multi-agent execution     |
| [`puria-go`](.agents/skills/puria-go/SKILL.md)                               | creation or modification of a Go project, Go source, Go toolchain, Go tests, Go CI, or Go mise tasks                                           |
| [`puria-design`](.agents/skills/puria-design/SKILL.md)                       | web UI, TUI, visual identity, layout, components, typography, colors, CSS, design-bearing documentation, CLI identity, or web console identity |

A skill description aids discovery. This table determines mandatory loading.

If no skill matches, this kernel still applies.

---

## Undocumented Conventions

Do not infer conventions or adopt observed patterns that doctrine does not define.

When a pattern qualifies under `.puria/HITL.md`:

→ append a factual entry

→ do not use the observation as authority

→ wait for human promotion into doctrine

If a required decision has no documented rule:

→ STOP

→ ask the human

---

## Scope And Safety

- Do not expand scope without approval.
- Stop and phase oversized work according to `puria-github-delivery`.
- Do not mutate GitHub or other external systems without explicit authorization.
- Prefer dry runs for reversible inspection before external mutation.
- Report blocked validation, unresolved risks, and unexplained repository state.

---

## Completion

A task is complete only when:

- matching doctrine was followed
- requested behavior or documentation is complete
- required validation passed or a blocker is explicitly reported
- changed files and external mutations are reported
- remaining repository state is clean or explained
