# REVIEW_LOOP.md

Substantial agent work must have a human verification boundary.

For new projects and substantial implementation tasks, agents must plan the work, create tracked tasks, implement one phase at a time, validate the result, and prepare a reviewable pull request for each phase.

The phase pull request must say what changed, why it matters, how to run it, how to check it, what validation ran, what the tester found, what could regress, and what remains unfinished.

The human must be able to review the phase from the pull request without guessing.

This file supplements `PURIA.md` and `.agents/skills/puria-github-delivery/SKILL.md`.

If sources conflict, stop and surface the conflict without modifying files or GitHub.
