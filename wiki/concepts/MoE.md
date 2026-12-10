---
title: MoE
aliases: [MoE, Mixture of Experts, 混合专家]
type: concept
tags: [llm-architecture, moe, model]
created: 2026-12-10
updated: 2026-12-10
sources:
  - "wiki/topics/AI资讯"
status: seed
---

# MoE（Mixture of Experts，混合专家）

> 大模型架构：用多个"专家"子网络 + 路由器按 token 动态选取激活，使**总参数量大、每 token 激活参数小**，兼顾能力与推理成本。

## 核心机制（seed 骨架，待补）

- 稀疏激活：每 token 只走 top-k 专家（如 Qwen 系 35B 总参 / 3B 激活）
- 本地实测意义：MoE 模型文件大但激活小，M1 Pro 上是否全驻留内存决定速度（experts 走 SSD 就锁 ~11 tok/s floor），见 [[Magnitude]] 实测表

## 相关

- [[LLM]] · [[开放权重]] · [[Qwen]] · [[投机解码]] · [[量化]]

## 来源

- （由 2026-12-10 Lint 处置 `[[MoE]]` 悬空时建的 seed；机制细节待补全，暂标 seed）
