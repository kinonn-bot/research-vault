---
title: "nerkyor Muse-Glimmer-1.5-30B-Coder393-EfficientThink"
org: nerkyor
model_id: nerkyor/Muse-Glimmer-1.5-30B-Coder393-EfficientThink
date: 2026-12-26
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - dense
  - multimodal
  - reinforcement-learning
  - reasoning
downloads: 14875
likes: 28
license: apache-2.0
pipeline: image-text-to-text
source: https://huggingface.co/nerkyor/Muse-Glimmer-1.5-30B-Coder393-EfficientThink
params: "30B dense"
context: "102400 (eval window; card protocol — native context per base card)"
architecture: "dense (Muse-Glimmer-1.5-30B post-train; Coder393 + EfficientThink RLOO)"
---

# nerkyor Muse-Glimmer-1.5-30B-Coder393-EfficientThink

**One-line:** Community post-train of Meta's Muse-Glimmer-1.5-30B (2026-12-22) — Coder393 coding-RL + EfficientThink chain compression (−37.5% thinking tokens, 0/918 truncations); LCB 96/100 and 92.74% macro on its own 798-item parity suite (lab-reported). 🔬 VL.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | — |
| HumanEval+ | — | — |
| MBPP | — | — |
| LiveCodeBench | 96.0 (100-item subset) *lab-reported* | nerkyor card |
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

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | 91.4 *lab-reported (500-item)* | nerkyor card |
| GPQA Diamond | 91.4 *lab-reported (198-item)* | nerkyor card |

> *Lab-reported provenance: 798-item strict-parity suite (GPQA 198 + MMLU 500 + LCB 100), single seed, reasoning_effort=xhigh, 102,400-token window, 94,208 max generation. Coder393 Champion BF16: GPQA 181/198 (91.41%), MMLU 454/500 (90.80%), LCB 96/100; macro 92.74% (vs base 92.15%). Ultra-long card (≈109KB) is self-published with no independent board entry.*

## Efficiency

- **Active params:** 30B dense (base Muse-Glimmer-1.5-30B)
- **Context length:** 102,400 tokens in the card's eval protocol; native max per base card
- **VRAM (fp16 rough):** ~60 GB BF16; card targets 24GB Q4 / 16GB Q3 community GGUF builds (llama.cpp)

## What makes it notable

nerkyor is a steady Qwen/Muse post-train vendor (Coder390 family) and this is its Muse-Glimmer entry: Stage-1 triple-gate shaping + Coder393 software-engineering RL, paired with EfficientThink compression that cuts median thinking tokens sharply (GPQA P50 2,940→2,220) at equal-or-better accuracy on the parity suite — the token saving matters more for agent loops than the +2–3pt LCB delta. Caveats are provenance: single-seed self-run suite, no SWE-bench/BFCL, no independent leaderboard. Worth tracking as a local-coding candidate; verify on your own harness before trusting the 92.74% headline. Apache-2.0.

## See also

- [[welcome]]
- Source: https://huggingface.co/nerkyor/Muse-Glimmer-1.5-30B-Coder393-EfficientThink
