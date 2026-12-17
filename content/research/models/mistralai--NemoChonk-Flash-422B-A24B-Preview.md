---
title: "MistralAI NemoChonk Flash 422B A24B Preview"
org: mistralai
model_id: mistralai/NemoChonk-Flash-422B-A24B-Preview
date: 2026-12-18
tags:
  - huggingface
  - image-text-to-text
  - coding
  - agentic
  - moe
  - vl
  - long-context
  - preview
downloads: 0
likes: 183
license: "mistral-5-ecosystem-open-weight-license (modified MIT; $1B revenue / Model-as-a-Service commercial-license cap)"
pipeline: image-text-to-text
source: https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview
params: "24.1B active / 422.1B total"
context: 1048576
architecture: "moe VL (Mistral 5 / NemoChonk; custom vLLM fork required)"
---

# MistralAI NemoChonk Flash 422B A24B Preview

**One-line:** Mistral 5 Flash Preview (422.1B total / 24.1B active MoE, 1M context, VL) — *AA Coding Agent Index 43.1, Terminal-Bench 4.1 47.0, Intelligence Index 40.4, all AA numbers as republished on the card*; Dec 17 weight drop. ⚠ large — datacenter serving only.

> Released 2026-12-17 (card changelog: "Initial release of Mistral 5 Flash Preview"; HF repo `createdAt` 2026-12-16T13:27Z, weights uploaded Dec 17). `pipeline_tag` is null on HF — multimodal text+image in, text out, so 🔬 VL; included per VL-with-coding-evals rule and established-lab launch-day exception (0 downloads at first fetch, 183 likes; 13 safetensors shards shipped). Same Mistral 5 Ecosystem Open-Weight License as Nano (modified MIT with $1B revenue / Model-as-a-Service commercial-license cap) — label the cap. Not gated (`gated: false`). Benchmarks below are the card's Artificial Analysis tables (Intelligence Index v5.0.2, Coding Agent Index v2.1, Cyber Index v1) at Max reasoning effort.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | — | not published |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published (AA Coding Agent Index uses SWE-Atlas-QnA-AA instead) |
| SWE-bench Multilingual | — | not published |
| Terminal-Bench 4.1 | 47.0 (Max, Mistral Vibe) | Artificial Analysis via card (DeepSeek V4.1 Flash 1214 54.0, GLM-5.3 40.4) |
| SWE-Atlas-QnA-AA | 57.5 | Artificial Analysis via card (DeepSeek 63.4, GLM-5.3 58.6) |
| FrontierCode 2.0-AA | 24.7 | Artificial Analysis via card (DeepSeek 29.5, GLM-5.3 21.3) |
| AA Coding Agent Index v2.1 | 43.1 | Artificial Analysis via card (DeepSeek V4.1 Flash 1214 49.0, GLM-5.3 40.1) |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |
| AA Intelligence Index v5.0.2 (Max) | 40.4 | Artificial Analysis via card (DeepSeek V4.1 Flash 1214 40.6, GLM-5.3 31.3, Amazon Ergo 38.0) |
| AutomationBench-AA | 71.4 | Artificial Analysis via card |
| Tool calling | Mistral vLLM fork `--tool-call-parser mistral --enable-auto-tool-choice`, 3-token MTP speculative decoding | card |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | not published |
| GPQA Diamond | — | not published |
| MATH | — | not published |
| AIME 2025 | — | not published |
| HLE-Diamond | 32.7 | Artificial Analysis via card (DeepSeek 33.1, GLM-5.3 17.9) |
| Terminal-Bench-Science 0.1 | 22.9 | Artificial Analysis via card (DeepSeek 30.5) |
| CritPt v2 Hard | 53.5 | Artificial Analysis via card (DeepSeek 42.0, GLM-5.3 33.5) |

## Efficiency

- **Active params:** 24.1B active / 422.1B total MoE (512 routed experts top-10 + shared expert, shortcut MoE, GDP linear-attention hybrid, 92 sublayers per `params.json`)
- **Context length:** 1,048,576 tokens (`max_position_embeddings` in `params.json`)
- **VRAM (fp16 rough):** card requires 8×H100, 4×H200, 2×B200 or 2×B300 (distributed MXFP4 checkpoint, 13 shards) — flag ⚠ large; not a local-run candidate despite the open weights.

## What makes it notable

The larger NemoChonk sibling: essentially tied with DeepSeek V4.1 Flash 1214 on AA Intelligence Index (40.4 vs 40.6) and ahead of GLM-5.3 / Amazon Ergo, with the strongest CritPt and Cyber Index (65.0) numbers on its card — but second on the Coding Agent Index (43.1 vs DeepSeek 49.0), driven by Terminal-Bench 4.1 (47.0 vs 54.0). Jointly pretrained with NVIDIA (30T tokens, 91.31% Mistral / 8.69% NVIDIA mix), from scratch like Nano. For this tracker the value is reference-class: it sets the frontier bar the local models chase, while the 422B footprint and custom vLLM fork rule out Pi/local agent deployment. No classic SWE-bench Verified / Aider / BFCL rows published — the AA agentic suite is the stand-in.

## See also

- [[welcome]]
- [[mistralai--NemoChonk-Nano-95B-A7B-Preview]]
- Source: https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview
- Serving: https://github.com/mistral/Mistral5-NemoChonk-Preview
