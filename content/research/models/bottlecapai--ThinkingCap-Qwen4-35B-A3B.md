---
title: "BottleCapAI/ThinkingCap-Qwen4-35B-A3B"
org: bottlecapai
model_id: bottlecapai/ThinkingCap-Qwen4-35B-A3B
date: 2026-12-17
tags:
  - huggingface
  - image-text-to-text
  - coding
  - agentic
  - moe
  - vl
  - token-efficient
  - finetune
downloads: 1044
likes: 168
license: apache-2.0
pipeline: image-text-to-text
source: https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B
params: "3B active (35B total)"
context: "1,000,000 (inherited from Qwen4-35B-A3B)"
architecture: "moe VL (qwen4_moe / Qwen4MoeForConditionalGeneration)"
---

# BottleCapAI/ThinkingCap-Qwen4-35B-A3B

**One-line:** Token-efficient finetune of Qwen/Qwen4-35B-A3B — holds base accuracy (76.7 vs 77.9 macro avg) while cutting output tokens 29% on average (SWE-bench Pro actually up: 84.31 vs 82.35), so agent loops run cheaper per task.

> Release date: repo `createdAt` 2026-12-09T19:31Z; `lastModified` 2026-12-14T10:00Z. Surfaced via `sort=trendingScore` + org-complement sweep (invisible to text-generation-filtered Streams A/B/C — pipeline is `image-text-to-text`). Apache-2.0 (base model's license, LICENSE file in repo), not gated. 🔬 VL with published coding/agentic evals — included per VL-with-coding-evals precedent. All numbers below are lab-reported (BottleCapAI card table, base vs ours at matched reasoning efforts).

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | — |
| HumanEval+ | — | — |
| MBPP | — | — |
| LiveCodeBench | — | — |
| Aider polyglot | — | — |
| SWE-bench Verified | — | — |
| SWE-bench Multilingual | — | — |
| SWE-bench Pro | *84.31 ±14.61 (base 82.35)* | *lab* |
| DeepSWE | *52.21 ±3.64 (base 59.07)* | *lab* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | — |
| τ²-Bench | *82.40 ±0.94 (base 82.30)* | *lab* |
| ToolACE | — | — |
| GAIA | — | — |
| Terminal-Bench 2.1 | *84.55 ±1.71 (base 84.83)* | *lab* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | — |
| GPQA Diamond | *84.22 ±1.59 (base 86.99)* | *lab* |
| MATH | — | — |
| AIME 2025 | — | — |
| RealWorldQA | *82.14 (base 82.88)* | *lab* |

Token reduction (ours vs base, mean output tokens): GPQA-Diamond −47.4%, Terminal-Bench 2.1 −38.1%, SWE-bench Pro −24.2%, DeepSWE −22.5%, τ²-Bench −18.7%; macro average −28.9% at −1.2pp accuracy (76.7 vs 77.9).

## Efficiency

- **Active params:** 3B active / 35B total (MoE, inherited from Qwen/Qwen4-35B-A3B)
- **Context length:** 1,000,000 tokens (inherited; verify in base `config.json` — this repo's `config.json` defers to the base)
- **VRAM (fp16 rough):** ~70 GB total weights (35B × 2 bytes) — quantized/GGUF sibling builds needed for local runs; ~6 GB active compute per token

## What makes it notable

A rare finetune whose headline is efficiency, not capability: ThinkingCap trades ~1pp macro accuracy for ~29% fewer thinking tokens, with SWE-bench Pro nominally above base (84.31 vs 82.35, wide error bars) and Terminal-Bench 2.1 / τ²-Bench essentially held. For agent loops billed by tokens or latency-bound local serving, that verbosity cut is the point — same Qwen4-35B-A3B weights class, cheaper trajectories. Caveats: every number is lab-reported at matched efforts (no independent AA/Aider/BFCL rows yet), DeepSWE drops ~7pp vs base, and serving needs the Qwen4 vLLM image / nightly (vLLM 0.36.0+) per the card.

## See also

- [[welcome]]
- [[Qwen--Qwen4-35B-A3B]]
- Source: https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B
