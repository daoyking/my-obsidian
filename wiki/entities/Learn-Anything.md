---
title: Learn Anything
aliases: [learn-anything, learn-anything.xyz]
type: entity
tags: [learning, knowledge-graph, curation, bun, jazz]
created: 2026-12-06
updated: 2026-12-07
sources:
  - https://learn-anything.xyz
  - https://github.com/learn-anything/learn-anything.xyz
status: seed
---

# Learn Anything

> 一张「知识地图」：把主题、学习资源做成可探索的 graph，帮你发现主题间的连接、决定下一步学什么。

## 是什么

- 定位：**学习导航 / 资源策展**（map of knowledge），主题 → 子领域 → 资源（book / course / paper / video…），跨主题 connections
- 历史技术栈（据第三方教程/分叉）：**TypeScript + Bun + React + TanStack Start + Jazz（状态管理）**；知识地图数据在 `learn-anything/maps` 仓（Markdown 组织，社区贡献）

## 源码现状（2026-12-07 核查）

- GitHub org `learn-anything` 的 **public_repos = 0**，主仓 URL 全部重定向到一个占位仓（`readme.md` + `soon.ts`，内容：*"open source in future 🖤"*，描述关联 linsa.io 的 E2E 加密内容存储构想，最后一次 push 2026-08-15）
- 即：**站点在线但源码暂不公开**，无法做源码级拆解；历史分叉仓（如 0xT4riq/learn-anything，Rust api + Go cli + Tauri app + React web 的多仓布局）可作为架构参考
- 结论：维持 seed 状态，等其真正开源或出现完整分叉再升级

## 适用场景（对我）

- 组织 [[Obsidian]] 知识库 / 规划学习路径时，可借它「图谱 + 策展 + 社区贡献地图」的思路；与本库 LLM Wiki（raw→wiki→CLAUDE.md，知识**沉淀**导向）互补——它是主题**发现**导向
- 与 [[AI-Agent]] 交叉：/learn:topic 式「先画知识地图再递归苏格拉底教学 + 间隔复习」的 CLI（npm learn-anything-cli）是另一种同名生态，注意区分

## 相关

[[Obsidian]] · [[AI-Agent]]

## 来源

- 站点: https://learn-anything.xyz （2026-12-06 页面摘要）
- 源码核查: 2026-12-07 尝试克隆 `learn-anything/learn-anything` 与 `learn-anything/learn-anything.xyz` 均落到占位仓（readme.md + soon.ts）；`gh api orgs/learn-anything` 显示 public_repos=0，org 名 Learn Anything，bio "Learn and keep track of any topic"
