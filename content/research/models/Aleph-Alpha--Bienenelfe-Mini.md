---
title: "Aleph-Alpha Bienenelfe-Mini"
org: Aleph-Alpha
model_id: Aleph-Alpha/Bienenelfe-Mini
date: 2026-12-16
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - moe
  - reasoning
  - long-context
  - tool-calling
downloads: 2063
likes: 64
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini
params: 0.65B active (11.9B total MoE)
context: 262144 (1M by extrapolation)
architecture: moe
---

# Aleph-Alpha Bienenelfe-Mini

**One-line:** Aleph Alpha's research-scale MoE (0.65B active) with full agentic post-training — SWE-bench Verified 57.8, LiveCodeBench v6 76.5, BFCL v4 59.0, τ² up to 82.5 — SFT/Base/GGUF siblings shipped alongside.

> Card caveat: positioned as a research proxy ("not intended for integration into AI systems or production use"). All numbers lab-reported (card HTML table, same harness vs Bienenelfe-1/1.1 family).

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | 56.2 (EN) / 73.8 (DE) | lab |
| LiveCodeBench v6 | 76.5 | lab |
| Aider polyglot | — | not published |
| SWE-bench Verified | 57.8 | lab (SFT 57.2; family table, opencode harness) |
| SWE-bench Multilingual | — | not published |
| SWE-bench Pro | — | not published |
| BenchCAD Code Edit / QA | 74.0 / 76.1 | lab |
| Terminal-Bench 2.1 | 18.0 (mini-swe-agent) | lab |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL v4 (overall) | 59.0 | lab |
| τ²-Bench Telecom / Retail / Airline | 82.5 / 64.6 / 63.3 | lab |
| τ³-Bench Banking | 20.9 | lab |
| ToolACE | — | not published |
| GAIA | — | not published |
| IFBench (loose-prompt) | 75.3 | lab |
| Tool-use support | Hermes-style tool calling, `--tool-call-parser bienenelfe1 --enable-auto-tool-choice` | card |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU (EN) / MMLU-Pro (EN) | 70.9 / 47.7 | lab |
| Global MMLU (DE) / MMLU-ProX (DE) | 66.1 / 42.1 | lab |
| GPQA Diamond (EN / DE) | 73.9 / 70.1 | lab |
| AIME 2025 (EN / DE) | 82.1 / 72.3 | lab |
| AIME 2026 (EN / DE) | 86.9 / 80.8 | lab |
| BeyondAIME | 62.6 | lab |

## Efficiency

- **Active params:** 0.65B (11.9B total MoE)
- **Context length:** 262,144 native (up to 1,048,576 by extrapolation; ≤262k recommended for complex tasks)
- **VRAM (fp16 rough):** ~24 GB BF16; GGUF sibling for tighter budgets

## What makes it notable

The rare small MoE trained explicitly for agentic loops (RL over tool-calling, terminal and SWE tasks) rather than chat: SWE-V 57.8 and LCB 76.5 at 0.65B active is unmatched per-active-param in this run, and τ²-Telecom 82.5 leads the family table. Against its own siblings it trades blows with Bienenelfe-1 at a fraction of the size. Two caveats: every number is the lab's own harness (no AA/BenchLM row yet), and the card disclaims production use — treat as a research/agentic-recipe reference that happens to be runnable, not a deployment target.

## See also

- [[welcome]]
- Source: https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini
- Siblings: [Base](https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini-Base) · [SFT](https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini-SFT) · [GGUF](https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini-GGUF)
