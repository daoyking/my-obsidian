---
title: 本地模型一键满速（Magnitude Qwen3.6 vs Qwen4 结论）
aliases: [q36, mg-room, 本地模型速度]
type: qa
tags: [local-llm, magnitude, qwen, inference, memory, apple-silicon]
created: 2026-12-10
updated: 2026-12-10
sources:
  - ~/.local/bin/mg-room
  - ~/.workbuddy/models.json
status: active
---

# QA：本机（M1 Pro 32GB）本地大模型到底哪个快、怎么一键满速？

## 结论（先给）

- **日常主力 = Qwen3.6 35B-A3B（13.5GB，全内存 18~24 tok/s 最稳）**，别用 Qwen4 当主力。
- **Qwen4 只在"机器空闲、手动腾出 22GB+ free"时才值得 load**（旗舰质量 + 1M 上下文），内存紧张时只有 10~11 tok/s，比 Qwen3.6 还慢。
- **一键满速**：敲 `q36`（= `~/.local/bin/mg-room -a`）自动腾内存 + load Qwen3.6。

## 关键认知：速度看的是 load 那一刻的 free，不是 load 之后

| free @ load 时 | Qwen3.6 速度 | experts 分布 |
|---|---|---|
| **≥14GB** | **~18-24 tok/s** | 全内存 ⭐ |
| 3~9GB | ~11 tok/s | 部分落 SSD 流式 |

load 完模型自己吃 ~13GB，free 自然掉到 2GB 左右是**正常的**（模型驻留占着），不代表慢。

## 三个模型本机实测对照

| 模型 | 体积 | 实测 | 判定 |
|---|---|---|---|
| **Qwen3.6 35B-A3B UD-Q2_K_XL** | 13.5GB | 18~24.8 tok/s | 日常主力 ⭐ |
| Qwen4 35B-A3B IQ2_S | 36.8GB | 无 drafter 2.5；有 DFlash2 10~16.6 | 32GB 装不下，experts 走 SSD |
| Qwen4 35B-A3B IQ2_XXS | 21GB | floor 11；free≥22 才 ~20 | 更小量化，仍需全内存 |

> 为什么 Qwen4 反而慢：36.8GB 装不进 32GB 统一内存，75% experts 落 SSD，M1 Pro ~200GB/s 带宽拖垮生成速度。换 IQ2_XXS（21GB）也只是"装得下"，要全驻留仍需 free≥22GB，而 22GB free 在正常负载下**不可达**（监控 1h43m 实测 free 只在 3.4~13GB 波动）。

## DFlash2 投机解码（drafter）

- 无 drafter 时 Qwen4 仅 2.5 tok/s；补上 DFlash2 drafter（790MB blob）后 10~16.6 tok/s（4 倍）。
- 触发：`magnitude models drafter <ID> auto`（服务自补下，**本地路径挂不上**——magnitude 只认 hub 缓存内 drafter）。

## 一键满速工具 `mg-room`

`~/.local/bin/mg-room`（`q36` 别名，写进 `~/.zshrc`）：

1. `magnitude models stop`（释放 ~13GB；命令是 `stop` 不是 `unload`）
2. 卸 Ollama 驻留模型（POST `http://127.0.0.1:11434/api/generate` 带 `keep_alive:0`；`/api/unload` 在此版本 404）
3. 等 free≥12GB（最多 3min）
4. `magnitude models load` Qwen3.6
5. `curl http://127.0.0.1:10100/inference/v1/chat/completions` 实测报速

`mg-room -a` 额外按 `~/.config/mg-room/autoclose.list`（默认三浏览器）**`osascript quit` 优雅退浏览器**（保留会话），未响应才 `killall`。Orca/DSH/WorkBuddy 不在名单（退了会中断任务 / 断当前会话）。

全链路实测：free 5.5 → 19GB → load → **24.8 tok/s 全内存**。

## 四个工具接入点（magnitude 双模型）

| 工具 | 接入位置 | 注意 |
|---|---|---|
| DSH desktop / antumi | `~/.dsh/profiles/{desktop,antumi}/cordis.patch.yml` 的 `llm-pi-ai` 加 magnitude provider | openai-completions；端点裸 curl 无需真鉴权 |
| WorkBuddy | `~/.workbuddy/models.json`（顶层数组） | **id 必须用完整 `hf:` 全串**，短别名 404 |
| Orca | `~/.config/opencode/opencode.json` | 在 orcarouter 块后加 magnitude provider；catalog db 是加密缓存不可明文写 |
| 棱镜 | `~/Library/Application Support/guanji/db.sqlite3` `model_providers` 表 | 插一行 base_url + api_key，UI 走 `GET /models` |

## 相关

- 工具与命令详见 [[Magnitude]]（entity 页）
- 相关：[[Qwen]] · [[Ollama]] · [[投机解码]] · [[量化]] · [[模型加载]]

## 来源

- 本机 2026-12-08 ~ 12-10 实测（`mg-room` 全链路、Qwen4 两轮推理、free 监控 mCeZ7G 1h43m）
- 记忆日志 `~/WorkBuddy/…/.workbuddy/memory/2026-12-08.md` / `2026-12-10.md`
