---
title: agent-desktop
aliases: [agent-desktop, vercel-labs/agent-desktop, agent desktop]
type: entity
tags: [ai-agent, computer-use, gui-automation, rust, desktop-automation, accessibility]
created: 2026-12-06
updated: 2026-12-07
sources:
  - https://github.com/vercel-labs/agent-desktop
status: active
---

# agent-desktop（vercel-labs）

> Vercel 官方的「Computer Use」CLI：给 AI Agent 操作真实桌面（GUI 自动化）的标准接口。Rust 实现、npm 分发（thin wrapper 套原生二进制）。
> 核心价值：让 Agent **可靠地驱动一台真实 macOS 桌面**——不是「截图 + 点坐标」，而是真的 Accessibility + 系统调用 + 结果校验。

## 是什么

跨 macOS / Windows / Linux 的桌面自动化 CLI。定位是「Agent 操作系统层」：observe（读 accessibility tree / 快照）→ act（click / check / 输入 / 窗口管理）→ verify（独立读取核验结果真发生）。

## 仓库骨架（Rust workspace，6 crate）

`Cargo.toml` 成员：`crates/core` / `macos` / `windows` / `linux` / `ffi` + 主 `src`（二进制）。

| 模块 | 职责 |
|------|------|
| `crates/core` | 平台无关核心：动作模型、adapter trait、沙箱域、快照、等待契约 |
| `crates/macos` | macOS 实现（Accessibility / CoreGraphics / VZ 沙箱） |
| `crates/windows` `linux` | 对应平台实现 |
| `crates/ffi` | cbindgen 导出 C FFI，供宿主进程嵌入 |
| `src/` | CLI 入口 + `dispatch`（会话/键鼠/剪贴板/沙箱/通知/光标 overlay）+ `command_policy` |

## 核心抽象：PlatformAdapter trait 组合

`crates/core/src/adapter/mod.rs:41`：

```rust
pub trait PlatformAdapter: ObservationOps + ActionOps + InputOps + SystemOps {}
```

四个能力面拆 trait（各平台只实现擅长的块）：
- `ObservationOps`（`observation.rs:30`）— 读 accessibility tree / 快照
- `ActionOps`（`actions.rs:6`）— 执行 click / check 等动作
- `InputOps`（`input.rs:9`）— 键鼠合成
- `SystemOps`（`system.rs:11`）— 窗口 / 系统表面管理

## 设计亮点（拉开差距的地方）

1. **Delivery Chain + Witness 校验**：动作不是「点了就算」，而是带 `EffectWitness` / `TargetWitness` / `WindowWitness`，执行后用**独立读取**（新快照或条件式 `wait`）验证结果真发生。`execute_verified_action` / `execute_chain` 把「动作→见证→核验」串成链路。
2. **优先语义 ref 而非坐标**：Skill 让 Agent 用 `check`/`uncheck`（会校验状态）代替 `click`/`toggle`，用限定 ref 代替屏幕坐标——降低 GUI 自动化 flakiness 的关键。
3. **headless 默认 + 策略门**（`command_policy`）：默认无头，只有显式 `--headed` 才进前台；部分操作无头下直接返回 `POLICY_DENIED`，Skill 强制 Agent 不得自行切 headed 救场；`close-app --force` 丢未保存工作需用户 consent。
4. **沙箱域**（`crates/core/src/sandbox/`）：独立子模块（`provider_protocol` / `provider_files` / `exec_passthrough` 等）；macOS 落到 `VZVirtualMachine` + guest agent 走 socket（避免 SSH）。
5. **wait 契约**：只认条件式等待，禁止固定 sleep（`wait_contract_tests.rs` 专门卡这点）。

## Agent 接口层

- `skills/agent-desktop*/SKILL.md`：按平台分技能，方法论「**Observe → Act → Verify**」。
- `agent-desktop status` 自检权限与 `supported_surfaces`；`skills get platform` 给各系统权限清单（macOS 需 Accessibility + Screen Recording；Windows 需交互式桌面会话；Linux 需可达的 AT-SPI 总线）。
- 辅助技能：`.agents/skills/technical-writer`、`architecture-diagram`。

## 工程纪律

- `edition = "2024"`、`rust-version = 1.89`、v1.4.0；`release` 用 `opt-level="z"` + LTO + `panic=abort` 压体积。
- 核心 crate `deny(clippy::unwrap_used, clippy::expect_used)`（`crates/core/src/lib.rs:1`）；CI 有 `[profile.ci]` 快速档。
- `.gitleaks.toml` 卡密钥泄漏。

## 适用场景（对我）

- 做 [[AI-Agent]] 应用时，「动作带可校验 effect + 独立 verify + 条件式 wait」这套模式，比「截图→大模型看→点坐标」鲁棒得多。
- 策略门（headless 默认、危险操作要 consent）是 Agent 安全性的好范式，可借鉴到自建 Agent 工具。

## 真机验证（macOS, 2026-12-07）

`npm i -g agent-desktop` → v1.4.0 macos/aarch64，实测验证上文的 Observe 环节：

- **权限**：沙箱里默认 `accessibility`/`screen_recording` 双 `denied`；`agent-desktop permissions --guide` 打开系统设置授权宿主 app（WorkBuddy）后，`status` 返回两项均 `granted`（印证「不静默失败、权限可机读」的设计）。
- **`snapshot` 输出**：`ok:true, complete:true`，抓宿主 WorkBuddy（v5.12.3），`ref_count:109`，`snapshot_id:s2hucwqlnygm28`。
  - 无障碍树 400+ 节点：button 63 / statictext 118 / image 25 / combobox 7 / radiobutton 6 / tablist / toolbar。
  - `available_actions` 按 role 派生：RightClick 413 / ScrollTo 419 / SetFocus 80 / **Click 108** / Expand·Collapse 各 7 / Toggle 6 / SetValue 7 / TypeText 1 —— 印证「动作面按 role 派生，非全节点可点」。
  - **语义 ref 实测存在**：如 `@…:e6`=group「筛选」带 `native_id:{kind:"ax_dom_identifier",value:"wb-popover-trigger:r4:"}`；`@…:e4`=button「收起侧边栏」—— 印证「优先语义 ref 而非坐标」。
- 结论：Observe（AX 树提取 + 可机读 ref + 动作面枚举）真机通过；Act/Verify 链路待后续动作类命令补验。

## 相关

[[Ponytail]] · [[Claude-Code]] · [[AI-Agent]] · [[Vercel-AI-SDK]]

## 来源

- GitHub: https://github.com/vercel-labs/agent-desktop （v1.4.0，Apache-2.0，2026-12-06 浅克隆读源码）
- 文档站: https://agent-browser.dev/desktop
- 本地克隆: `/Users/jindy/WorkBuddy/2026-12-06-18-49-34/deepdive/agent-desktop/`
- 真机 snapshot 原始输出（48KB）: `/Users/jindy/.workbuddy/projects/Users-jindy-WorkBuddy-2026-12-06-18-49-34/fa755dd8-27ca-4070-bab9-f237bfd533d3/tool-results/call_9bf0c79015b84c36ae12d249-73f0275f.txt`（2026-12-07）
