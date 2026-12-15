---
name: Implement GitHub Issue
description: Implement an approved GitHub Issue in a focused change and prepare it for human review.
agent: agent
---

Implement GitHub Issue `${input:issue:Enter GitHub Issue number or URL}`.

Before editing:
1. Use the [shared GitHub workflow](../../docs/agents/README.md) for authorized reads. If access is unavailable, ask for the relevant details.
2. Read the repository-wide and applicable path-specific instructions.
3. Inspect the relevant code, tests, docs, and ADRs.
4. Summarize the scope and provide a concise plan.
5. Stop for approval if the issue is ambiguous, cross-cutting, security-sensitive, changes a rule interpretation, or requires a new dependency.

After approval:
- Work only within the issue scope.
- Include the issue number in the dedicated branch name if branch creation is authorized.
- Implement tests and documentation.
- Run relevant lint, tests, and builds.
- Review the diff for unrelated changes and secrets.

Do not merge, push to main, bypass CI, close the issue or change Project status. Report only confirmed actions.

Final report:
- Summary.
- Files changed.
- Tests and exact results.
- Acceptance criteria status.
- Risks and follow-up work.
- Suggested PR title and description.
