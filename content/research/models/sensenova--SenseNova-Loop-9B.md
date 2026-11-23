---
title: "SenseNova SenseNova-Loop-9B"
org: sensenova
model_id: sensenova/SenseNova-Loop-9B
date: 2026-11-24
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - moe
  - looped
downloads: 2036
likes: 633
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/sensenova/SenseNova-Loop-9B
params: 9B distinct (14.6B inference-equivalent)
context: 512000
architecture: "looped (32 layers executed as 56; custom sensenova_loop - needs repo model code; VL-native)"
---

# SenseNova SenseNova-Loop-9B

**One-line:** SenseNova's looped-architecture GA release (9B distinct params, 512K context, Apache-2.0) — *Terminal-Bench 2.1 59.55, GAIA 69.90, AutomationBench 36.67*, all *lab-reported*; the official follow-up to the 10-31 Preview, competitive with Qwen3.8-27B on agentic/data-analysis rows.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | — | not published (loop-scaling study cites LCB-V6 gains with deeper loops, no release headline number) |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published |
| SWE-bench Multilingual | — | not published |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | *69.90* | *lab (up from 37.86 on the Preview)* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | not published |
| GPQA Diamond | — | not published |
| MATH | — | not published |
| AIME 2025 | — | not published |

## Efficiency

- **Active params:** 9B distinct (14.6B inference-equivalent; 24 middle layers executed twice = 56 layer computations per pass)
- **Context length:** 512000 tokens
- **VRAM (fp16 rough):** ~20 GB (BF16 backbone; 4-bit weights ~4.9 GB, ~15 GiB at 256K ctx with 8-bit KV cache; official AWQ + GGUF shipped day one)
- **Deploy note:** custom `sensenova_loop` architecture — needs `trust_remote_code=True` (transformers 5.18.0, torch 2.11, CUDA 13); stock transformers will not load it

## What makes it notable

GA release (2026-11-17) of the Preview vaulted 2026-10-31: beats the Preview on all seven reported benchmarks — Terminal-Bench 2.1 40.45 to 59.55, GAIA 37.86 to 69.90, AutomationBench 14.33 to 36.67. Against Qwen3.8-27B it matches AutomationBench (36.67) and AIDABench (65.31 vs 65.01), trails NL2Repo (41.36 vs 44.60); BIRD 72.34 (+0.96pp vs Preview). The loop-scaling study is the genuinely interesting part: holding data constant, 3-4 loops beat the default 2-loop config on AIDABench-QA (+6.42%), Workbuddy-office (+16.93%) and LCB-V6 (+8.10%) — depth-from-compute rather than depth-from-params, same family idea as Inkling-2's looped MoE. No SWE-bench/Aider/BFCL published, so agent-loop suitability rests on TB2.1 + GAIA only — validate tool-calling on your own harness before piping it into an agent. The 9B/512K/15-GiB-at-256K envelope is the real selling point for local long-context agent work.

## See also

- [[welcome]]
- Source: https://huggingface.co/sensenova/SenseNova-Loop-9B
- Preview: https://huggingface.co/sensenova/SenseNova-Loop-9B-Preview
