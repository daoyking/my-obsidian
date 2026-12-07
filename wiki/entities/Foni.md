---
title: Foni
aliases: [foni, iasonasandreadis/foni]
type: entity
tags: [macos, dictation, speech-to-text, local-llm, mlx, productivity]
created: 2026-12-06
updated: 2026-12-06
sources:
  - https://github.com/iasonasandreadis/foni
  - https://jayandreadis.com/foni
status: active
---

# Foni

> Mac 上免费开源的 **Wispr Flow 替代品**：按住 Fn 说话，松开后干净文字直接出现在光标处。语音不出本机。MIT。

## 是什么

「按住键 → 说话 → 松开 → 光标处出清洗后的文本」的本地语音输入工具，Apple Silicon（M1+）macOS 14+。

## 技术栈

- **语音识别**：NVIDIA **Parakeet TDT 0.6B v3**（CC BY 4.0），经 `parakeet-mlx` + **MLX** 跑在 Apple GPU 上，语音永不出机器
- **AI 清洗**（本地档）：[[Ollama]] 风格的本地 Qwen 小模型（mlx-lm，约 2GB）
- **AI 清洗**（云档）：自己的 Claude API key（Haiku）/ OpenAI / OpenRouter / Groq / 本地 Ollama · LM Studio
- 卸载即删 `~/.foni` + HF cache 里的 `models--mlx-community--parakeet-tdt-0.6b-v3`

## 关键特性

- 25 语言（含希腊语重音识别）；按 App 切风格（邮件正式 / 代码原样 / 聊天随意）
- 读光标周围上下文纠正拼写（密码框自动屏蔽）；错词一次修正即学会（"rabbits"→"RAM"）
- 会话笔记（会议室/扬声器通话 → 标题+要点+待办）；边说边转，长录音只等最后几秒
- 说话时自动静音 Mac（视频音乐不会被录进去）
- 实测（MacBook Air M4 16GB + Claude）：常驻 ~1.6GB，松手到出文本 ~0.5s

## 适用场景（对我）

本地优先 + 隐私友好的语音输入，与 [[VirtualBuddy]] 同属「Mac 上的实用本地工具」类；写代码/写文档时手速工具。

## 相关

[[Apple]] · [[Ollama]] · [[VirtualBuddy]]

## 来源

- GitHub: https://github.com/iasonasandreadis/foni （MIT，2026-12-06 通过 GitHub 页面 README 摘要）
