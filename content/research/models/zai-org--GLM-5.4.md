---
title: "Z.AI GLM-5.4"
org: zai-org
model_id: zai-org/GLM-5.4
date: 2026-12-24
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - moe
  - looped
  - multimodal
downloads: 328
likes: 438
license: other (GLM-5.4 License, permissive with $1B MaaS-revenue security-review clause)
pipeline: text-generation
source: https://huggingface.co/zai-org/GLM-5.4
params: "754B total MoE (256 routed experts, top-8; active count not published by lab)"
context: 1048576
architecture: "looped MoE (Loop Transformer, 28 shared layers run 2 iterations, sparse attention with index reuse)"
---

# Z.AI GLM-5.4

**One-line:** Z.AI's first Loop Transformer flagship (754B total, API 2026-11-23, weights 2026-12-23) — ⚠ large; no published SWE-bench Verified / Aider / BFCL numbers — ⚠ no published standard coding/agentic benchmarks, agent-loop suitability unknown on the lab's own tables (BenchLM carries third-party Terminal-Bench 4.1 and PostTrainBench rows).

> ⚠ All benchmark numbers below are **third-party / BenchLM-compiled** (benchmark-run rows, not lab-reported). The HF model card publishes **no benchmark table at all** — no SWE-bench, Aider, LiveCodeBench, BFCL, or τ-Bench numbers anywhere on the card, and no `.eval_results/` files in the repo. The lab blog (2026-11-23) likewise publishes no headline coding scores, only a 30B iso-parameter loop ablation chart (image-only). Do not read the `—` cells as zero — they are unpublished.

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
| PostTrainBench v1.2 | 32.1 | BenchLM (benchmark-run row) |
| OpenHarmony Bench v1.2 | 67.23 | BenchLM (benchmark-run row) |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |
| Terminal-Bench 4.1 | 44.20 | BenchLM (benchmark-run row) |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | not published |
| GPQA Diamond | — | not published |
| MATH | — | not published |
| AIME 2025 | — | not published |

## Efficiency

- **Active params:** not published by lab (MoE: 256 routed experts, top-8 per token, 1 shared expert; 754B total params)
- **Context length:** 1,048,576 tokens (config `max_position_embeddings`, text_config)
- **VRAM (fp16 rough):** ⚠ large — 754B total params; this repo is MXFP8 (780GB total file size), the `zai-org/GLM-5.4-BF16` sibling is 1.51TB. Not locally runnable on consumer hardware; datacenter serving only (vLLM/SGLang/TokenSpeed recipes published).

## What makes it notable

GLM-5.4 is Z.AI's first flagship on the Loop Transformer architecture: a 750B-scale GLM-5 base with 28 middle layers weight-shared and run for 2 iterations (gated progressive updates, hybrid global+sliding-window KV cache, sparse-attention index reuse), which the lab claims reaches intelligence comparable to 2T-3T parameter models with ~10% more training compute at iso-parameter scale on its 30B ablation. The open weights dropped 2026-12-23 11:21Z (repos staged privately since 2026-12-01; API launch was 2026-11-23) under the custom GLM-5.4 License — permissive for local/self-hosted use, with a security-review requirement only if the licensee's Model-as-a-Service revenue exceeds $1B in any 12 months. BenchLM's independent compilation puts it at Capability 65.7 (#41/227), Coding #35/190, Agentic #37/192, with Terminal-Bench 4.1 at 44.20% — respectable, but the absence of any published SWE-bench Verified / BFCL numbers means its agent-loop ranking rests entirely on third-party rows until the lab (or an independent harness) publishes standard coding evals. Sibling: `zai-org/GLM-5.4-BF16` is the same weights in BF16, not a separate release.

## See also

- [[welcome]]
- Source: https://huggingface.co/zai-org/GLM-5.4
