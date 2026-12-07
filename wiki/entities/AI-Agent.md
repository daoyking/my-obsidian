---
title: AI-Agent
aliases: [AI Agent, Agent, 智能体, agentic]
type: entity
tags: [ai-agent, llm, autonomous, tool-use]
created: 2026-12-06
updated: 2026-12-06
sources: []
status: seed
---

# AI-Agent

> Seed 页：LLM 驱动的自主智能体——能感知环境、调用工具、规划并循环执行多步任务的系统。

## 定义

AI Agent = LLM（推理与决策）+ 工具（行动能力）+ 循环（observe → act → verify → 再 observe）。相比一次性问答，agent 的价值在于**端到端完成任务**而非生成单轮回答。

## 核心组成

- **规划**：任务分解（planner / todo 列表）
- **工具调用**：function calling / MCP / CLI / API
- **记忆**：短期（上下文）/ 长期（知识库、向量库）
- **校验回路**：结果核验（如 [[agent-desktop]] 的 witness 校验、测试门禁）

## 生态（相关实体）

- 编码 agent：[[Claude-Code]] · [[Cursor]] · [[Ponytail]]（编码 agent 的规则集）
- 桌面操作：[[agent-desktop]]（Computer Use）
- 框架/SDK：[[Vercel-AI-SDK]] · 评估：[[Agent评估]]

## 待研究问题

- Agent 工具集设计的「可靠性 vs 能力」权衡
- Computer Use 语义化（accessibility tree）vs 纯视觉（截图+VLM）两条路线的取舍

## 来源

本页为 seed 骨架，待 Lint 时按 Lint 规则补全来源。
