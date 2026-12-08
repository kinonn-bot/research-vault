---
title: "soketlabs EKA-1"
org: soketlabs
model_id: soketlabs/EKA-1
date: 2026-12-09
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - moe
  - hybrid
  - long-context
  - tool-calling
downloads: 3104
likes: 115
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/soketlabs/EKA-1
params: 3.6B active (26.3B total)
context: 65536
architecture: "hybrid moe RASLNet (Mamba-2 + Latent MoE + MLA, 52 layers)"
---

# soketlabs EKA-1

**One-line:** IndiaAI-Mission-backed 26.3B/3.6B hybrid MoE for math, code and reasoning — HumanEval 95.1 / HumanEval+ 89.6 at small-model inference cost, with tool calling wired in.

> Surfaced via trending window (`createdAt` 2026-11-30, `lastModified` 2026-12-08). Apache-2.0, not gated. Custom RASLNet architecture — needs `trust_remote_code`; upstream llama.cpp has no `eka` arch yet (vendor GGUF repo only).

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | *95.1* | *lab* |
| HumanEval+ | *89.6* | *lab* |
| MBPP | *89.9* | *lab* |
| MBPP+ | *75.1* | *lab* |
| LiveCodeBench | — | — |
| Aider polyglot | — | — |
| SWE-bench Verified | — | — |
| SWE-bench Multilingual | — | — |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | — |
| τ-Bench | — | — |
| ToolACE | — | — |
| GAIA | — | — |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | *80.5 (MMLU-Redux)* | *lab* |
| GPQA Diamond | — | — |
| MATH | *92.2 (MATH500)* | *lab* |
| AIME 2025 | — | — |
| GSM8K | *92* | *lab* |

## Efficiency

- **Active params:** 3.6B (26.3B total)
- **Context length:** 65536 tokens
- **VRAM (fp16 rough):** ~53 GB (custom arch — needs repo model code; GGUF Q8_0/Q5_K_M at soketlabs/EKA-1-GGUF needs a patched llama.cpp)
- **Note:** lab states benchmarks compare against RL-trained models while EKA-1 is SFT-only; RL phase is pending for the next release.

## What makes it notable

EKA-1 is a from-scratch IndiaAI-Mission build (6.52T pretrain + 630B mid-train/anneal + 1.78T SFT), not a Qwen/Llama fine-tune — novel-training-data include. HumanEval+ 89.6 leads the card's comparison set (incl. Qwen3.8-27B 82.9, gpt-oss-20b 86). Caveats: SFT-only, no SWE-bench/Aider/BFCL published, and deployment needs custom code. Still the strongest small-model HumanEval row in this week's window.

## See also

- [[welcome]]
- Source: https://huggingface.co/soketlabs/EKA-1
