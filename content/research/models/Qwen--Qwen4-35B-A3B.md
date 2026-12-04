---
title: "Qwen/Qwen4-35B-A3B"
org: Qwen
model_id: Qwen/Qwen4-35B-A3B
date: 2026-12-05
tags:
  - huggingface
  - coding
  - agentic
  - instruct
  - moe
  - hybrid-attention
  - vision
  - long-context
downloads: 12
likes: 3961
license: apache-2.0
pipeline: image-text-to-text
source: https://huggingface.co/Qwen/Qwen4-35B-A3B
params: 3B active (35B + 20B PLE + 2B MTP)
context: 1048576
architecture: hybrid moe (Gated DeltaNet + sparse attention)
---

# Qwen/Qwen4-35B-A3B

**One-line:** First open Qwen4 — 35B-A3B hybrid-linear/sparse-attention MoE with native 1M context and vision, positioned for long-horizon agentic + visual coding work. 🔬 VL (image-text-to-text) included per VL-with-coding-evals precedent.

> Release date: repo `createdAt` 2026-12-03T02:45Z; HF blog "Welcome Qwen 4" published 2026-12-04; r/LocalLLaMA thread Dec 3. Weights (33 safetensors BF16 + FP8 sibling) live from day one — announced AND released. At 41h old this run it clears the 36h cut by soft boundary (established-lab GA + 3961 likes + web confirmation, DeepSeek-0731 precedent).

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
| DeepSWE | *61.8* | *lab via BenchLM (best verified Muse Wonder Full 79.0, gap 17.2)* |
| NL2Repo | *51.7* | *lab via BenchLM (best verified DeepSeek-V4.1-Flash-1017 68.2, gap 16.5)* |
| FrontierCode-AA 2.0 | 16.1 | Artificial Analysis (independent) |
| Terminal-Bench 4.1 | 21.2 | Artificial Analysis (independent) |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | — |
| τ-Bench | — | — |
| ToolACE | — | — |
| GAIA | — | — |
| AutomationBench-AA | 57.9 | Artificial Analysis (independent) |
| AA Intelligence Index | 25 | Artificial Analysis (independent; #1/17 open 4–40B class) |
| APEX-Agents v1.1 | — | cited on card (Mercor), value not extracted |
| Work360 (industrial workflows) | *42.9* | *lab via BenchLM (own benchmark, shown only)* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | — |
| GPQA Diamond | *86.9* | *lab via BenchLM (best verified GPT-6.2 Astra 97.0)* |
| MMMU-Pro | 76 | Artificial Analysis (independent) |
| HLE-Diamond | 11.1 | Artificial Analysis (independent) |
| HealthBench Professional | *47.4* | *lab via BenchLM* |
| ChartoGraphy (no tools) | *27.8* | *lab via BenchLM (multimodal row)* |
| Video-Index | *52.9* | *lab via BenchLM (shown only)* |

## Efficiency

- **Active params:** 3B (35B MoE + ~20.5B per-layer n-gram embeddings + 2B MTP ≈ 57B on disk; 256 experts, 8 routed + 1 shared)
- **Context length:** 1048576 tokens native (AA reports 984k usable)
- **VRAM (fp16 rough):** ~112 GB BF16 (~57 GB via FP8 sibling; GGUF/OMLX/MTP-drafter repos ship day-0)

## What makes it notable

Opens the Qwen4 generation: 10×(3× Gated DeltaNet → MoE + 1× Qwen Sparse Attention → MoE) with gated-residual streams and a giant bigram/trigram embedding table at layer 2 — built for cheap 1M-context inference with visibly more concise thinking per effort level. Lab frames it as the long-horizon work assistant (frontend, 3D modeling, game dev with professional tools) under the Qwen4-Max flagship. Independent AA numbers confirm mid-tier agentic strength (Index 25 leads its size class; TB4.1 21.2, FrontierCode 16.1) while BenchLM coding rows are lab-only so far (Coding #50/182 at 61.3). Apache-2.0, day-0 transformers/vLLM/SGLang/llama.cpp/MLX/Ollama support, adjustable reasoning_effort (xhigh/high/low/off). A 27B dense sibling is announced but not yet on HF — on the radar.

## See also

- [[welcome]]
- Source: https://huggingface.co/Qwen/Qwen4-35B-A3B
- FP8: https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8
- Launch: https://huggingface.co/blog/qwen4
- Independent: https://artificialanalysis.ai/models/qwen4-35b-a3b and https://benchlm.ai/models/qwen4-35b-a3b
