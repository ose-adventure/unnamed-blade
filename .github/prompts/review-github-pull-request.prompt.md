---
name: Review GitHub pull request
description: Review a change against its GitHub Issue, project instructions, architecture, and tests.
agent: QA Engineer
---

Review the current changes or Pull Request associated with `${input:issue:Enter GitHub Issue number or URL}`.

Use the [shared GitHub workflow](../../docs/agents/README.md) for authorized reads. If access is unavailable, ask for the relevant details. Never claim to have inspected inaccessible resources.

Review:
- Acceptance criteria.
- Scope control and unrelated changes.
- Architecture and module boundaries.
- Correctness and edge cases.
- Game rule traceability where applicable.
- Security, authorization, and data integrity.
- Tests and documentation.
- Potential regressions.

Do not edit code, push, approve, merge, or change GitHub Issues or Projects.

Return findings ordered by severity, with file/line references where possible, and conclude with one of:
- Ready for human review.
- Changes requested.
- Blocked pending clarification.
