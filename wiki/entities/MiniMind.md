---
title: MiniMind
aliases: [minimind, minimind-3, jingyaogong/minimind]
type: entity
tags: [llm, training, pytorch, moe, tutorial]
created: 2026-12-06
updated: 2026-12-06
sources:
  - https://github.com/jingyaogong/minimind
status: active
---

# MiniMind

> 开源「从 0 训练一个小 LLM」教学项目：让个人 GPU 用户用单张 NVIDIA 3090、约 **3 元 + 2 小时**（SFT 1 epoch）复现完整训练流程。口号「大道至简」。

## 是什么

主线 **minimind-3**（64M）与 **minimind-3-moe**（198M-A64M），结构对齐 [[DeepSeek-Harness]] 之外的 Qwen3 生态（Pre-Norm + RMSNorm + SwiGLU + RoPE + YaRN 外推）。纯 **PyTorch 原生**实现——不依赖 transformers / trl / peft 的高层抽象，所有核心算法手写，适合真正看懂 LLM 训练全链路。

## 关键规格

| 维度 | 内容 |
|------|------|
| 模型 | Dense 64M；MoE 198M-A64M（4 experts / top-1 routing） |
| Tokenizer | 自定义 BPE + ByteLevel，词表仅 6400 |
| 训练成本 | 3090 租卡约 ¥3 + 2h（SFT） |
| 协议 | Apache 2.0 |

## 适用场景（对我）

- 本地优先路线（[[Ollama]] / [[llmfit]] 等）之外的理论补全：知道 64M 模型从预训练到 SFT 到推理怎么串。
- 无大预算 GPU 时唯一能完整跑通「训练」环节的教材级项目。

## 相关

[[Ollama]] · [[AI-Agent]] · [[DeepSeek-Harness]]

## 来源

- GitHub: https://github.com/jingyaogong/minimind （Apache 2.0，2026-12-06 通过 GitHub 页面摘要）
- 本轮未克隆源码，仅基于 README 摘要，细节待 Lint 补全
