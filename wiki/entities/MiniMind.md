---
title: MiniMind
aliases: [minimind, minimind-3, jingyaogong/minimind]
type: entity
tags: [llm, training, pytorch, moe, tutorial]
created: 2026-12-06
updated: 2026-12-07
sources:
  - https://github.com/jingyaogong/minimind
status: active
---

# MiniMind

> 开源「从 0 训练一个小 LLM」教学项目：单张 NVIDIA 3090、约 **3 元 + 2 小时**（SFT 1 epoch）复现完整训练链路。口号「大道至简」，Apache 2.0。

## 是什么

主线 **minimind-3**（Dense 64M）与 **minimind-3-moe**（198M-A64M），结构对齐 Qwen3 生态（Pre-Norm + RMSNorm + SwiGLU + RoPE + YaRN 外推）。纯 **PyTorch 原生**实现，不依赖 transformers 高层抽象（只用 `PretrainedConfig` / `GenerationMixin` 壳），训练链路 `trainer/train_*.py` 一文件一链路：pretrain / SFT / LoRA / DPO / PPO / GRPO / CISPO / Tool Use / Agentic RL / 蒸馏。

## 模型规格（`model/model_minimind.py` 实读）

| | minimind-3 | minimind-3-moe |
|---|---|---|
| 参数 | 64M | 198M，激活 64M |
| 层 / d_model | 8 / 768 | 同左 |
| 注意力 | 8 q-heads / 4 kv-heads（GQA），head_dim 96，RoPE θ=1e6，YaRN 外推 32768 | 同左 |
| MoE | — | 4 experts / top-1，无 shared expert，`router_aux_loss_coef=5e-4` |
| Tokenizer | BPE+ByteLevel，词表仅 6400（压低 embedding 占比；跨 tokenizer 比较用 BPB 而非 PPL） | 同左 |

## 关键实现细节（值得抄的写法）

- **Attention**（`model/model_minimind.py:91`）：Q/K 各自 per-head RMSNorm（`q_norm`/`k_norm`），GQA 用 `repeat_kv` 展开；有 `F.scaled_dot_product_attention` 走 flash，否则手算 causal mask + softmax fallback。
- **SwiGLU**：`down(act(gate(x)) * up(x))`，三矩阵无 bias。
- **MoE 路由**（`MOEFeedForward`）：softmax→topk；top-1 权重用 **straight-through**（`top1 - top1.detach() + 1.0`，前向恒 1、梯度走真实 logit）；负载均衡 aux loss `(load * scores.mean(0)).sum() * num_experts * coef`；未命中专家补 `0 * expert_params` 保证梯度（`y[0,0] += 0*...` 技巧）。
- **MoE 训练成本**：token 按专家分桶后逐个 forward，kernel 启停开销大，4 experts/top-1 实测约比同规模 dense 慢 50%（README 明示；要快需 Triton / DeepSpeed-MoE / Megatron 类 fused 算子）。
- **transformers≥5.x 适配**：RoPE buffer 在 meta-device init 后清零，`MiniMindModel.forward` 检测 `freqs_cos[0,0]==0` 就重算重注册（源码注释写明）。
- **预训练**（`trainer/train_pretrain.py`）：lr 线性 warmup + `get_lr` 调度，bf16 autocast，checkpoint 存 fp16 state_dict（`v.half()`），`seed=42`（DDP 每 rank seed+rank）。
- **数据增广**（`dataset/lm_dataset.py`）：`pre_processing_chat` 以 `add_system_ratio=0.2` 随机注入 10 条 system prompt 模板；tool-use 数据完整保留不处理。

## 成本表（单卡 3090，README 估算，租卡 ≈1.3¥/h）

minimind-3 SFT ≈2.31h / ¥3.0；minimind-3-moe SFT ≈3.23h / ¥4.2。

## 适用场景（对我）

本地优先路线（[[Ollama]] / [[llmfit]]）之外的理论补全：小模型从预训练→SFT→RL 全链路怎么串；无大预算 GPU 时唯一能完整跑通「训练」的教材级项目。

## 相关

[[Ollama]] · [[AI-Agent]] · [[DeepSeek-Harness]]

## 来源

- GitHub: https://github.com/jingyaogong/minimind （Apache 2.0）
- 源码深潜：2026-12-07 浅克隆 `/Users/jindy/WorkBuddy/2026-12-06-18-49-34/deepdive/minimind/`（23M），实读 `model/model_minimind.py`、`trainer/train_pretrain.py`、`trainer/trainer_utils.py`、`dataset/lm_dataset.py`、README
