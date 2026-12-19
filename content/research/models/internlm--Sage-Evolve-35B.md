---
title: "InternLM Sage-Evolve-35B"
org: internlm
model_id: internlm/Sage-Evolve-35B
date: 2026-12-20
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - moe
  - post-training
  - long-context
downloads: 18042
likes: 57
license: mit
pipeline: text-generation
source: https://huggingface.co/internlm/Sage-Evolve-35B
params: "3B active / 35B total"
context: 262144
architecture: moe
---

# InternLM Sage-Evolve-35B

**One-line:** *35B/3B-active MoE evolved by Shanghai AI Lab's Sage Evolve 1.0 self-evolution loop (MIT) — LiveCodeBench v6 86.86, LiveCodeBench Pro 81.16, LongBench v2 66.00, all lab-reported; zero SWE-bench/BFCL/τ-Bench numbers published.*

> ⚠ No published SWE-bench Verified, BFCL, or τ-Bench numbers — agent-loop suitability inferred from LiveCodeBench + long-context only.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | *86.86 (v6)* | *lab (OpenCompass, 175 problems)* |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published |
| SWE-bench Multilingual | — | not published |
| LiveCodeBench Pro | *81.16* | *lab (706 problems)* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | not published |
| GPQA Diamond | — | not published |
| MATH | — | not published |
| AIME 2025 | — | not published |
| LongBench v2 | *66.00* | *lab* |
| RULER 128K / 256K | *97.78 / 97.21* | *lab* |
| MRCR v2 (256K) | *95.84* | *lab* |
| IFBench | *84.20* | *lab* |

*All numbers lab-reported (model card table: Sage-Evolve-35B vs Qwen3.5-35B-Base/A3B, Qwen3.6-35B-A3B, Qwen3.8-27B, GLM-5.3-Flash, DeepSeek-V4.1-Flash).*

## Efficiency

- **Active params:** 3B (total 35B)
- **Context length:** 256K evaluated (RULER 256K row)
- **VRAM (fp16 rough):** ~70 GB total weights; quantize for local use

## What makes it notable

Sage-Evolve-35B is a method story more than a leaderboard story: Shanghai AI Lab's black-box self-evolution post-training (diagnosis → planning → data construction → training → validation, with dynamic task banks and a concealed evaluation matrix) applied to a 35B/3B MoE base. On the card's own table it ranks first among comparable-scale models on 10 of 14 benchmarks, with LiveCodeBench v6 86.86 underlined as best-in-class and strong long-context retention (RULER 256K 97.21, MRCR-256K 95.84). The gap that matters for this tracker: no SWE-bench, BFCL, or τ-Bench at all — competitive-programming strength does not yet prove repo-editing or tool-calling reliability, so treat agent suitability as unproven until independent agentic evals land.

## See also

- [[welcome]]
- Source: https://huggingface.co/internlm/Sage-Evolve-35B
