---
title: "RadixArk DaisyRose-27B"
org: RadixArk
model_id: RadixArk/DaisyRose-27B
date: 2026-11-22
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - dense
  - vl
  - instruct
  - rl-post-train
downloads: 1375
likes: 260
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/RadixArk/DaisyRose-27B
params: 27B dense
context: 262144
architecture: dense (Qwen3.8-27B base, RL-only post-train; VL-native)
---

# RadixArk DaisyRose-27B

**One-line:** RadixArk's debut — RL-only (no SFT/distillation) post-train of Qwen3.8-27B on ~1,200 curated 1M-token long-horizon agent tasks — Terminal-Bench 4.1 12.0 (from 5.6), TB2.1 75.5, SWE-Pro v2 94.7, all *lab-reported*; drop-in 27B replacement for the base model.

> Released 2026-11-18 (HF repo; RadixArk blog radixark.com/blog/daisyrose-27b). `pipeline_tag: image-text-to-text`, so VL — included per the VL-with-coding-evals rule. Apache-2.0, not gated (`base_model_relation: finetune` is declared, but this is a novel RL recipe with a >5pp headline gap on TB4.1, so included per the novel-post-training rule). BF16 weights here; FP8/NVFP4/GGUF siblings + a DSpark speculative drafter (drafter = skip class, not tracked) shipped alongside. All numbers *lab-reported* (internal mini-swe-agent/Terminus harnesses, multi-rep averages).

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | — | not published |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published (lab uses SWE-Pro v2 harness instead) |
| SWE-bench Pro v2 | *94.7* | *lab (mini-swe-agent, 5 reps; base Qwen3.8-27B: 91.3)* |
| DeepSWE v1.1 | *46.2* | *lab (mini-swe-agent, 8 reps; base: 42.2)* |
| Terminal-Bench 2.1 | *75.5* | *lab (Terminus 2, 5 reps; base: 73.0)* |
| Terminal-Bench 4.1 | *12.0* | *lab (mini-swe-agent + summarization, 8 reps; base: 5.6)* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |
| IFBench | *82.4* | *lab (prompt-level loose accuracy; base: 79.5)* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — / — | not published |
| GPQA Diamond | *90.7* | *lab (8 reps; base: 89.2)* |
| HLE (text only) | *34.3* | *lab (GPT-6 Luna grader, no tools; base: 33.9)* |

## Efficiency

- **Active params:** 27B dense (keeps base architecture, tokenizer, chat template — drop-in replacement)
- **Context length:** 262,144 tokens (256K; trained on sessions up to 1M tokens)
- **VRAM (fp16 rough):** ~54 GB — single 80GB card or 2×48GB; FP8/NVFP4 siblings cut it to ~27–30 GB

## What makes it notable

A first-model lab beating its 27B base on every reported coding axis with RL alone (18 days on 144 H200s, no SFT) is a credible post-training signal: TB4.1 more than doubles (5.6 → 12.0) and SWE-Pro v2 hits 94.7, within striking distance of Inkling 2 Small's 97.7 at ~1/22nd the total params. Absolute ceiling still trails the big MoEs (DeepSWE 46.2 vs Inkling-2-Small 72.1), so position it as the best local-runnable Qwen3.8-27B upgrade for agent loops, not a frontier challenger. Watch RadixArk — labs whose debut is an RL recipe on someone else's base sometimes ship the from-scratch model next.

## See also

- [[welcome]]
- Source: https://huggingface.co/RadixArk/DaisyRose-27B
- Blog: https://www.radixark.com/blog/daisyrose-27b
