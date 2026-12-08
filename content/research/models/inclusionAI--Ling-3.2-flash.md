---
title: "inclusionAI Ling-3.2-flash"
org: inclusionAI
model_id: inclusionAI/Ling-3.2-flash
date: 2026-12-09
tags:
  - huggingface
  - coding
  - agentic
  - instruct
  - moe
  - hybrid-linear
  - multimodal
  - thinking
  - tool-calling
  - long-context
downloads: 697
likes: 72
license: mit
pipeline: image-text-to-text
source: https://huggingface.co/inclusionAI/Ling-3.2-flash
params: 25B active (560B total)
context: 1048576
architecture: "hybrid-linear moe (63 KDA + 9 Gated MLA, 7 to 1)"
---

# inclusionAI Ling-3.2-flash

**One-line:** inclusionAI's 560B/25B native-multimodal MoE follow-up to Ling-3.1-flash — DeepSWE 72.1 with 1M context, positioned for multi-step codebase engineering. 🔬 VL (image-text-to-text) included per VL-with-coding-evals precedent.

> Release date: repo `createdAt` 2026-12-07T02:55Z (41h before this run's 2026-12-08T20Z slot — included via soft boundary: established lab + weights live day one + published agentic evals, DeepSeek-0731 precedent). MIT, not gated. FP8-native checkpoint from the origin lab (54 safetensors, no BF16 sibling — storage dtype per FP8 exception, not a quant re-release).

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
| DeepSWE | *72.1* | *lab* |
| Terminal-Bench-Science 0.1 | *19.1* | *lab* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | — |
| τ-Bench | — | — |
| ToolACE | — | — |
| GAIA | — | — |
| AA-Briefcase v1.1 (Elo) | *1534* | *lab* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | — |
| GPQA Diamond | — | — |
| MATH | — | — |
| AIME 2025 | — | — |
| AA Intelligence Index v5.0.2 | *33* | *lab (citing Artificial Analysis)* |
| GDP.pdf all-pass | *24.8* | *lab* |
| OmniDocBench 1.5 | *92.1* | *lab* |

## Efficiency

- **Active params:** 25B (560B total + MTP weights included)
- **Context length:** 1048576 tokens (YaRN-extended; 262144 native)
- **VRAM (fp16 rough):** ~1120 GB (FP8-native checkpoint — needs 8x141GB-class GPUs per SGLang recipe, or 4x Blackwell B300/GB300)

## What makes it notable

Successor to Ling-3.1-flash with a large DeepSWE jump (59.7 → 72.1) and 4x Terminal-Bench-Science gain (4.3 → 19.1). Same 560B/25B hybrid-linear envelope as the Ling-3.x flash line, still MIT. Caveat: all numbers above are lab-reported from the model card (benchmark comparison charts are images); no independent AA/Aider/LiveCodeBench rows yet. Custom `bailing_moe_v3_vl` code (`trust_remote_code`) and FP8 storage mean stock-transformers/vLLM loads need the SGLang cookbook path.

## See also

- [[welcome]]
- Source: https://huggingface.co/inclusionAI/Ling-3.2-flash
