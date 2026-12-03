---
title: "Aleph-Alpha/Bienenelfe-1.1"
org: Aleph-Alpha
model_id: Aleph-Alpha/Bienenelfe-1.1
date: 2026-12-04
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - moe
  - reasoning
downloads: 3781
likes: 165
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/Aleph-Alpha/Bienenelfe-1.1
params: 75B-A3.4B
context: 262144
architecture: moe
---

# Aleph-Alpha/Bienenelfe-1.1

**One-line:** Aleph-Alpha's 75B-A3.4B reasoning MoE refresh — SWE-V 70.4 with LiveCodeBench v6 at 93.0, surfaced by a 2026-12-03 repo refresh two weeks after the 11-23 release.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | *84.0* | *lab (EN)* |
| HumanEval+ | — | — |
| MBPP | *64.8* | *lab (EN)* |
| LiveCodeBench | *93.0* | *lab (v6)* |
| Aider polyglot | — | — |
| SWE-bench Verified | *70.4* | *lab (card + .eval_results YAML)* |
| SWE-bench Multilingual | — | — |
| Terminal-Bench 2.1 | *35.6* | *lab (card + .eval_results YAML)* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | *62.7* | *lab (v4 overall)* |
| τ-Bench | — | — |
| ToolACE | — | — |
| GAIA | — | — |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | *80.2* / *59.3* | *lab (EN)* |
| GPQA Diamond | *87.1* | *lab (EN; card + .eval_results YAML)* |
| MATH | — | — |
| AIME 2025 | — (AIME 2026: *95.8*) | *lab (.eval_results YAML)* |

## Efficiency

- **Active params:** 3.44B (75.1B total MoE)
- **Context length:** 262144 native (up to 1048576 by extrapolation; vendor recommends ≤262144 for complex tasks)
- **VRAM (fp16 rough):** ~150 GB

## What makes it notable

Kolibri-successor family from Aleph-Alpha with a wide EN+DE eval grid (German-language HumanEval/MMLU/GPQA alongside English). Coding numbers sit a tier below the current SWE-V leaders (Ornith-1.5-397B *86.0*, flint-v1.1 *76.6*) but LiveCodeBench v6 93.0 is genuinely strong. Commit history shows "Release 2026-11-23" with a 12-03 refresh — weights date to November, so treat as trending catch-up, not a fresh drop. FP8 tag present on the repo; full-precision sibling layout (31 × BF16 shards ≈ 150 GB) assumed — verify dtype before pulling.

## See also

- [[welcome]]
- Source: https://huggingface.co/Aleph-Alpha/Bienenelfe-1.1
