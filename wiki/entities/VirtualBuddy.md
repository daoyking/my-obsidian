---
title: VirtualBuddy
aliases: [vb, vbctl, insidegui/VirtualBuddy]
type: entity
tags: [apple-silicon, virtualization, virtualization-framework, swift, arm-linux, tooling]
created: 2026-12-06
updated: 2026-12-07
sources:
  - https://github.com/insidegui/VirtualBuddy
status: active
---

# VirtualBuddy

> Apple Silicon 上的 macOS / Linux (ARM64) 虚拟化管理器（Swift GUI + `vbctl` CLI），作者 Guilherme Rambo（insidegui）。BSD-2，~9k stars。`brew install --cask virtualbuddy`。

## 架构（源码实读，~88M 仓）

- **驱动层：Virtualization.framework**（`VZVirtualMachine` / `VZVirtualMachineConfiguration`），**不是** 底层的 Hypervisor.framework C API（全仓 0 处 `HypervisorClient`/`hypervisor_*` 引用；核心文件 `VirtualCore/Source/Virtualization/VBVirtualMachine+Virtualization.swift`、`VMInstance.swift`、`VMController.swift`、`VMNetworkAttachmentHelper.swift`）。比 hypervisor.framework 高一层：自带 NVRAM / 网络附加 / USB 直通等封装，代价是受 Apple 对 VZ 的能力限制（如 macOS guest 需 macOS 14+ 的 guest app 做共享/剪贴板）。
- **仓结构**：`VirtualCore/`（核心，Source/ 下 Virtualization、Restore、SavedSession、Security、USB、ReleaseTrains、VirtualCatalog…）、`VirtualUI/`（SwiftUI，Session/Installer 视图 + `SwiftUIVMView`）、`VirtualBuddy/`（app target + `CommandLine/vbctl/`）、`VirtualBuddyGuest` + `VirtualBuddyGuestHelper`（guest 内 agent，挂载 Guest 盘、共享/剪贴板/保存恢复会话）、`Packages/`（MacDebugHost/MacDebugTarget/MacDebugProtocol + AppStoreConnectDevices，给 Xcode 设备调试用的协议栈）。
- **vbctl**（`VirtualBuddy/CommandLine/vbctl/`）：`ControlClient` 连主 app 的控制通道，`ControlOutput` 输出**结构化枚举**（machines / machine / app / guest / guestInfo / appearance / tunnels / tunnelChange / display / shares / network / usb）——每条命令吐 JSON 可机读，方便脚本/Agent 消费。

## 关键特性（README + 源码）

| 维度 | 内容 |
|------|------|
| 系统要求 | Apple Silicon，macOS 14 Sonoma+；guest 为 macOS 12+ / ARM64 Linux（Ubuntu Desktop/Server） |
| 安装 | macOS 走 IPSW restore image（部分需 Xcode 或 Apple Developer 下载的设备支持文件）；Linux 走 ARM64 ISO |
| 会话 | save/resume macOS 14+ VM、duplicate VM |
| 服务隧道 | 宿主 ↔ macOS guest 之间转发 loopback TCP 端口 + Unix socket（`Documentation/ServiceTunnels.md`） |
| macOS 27 host+guest | USB 直通 + 自动建首用户跳过 Setup Assistant |
| 分发 | cask 安装；`VirtualCatalog` 模块管镜像目录，安装向导显示本机支持哪些 |

## 与我相关

- 本地优先路线（[[Ollama]] / [[llmfit]]）之外的**隔离沙箱层**：agent / 实验 / 不信任代码跑 VM 里，不污染主系统
- 与 [[agent-desktop]] 的 sandbox 域（`VZVirtualMachine` + guest agent socket）同源：agent-desktop 把 VZ 沙箱当动作执行隔离层，VirtualBuddy 把 VZ 做成完整 VM 生命周期管理器（目录/恢复/USB/隧道/guest app）——两者是同一框架的两层用法
- 对照：Virtualization.framework（VirtualBuddy）vs Hypervisor.framework（Utm / Tart 更低层路线，功能更多但更底层）

## 相关

[[Apple]] · [[agent-desktop]] · [[Ollama]]

## 来源

- GitHub: https://github.com/insidegui/VirtualBuddy （BSD-2，~9k stars）
- 源码深潜：2026-12-07 浅克隆 `/Users/jindy/WorkBuddy/2026-12-06-18-49-34/deepdive/VirtualBuddy/`（88M），实读仓结构、`VirtualCore/Source/Virtualization/*`、`vbctl`（ControlClient/ControlOutput）、README
- 修正：旧版误写 hypervisor.framework，实为 Virtualization.framework（VZ* 全家桶）
