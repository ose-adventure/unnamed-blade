---
name: Game Engine — game mechanics
description: Standards for deterministic, framework-independent tabletop rules implementation.
applyTo: "libs/game-engine/**/*.ts"
---

# Game engine instructions

- This package is a framework-independent TypeScript domain library.
- Do not import Angular, NestJS, Mongoose, HTTP clients, browser APIs, or UI packages.
- Implement only mechanics supported by a verified project rules specification.
- Every mechanic must link to a project rule record or GitHub Issue that identifies its source and interpretation.
- Explicitly distinguish verified source rules, project house rules, unresolved interpretations, and technical implementation details.
- Follow the [rules transition](../../docs/rules/README.md). Never substitute mechanics or terminology across systems without explicit approval.
- Do not reproduce protected source text or tables in comments, fixtures, tests, or documentation.
- Inject randomness, clocks, and other nondeterministic dependencies so tests can control them.
- Prefer pure functions for calculations and explicit state transitions for operations.
- Model dice expressions and results with validated types; reject invalid dice counts and sides.
- Keep rule resolution separate from persistence, narrative presentation, and API concerns.
- Test minimum/maximum values, edge cases, invalid inputs, and any rule-specific rounding or ordering behavior.
- Do not silently change an existing mechanic's behavior. Treat such changes as potentially breaking and request approval.
