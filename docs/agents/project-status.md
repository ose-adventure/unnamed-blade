# Unnamed Blade (UB) — Project status

Last verified 2026-12-15 against `main` at `54f3a1e`.

## Current position

Phase 1 is complete. [PR #6](https://github.com/unnamed-blade/unnamed-blade/pull/6) integrated the same repository tree as the reviewed commit `2c6051c`. The changes address M-03 (architecture approval), L-01 (security coverage) and L-02 (document responsibilities).

**Next proposed action — Phase 2.** GitHub MCP was unavailable to Codex at verification. Inspect available integration options and submit a least-privilege configuration proposal to the Product Owner. Obtain approval before changing settings or permissions. Verify identity and read access through MCP separately from GitHub CLI.

## Coordination

The Product Owner sets priorities and gives final approval. Codex coordinates dependencies, proposes tasks and acceptance criteria, maintains this record and implements authorized work. Use a separate reviewer when practical. Codex prepares a focused review prompt for the appropriate [Copilot specialist](../../.github/agents/) and records the actual findings. Human review remains mandatory.

## Operational phases

Only phase 1 is complete. The remaining sequence is planned. The [product roadmap](../product/roadmap.md) describes product deliveries separately.

| Phase | Depends on | Completion evidence |
|---|---|---|
| 1. Codex onboarding | — | Shared instructions verified on `main` in PR #6. |
| 2. GitHub MCP | 1 | Codex verifies the account, permissions and read access to the repository, Issues and PRs. |
| 3. GitHub Projects | 2 | Verify the actual board, fields, states and automations. Document Kanban flow and branch, commit and PR conventions. |
| 4. Agents and skills | 2, 3 | Resolve M-01 and M-02, validate five profiles and scoped instructions, and complete a small documentation task with independent review. |
| 5. Rules migration | 4 | Verify sources, licensing and attribution for the [SRD 5.2.1 transition](../rules/README.md). Classify DR-000 through DR-016, review specifications, preserve history and adapt the rules specialist. |
| 6. Product and backlog | 5 | Reconcile [functional decisions](../product/functional-decisions.md), requirements, MVP and roadmap with the approved rules. Obtain owner prioritization of GitHub Issues. |
| 7. Technical foundation | 6 | Verify Nx, Angular, NestJS, libraries, MongoDB, Firebase Authentication, Jest, Playwright and GitHub Actions against the [architecture decisions](../architecture/architecture-decisions.md) and [ADRs](../architecture/adr/). |
| 8. Implementation | 7 | Deliver prioritized work incrementally with acceptance evidence, independent review and human approval. |

## Open dependencies and review findings

- **Phase 3.** A previous CLI query lacked `read:project`. Recheck access for the selected client before requesting any additional permission. Board configuration remains unverified.
- **Phase 4, M-01.** Verify prompt discovery and execution in the actual VS Code session. Static checks covered paths and links only.
- **Phase 4, M-02.** Develop and test reusable skill procedures across Codex and Copilot. Existing metadata and prompt links do not demonstrate execution.
- **Phases 5–6.** The rules migration remains pending. Reconcile legacy OSE references in DF-007, RF-CHR-01 and RF-RUL-06 before implementing affected mechanics.

See the [coordination guide](README.md#session-recovery) for session recovery and [maintenance](README.md#maintenance) for update criteria.
