---
title: Foni
aliases: [foni, iasonasandreadis/foni]
type: entity
tags: [macos, dictation, speech-to-text, local-llm, mlx, productivity]
created: 2026-12-06
updated: 2026-12-07
sources:
  - https://github.com/iasonasandreadis/foni
  - https://jayandreadis.com/foni
status: active
---

# Foni

> Mac 上免费开源的 **Wispr Flow 替代品**：按住 Fn 说话，松开后干净文字直接出现在光标处。语音不出本机。MIT，纯 Python（rumps 菜单栏 app），约 2.2MB 仓。

## 架构（`foni/foni/` 实读，全部 Python + PyObjC）

**热键层**（`hotkeys.py`）：macOS 按键 flag 常量 `FN=0x800000 / OPT / CMD / CTRL / SHIFT`；默认热键 **Fn（keycode 63）**，但 8 组左右修饰键都可配置。`command_modifier()` 会挑一个「没被占用的修饰键」当语音命令键（Ctrl+C 组合 = 改写/新写），避免和已配置热键冲突——这个「动态选命令键」的小设计很巧。

**录音层**（`audio.py`）：`Recorder` 用 AudioUnit（PyObjC）按 `BLOCK` 块回调收集 `float32` chunk，`get_audio()` 才 `np.concatenate`；录音时长 = `len(chunks)*BLOCK/SAMPLE_RATE`。

**识别层**（`speech.py`）：
- `Transcriber` 双引擎：默认 `parakeet`（`parakeet_mlx.from_pretrained`，模型 `models--mlx-community--parakeet-tdt-0.6b-v3`），fallback `mlx_whisper`
- **边说边转**：`split_at_pauses`（长段 90s/短 45s）分块转写；`ahead` 机制让录音没停时先转前段，松手只等最后几秒
- **词纠正学习**（`sounds_like_your_words`）：把历史错词存进 vocab，用 `difflib.SequenceMatcher` 相似度 ≥0.85 + 辅音骨架（`_consonants`/`_one_apart`）判定「听起来像」，一次纠正即学会

**清洗层**：
- 本地 `ai_local.py`：`AIEditor` 用 `mlx_lm.load + stream_generate`（Qwen 小模型 ~2GB），**预计算 prompt cache**（`make_prompt_cache`）固定指令只付一次成本
- 云端 `ai_cloud.py`：Claude Haiku / OpenAI / OpenRouter / Groq / 本地 Ollama·LM Studio；菜单显示每次清洗花费

**注入层**（`system.py`，核心）：PyObjC 直接调
- **AX API**：`AXUIElementCreateSystemWide()` 拿 `AXFocusedUIElement` → 读 `AXValue` 拿光标上下文做拼写纠正；密码框检测自动屏蔽
- **CGEvent**：`CGEventCreateKeyboardEvent` + `CGEventPost(kCGHIDEventTap)` 合成按键把清洗后文本打进焦点应用
- **NSPasteboard** 兜底粘贴
- 说话时自动静音 Mac 输出（视频/音乐不进录音）

**app 主体**（`app.py`）：`Foni(rumps.App)` 菜单栏 app，状态机 `recording → latched → working`；`_pill_wanted` 控制「小火苗」浮层（0.18s 内误触不闪）；会话笔记（会议室/扬声器通话 → AI 写标题+要点+待办，存 Documents/Foni Notes）。

## 关键特性

- 25 语言（含希腊语重音：AI 知道 Parakeet 常把 Greek 的 "s" 听成 "sh"，按上下文纠 "shipping" vs "sipping"）
- 按 App 切书写风格（邮件正式 / 代码编辑器原样 / 聊天随意 / 暂停风格=原样直出）
- 实测（MacBook Air M4 16GB + Claude）：常驻 ~1.6GB，松手到出文本 ~0.5s；本地档每次工作才吃 ~2GB
- 卸载：删 `~/.foni` + HF cache 的 parakeet 模型目录

## 适用场景（对我）

本地优先 + 隐私友好的语音输入；「AX 读上下文 + CGEvent 注入 + 动态命令键 + prompt cache」这套组合拳，做 [[AI-Agent]] 的桌面 GUI 交互层时直接可参考。与 [[VirtualBuddy]] 同属 Mac 实用本地工具。

## 相关

[[Apple]] · [[Ollama]] · [[VirtualBuddy]] · [[AI-Agent]]

## 来源

- GitHub: https://github.com/iasonasandreadis/foni （MIT，2026-12-06 README 摘要）
- 源码深潜：2026-12-07 浅克隆 `/Users/jindy/WorkBuddy/2026-12-06-18-49-34/deepdive/foni/`（2.2M），实读 `hotkeys.py` / `audio.py` / `speech.py` / `ai_local.py` / `system.py` / `app.py` / README
