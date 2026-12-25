---
title: "InclusionAI Agent-Venus-35BA3B"
org: inclusionAI
model_id: inclusionAI/Agent-Venus-35BA3B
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
downloads: 2300
likes: 76
license: apache-2.0
pipeline: image-text-to-text
source: https://huggingface.co/inclusionAI/Agent-Venus-35BA3B
params: "35B total / 3B active"
context: "262144 (256K)"
architecture: "moe (Qwen4MoeForConditionalGeneration), post-trained on Qwen/Qwen4-35B-A3B"
---

# InclusionAI Agent-Venus-35BA3B

**One-line:** Agent-first post-train of Qwen4-35B-A3B (2026-12-22) — beats its base on 19 of 20 capability benchmarks at fewer generated tokens; the 35B sibling of Agent-Venus-125BA6B. 🔬 VL.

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

> *Lab-reported agentic scores (card, own harness; see What makes it notable) — not BFCL/τ-Bench-comparable: MCP-Atlas 85.7 · OSWorld-Verified 83.1 · Terminal-Bench 2.1: 86.7 (Terminal-Bench 4.1: 12.1) · GAIA2 62.1 · BrowseComp-V³ 55.7 · Skill-Use 76.3 (tied 1st).*

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | — |
| GPQA Diamond | — | — |
| MATH | — | — |
| AIME 2025 | — | — |

## Efficiency

- **Active params:** 3B (total 35B MoE)
- **Context length:** 262,144 tokens (256K; vLLM BF16 single-GPU serving example on the card)
- **VRAM (fp16 rough):** ~70 GB total weights (3B active keeps per-token compute small; quant recommended locally)

## What makes it notable

Ant Group finetunes Qwen4-35B-A3B into a dedicated agent model ("Agent-Venus"): card claims it outperforms the Qwen4 base on 19 benchmarks and ties on the 20th (Skill-Use), while generating fewer tokens on 11 of 16 same-harness benchmarks. Positioning is computer-use/tool-use (OSWorld-Verified 83.1, MCP-Atlas 85.7, GAIA2 62.1, BrowseComp-V³ 55.7) with Terminal-Bench 2.1 at 86.7 lab-reported; no public SWE-bench/Aider/BFCL numbers, so repo-coding suitability rests on the lab's own 20-benchmark suite. Apache-2.0. The 125B sibling (`Agent-Venus-125BA6B`, Qwen Community 1.0) ranks first outright on 17 of 20.

## See also

- [[welcome]]
- Source: https://huggingface.co/inclusionAI/Agent-Venus-35BA3B
