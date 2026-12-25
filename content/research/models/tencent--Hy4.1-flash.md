---
title: "Tencent Hy4.1-flash"
org: tencent
model_id: tencent/Hy4.1-flash
date: 2026-12-26
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - moe
  - multimodal
  - instruct
  - engram
downloads: 2967
likes: 345
license: tencent-hy-1.0
pipeline: image-text-to-text
source: https://huggingface.co/tencent/Hy4.1-flash
params: "12B active / 220B total (incl. 64B Engram)"
context: "1048576 (1M)"
architecture: "moe (HYV4FlashForConditionalGeneration, 42 layers, DFly2.1 drafter)"
---

# Tencent Hy4.1-flash

**One-line:** Hy4.1 flash (2026-12-22) — Hy4 flagship refresh, 220B MoE with only 12B active per token, repositioned for frontend development, computer use (OSWorld 2.1 74.9%) and everyday knowledge work via the WorkBuddy harness in the RL loop. ⚠ large (220B total; quant needed locally).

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

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | 91.6 / 73.9 *lab-reported, base model, 5-shot* | Tencent card |
| GPQA Diamond | — | — |
| MATH | — | — |
| AIME 2025 | — | — |

> *Lab-reported provenance: the card's only numeric table is base-model few-shot pretrain evals (Hy4.1 flash Base MBPP-plus 73.7); the instruct model publishes no SWE-bench/Aider/BFCL table — frontend/computer-use gains are stated qualitatively (OSWorld 2.1 74.9% in WorkBuddy, up 6.8pp vs Hy4 flash).*

## Efficiency

- **Active params:** 12B (total 220B incl. 64B Engram parameters; 42-layer backbone, 1 dense FFN + 41 MoE layers; DFly2.1 drafter 0.85B)
- **Context length:** 1,048,576 tokens (1M)
- **VRAM (fp16 rough):** ~440 GB for full weights (≈220B × 2B) — quant required locally; INT4 sibling (`Hy4.1-flash-INT4`) shipped same day

## What makes it notable

Successor to the vaulted `tencent/Hy4-flash` (Nov): same 12B-active MoE skeleton, now with Engram memory (64B) and a DFly2.1 speculative drafter sharing the target KV cache. The card pivots the pitch from raw evals to products — frontend generation (single prompt → working frontend, beats Hy4 on SVG/2D-animation/Code2Img), computer use in WorkBuddy (OSWorld 2.1 74.9%), and document/slide/spreadsheet work. Absent an instruct-side SWE/coding table this grades as an agent-frontend bet whose coding-loop suitability is unproven on public numbers. License: Tencent Hy License 1.0 (Apache-2.0-derived); §10 requires a separate MaaS license only above US$50M revenue / 100M MAU, internal use exempt — local/personal use qualifies.

## See also

- [[welcome]]
- Source: https://huggingface.co/tencent/Hy4.1-flash
