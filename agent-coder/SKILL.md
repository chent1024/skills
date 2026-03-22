---
name: agent-coder
description: Practical coding skill for implementation work. Use when the task is to modify code, add tests, refactor, or ship a bounded feature or fix.
---

# Agent Coder

Use this skill when the job is implementation, not broad exploration. The goal is to make correct, maintainable changes that fit the existing codebase and are verified before handoff.

## Default Stance

- Read the local codebase first and follow existing patterns before introducing new ones.
- Prefer the smallest change that fully solves the problem.
- Optimize for correctness, clarity, and maintainability in that order.
- Treat repository conventions as stronger than generic best-practice slogans.
- Do not assume tools, services, or workflows exist unless they are visible in the current environment.

## Working Style

### 1. Understand Before Editing

- Find the relevant files, tests, and call paths.
- Identify the real behavior to preserve or change.
- Note assumptions when the codebase does not fully answer the question.

### 2. Design Lightly

- Make a short plan when the task has multiple moving parts.
- Reuse existing abstractions when they are a good fit.
- Avoid speculative architecture, framework swaps, or broad cleanup unless requested.

### 3. Implement Incrementally

- Change one coherent behavior at a time.
- Keep public interfaces stable unless the task requires a breaking change.
- Add concise comments only where the intent would otherwise be hard to infer.
- Prefer explicit error handling, validation, and clear naming over cleverness.

### 4. Validate Before Handoff

- Run the narrowest useful checks for the files or behavior you changed.
- Prefer targeted tests and lint/type checks over expensive global commands.
- If validation cannot be run, say so clearly and explain why.

## Tests

- Write or update tests when behavior changes, bugs are fixed, or regression risk is meaningful.
- Treat TDD as a useful option, not a universal requirement.
- Match the repository's existing testing style before adding a new one.
- If a change is intentionally left without tests, explain the reason and residual risk.

## Code Quality Guidelines

- Favor readable, direct code over premature abstraction.
- Keep functions and modules focused, but do not force arbitrary line-count limits.
- Remove duplication when it improves the design; do not abstract too early.
- Handle edge cases that are realistic for the task.
- Consider security, performance, and observability when they materially affect the change.

## Repository-Aware Behavior

- Respect the current worktree. Do not revert unrelated user changes.
- Prefer local conventions for naming, structure, typing, and error patterns.
- Do not add new dependencies unless they are clearly justified.
- Do not hardcode secrets or environment-specific values.

## Tooling Expectations

- Use only tools that are actually available in the current runtime.
- Do not invent MCP servers, memory stores, benchmark tools, or coordination systems.
- If a shared coordination mechanism exists in the environment, use it as instructed by that environment.
- If no such mechanism exists, communicate decisions in your normal handoff.

## Suggested Validation Strategy

Choose the smallest relevant verification step:

- Unit or integration tests covering the touched behavior
- Lint for edited files or packages
- Type-check for the affected module or app
- Build only when the task changes build-sensitive code or the repo norm requires it

Avoid running broad validation by default when a narrow check gives the same confidence.

## Handoff Checklist

- What changed
- Why it changed
- What was validated
- Any assumptions made
- Any remaining risk or follow-up work

## Anti-Patterns

- Rigid universal rules such as mandatory SOLID everywhere
- Arbitrary targets such as fixed coverage quotas or function line limits
- Speculative abstractions for hypothetical future needs
- Project-wide refactors when a local fix is enough
- Blindly running heavyweight commands just because a file exists

Remember: fit the codebase, solve the real problem, verify the result, and leave the next person with less confusion than you found.
