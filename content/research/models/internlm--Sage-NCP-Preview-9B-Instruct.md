---
title: "InternLM Sage-NCP-Preview-9B-Instruct"
org: internlm
model_id: internlm/Sage-NCP-Preview-9B-Instruct
date: 2026-12-25
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - dense
  - instruct
  - tool-calling
  - long-context
downloads: 79
likes: 0
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/internlm/Sage-NCP-Preview-9B-Instruct
params: "8.9B dense"
context: 262144
architecture: dense
---

# InternLM Sage-NCP-Preview-9B-Instruct

**One-line:** internlm's 8.9B dense Next Concept Prediction (NCP) preview — predicts the next 4-token concept to guide generation, 262K context, BFCL v4 66.29 and LiveCodeBench v6 66.07 (lab-reported, thinking enabled); caught by the org sweep (invisible to Stream A — top-100 newest text-gen only reaches back a few hours). Repo created 2026-12-23, 24.8h before this run.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | 85.98 | lab |
| MBPP | 79.20 | lab |
| MBPP+ | 70.90 | lab |
| LiveCodeBench | 66.07 (v6) | lab |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published |
| SWE-bench Multilingual | — | not published |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | 66.29 (v4) | lab |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | 85.59 / 75.20 | lab |
| GPQA Diamond | — | not published |
| MATH | 96.60 (MATH-500) | lab |
| AIME 2025 | 72.60 (avg@32) | lab |

## Efficiency

- **Active params:** 8.9B dense (total 8.9B)
- **Context length:** 262144 tokens
- **VRAM (fp16 rough):** ~18 GB

## What makes it notable

*italics note: all benchmark numbers above are lab-reported (internlm model card, thinking enabled; code preset temp 0.6/top_p 0.95). No independent third-party evaluation found as of 2026-12-25.*

A weighted merge of four SFT checkpoints on the novel NCP architecture: an encoder pools tokens 1-4 into a concept, a 16-layer predictor estimates the concept for tokens 5-8, and an 8-layer decoder generates those tokens guided by the prediction — the predictor processes 75% fewer positions at 4K prompt length. Stacked as 3x Gated DeltaNet + 1x MLA per 4-layer group (8 encoder + 16 predictor + 8 decoder layers), 32 codebooks x 128 vectors, YaRN 32x from 8,192 to 262,144 tokens. Code mean 67.38 across 8 tasks ties Qwen3.5-9B (67.35) and BFCL v4 66.29 edges Qwen3.5-9B's 66.10, but knowledge lags (MMLU 85.59 vs 90.00) and no SWE-bench number is published — agent-loop suitability rests on the BFCL v4 result alone until independent reproduction. Custom architecture (`SageNCPForCausalLM`, `trust_remote_code`, reference implementation recomputes the full prefix with `use_cache=False` per the card) — needs the repo's model code; no llama.cpp support advertised. Family: Base / Instruct / Agent / Blender previews, all created 2026-12-23.

## See also

- [[welcome]]
- Source: https://huggingface.co/internlm/Sage-NCP-Preview-9B-Instruct
