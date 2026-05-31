# Harness Engineering Skill

[English](README.md)

这个仓库包含一个 Codex skill，用来把代码仓库改造成更适合 Codex 这类 coding agent 工作的环境。

这个 skill 基于 OpenAI 文章：[《工程技术：在智能体优先的世界中利用 Codex》](https://openai.com/zh-Hans-CN/index/harness-engineering/)。它关注的不是让 Codex 单次多写一些代码，而是改善仓库周围的上下文、工具、文档和验证循环，让 Codex 能更可靠地理解项目、修改代码、验证结果并处理失败。

## 它帮助 Codex 做什么

- 让仓库更容易被 agent 理解，例如改进 `AGENTS.md`、架构说明、产品规则和文档索引。
- 把反复依赖人工说明的规则，沉淀成仓库里的文档、测试、lint、schema、CI 或工具。
- 设计 Codex 可以自己运行的验证闭环，例如启动应用、跑测试、检查 UI、读取日志、查询指标和收集 PR 证据。
- 为复杂任务使用 execution plan，让目标、决策、进度、验证命令和剩余技术债能跨上下文保留下来。
- 审计仓库中限制 agent 自主工作的缺口，并提出小而高价值的改进 PR。
- 把反复出现的 review comment 或缺陷，转化成自动化规则、共享工具或清理机制。

## 仓库内容

```text
SKILL.md
agents/
  openai.yaml
references/
  principles.md
```

- `SKILL.md`：Codex skill 的入口和工作流。
- `agents/openai.yaml`：Codex skill 发现和展示用的 UI 元数据。
- `references/principles.md`：从原文整理出的 harness engineering 原则和检查清单。

## 什么时候使用

适合在这些场景使用：

- 编写或改进 `AGENTS.md` 等 agent 面向的仓库说明。
- 整理仓库文档、架构图、产品规则或 execution plan。
- 改进 lint、测试、schema、CI 或可观测性。
- 改进 PR review 流程、CI 修复流程和验证证据。
- 提升 Codex 的自主性、仓库可维护性，或减少反复出现的 review 摩擦。

## 安装

把这个仓库 clone 或复制到 Codex skills 目录：

```powershell
git clone https://github.com/Hakurei-git/harness-engineering-skill.git "$env:USERPROFILE\.codex\skills\harness-engineering"
```

安装后可以这样显式调用：

```text
Use $harness-engineering to assess this repository and propose changes that make Codex more reliable end to end.
```

## 校验

这个 skill 已用 Codex skill creator 的校验脚本验证：

```powershell
python "$env:USERPROFILE\.codex\skills\.system\skill-creator\scripts\quick_validate.py" "$env:USERPROFILE\.codex\skills\harness-engineering"
```
