---
title: llmfit
aliases: [llmfit, lf]
type: entity
tags: [llm-inference, local-model, apple-silicon, cli, tooling]
created: 2026-12-07
updated: 2026-12-07
sources:
  - ~/.local/bin/llmfit
status: seed
---

# llmfit

> 本机 LLM 推理能力评估 CLI（Rust，v1.1.20）：探测 Apple Silicon 统一内存 + GPU 后，为本地 LLM 推理打分、推荐合适模型。装在 `~/.local/bin/llmfit`。

## 关键用法（本机固化）

- **所有评分/推荐命令必须带 `--profile apple-m1-pro-32gb`**，否则 M1 Pro 会被判成纯 CPU
- 已写进 `~/.zshrc` 的 `lf()` 函数（`doctor`/`system` 例外）；常用 `lf fit -n 10`
- `--cli`/`--csv` 是全局 flag（放子命令前）；`--json` 前后都行
- 已配成 WorkBuddy MCP server（`~/.workbuddy/mcp.json` 的 `llmfit`，6 个 tool）

## 用途

本地优先路线（[[Ollama]] / [[MiniMind]] 之外的推理选型）：判断 M1 Pro 32GB 统一内存下哪些模型能流畅跑、量化档位选多少。

## 相关

[[Ollama]] · [[MiniMind]] · [[VirtualBuddy]] · [[Apple]]

## 来源

- 本机 `~/.local/bin/llmfit`（2026-12-07 由用户长期记忆提取；seed 骨架，待补全版本/仓库信息）
