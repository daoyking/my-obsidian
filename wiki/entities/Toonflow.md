---
title: Toonflow
aliases: [Toonflow-app, HBAI-Ltd/Toonflow-app]
type: entity
tags: [ai-video, short-drama, vue, electron, bun, infinite-canvas, mcp, a2a]
created: 2026-12-06
updated: 2026-12-06
sources:
  - https://github.com/HBAI-Ltd/Toonflow-app
status: active
---

# Toonflow

> 开源 AI 短剧 / 漫剧 / 视频创作平台（HBAI-Ltd）：无限画布写剧本分镜 → 3D 白模预演搭景排机位 → 按镜头生成视频。MIT，本地可部署。

## 技术栈

- **TypeScript + Bun 1.4.5 + Vue 3 + Electrobun**（桌面端）
- 模型自由接入：在线供应商 / 第三方 API / 本地大模型 / ComfyUI；内置 Seedance / Seedream / MiniMax / Wan 等
- **MCP + A2A**：AI 助手直接读写画布
- 插件市场（节点/工具/技能一键安装）
- 本地部署：Windows / macOS / Linux / Android / Docker；22 种界面语言

## 核心亮点

1. **白模预演**：粘贴剧本一键 3D 搭景、分镜、排走位；天气/时间/地形随手改（物件画笔涂放树木/围墙/铺装）
2. **无限画布**：剧本、角色、场景、视频片段连线复用；角色三视图资产
3. **AI 视频生成**：@ 引用资产按镜头出片
4. 创作流程：剧本分镜 → 角色与场景 → 白模预演 → 按镜头生成视频 → 剪辑下载

## 适用场景（对我）

- 多模态生成 + Agent 读写的产品形态可借鉴到 [[AI-Agent]] 应用
- Electrobun 桌面分发 + MCP/A2A 的架构组合，是我做 LSH / 本地工具面板时的参考样本

## 相关

[[AI-Agent]] · [[Vercel-AI-SDK]]

## 来源

- GitHub: https://github.com/HBAI-Ltd/Toonflow-app （MIT，2026-12-06 通过 GitHub 页面 README 摘要；曾获 Trendshift 多类别「Repository Of The Day/Week/Month」）
