---
title: "MistralAI NemoChonk Nano 95B A7B Preview"
org: mistralai
model_id: mistralai/NemoChonk-Nano-95B-A7B-Preview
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
likes: 465
license: "mistral-5-ecosystem-open-weight-license (modified MIT; $1B revenue / Model-as-a-Service commercial-license cap)"
pipeline: image-text-to-text
source: https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
params: "6.7B active / 95.2B total"
context: 1048576
architecture: "moe VL (Mistral 5 / NemoChonk; custom vLLM fork required)"
---

# MistralAI NemoChonk Nano 95B A7B Preview

**One-line:** Mistral 5 Nano Preview (95.2B total / 6.7B active MoE, 1M context, VL) — *AA Coding Agent Index 31.1, Terminal-Bench 4.1 25.8, Cyber Index 64.4, all AA numbers as republished on the card*; first Mistral/NVIDIA Nemotron Coalition joint pretrain, weights on HF Dec 17.

> Released 2026-12-17 (card changelog: "Initial release of Mistral 5 Nano (Preview)"; HF repo `createdAt` 2026-12-16T13:29Z, single "Squash history" commit 2026-12-17T16:29Z). `pipeline_tag` is null on HF — multimodal text+image in, text out, so 🔬 VL; included per VL-with-coding-evals rule and established-lab launch-day exception (0 downloads at first fetch, 465 likes — downloads lag because serving needs Mistral's vLLM fork, not stock transformers). License is the Mistral 5 Ecosystem Open-Weight License (modified MIT): free below the cap, but operating a Model-as-a-Service business or aggregate revenue over $1B in any consecutive 12 months requires a separate commercial license — label the cap, do not treat as unconditional Apache-style. Not gated (`gated: false`). Benchmarks below are the card's Artificial Analysis tables (Intelligence Index v5.0.2, Coding Agent Index v2.1, Cyber Index v1) at Max reasoning effort — independent AA evaluations republished by the lab, not lab-run numbers.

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
| Terminal-Bench 4.1 | 25.8 (Max, Mistral Vibe) | Artificial Analysis via card (GLM-5.3-Flash 34.3 in same harness) |
| SWE-Atlas-QnA-AA | 48.4 | Artificial Analysis via card |
| FrontierCode 2.0-AA | 19.2 | Artificial Analysis via card |
| AA Coding Agent Index v2.1 | 31.1 | Artificial Analysis via card (GLM-5.3-Flash 36.8) |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |
| AA Intelligence Index v5.0.2 (Max) | 35.7 | Artificial Analysis via card (Inkling 2 Small 30.7, Qwen4 35B A3B xhigh 24.7, Qwen3.8-Flash-Next 28.2) |
| AutomationBench-AA | 70.2 | Artificial Analysis via card |
| Tool calling | Mistral vLLM fork `--tool-call-parser mistral --enable-auto-tool-choice`, 3-token MTP speculative decoding | card |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | not published |
| GPQA Diamond | — | not published |
| MATH | — | not published |
| AIME 2025 | — | not published |
| HLE-Diamond | 24.6 | Artificial Analysis via card |
| Terminal-Bench-Science 0.1 | 18.1 | Artificial Analysis via card |
| CritPt v2 Hard | 40.0 | Artificial Analysis via card |

## Efficiency

- **Active params:** 6.7B active / 95.2B total MoE (512 routed experts top-10 + shared expert, shortcut MoE, GDP linear-attention hybrid, 72 sublayers per `params.json`)
- **Context length:** 1,048,576 tokens (`max_position_embeddings` in `params.json`)
- **VRAM (fp16 rough):** checkpoint ships MXFP4 experts; card requires 1× H100 or H200 (FP8) — not a laptop/local-quant model. Full-precision equivalent would be ~190 GB; budget for the MXFP4 shards (4 safetensors files) plus KV cache at 1M context.

## What makes it notable

The Mistral 5 / NVIDIA Nemotron Coalition debut at single-GPU scale: 95B total but only 6.7B active, 1M context, and an AA Intelligence Index (35.7) above Inkling 2 Small and Qwen3.8-Flash-Next on the card's own table, with a standout Cyber Index (64.4 vs GLM-5.3-Flash 49.9). Coding-agent scores are mid-pack (Index 31.1, Terminal-Bench 4.1 25.8) — frontier-adjacent intelligence, not frontier coding. Practical blockers for local agent use: custom Mistral 5 architecture requiring the Mistral vLLM fork (build from source on Blackwell), H100-class hardware, and the $1B-cap license. Pretrained from scratch (21T tokens, no base model) — a genuine new family, not a post-train.

## See also

- [[welcome]]
- [[mistralai--NemoChonk-Flash-422B-A24B-Preview]]
- Source: https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
- Serving: https://github.com/mistral/Mistral5-NemoChonk-Preview
