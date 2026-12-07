---
title: Toonflow
aliases: [Toonflow-app, HBAI-Ltd/Toonflow-app]
type: entity
tags: [ai-video, short-drama, vue, electron, bun, infinite-canvas, mcp, a2a]
created: 2026-12-06
updated: 2026-12-07
sources:
  - https://github.com/HBAI-Ltd/Toonflow-app
status: active
---

# Toonflow

> 开源 AI 短剧 / 漫剧 / 视频创作平台（HBAI-Ltd）：无限画布写剧本分镜 → 3D 白模预演搭景排机位 → 按镜头生成视频。MIT，本地可部署，~123MB 仓。

## 技术栈（源码实读）

- **Bun monorepo**（`bun.lock` + `bun run --filter` 全仓跑），workspace = `apps/*` + `packages/*` + `packages/{multiTenant,nodes,tools,teams,ext}/*`
- **桌面端：Electrobun**（`mainProcess: "bun"`，不是 Electron）——Bun 直接当主进程跑，省掉了 Node 层；入口 `apps/desktop/src/bootstrap.ts`
- **Web 端：Vue 3.5 + Element Plus 2.14 + Pinia 4 + Vue Router 5 + TDesign-Chat**，画布用 **@vue-flow/core + @vue-flow/background + @vue-flow/minimap + @tabler/icons**，编辑器 **@tiptap/vue-3**，虚拟列表 **@tanstack/vue-virtual**
- 多进程分发：Electrobun `copy` 配置把 `ffmpegWorker.js` / `localModelProcess.js` / `sandboxProcess.js` / `photon-node`（Photon WASM）分别打包到 `bun/` 目录，避免跨机路径依赖
- Windows 专属 launcher 系列（startup / protocol / saveFileDialog / updateHelper / runtimeDownloader）单独 `.exe`

## 仓库结构（`packages/` 实读）

| 包 | 用途 |
|---|---|
| `apps/web` `apps/desktop` `apps/server` `apps/mobile` `apps/updateServer` | 前端 / 桌面 / 后端 / 移动 / 更新分发 |
| `packages/mcp` | MCP 协议实现（`src/stdio.ts` / `client.ts` / `index.ts`），暴露画布给 Agent |
| `packages/nodes/*` | 画布节点：textNode / imageNode / videoNode / audioNode / imageGenerationNode / videoGenerationNode / audioGenerationNode / frameAnalysisNode / trumanMap |
| `packages/asr` `packages/ffmpeg` | 语音识别 + 视频处理 |
| `packages/tools/*` `packages/ext/*` | 插件市场（工具/扩展，一键安装） |
| `packages/skills` | Agent 可读写的技能定义 |
| `packages/providers` `packages/modelIcons` | 模型供应商抽象（Seedance/Seedream/MiniMax/Wan/ComfyUI…） |
| `packages/multiTenant/*` `packages/teams/*` | 多租户 + 团队协作 |

## AGENTS.md 规范（有自己一套 AI 协作约定）

- **多租户规范**：涉及多租户前必须先读 `.agent/multiTenantContext.md` + `.agent/multiTenant.md`
- **线上 OSS / 数据库保护**：禁止删除线上文件/记录（含软删、级联、`TRUNCATE`/`DROP`），修复/构建/发布授权**不隐含**删除授权；必须删除时先说明目标环境 + 范围 + 原因 + 影响等确认
- **代码风格**：小驼蛇（lowerCamelCase）统一，**禁止**全大写常量 / 短横线 / 蛇形 / 帕斯卡作文件名；函数小而聚焦，模板 DOM 类名与 SCSS 选择器同名
- 工具按业务模块放到 `utils/*/`，不额外搭 controller/service/repository

## 关键特性（实读验证）

- **白模预演**：`trumanMap` 节点 = 3D 白模场景，一键搭景 / 分镜 / 排走位
- **无限画布**：Vue Flow 实现，`@vue-flow/minimap` 做小地图，`@tanstack/vue-virtual` 做长列表虚拟化
- **MCP 读写画布**：`packages/mcp` 的 `stdio.ts` 是标准 MCP stdio server 入口，Agent 可直接调 Toonflow 画布
- **Electrobun 而非 Electron**：Bun 直接当 main process，比 Electron 的 Chromium+Node 组合更轻；WASM（Photon / anydoc / just-bash）external 出去单独管理

## 适用场景（对我）

多模态生成 + Agent 读写的产品形态；Electrobun + MCP 的架构是 LSH / 本地工具面板的参考样本；AGENTS.md 的「线上 OSS 保护红线」写法可以直接搬到 hmnmt 复刻项目里做 ECS 部署约束。

## 相关

[[AI-Agent]] · [[Vercel-AI-SDK]] · [[Ponytail]]

## 来源

- GitHub: https://github.com/HBAI-Ltd/Toonflow-app （MIT，2026-12-06 README 摘要；曾获 Trendshift 多类别「Repository Of The Day/Week/Month」）
- 源码深潜：2026-12-07 浅克隆 `/Users/jindy/WorkBuddy/2026-12-06-18-49-34/deepdive/Toonflow-app/`（123M），实读 `package.json` / `electrobun.config.ts` / `AGENTS.md` / `packages/web` 依赖 / `packages/mcp` 结构
