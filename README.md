# Harness Engineering Skill

[简体中文](README.zh-CN.md)

This repository contains a Codex skill for applying harness engineering principles to software repositories.

The skill is based on OpenAI's article, ["Engineering: Harnessing Codex in an agent-first world"](https://openai.com/zh-Hans-CN/index/harness-engineering/). It helps Codex inspect and improve the environment around a codebase so agents can understand context, make changes, validate work, and recover from failures with less human back-and-forth.

## What It Helps Codex Do

- Make a repository more agent-readable through concise entry points such as `AGENTS.md`, architecture notes, product specs, and indexed documentation.
- Convert repeated human instructions into durable repo artifacts, tests, lints, schemas, CI checks, or reusable tooling.
- Design validation loops that Codex can run directly, including focused tests, app startup, UI checks, logs, metrics, traces, and PR evidence.
- Use execution plans for complex tasks so progress, decisions, validation, and remaining debt survive context changes.
- Audit a repository for gaps that limit agent autonomy, then propose small, high-leverage PRs.
- Turn recurring review comments or defects into mechanical enforcement and cleanup systems.

## Repository Contents

```text
SKILL.md
agents/
  openai.yaml
references/
  principles.md
```

- `SKILL.md`: the Codex skill entry point and workflow.
- `agents/openai.yaml`: UI metadata for Codex skill discovery.
- `references/principles.md`: the source-derived harness engineering checklist and principles.

## When To Use

Use this skill when working on:

- `AGENTS.md` or other agent-facing repository instructions.
- Repository documentation, architecture maps, product specs, or execution plans.
- Lint, test, schema, CI, or observability improvements.
- PR review workflows, CI repair loops, and validation evidence.
- Agent autonomy, repo maintainability, or repeated review friction.

## Installation

Clone or copy this repository into your Codex skills directory:

```powershell
git clone https://github.com/Hakurei-git/harness-engineering-skill.git "$env:USERPROFILE\.codex\skills\harness-engineering"
```

After installation, invoke it explicitly with:

```text
Use $harness-engineering to assess this repository and propose changes that make Codex more reliable end to end.
```

## Validation

The skill was validated with Codex's skill creator validator:

```powershell
python "$env:USERPROFILE\.codex\skills\.system\skill-creator\scripts\quick_validate.py" "$env:USERPROFILE\.codex\skills\harness-engineering"
```
