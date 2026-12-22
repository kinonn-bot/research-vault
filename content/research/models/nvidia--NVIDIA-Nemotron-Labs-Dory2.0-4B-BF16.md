---
title: "NVIDIA Nemotron-Labs Dory2.0-4B"
org: nvidia
model_id: nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16
date: 2026-12-23
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - looped
  - latent-recurrent
  - nvidia
  - instruct
  - tool-use
  - edge
downloads: 2
likes: 20
license: OpenMDW-1.1
pipeline: text-generation
source: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16
params: "4B total (elastic latent recurrence, 1-4 loops at inference)"
context: 262144
architecture: "looped — hybrid Gated DeltaProduct + attention, shared 24-layer block run 1-4x (Dory2ForCausalLM, custom model_type dory2)"
---

# NVIDIA Nemotron-Labs Dory2.0-4B

**One-line:** NVIDIA's second-generation looped 4B — one checkpoint, elastic 1-4 inference loops take SWE-bench Verified 47.1 → **65.5** (K=4, lab-reported) with 34-44% fewer output tokens than K=1; successor to Dory1.0 (SWE-V 61.8 at 4 loops). Repo staged 2026-12-20, card + public launch 2026-12-22 17:51Z — included at 2 downloads under the established-lab launch-day rule (JetBrains Mellum2.1 precedent).

> ⚠ All numbers below are **lab-reported** (NVIDIA NeMo Gym / NeMo Evaluator SDK, single run per setting). Dory scores are quoted across loop counts K=1/2/3/4 — K=4 is the accuracy ceiling, K=1 is the speed point; most comparisons below use K=4. No independent replication published yet. Custom architecture (`Dory2ForCausalLM`, model_type `dory2`) — stock transformers will not load it; use NVIDIA's Dory code path or the published GGUF/NVFP4 exports.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | *57.8 / 72.8 / 76.0 / 77.4 (K=1/2/3/4, v6)* | *lab — vs Qwen3.5-9B 66.5, Gemma4-26B-A4B 79.9, Qwen3.6-35B-A3B 79.3* |
| Aider polyglot | — | not published |
| SWE-bench Verified | *47.1 / 61.5 / 64.1 / 65.5 (K=1/2/3/4)* | *lab — vs Qwen3.5-9B 61.0, Gemma4-26B-A4B 57.5, Qwen3.6-35B-A3B 69.9* |
| SWE-bench Multilingual | — | not published |
| SciCode | *20.3 / 32.4 / 35.2 / 35.2 (K=1/2/3/4)* | *lab* |
| Terminal-Bench 2.1 | *14.5 / 25.8 / 30.8 / 30.1 (K=1/2/3/4)* | *lab — vs Qwen3.6-35B-A3B 43.4* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ³-Banking | *10.7 / 18.4 / 20.0 / 19.7 (K=1/2/3/4)* | *lab — highest in card table at K=3* |
| ToolACE | — | not published |
| GAIA | — | not published |
| GDPval (Elo) | *651 / 878 / 941 / 943 (K=1/2/3/4)* | *lab — vs Qwen3.6-35B-A3B 987* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | not published |
| GPQA Diamond | *65.7 / 72.5 / 74.6 / 75.6 (K=1/2/3/4)* | *lab* |
| MATH | — | (see AIME rows) |
| AIME 2025 | *74.8 / 91.4 / 93.2 / 94.6 (K=1/2/3/4)* | *lab — highest in card table at K=4* |
| AIME 2026 | *72.8 / 89.6 / 91.4 / 93.4 (K=1/2/3/4)* | *lab* |
| HLE | *8.5 / 13.7 / 15.7 / 15.8 (K=1/2/3/4)* | *lab* |
| IFBench | *67.0 / 72.7 / 75.3 / 76.0 (K=1/2/3/4)* | *lab* |
| AA-LCR | *57.0 / 69.2 / 72.2 / 73.0 (K=1/2/3/4)* | *lab — highest in card table at K=4* |

## Efficiency

- **Active params:** 4B (fixed; loop count scales compute per token, not parameters)
- **Context length:** 262,144 tokens
- **VRAM (fp16 rough):** ~8 GB; NVFP4 (~3.5 GB) and GGUF exports published alongside BF16
- **Looping economics:** last-loop KV caching keeps attention KV at the one-loop footprint; self-speculative decoding drafts at K=1 and verifies at higher K; 34%/42%/44% fewer output tokens at K=2/3/4 vs K=1 (card-average)

## What makes it notable

Elastic Latent Recurrence over a hybrid Gated DeltaProduct + attention block: the shared 24-layer block runs 1-4 times per request, trading latency for accuracy in one checkpoint — SWE-bench Verified climbs 47.1 → 65.5 and LiveCodeBench v6 57.8 → 77.4 across K, while output length shrinks (latent-space thinking instead of longer chains). At K=4 it beats Qwen3.5-9B and Gemma4-26B-A4B on SWE-V (65.5 vs 61.0/57.5) but trails Qwen3.6-35B-A3B (69.9), and Terminal-Bench 2.1 (30.8 peak) still lags the larger MoE field — the loop trick buys reasoning depth, not broad agentic range. Direct successor to the vaulted Dory1.0 (+3.7 SWE-V at K=4, +14 TB2.1 at K=3 vs 1.0's 22.2 peak).

## See also

- [[welcome]]
- Source: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16
