---
title: "Third Intelligence edama-petit-0.1-31b-a3b"
org: third-intelligence
model_id: third-intelligence/edama-petit-0.1-31b-a3b
date: 2026-12-26
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - moe
  - hybrid
  - mamba
  - reasoning
downloads: 2593
likes: 237
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/third-intelligence/edama-petit-0.1-31b-a3b
params: "31.2B total / ~3.2B active"
context: "262144 (256K)"
architecture: "hybrid moe (NemotronHForCausalLM, Mamba-2/attention), trained from scratch"
---

# Third Intelligence edama-petit-0.1-31b-a3b

**One-line:** From-scratch hybrid Mamba-2/attention MoE (31.2B/~3.2B active, research preview; card updated 2026-12-25) with a unusually transparent 19-model benchmark card — long-context multi-turn agent (τ² Telecom 98.2) but weak repo-coding (SWE-bench Verified 47.1 in the lab's generic Harbor scaffold).

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | — |
| HumanEval+ | 86.5 *lab-reported* | Third Intelligence card |
| MBPP | — | — |
| LiveCodeBench | 61.0 (v6) *lab-reported* | Third Intelligence card |
| Aider polyglot | — | — |
| SWE-bench Verified | 47.1 *lab-reported, Harbor terminus-2 generic scaffold* | Third Intelligence card |
| SWE-bench Multilingual | — | — |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | 29.9 (v4 overall, partial setup, max 60) *lab-reported* | Third Intelligence card |
| τ-Bench | — | — |
| ToolACE | — | — |
| GAIA | — | — |

> *Lab-reported provenance: BFCL v4 was run **partially** (non-live/live/irrelevance/multi-turn only; official overall weights agentic categories 40%, here counted 0 of 100 → max 60). Card's own caveat: model often answers in plain text instead of emitting tool calls (320/400 simple-Python BFCL items unparsable). Multi-step τ²-bench is comparatively strong: Airline 70.0 · Retail 77.9 · Telecom 98.2.*

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | 87.8 / 82.7 *lab-reported* | Third Intelligence card |
| GPQA Diamond | 72.7 (avg@8) *lab-reported* | Third Intelligence card |
| MATH | 99.0 (MATH500) *lab-reported* | Third Intelligence card |
| AIME 2025 | 82.5 *lab-reported* | Third Intelligence card |

## Efficiency

- **Active params:** ~3.2B (total 31.2B hybrid Mamba-2/attention MoE)
- **Context length:** 262,144 tokens (256K)
- **VRAM (fp16 rough):** ~62 GB total weights (3.2B active)

## What makes it notable

Rare from-scratch pretrain in the post-training flood: Third Intelligence's research-preview bilingual (ja/en) hybrid. The card is the story — a 19-model, ~35-benchmark table with explicit setup notes (first-grading-result scoring, Harbor terminus-2 scaffold added 2026-12-25, timeouts counted unresolved). Its weakness profile is the inverse of most agent models: excellent long-horizon multi-turn tool use (τ² Telecom 98.2, Airline 70.0) but poor function-calling discipline and weak repo-level coding (SWE-bench Verified 47.1, SWE-bench Live all 7.5). For an agent loop that holds state across long turns this is interesting; for patch-editing agents it is not yet competitive with Qwen3.6-class post-trains.

## See also

- [[welcome]]
- Source: https://huggingface.co/third-intelligence/edama-petit-0.1-31b-a3b
