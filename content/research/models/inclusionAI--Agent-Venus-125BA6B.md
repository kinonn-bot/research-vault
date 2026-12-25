---
title: "InclusionAI Agent-Venus-125BA6B"
org: inclusionAI
model_id: inclusionAI/Agent-Venus-125BA6B
date: 2026-12-26
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - moe
  - multimodal
  - tool-use
  - function-calling
  - computer-use
downloads: 1582
likes: 61
license: qwen-community-1.0
pipeline: image-text-to-text
source: https://huggingface.co/inclusionAI/Agent-Venus-125BA6B
params: "125B total / 6B active"
context: "262144 (256K)"
architecture: "moe (Qwen4ExpForConditionalGeneration), post-trained on Qwen/Qwen3.8-Flash-Next"
---

# InclusionAI Agent-Venus-125BA6B

**One-line:** 125B-A6B agent post-train (2026-12-22) — ranks first outright on 17 of 20 capability benchmarks in its own card (MCP-Atlas 89.8, OSWorld-Verified 85.9, Terminal-Bench 2.1 88.8 lab-reported). 🔬 VL.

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

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | — |
| τ-Bench | — | — |
| ToolACE | — | — |
| GAIA | — | — |

> *Lab-reported agentic scores (card, own harness) — not BFCL/τ-Bench-comparable: MCP-Atlas 89.8 · OSWorld-Verified 85.9 · OSWorld 2.1: 70.4 · Terminal-Bench 2.1: 88.8 (4.1: 34.3) · GAIA2 64.1 · BrowseComp-V³ 60.0.*

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | — |
| GPQA Diamond | — | — |
| MATH | — | — |
| AIME 2025 | — | — |

## Efficiency

- **Active params:** 6B (total 125B MoE)
- **Context length:** 262,144 tokens (256K)
- **VRAM (fp16 rough):** ~250 GB total weights — quant required locally

## What makes it notable

Larger sibling of `Agent-Venus-35BA3B`, post-trained on Qwen3.8-Flash-Next: the card's 20-benchmark suite puts it first outright on 17 (sharing Skill-Use 76.3% with the 35B), with all 16 same-harness benchmarks improved over its base at fewer tokens on 12. Headline rows are agentic-computer-use (OSWorld-Verified 85.9, OSWorld 2.1 70.4, MCP-Atlas 89.8 attach to its tool-use claim). No public SWE-bench/Aider/BFCL table — coding-agent fitness is lab-asserted via the 20-benchmark suite and Terminal-Bench 2.1 88.8 (lab-reported). License Qwen Community 1.0 (commercial use OK below thresholds; cap noted here per policy).

## See also

- [[welcome]]
- Source: https://huggingface.co/inclusionAI/Agent-Venus-125BA6B
