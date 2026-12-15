---
title: "ukisai Swift-Qwen4-35B-A3B"
org: ukisai
model_id: ukisai/Swift-Qwen4-35B-A3B
date: 2026-12-16
tags:
  - huggingface
  - coding
  - agentic
  - instruct
  - moe
  - reasoning
  - long-context
  - vl
  - efficient-thinking
  - post-training
downloads: 4050
likes: 536
license: apache-2.0
pipeline: image-text-to-text
source: https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B
params: 3B active (35B MoE)
context: 262144
architecture: moe
---

# ukisai Swift-Qwen4-35B-A3B

**One-line:** Reasoning-efficient post-train of Qwen4-35B-A3B — ~54% fewer thinking tokens at equal-or-better scores: Terminal-Bench 2.1 77.1 (+7pp vs base), DeepSWE 53.4, LiveCodeBench 72.2. 🔬 VL (image-text-to-text) included per VL-with-coding-evals rule.

> All numbers lab-reported (same saved harness + 5 seeds for base vs Swift, 262k context — not the base's full 1M setup; ukisai notes the 1M-context base numbers flatter the base for local use). Novel post-training (contextual on-policy distillation + adaptive entropy-sparing + module-decoupled distillation for Qwen4 hybrid attention) with >5pp headline gap — included per novel-post-training rule, not a plain fine-tune. Repo frontmatter carries `gated: true` but the HF API reports `gated: false` and the raw card fetches anonymously — treated as ungated; recheck if pulls fail.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | 72.16 (vs base 65.03) | lab |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published |
| SWE-bench Multilingual | — | not published |
| DeepSWE v1.1 | 53.39 (vs base 52.21) | lab |
| Terminal-Bench 2.1 | 77.12 (vs base 70.11) | lab |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |
| IFBench | 44.60 (vs base 43.80) | lab |
| Tool-use support | vLLM `--tool-call-parser qwen4`, served at `reasoning_effort=xhigh` | card |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — / 84.48 (vs base 84.91) | lab |
| GPQA Diamond | 87.17 (vs base 87.07) | lab |
| MATH | — | not published |
| AIME 2026 | 95.33 (vs base 94.00) | lab |

## Efficiency

- **Active params:** 3B (35B MoE + ~20.5B n-gram table + 2B MTP, inherited from base)
- **Context length:** 262,144 (benchmarked here, not the base's 1M)
- **VRAM (fp16 rough):** ~112 GB BF16; origin GGUF/GSQ-RCO/MLX quants linked from card for local runs

## What makes it notable

The interesting claim is efficiency, not raw score: roughly half the thinking tokens (median −54% on TB2.1) while gaining ~7pp on the base — the token saving compounds across multi-step agent rollouts where thinking dominates cost. Absolute scores (TB2.1 77.1, LCB 72.2) sit below Inkling-2-Mini's on SWE-V but no SWE-V number is published for Swift either way. Ukisai's harness transparency (saved eval protocols, 5 seeds, paired caps) is above the usual lab-blog standard. Watch the `gated: true` frontmatter flag before scripting pulls.

## See also

- [[welcome]]
- Source: https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B
- Base: [[Qwen--Qwen4-35B-A3B]]
- Method: https://arxiv.org/pdf/2608.07935 and https://arxiv.org/pdf/2611.11901v1
