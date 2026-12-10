---
title: Magnitude
aliases: [magnitude, magnitude-local]
type: entity
tags: [local-llm, inference, runtime, gguf, speculative-decoding, apple-silicon, cli]
created: 2026-12-10
updated: 2026-12-10
sources:
  - ~/.local/bin/mg-room
  - ~/.workbuddy/models.json
  - ~/.config/opencode/opencode.json
status: active
---

# Magnitude

> 本机 LLM 本地推理运行时（CLI + 常驻服务）：跑 GGUF 量化模型，OpenAI 兼容端点 `http://127.0.0.1:10100/inference/v1`，支持 DFlash 投机解码（drafter）、MoE 专家内存/SSD 混合驻留。CLI 在 `~/.magnitude/bin/magnitude`，与 [[Ollama]] / [[llmfit]] 同属"本地优先"路线，但 Magnitude 面向更大 MoE 旗舰模型。

## 是什么

- **CLI**：`magnitude`（`~/.magnitude/bin/magnitude`，需 `export PATH="$HOME/.magnitude/bin:$PATH"`）
- **服务**：常驻 `127.0.0.1:10100`，裸 `curl` 无需鉴权（WorkBuddy/Orca 注册时填一个假 `apiKey: magnitude-local` 即可）
- **模型**：HuggingFace GGUF，单 slot 驻留（同一时间只 load 一个，切模型先 `models stop`）

## 常用命令

| 命令 | 作用 |
|---|---|
| `magnitude models list` | 列已注册模型（名称 / 量化 / 体积 / 预估 tok/s / ctx / 状态 / 完整 ID） |
| `magnitude models show <ID>` | 看该模型 `Runtime`（experts 分布）与 `DRAFTER` |
| `magnitude models load <ID>` | 加载（之后轮询 `magnitude status \| grep 'Active model'` 直到非 Loading） |
| `magnitude models stop` | 卸载当前模型（**注意：是 `stop`，不是 `unload`/`eject`**） |
| `magnitude models drafter <ID> auto` | 让服务自补下投机 drafter blob（本地路径挂不上，只认 hub 缓存内 drafter） |
| `magnitude hardware` | 统一内存状态；`Free` 行格式 `  Free   6.2 GB`（带小数），取值 `grep -E '^[[:space:]]*Free' \| awk '{print $2}'` |
| `magnitude connections sync hermes` | 注册进 Hermes |

**模型 ID 必须用完整 `hf:` 全串**——端点只认全串，短别名会 404：

- Qwen3.6：`hf:unsloth/Qwen3.6-35B-A3B-MTP-GGUF/Qwen3.6-35B-A3B-UD-Q2_K_XL.gguf`
- Qwen4 IQ2_S：`hf:ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF/Qwen4-35B-A3B-GSQ-RCO-IQ2_S-00001-of-00002.gguf`
- Qwen4 IQ2_XXS：`hf:unsloth/Qwen4-35B-A3B-GGUF/UD-IQ2_XXS/…00001-of-00002.gguf`

## 本机实测结论（M1 Pro 32GB 统一内存）

| 模型 | 体积 | 本机实测 | 说明 |
|---|---|---|---|
| **Qwen3.6 35B-A3B UD-Q2_K_XL** | 13.5GB | **18~24 tok/s** ⭐ 日常主力 | 全装内存，最稳 |
| Qwen4 35B-A3B IQ2_S | 36.8GB | 无 drafter 2.5；有 DFlash2 10~16.6 | 36.8GB 装不进 32GB，experts 走 SSD 流式 |
| Qwen4 35B-A3B IQ2_XXS | 21GB | floor ~11；free≥22GB 才 ~20 | 小量化整包，仍需全内存才快 |

**核心认知**：速度取决于 **load 那一刻有多少 free 内存**，而非 load 之后。free≥12GB → Qwen3.6 ~18-24 tok/s；3~9GB → ~11 tok/s（experts 部分落 SSD）。load 后 free 自然掉到 2GB 属正常（模型驻留占着），不代表慢。

## 一键满速工具（本机固化）

- **`~/.local/bin/mg-room`**（`q36` 别名）：一键腾内存 + 全速 load Qwen3.6。
  - 安全模式 `mg-room`：`stop` 当前模型 → 卸 Ollama 驻留（POST `/api/generate` `keep_alive:0`）→ 等 free≥12GB（最多 3min）→ `load` Qwen3.6 → 实测报速。
  - aggressive `mg-room -a`：额外按白名单 `~/.config/mg-room/autoclose.list`（默认 Google Chrome / Safari / Microsoft Edge）**优雅 `osascript quit` 退浏览器**（保留会话），未响应才 `killall` 兜底。**Orca / DSH / WorkBuddy 绝不入名单**（会中断任务 / 断会话）。
  - 全链路实测：free 5.5→19GB → load Qwen3.6 → **24.8 tok/s 全内存**。

## 已接入的工具

Magnitude 双模型已注册进（详见 [[qa/本地模型一键满速-Magnitude|本地模型一键满速 QA]]）：
- DSH `desktop` / `antumi`（`~/.dsh/profiles/*/cordis.patch.yml` 的 `llm-pi-ai` 加 `magnitude` provider，openai-completions）
- WorkBuddy `~/.workbuddy/models.json`（id 必须用全串，否则 404）
- Orca `~/.config/opencode/opencode.json`（`npm @ai-sdk/openai-compatible` provider）
- 棱镜 `~/Library/Application Support/guanji/db.sqlite3`（`model_providers` 表插一行）

## 相关实体

- [[Ollama]] · [[llmfit]] · [[Qwen]] · [[Apple]] · [[OpenRouter]] · [[Hermes]]

## 相关概念

- [[投机解码]] · [[量化]] · [[模型加载]] · [[常驻Agent]]

## 来源

- 本机 `~/.local/bin/mg-room` + `~/.workbuddy/models.json` + `~/.config/opencode/opencode.json`（2026-12-08~10 实读 + 实测）
- 详见 [[qa/本地模型一键满速-Magnitude|本地模型一键满速 QA]]（Qwen3.6 vs Qwen4 结论与 mg-room 全链路实测）
