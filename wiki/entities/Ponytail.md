---
title: Ponytail
aliases: [ponytail, ponytail.dev, DietrichGebert/ponytail]
type: entity
tags: [ai-agent, ruleset, prompt-engineering, coding-agent, yagni]
created: 2026-12-06
updated: 2026-12-06
sources:
  - https://github.com/DietrichGebert/ponytail
  - https://ponytail.dev
status: active
---

# Ponytail（ponytail.dev）

> 一套「让 AI 编码 Agent 少写代码」的规则集 / 技能集。本质**不是程序，是一个 prompt + 多 agent 适配层 + 注入 hooks**。
> 口号：*"He says nothing. He writes one line. It works."*（懒散的资深开发者）

## 是什么

把「资深懒散开发者」的心智注入到 AI agent：写**刚好够用**的最少代码，且正确性不降。官方基准（Claude Code，Opus 5.5，39 任务，同 agent 带/不带技能各跑 5 次）：

| 指标 | 带 Ponytail 5 | 说明 |
|------|--------------|------|
| 代码行数 | -53% | vs 无技能基线 |
| 耗时 | -41% | |
| 成本 | -26% | |
| 输出 token | -45% | |
| 高风险逻辑带测试率 | 98% | 无技能仅 68% |

**关键原则**：目标从来不是「最少 token」，而是「只写任务需要的，绝不削减信任边界校验 / 数据丢失防护 / 安全 / 无障碍」。代码变小是因为**必要**，不是 golf。

## 核心机制：爬梯子 7 级（取第一个站得住的）

1. 这事需不需要存在？（模糊需求给最小版核心）
2. 代码库里有没有现成的？（复用周边写法）
3. 标准库 / 平台原生能解决？（house 组件优先于原生控件）
4. 已安装依赖能解决？（绝不为几行代码加依赖）
5. 能否一行搞清？
6. 才写最小实现 +（有新逻辑就补一个测试）

三档：`lite`（照做 + 提更省选项）/ `full`（默认，上面全规则）/ `ultra`（连需求本身都质疑）。
输出约定：每条回复末尾 1-2 行「跳过了什么 / 没检查什么 + 风险」。

## Review / Audit 重建（v5）

- `/ponytail-review`：**读改动牵涉的代码而不只是 diff**（grep 所有 caller），按 6 类查：Bug / Risk(安全+数据丢失) / Scale(并发负载) / 缺测试 / Speed / Lean。
- 报告强约束：每个 finding 必须有「具体输入→具体错误结果」的 case，否则不报；输出 `Must fix / Should fix / Nice to have` 三组，跨组编号（用户可说「修 2 和 5」），结尾 `Verdict: Ship` 或 `Verdict: fix 1 and 3 first`。
- 官方基准：100% 命中 planted problems（无技能 87%）；100% 命中 diff 外问题（无技能 78%）；6 个安全任务 30 次全过。

## 仓库架构（可移植设计的范本）

核心 4 块，适配矩阵铺满顶层：

| 块 | 内容 |
|----|------|
| `skills/` | 7 个 SKILL：`ponytail`(主) / `review` / `audit` / `help` / `gain` / `debt` |
| `commands/` | 同名 `.toml`（给 Codex 等命令式 agent） |
| `hooks/` | 注入 + 成本 band（`ponytail-activate.js`、`band/register.tsx`、各 `*-hooks.json`） |
| `AGENTS.md` | 给「只读规则文件」agent 的精简版（= SKILL 的 compact） |

20+ agent 适配目录：`.claude-plugin/` `.codex-plugin/` `.cursor/` `.windsurf/` `.opencode/` `.qoder/` `.kiro/` `.devin-plugin/` `.grok-plugin/` `.kimi-plugin/` `.openclaw/` `.qoder-plugin/` + `pi-extension/`、`gemini-extension.json`。

**成本 Band（v5.3，Claude Code 专属）**：prompt 上方条带显示任务成本 / token / agent 耗时 / 代码复用率 / 改动后测试是否通过；`Board` 本地页汇总跨项目会话，数据存 `~/.config/ponytail/band/` 不出机器。

## 安装

```
# Claude Code
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
# Codex
codex plugin marketplace add DietrichGebert/ponytail
codex plugin add ponytail@ponytail
# 其它 agent：拷 AGENTS.md 或装 skills/ponytail/SKILL.md（见 INSTALL.md）
```

## 适用场景（对我）

- 跑 [[Claude-Code]] / Codex 写码时压住代码膨胀与 token 成本。
- **架构范式可照抄**：「同一份规则 → 20 agent 适配」的可移植设计（hooks 做生命周期注入、skill 做内容、AGENTS.md 做降级）——做 [[AI-Agent]] 应用 / 写 Skill 时的工程模板。

## 相关

[[Claude-Code]] · [[Cursor]] · [[agent-desktop]] · [[AI-Agent]]

## 来源

- GitHub: https://github.com/DietrichGebert/ponytail （v5，MIT，2026-12-06 浅克隆读源码）
- 官网: https://ponytail.dev
- 本地克隆: `/Users/jindy/WorkBuddy/2026-12-06-18-49-34/deepdive/ponytail/`
