---
title: Hermes
aliases: [hermes, Hermes CLI]
type: entity
tags: [llm-inference, provider-router, cli, local-first]
created: 2026-12-10
updated: 2026-12-10
sources:
  - ~/.hermes/config.yaml
status: seed
---

# Hermes

> 本地 LLM provider 路由 / 多模型 CLI：管理多个 provider（云端 magpie 网关、本地 [[Ollama]] / [[Magnitude]] 等），按 provider 路由请求。配置在 `~/.hermes/config.yaml`。

## 是什么

- 一个 provider 路由层，可切换 /model 在不同后端间选模型
- 本机默认 provider 为 `magpie`（网关），本地 [[Magnitude]] 的 Qwen3.6 / Qwen4 已注册进 config（约 200/237 行，reasoning override=high，Connections=Connected）

## 本机用法

- `magnitude connections sync hermes` 把 [[Magnitude]] 模型注册进 Hermes
- 用本地 Magnitude 模型需 `/model` 切到 `magnitude-local/...` 那条（默认仍是 magpie）

## 相关实体

- [[Magnitude]] · [[Ollama]] · [[OpenRouter]]

## 来源

- 本机 `~/.hermes/config.yaml`（2026-12-08~10 实测注册 Magnitude 双模型；seed 骨架，细节待补全）
