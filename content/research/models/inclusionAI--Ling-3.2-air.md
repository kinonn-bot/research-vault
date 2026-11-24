---
title: "inclusionAI Ling-3.2-air"
org: inclusionAI
model_id: inclusionAI/Ling-3.2-air
date: 2026-11-25
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - moe
  - hybrid-linear
  - multimodal
  - thinking
  - tool-calling
  - long-context
downloads: 733
likes: 173
license: mit
pipeline: multimodal
source: https://huggingface.co/inclusionAI/Ling-3.2-air
params: 124B total / 5.5B active
context: 262144
architecture: hybrid-linear moe (VL-native)
---

# inclusionAI Ling-3.2-air

**One-line:** inclusionAI's 124B/5.5B hybrid-linear MoE follow-up to Ling-3.0-flash-VL (MIT, VL-native, 256K) — workflow-automation specialist; ⚠ lab-reported agentic numbers only, no classic coding evals published.

> Release 2026-11-23/24 (weights uploaded 11-23 07:25Z, card finalized 11-23, config fix 11-24 08:31Z). MIT license, API `pipeline_tag` unset, not gated. 13 FP8-native safetensors; custom `bailing_moe_v3_vl` code (`--trust-remote-code`). All numbers below are lab-reported — no independent source yet.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | — | not published |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published |
| SWE-bench Multilingual | — | not published |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |
| Terminal-Bench 4.0 | *27%* | *lab-reported* |
| AA Intelligence Index v5.0.1 | *23* | *lab-reported* |
| AA-Briefcase v1.1 (Elo) | *1340* | *lab-reported* |
| AutomationBench-AA | *61%* | *lab-reported* |
| GDP.pdf all-pass | *16%* | *lab-reported* |
| Harvey LAB-AA v1.1 | *87.7%* | *lab-reported* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | not published |
| GPQA Diamond | — | not published |
| MATH | — | not published |
| AIME 2025 | — | not published |

## Efficiency

- **Active params:** 5.5B (124B total; 512 routed experts, 8 active + 1 shared; 35 KDA + 7 gated MLA layers)
- **Context length:** 262,144 tokens (recommended recipe)
- **VRAM (fp16 rough):** ~248 GB BF16-equivalent; ~124 GB as shipped (FP8-native) — vendor recipe is 4x141GB GPUs (H20/H200) or 4-GPU Blackwell

## What makes it notable

Shares the native multimodal architecture of Ling-3.0-flash-VL (image + video input, thinking mode, ling3 tool-call parser, day-0 SGLang image with MTP speculative decoding). Positioned for workflow automation and professional-document reasoning rather than raw codegen: AA-Briefcase Elo up 353 points over its predecessor and AutomationBench-AA up from 15.7% to 61%. Against coding-agent peers it is unevaluable today — no SWE-bench, LiveCodeBench, or BFCL numbers exist. Re-check in a week for independent (AA/BenchLM) coverage before routing agent loops through it.

## See also

- [[welcome]]
- Source: https://huggingface.co/inclusionAI/Ling-3.2-air
