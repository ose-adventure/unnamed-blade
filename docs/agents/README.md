# Unnamed Blade (UB) — Codex and GitHub Copilot

## Document responsibilities

- [AGENTS.md](../../AGENTS.md) is the entry point for Codex.
- [.github/copilot-instructions.md](../../.github/copilot-instructions.md) defines the operating policy shared by Codex and Copilot.
- [.github/instructions/](../../.github/instructions/) contains instructions for specific paths and technical areas.
- [.github/agents/](../../.github/agents/) defines specialist responsibilities and restrictions.
- This guide (`docs/agents/README.md`) describes working procedures.
- [Project status](project-status.md) tracks coordination milestones, dependencies, blockers and the next proposed action.
- [docs/product/](../product/) records functional requirements and decisions.
- [docs/architecture/](../architecture/) documents the architecture and its ADRs.
- [docs/rules/](../rules/README.md) records game rules, decisions and the current rules transition.

Links help readers navigate between documents. Each document governs its own scope. Respect accepted decisions and report any conflicts to the project owner before proceeding.

## Session recovery

1. Check the current branch and working tree. Read [project status](project-status.md) and the shared instructions before planning work.
2. Compare the last verified milestone with Git history and the current branch. Local remote-tracking references can be stale. Use the shared GitHub workflow below for authorized checks of linked Issues, PRs and Projects.
3. Summarize the last confirmed outcome, current priority, blockers and next action for the Product Owner. Distinguish unverified information from confirmed facts. A proposed next action grants no permission to execute it.

## Task prompts

- `.github/prompts/*.prompt.md`: reusable task prompts.

## Initial setup in VS Code

1. Open the repository root as the VS Code workspace.
2. Ensure GitHub Copilot and GitHub Copilot Chat are installed and signed in.
3. Open Chat in Agent mode.
4. Open the agent picker and verify that Architect, OSE Rules Specialist, Frontend Developer, Backend Developer, and QA Engineer are listed.
5. If an agent does not appear, run Developer: Reload Window and check the file extension and YAML frontmatter.
6. Verify repository instructions are being included in Copilot Chat. Ask Copilot to summarize the project constraints and compare the answer with `.github/copilot-instructions.md`.
7. Test the read-only QA Engineer before allowing an implementation task.

## Important operating boundaries

Copilot instructions and agent profiles are guidance, not a security boundary. Enforce important restrictions with GitHub branch rules, repository permissions, protected environments, CI checks, and human review.

- Never give an agent permission to merge its own PR.
- Do not store GitHub, MongoDB, or deployment credentials in this repository.
- Use OAuth and least-privilege access for MCP integrations.
- Review any requested MCP permission scopes before granting them.
- Do not allow agents to operate against production databases.

## Shared GitHub workflow

Use GitHub Issues for tasks and GitHub Projects for Kanban planning and tracking. Do not use Scrum, sprints or story points.

1. Read the Issue by number or URL. Check scope, acceptance criteria and relevant repository decisions. Ask about conflicts before implementation.
2. Check the linked Project when authorized. Verify its actual fields, statuses and automation before suggesting updates. Report unavailable information and leave the board unchanged.
3. For approved implementation work, check the working tree and branch, protect unrelated edits and follow the Git safeguards in section 10 of the repository instructions.
4. Link the Issue in the PR and document checks, limitations and AI involvement using the [PR template](../../.github/pull_request_template.md). Use automatic closure only when authorized and fully resolved. Human reviewers alone complete their checklist and decide on merge.

Use GitHub MCP for authorized reads when available. If unavailable, report it and use read-only GitHub CLI queries such as `gh issue view 123 --json number,title,body,state` only if the role permits commands. Otherwise request the missing information. Never assume shared permissions between clients or request broader access automatically.

## First validation exercise

Use [Prepare GitHub Issue](../../.github/prompts/prepare-github-issue.prompt.md) on a small Issue without editing it. Ask QA Engineer to [review a small change](../../.github/prompts/review-github-pull-request.prompt.md). Use [Implement GitHub Issue](../../.github/prompts/implement-github-issue.prompt.md) only after these checks and explicit task approval.

## Maintenance

Codex proposes a [status update](project-status.md) when a phase starts or ends, priorities change, a blocker appears or clears, or a review leaves follow-up work. Include it in the relevant PR when possible. Record the verification date and link the evidence. Confirm integration before marking work complete. Keep task details in Issues, live tracking in Projects and decisions in their owning documents.

Update these instructions when:
- An ADR changes.
- The stack or repository layout changes.
- A new security or licensing requirement is approved.
- A new agent role is introduced.
- CI commands or test conventions change.
