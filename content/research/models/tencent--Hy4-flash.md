---
title: "Tencent Hy4 flash"
org: tencent
model_id: tencent/Hy4-flash
date: 2026-11-22
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - moe
  - vl
  - mla
  - instruct
  - long-context
  - large
downloads: 5588
likes: 525
license: tencent-hy-license-1.0
pipeline: text-generation
source: https://huggingface.co/tencent/Hy4-flash
params: 12B active / 220B total MoE
context: 1048576
architecture: moe (LatentMoE + hybrid sparse/SWA + MLA + Engram; VL-native)
---

# Tencent Hy4 flash

**One-line:** Tencent's cost-efficiency flagship (220B total / ~12B active, 1M context, Tencent Hy License 1.0 with $50M-revenue MaaS cap) — *DeepSWE 64.6*, Terminal-Bench 4.1 11.8 (independently run), HLE w/ tools 55.2 — ⚠ large, datacenter-only, not a local runner.

> Released 2026-11-17 (HF repo with 148 weight files + FP8 + base siblings; Tencent launch post hy.tencent.ai/research/hy4-flash). `pipeline_tag: image-text-to-text`, so VL — included per the VL-with-coding-evals rule. License is `license:other` → Tencent Hy License 1.0 (Apache-2.0-derived; §10 requires a separate written license only if aggregate revenue > US$50M/12mo or >100M MAU MaaS use; fine for personal/local runs — cap labeled here). Coding numbers below are *lab-reported* except Terminal-Bench 4.1, which the TB leaderboard ran independently.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | *73.7 (MBPP-plus, base model)* | *lab (few-shot pretrain table)* |
| LiveCodeBench | — | not published |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published |
| SWE-bench Multilingual | — | not published (Hy4-preview sibling: 82.9) |
| DeepSWE | *64.6* | *lab via BenchLM (Tencent-reported)* |
| ProgramBench | *16.0* | *lab via BenchLM (Tencent-reported)* |
| Terminal-Bench 4.0 | *19.2* | *lab (appendix chart)* |
| Terminal-Bench 4.1 | 11.8 | Terminal-Bench leaderboard (independent run; Vals mirror 15.15) |
| HLE (text only) | *55.2* | *lab via BenchLM (Tencent-reported)* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |
| HLE w/ tools | *55.2* | *lab via BenchLM (Tencent-reported)* |
| AutomationBench | *52.2* | *lab via BenchLM (Tencent-reported)* |
| OSWorld 2.1 | *68.1* | *lab via BenchLM (Tencent-reported)* |
| APEX-Agents | *63.1* | *lab via BenchLM (Tencent-reported)* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro (base) | *88.7 / 71.1* | *lab (few-shot pretrain table)* |
| MMMU-Pro (multimodal) | *75.8* | *lab via BenchLM (Tencent-reported)* |
| ZeroBench w/ Python | *45.8* | *lab via BenchLM (Tencent-reported)* |

## Efficiency

- **Active params:** ~11.7B active (text 11.3B + vision 0.43B) / 220B total (155.5B backbone + 63.5B Engram n-gram tables + ViT + 0.85B DFly2 speculative drafter)
- **Context length:** 1,048,576 tokens (1M)
- **VRAM (fp16 rough):** ~440 GB full precision — datacenter only; FP8 sibling (`tencent/Hy4-flash-FP8`) halves it but stays rack-tier ⚠ large

## What makes it notable

Hy4-flash is Tencent's answer to the DeepSeek-V4-Flash efficiency lane: LatentMoE + hybrid sparse/SWA attention + a built-in speculative drafter (DFly2 reuses KV cache at near-zero cost) push per-token cost to $0.07/M input on TokenHub. On agentic breadth it is the widest-published Tencent card to date (7 public agent benchmarks: DeepSWE, ProgramBench, TB4.0, APEX-Agents, AutomationBench, HLE, OSWorld). Absolute coding ceiling lags the frontier (TB4.1 11.8 independent vs Claude Fable 5.2 65.8; DeepSWE 64.6 vs Muse Wonder 79.0), but DeepSWE 64.6 at 12B active is strong perf-per-active-param. Track for cheap high-volume agent rollouts via API, not for local runs.

## See also

- [[welcome]]
- Source: https://huggingface.co/tencent/Hy4-flash
- Launch post: https://hy.tencent.ai/research/hy4-flash
- Sibling: [[tencent--Hy4-preview]] (770B flagship preview, Apache-2.0)
