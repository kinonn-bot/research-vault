---
title: "Aleph-Alpha Kolibri-1.1"
org: Aleph-Alpha
model_id: Aleph-Alpha/Kolibri-1.1
date: 2026-11-25
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - moe
  - sparse-attention
  - reasoning
  - bilingual
  - long-context
downloads: 272
likes: 107
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/Aleph-Alpha/Kolibri-1.1
params: 75B total / 3.44B active
context: 262144
architecture: moe with sparse attention
---

# Aleph-Alpha Kolibri-1.1

**One-line:** Aleph Alpha's 75B/3.4B sparse-attention MoE successor to Kolibri-1 (Apache-2.0, DE/EN, 262K, 1M extrap) — SWE-V 70.4 with LCB-v6 93.0 at 0.21 GPU-h per 1k eval tasks.

> Released 2026-11-20 (repo created 09:01Z; card + `.eval_results` + first-party GGUF published same window; README touched 11-24). Apache-2.0, `pipeline_tag: text-generation`, not gated. Continued training from a Kolibri-1 mid-training checkpoint (805B mid-training + 201B long-context + SFT/RL). All numbers below are lab-reported (card tables + Aleph Alpha blog) — no independent leaderboard yet. Below the usual 1000-download trending floor at 272 dl / 107 likes, included as an established-lab release with machine-readable published evals; official GGUF (31k dl on the `-GGUF` sibling) corroborates real demand.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval (EN) | *84.0* | *lab-reported* |
| HumanEval+ | — | not published |
| MBPP (EN) | *64.8* | *lab-reported* |
| LiveCodeBench v6 | *93.0* | *lab-reported* |
| Aider polyglot | — | not published |
| SWE-bench Verified | *70.4* | *lab-reported* |
| SWE-bench Multilingual | — | not published |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL v4 (overall) | *62.7* | *lab-reported* |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |
| Terminal-Bench 2.1 | *35.6* | *lab-reported* |
| BrowseComp | *34.8* | *lab-reported* |
| BrowseComp-Plus (dense) | *43.9* | *lab-reported* |
| IFBench (loose-prompt) | *82.7* | *lab-reported* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU (EN) / MMLU-Pro (EN) | *80.2 / 59.3* | *lab-reported* |
| GPQA Diamond (EN) | *87.1* | *lab-reported* |
| MATH | — | not published |
| AIME 2026 (EN) | *95.8* | *lab-reported* |
| AIME 2025 (EN) | *98.3* | *lab-reported* |

## Efficiency

- **Active params:** 3.44B (75B total; 2 dense + 48 MoE layers, 384 routed experts, 6 active + 1 shared; 4-to-1 sliding-window to sparse attention)
- **Context length:** 262,144 tokens native (1,048,576 by extrapolation; vendor recommends max 262K for complex tasks)
- **VRAM (fp16 rough):** ~150 GB full weights — official GGUF quants ship in-repo for llama.cpp; 8-bit serving measured on 1x8xB200 in the card's cost model

## What makes it notable

Beats its predecessor everywhere that matters for agents (SWE-V 64.0 to 70.4, TB2.1 25.8 to 35.6, LCB-v6 85.4 to 93.0) and matches Qwen3.8-27B on SWE-V (70.8) at roughly one-eighth the active params — the card's cost-per-task plot (73.2% overall at 0.21 GPU-h/1k tasks) is the efficiency story. Catches: German/English only, no Aider or tau-bench numbers, and BFCL 62.7 trails Qwen3.8-27B-class tool-callers. Best fit is a cheap high-volume background coder where German/English suffices and tool routing stays simple.

## See also

- [[welcome]]
- Source: https://huggingface.co/Aleph-Alpha/Kolibri-1.1
