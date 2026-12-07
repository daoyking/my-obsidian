---
title: VirtualBuddy
aliases: [vb, vbctl, insidegui/VirtualBuddy]
type: entity
tags: [apple-silicon, virtualization, hypervisor-framework, swift, arm-linux, tooling]
created: 2026-12-06
updated: 2026-12-06
sources:
  - https://github.com/insidegui/VirtualBuddy
status: active
---

# VirtualBuddy

> Apple Silicon 上的 macOS / Linux (ARM64) 虚拟化管理器（GUI + CLI），由 **hypervisor.framework** 驱动，BSD-2，~9k stars。作者 Guilherme Rambo（insidegui，Apple/IBM 系知名 Mac 开发）。

## 是什么

把「在 Mac 上跑别的 OS」这件事做成日常可用工具：

- 跑 macOS（同架构双系统）与 Linux（ARM64 镜像）
- 基于 `VirtualBuddy` 框架（原 VirtualBox 作者？——否，hypervisor.framework + `vbctl` CLI），BSD-2 协议

## 关键特性

| 维度 | 内容 |
|------|------|
| 分发 | `brew install --cask virtualbuddy`，v2.2.1（2026-12） |
| 驱动 | Apple hypervisor.framework（M 系列专用，无 x86 路径） |
| CLI | `vbctl`：`vbctl list / run / create --image <vm> / clone` |
| 架构 | Swift + SwiftUI 写 UI，虚拟化层调 Hypervisor.framework C API |
| 协议 | BSD-2-Clause |

## 与我相关

- 本地优先路线（[[Ollama]] / [[llmfit]]）之外的**隔离沙箱层**：给 agent / 实验 / 不信任的代码跑在 VM 里，不污染主系统
- 与 [[agent-desktop]] 的 sandbox 域（VZVirtualMachine + guest agent）可对照：VirtualBuddy 走 hypervisor.framework（更低层、更快、更"真"），Virtualization.framework 是更高层的安全沙箱路线

## 相关

[[Apple]] · [[agent-desktop]] · [[Ollama]]

## 来源

- GitHub: https://github.com/insidegui/VirtualBuddy （BSD-2，~9k stars，v2.2.1，2026-12-06 通过 GitHub 页面 README 摘要）
