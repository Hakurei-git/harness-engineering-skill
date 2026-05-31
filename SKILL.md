---
name: harness-engineering
description: Apply OpenAI harness engineering principles to design, audit, or refactor repositories so coding agents like Codex can work reliably. Use when asked to make a codebase agent-readable, improve AGENTS.md, repo docs, execution plans, validation loops, lints, observability, PR review workflows, autonomy, or cleanup systems for agent-first software engineering.
---

# Harness Engineering

## Overview

Use this skill to make a repository easier for Codex and other coding agents to understand, change, validate, and maintain. Treat the codebase as the durable operating environment: humans steer intent and judgment; agents execute through discoverable docs, tools, constraints, and feedback loops.

For the source-derived principles and detailed checklist, read `references/principles.md` when auditing a repository, designing a harness, or making broad workflow changes.

## Workflow

1. Orient from the repo, not from assumptions.
   - Read `AGENTS.md`, `README`, architecture docs, docs indexes, package scripts, CI, lint/test config, and any worktree/dev-server instructions.
   - Identify knowledge that is required but invisible to agents: chat threads, Google Docs, tribal knowledge, dashboards with no local access, or undocumented deployment behavior.

2. Classify the task.
   - Audit: return ranked gaps and first PRs.
   - Implementation: patch docs, scripts, lints, tests, or tooling that improve agent reliability.
   - Review: check whether a proposed change improves agent readability, mechanical enforcement, or feedback quality.

3. Make context progressively discoverable.
   - Keep `AGENTS.md` short and map-like. It should route agents to deeper sources, not become an encyclopedia.
   - Put durable knowledge in versioned repo files: architecture, product specs, design decisions, execution plans, quality standards, reliability/security notes, generated schemas, and tool references.
   - Add indexes, owners, freshness markers, and cross-links where they reduce navigation cost.

4. Encode constraints mechanically.
   - Prefer lints, structural tests, schema checks, type boundaries, and CI jobs over prose-only instructions.
   - Enforce architecture edges, file-size limits, naming conventions, structured logging, platform reliability rules, and boundary parsing where they matter.
   - Write tool and lint errors with enough remediation context for an agent to fix the issue without outside explanation.

5. Build feedback loops agents can run.
   - Provide commands to start the app from a worktree, run focused tests, drive UI flows, inspect logs, query metrics/traces, reproduce bugs, and collect evidence.
   - Favor machine-readable output, stable command names, deterministic setup, and per-worktree isolation.
   - When an agent stalls, ask what capability, context, tool, or constraint is missing, then encode the answer into the repo.

6. Treat plans and evidence as first-class artifacts.
   - Use lightweight task plans for small changes.
   - Use execution plans for complex work, including goal, acceptance criteria, progress log, decisions, validation commands, and follow-up debt.
   - Commit useful plans, demos, reproduction steps, and validation evidence when they help future agents.

7. Increase autonomy in stages.
   - First make agents verify current state and run tests.
   - Then make them reproduce bugs and capture evidence.
   - Then let them implement fixes, validate locally, open PRs, respond to review, repair CI, and escalate only judgment calls.
   - Do not assume end-to-end autonomy generalizes unless the repo provides comparable structure and tools.

8. Garbage-collect entropy.
   - Convert recurring review comments and defects into docs, lints, tests, or shared utilities.
   - Maintain a tech-debt tracker and run periodic doc/quality gardening.
   - Prefer frequent small cleanup PRs over rare large rewrites.

## Output Formats

For an audit, lead with:

```markdown
## Agent-Readability Gaps
- [P1] Gap - evidence - concrete fix

## Mechanical Enforcement Gaps
- [P1] Gap - evidence - concrete fix

## Feedback Loop Gaps
- [P1] Gap - evidence - concrete fix

## First PRs
1. Small, high-leverage change
2. Next change
```

For implementation, report changed files, validation commands, remaining risks, and the next harness improvement that would compound the work.

## Avoid

- Expanding `AGENTS.md` into a long manual.
- Relying on instructions that are not discoverable in the repo.
- Solving repeated failures with more prompting instead of better tools, docs, checks, or observability.
- Adding subjective taste rules only as prose when they can be encoded as lint, tests, templates, or shared helpers.
- Treating flaky checks and fast PR throughput as a reason to skip evidence; triage the feedback loop instead.
