---
title: "Meta Muse Glimmer 1.5-30B"
org: meta-models
model_id: meta-models/Muse-Glimmer-1.5-30B
date: 2026-12-20
tags:
  - huggingface
  - image-text-to-text
  - coding
  - agentic
  - vision-language
  - dense
  - local
downloads: 4645
likes: 700
license: apache-2.0
pipeline: image-text-to-text
source: https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
params: "29.6B dense (incl. ~1.8B perception encoder)"
context: 1048576
architecture: dense
---

# Meta Muse Glimmer 1.5-30B

**One-line:** *29.6B dense VL refresh of Muse Glimmer 1.0 (Meta Superintelligence Labs, Apache-2.0) — DeepSWE v1.1 74.1, Terminal-Bench 4.1 (AA) 34.9, FrontierCode-AA 2.0 26.2, AA Intelligence Index 34, all lab/AA-as-published-on-card; 1M+ context, quantization-aware distillation for local deployment.*

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | — | not published |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published (card uses DeepSWE + TB + FrontierCode-AA) |
| SWE-bench Multilingual | — | not published |
| DeepSWE v1.1 | 74.1 | lab (mini_swe_agent_v2 harness) |
| Terminal-Bench 4.1 | 34.9 | Artificial Analysis via card |
| FrontierCode-AA 2.0 | 26.2 | Artificial Analysis via card |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | *84.0 (Omnilingual GAIA en)* | *lab* |
| AutomationBench | *65.0* | *Artificial Analysis via card* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | not published |
| GPQA Diamond | — | not published |
| MATH | — | not published |
| AIME 2025 | — | not published |
| HLE Diamond | *24.7* | *Artificial Analysis via card* |

*AA-sourced rows are as republished on the model card (AA Intelligence Index v5.0.2: Glimmer 1.5 = 34 vs Glimmer 1.0 = 6, Inkling-2-Mini = 20, Qwen4-35B-A3B = 25). DeepSWE is lab-reported.*

## Efficiency

- **Active params:** 29.6B dense
- **Context length:** 1M+ tokens
- **VRAM (fp16 rough):** ~59 GB; QAD variants target consumer hardware

## What makes it notable

Glimmer 1.5 is the first substantive Ultralytics-free Meta Superintelligence Labs open drop at 30B dense: same size as Glimmer 1.0 but a step-change in agentic coding (DeepSWE 74.1 vs Inkling-2-Mini 48.2 and Qwen4-35B-A3B 63.0 on Meta's own table) and the top Terminal-Bench 4.1 (AA) score in its comparison set. Watch the custom-architecture cost: `muse_glimmer` / `MuseGlimmerForConditionalGeneration` is not stock Transformers — upstream engine support was still pending at launch per the card's getting-started note, so local agent use needs the Meta guide / fork, unlike the Qwen4 sibling. VL by pipeline tag; included here because it publishes DeepSWE/TB/FrontierCode agentic-coding evals.

## See also

- [[welcome]]
- Source: https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
