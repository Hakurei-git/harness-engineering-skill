# Harness Engineering Principles

Derived from OpenAI's article "Engineering: Harnessing Codex in an agent-first world" published February 11, 2026: https://openai.com/zh-Hans-CN/index/harness-engineering/

Use this reference when auditing or redesigning a repository for agent-first engineering.

## Core Model

- Humans steer; agents execute. Human effort should focus on intent, architecture, prioritization, acceptance criteria, judgment, and improving the environment.
- The scarce resource is human attention. Invest in systems that let agents gather context, make changes, validate, and recover without copy/paste mediation.
- Agent failure is usually a signal about the harness. Ask what capability, tool, constraint, feedback signal, or durable context is missing.

## Repository as System of Record

Agents can only reason over context they can access. Put durable knowledge in versioned repo artifacts instead of chat, ad hoc docs, or memory.

Recommended shape:

```text
AGENTS.md                  # concise map and operating rules
ARCHITECTURE.md            # top-level package/domain map
docs/
  design-docs/             # indexed design history and principles
  exec-plans/              # active, completed, and debt-tracking plans
  generated/               # schemas and generated references
  product-specs/           # product behavior and acceptance criteria
  references/              # LLM-readable upstream/tool references
  DESIGN.md
  FRONTEND.md
  PLANS.md
  PRODUCT_SENSE.md
  QUALITY_SCORE.md
  RELIABILITY.md
  SECURITY.md
```

Adapt names to the repo, but keep the principle: a small stable entry point, indexed deeper sources, and mechanically checked freshness where possible.

## Agent Readability Checklist

- Is `AGENTS.md` short enough to stay in context and specific enough to route work?
- Are architecture boundaries, product behavior, and quality bars discoverable from repo files?
- Are external decisions copied into durable Markdown or generated references?
- Are docs indexed, cross-linked, and validated for freshness or ownership?
- Are important command names stable and documented near the repo root?
- Can an agent infer the domain model from code, schemas, tests, and docs without hidden context?

## Mechanical Enforcement Checklist

- Are important invariants encoded as lints, type checks, tests, schema validation, or CI gates?
- Are architecture dependency directions mechanically checked?
- Are data shapes parsed at boundaries instead of guessed downstream?
- Are logs structured and named consistently?
- Are file size, naming, layering, reliability, and platform rules enforced where drift is costly?
- Do custom lint/test failures explain how to fix the issue?

## Feedback Loop Checklist

- Can an agent start the app for a single worktree without disturbing other work?
- Can it run focused tests, full tests, formatters, and type checks with documented commands?
- Can it drive relevant UI flows through browser automation or another deterministic interface?
- Are logs, metrics, and traces accessible locally or through documented query commands?
- Can it reproduce a bug, collect before/after evidence, and attach that evidence to a PR?
- Can it inspect review feedback and CI failures, patch, rerun validation, and update the PR?

## Autonomy Ladder

1. Inspect current state and summarize evidence.
2. Run local validation and explain failures.
3. Reproduce a bug or user journey.
4. Implement a focused fix.
5. Validate the fix with tests, UI checks, logs, or metrics.
6. Open or update a PR with evidence.
7. Respond to review comments and CI failures.
8. Merge or hand off only when judgment or policy requires a human.

Move up the ladder only after the lower rung is reliable in that repository.

## Entropy Management

Agent-generated code tends to replicate existing patterns, including weak ones. Keep the codebase coherent by turning human taste into reusable mechanisms:

- Shared utilities instead of repeated helpers.
- Typed SDKs or boundary validation instead of speculative data probing.
- Quality scorecards and tech-debt trackers.
- Scheduled doc gardening and focused cleanup PRs.
- Review comments converted into docs, lints, tests, templates, or examples.

## Practical Audit Questions

Ask these before recommending changes:

- What task should Codex be able to complete with less human attention?
- What information would a new agent fail to discover today?
- What repeated review comment can be converted into a rule or tool?
- What validation step still depends on a human looking at a screen or dashboard?
- What command, output, or local service would let an agent close the loop itself?
- Which first PR is small, low-risk, and will make every later agent run more reliable?
