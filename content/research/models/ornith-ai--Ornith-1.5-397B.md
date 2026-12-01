---
title: "Ornith 1.5 397B"
org: ornith-ai
model_id: ornith-ai/Ornith-1.5-397B
date: 2026-12-02
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - moe
downloads: 366770
likes: 240
license: mit
pipeline: text-generation
source: https://huggingface.co/ornith-ai/Ornith-1.5-397B
params: 397B MoE
context: 262144
architecture: moe
---

# Ornith 1.5 397B

**One-line:** Flagship of the Ornith-1.5 self-improvement family — 397B MoE with top-tier repo-level coding scores (SWE-V 86.0, SWE-Pro 65.1). ⚠ *weights date to 2026-08; surfaced by a 2026-12-01 card/benchmark-chart refresh, not a new weight drop. All numbers lab-reported.*

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | — |
| HumanEval+ | — | — |
| MBPP | — | — |
| LiveCodeBench | — | — |
| Aider polyglot | — | — |
| SWE-bench Verified | *86.0* | *lab (OpenHands harness)* |
| SWE-bench Multilingual | *79.6* | *lab* |
| SWE-bench Pro | *65.1* | *lab* |
| Terminal-Bench 2.1 (Claude Code) | *80.8* | *lab (table; prose claims 86.1 — discrepancy, use table)* |
| Frontier-Bench v0.1 | *13.5* | *lab* |
| NL2Repo | *59.5* | *lab* |
| SWE Atlas QnA | *55.6* | *lab* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | — |
| τ-Bench | — | — |
| ToolACE | — | — |
| GAIA | — | — |
| MCP-Atlas | *80.0* | *lab* |
| Toolathlon-Verified | *71.2* | *lab* |
| WideSearch | *80.8* | *lab* |
| BrowseComp | *86.6* | *lab* |
| ClawEval | *81.4* | *lab* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | — |
| GPQA Diamond | *92.8* | *lab* |
| MATH | — | — |
| HLE (no tools / with tools) | *44.6 / 56.1* | *lab* |
| AIME 2025 | — | — |

## Efficiency

- **Active params:** undisclosed (397B total MoE on Qwen3.5 base)
- **Context length:** 262144 tokens (extensible to ~1M via YaRN factor 4.0)
- **VRAM (fp16 rough):** ~800GB bf16 (per card; 8×H200 141GB reference setup) — ⚠ large, multi-GPU serving only

## What makes it notable

Post-trained on Qwen3.5-397B-class base with a "self-improvement loop" RL recipe (joint task-generation + scaffold + rollout optimization) that clears the >5pp-novelty bar (beats prior Ornith-1.0-397B by 10+pp on several rows, e.g. SWE Atlas 55.6 vs 41.2). Card table puts it at parity with Claude Opus 4.8 on TB 2.1/SWE-V and ahead of DeepSeek-V4-Flash-0731 and GLM-5.2 across most coding rows — all lab-run, no independent replication found yet. No BFCL/τ-Bench numbers, but MCP-Atlas + Toolathlon-Verified + ClawEval serve as agentic stand-ins. MIT license, 366k downloads of community interest. Note the internal inconsistency (prose 86.1 vs table 80.8 on TB 2.1) when citing.

## See also

- [[welcome]]
- Source: https://huggingface.co/ornith-ai/Ornith-1.5-397B
