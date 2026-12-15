---
name: Prepare GitHub Issue
description: Improve a draft GitHub Issue so an implementation agent can execute it safely.
agent: Architect
---

Prepare this GitHub Issue for agent execution: `${input:issue:Enter GitHub Issue number or URL}`.

Use the [shared GitHub workflow](../../docs/agents/README.md) for authorized reads. If access is unavailable, ask for the relevant details.

Do not edit code or update GitHub. Produce a proposed revision containing:
- Clear user/business outcome.
- Scope included and explicitly excluded.
- Preconditions and dependencies.
- Acceptance criteria written as verifiable outcomes.
- Required tests.
- Relevant architecture/rules references.
- Security, privacy, and licensing considerations.
- Definition of Done.
- Questions that must be answered before the issue is marked ready.

Do not invent product decisions or game rules. Mark assumptions clearly.
