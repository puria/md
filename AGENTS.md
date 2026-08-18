# AGENTS.md

This repository is governed by Puria doctrine.

Before any action, agents MUST read `PURIA.md`. It defines doctrine precedence, mandatory boot behavior, and task-to-skill routing.

Puria doctrine consists of:

- `PURIA.md` as mandatory kernel and router
- every task-matching `.agents/skills/*/SKILL.md`
- references that a matching skill marks as required

If `PURIA.md` is missing, unreadable, or unclear:

→ STOP

→ DO NOT modify files or external systems

→ report the problem

There is no fallback behavior.

---

## Mandatory Skill Loading

Use `PURIA.md` routing table. Load every matching skill, not only first match.

Available project doctrine skills:

- `.agents/skills/puria-engineering/SKILL.md`
- `.agents/skills/puria-git/SKILL.md`
- `.agents/skills/puria-github-repository/SKILL.md`
- `.agents/skills/puria-github-delivery/SKILL.md`
- `.agents/skills/puria-go/SKILL.md`
- `.agents/skills/puria-design/SKILL.md`

Domain rules live in matching skills so unrelated doctrine need not enter context.

---

## Supporting Sources

Matching skills identify when these supporting sources are required:

- `.puria/HITL.md` — non-authoritative human-decision buffer
- `.puria/design/DESIGN.md` — design-system source
- `.puria/agents/GITHUB_OPERATOR.md` — GitHub operations role
- `.puria/agents/AGENT_EXECUTION_WORKFLOW.md` — tracked execution workflow
- `.puria/agents/INTEGRATOR.md` — integration role
- `.puria/agents/DEFAULT_PHASE_WORKFLOW.md` — substantial-work phases
- `.puria/operations/BRANCH_PROTECTION.md` — `main` enforcement
- `.puria/operations/REPOSITORY_BOOTSTRAP.md` — repository bootstrap

Supporting sources do not override `PURIA.md` or matching skills.

---

## Execution

- Do not infer conventions.
- Do not adopt undocumented patterns.
- Use only rules in kernel, matching skills, and their required references.
- Load `puria-git` before any repository mutation.
- Load `puria-github-delivery` for new projects and substantial work.
- Load `puria-github-repository` before managing GitHub repository settings.
- Do not commit substantial work directly to `main`.

If instructions conflict, follow `PURIA.md` conflict procedure.
