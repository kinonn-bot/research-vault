---
title: "OVHaiLLM Olala-v1.0-mini-7A1B"
org: OVHaiLLM
model_id: OVHaiLLM/Olala-v1.0-mini-7A1B
date: 2026-11-23
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - moe
  - mamba
  - hybrid
  - reasoning
  - tool-calling
  - instruct
downloads: 62806
likes: 268
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/OVHaiLLM/Olala-v1.0-mini-7A1B
params: 1B active / 7B total MoE
context: 100000
architecture: hybrid mamba-moe (custom olala - needs repo model code)
---

# OVHaiLLM Olala-v1.0-mini-7A1B

**One-line:** OVHcloud's first open family — EU-sovereign hybrid Mamba-3/MoE reasoning model (1B active / 7B total, Apache-2.0) with *HumanEval+ 88.3*, *MBPP+ 75.1*, *BFCL V3 59.6*, all *lab-reported*; laptop-class agent backbone, no SWE-bench published.

> Announced 2026-11-17, launched at the OVHcloud AI Summit 2026-11-19 (HF repo staged 10-30). Surfaced via the trending window — 62k downloads, never previously tracked. `pipeline_tag: text-generation`, Apache-2.0, not gated. All numbers below are *lab-reported* (model-card comparison table vs 18 models across size tiers, one sample per question; no independent AA/BenchLM run yet).

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | *88.3* | *lab (vs LFM2.5-2.6B 90.2, Ministral-3-8B 91.1, Luciole-23B-Thinking 77.4)* |
| MBPP | — | not published |
| MBPP+ | *75.1* | *lab (vs LFM2.5-2.6B 74.9, Ministral-3-8B 79.0, Luciole-23B-Thinking 71.7)* |
| LiveCodeBench | — | not published |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published |
| SWE-bench Multilingual | — | not published |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | *59.6 (V3, all 23 categories)* | *lab (vs LFM3-1.7B 74.1 best-in-table, Ministral-3-8B 67.8)* |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — / — | not in card table |
| GPQA Diamond | *50.5* | *lab (vs Ling-3.0-tiny 68.7 best-in-row, Ministral-3-8B 56.6)* |
| MATH | — | not published (AIME below instead) |
| AIME 2024 | *60.7* | *lab* |
| AIME 2025 | *61.3* | *lab* |
| IFBench | *57.7* | *lab (2nd in its size tier behind LFM2.5-2.6B 59.0)* |
| Multi-IF (8 langs) | *71.2* | *lab* |

## Efficiency

- **Active params:** ~1B active / 7B total (256 routed experts, 6 active + 1 shared per token; 36 layers: 29 Mamba-3 + 7 attention, only 7 keep a KV cache)
- **Context length:** 100000 tokens (config `max_position_embeddings`; card notes a 128K version is coming soon)
- **VRAM (fp16 rough):** ~14 GB dense-equivalent — vendor positions it as laptop-runnable
- **Custom architecture:** yes — `OlalaForCausalLM` (`model_type: olala`, `trust_remote_code` required); no stock vLLM/SGLang/llama.cpp path day one

## What makes it notable

Europe's first credible laptop-class reasoning + tool-use open model: 12.8T pretraining tokens across JUPITER/Jean Zay/MeluXina, SFT then RL specifically for multi-turn tool calling, four reasoning-effort levels, 38-language annealing with explicit multilingual evals (MGSM-11, Multi-IF-8). Coding signal is real but narrow — HumanEval+/MBPP+ only, no SWE-bench/Aider/LiveCodeBench, and BFCL V3 59.6 trails same-table LFM3-1.7B (74.1) by 15pp, so position it as an efficient French/EU-hosted chat + tool-use backbone (OVHcloud AI Endpoints, GDPR-shaped), not a repo-work agent. Watch the 128K follow-up and whether an independent eval confirms the card table.

## See also

- [[welcome]]
- Source: https://huggingface.co/OVHaiLLM/Olala-v1.0-mini-7A1B
- Technical report: https://huggingface.co/OVHaiLLM/Olala-v1.0-mini-7A1B/blob/main/Olala-v1.0-mini.pdf
- Launch: https://corporate.ovhcloud.com/en/newsroom/news/ovh-olala-mini/
