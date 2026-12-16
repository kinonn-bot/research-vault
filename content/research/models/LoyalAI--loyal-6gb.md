---
title: "LoyalAI/loyal-6gb"
org: LoyalAI
model_id: LoyalAI/loyal-6gb
date: 2026-12-17
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - gguf
  - ternary
  - tool-use
  - first-checkpoint
downloads: 1856
likes: 249
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/LoyalAI/loyal-6gb
params: "26.9B ternary (27B class, Qwen3.8-27B base)"
context: "262144"
architecture: "dense ternary GGUF (rotated-basis -1/0/+1 weights, patched llama.cpp)"
---

# LoyalAI/loyal-6gb

**One-line:** First checkpoint of a 26.9B ternary (1.58-bit) model — 6.16 GB GGUF total — that claims to match/beat its full-precision Qwen3.8-27B base on BFCL v4 (75.0 vs 70.8) and τ³-Bench (84.2 vs 72.8) despite ~8.7x smaller weights.

> Release date: repo `createdAt` 2026-12-16T02:51Z (~20h before this run — inside the 36h New window; 1,856 downloads / 249 likes). `lastModified` 2026-12-16T02:56Z. Apache-2.0, not gated. ⚠ Inclusion rationale differs from the standard quant-repack skip: this is not a post-hoc GGUF conversion — it is a ternary-trained checkpoint (rotated-basis ±1/0 weights requiring a patched llama.cpp runtime in-repo) shipped as the lab's canonical artifact, with tool-use evals run on the ternary weights expanded to BF16, and "first checkpoint, still training" stated on the card. Included as New with the caveat flagged; if follow-ups regress to plain quants of the same base, skip those. All numbers below are lab-reported.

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

No coding benchmarks published on the card — position is assistant/tool-use, not code generation. Agent-loop suitability for coding is therefore unproven from this card alone.

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL v3 | *76.2 (base Qwen3.8-27B 71.2, Bonsai 2.5 27B 72.6)* | *lab* |
| BFCL v4 | *75.0 (base 70.8, Bonsai 72.6→67.2)* | *lab* |
| τ²-Bench | *82.4 (base 80.6, Bonsai 82.0)* | *lab* |
| τ³-Bench | *84.2 (base 72.8, Bonsai 73.9)* | *lab* |
| ToolACE | — | — |
| GAIA | — | — |

BFCL v4 detail (lab): Non-live AST 84.4, Live 78.2, Irrelevance detection 77.9, Multi-turn 53.0, Memory 69.3. Note the card's method line: τ²-Bench was run with ternary weights expanded to BF16 (presence penalty 1.5, temp 1.0) — the served ternary GGUF path is not independently re-measured in the card.

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | — |
| GPQA Diamond | — | — |
| MATH | — | — |
| AIME 2025 | — | — |
| IFEval | *91.8 (base 91.3)* | *lab* |
| IFBench | *75.9 (base 71.0)* | *lab* |

## Efficiency

- **Active params:** 26.9B (dense, ternary) — base `Qwen/Qwen3.8-27B`
- **Context length:** 262,144 tokens (full base window retained per card)
- **Storage / VRAM:** 6.16 GB single GGUF (vs 53.8 GB at 16-bit) — laptop-runnable; needs the in-repo patched llama.cpp (commit pinned in `runtime/llama-cpp-base-commit.txt` + `runtime/llama-cpp-explicit-post.patch`)

## What makes it notable

If the lab numbers hold on the actual ternary path, this is the first laptop-size checkpoint in its class to claim parity-or-better tool calling vs its own 16-bit base — BFCL v4 +4.2pp and τ³-Bench +11.4pp at 1/8.7 the bytes. The honesty markers are good (first checkpoint, still training; BF16-expansion caveat stated; full runtime patch shipped). What is missing for this tracker: any coding eval (SWE-bench/Aider/LiveCodeBench all `—`), independent verification, and stock-llama.cpp compatibility. Worth watching the next checkpoint; do not treat v1 tool numbers as coding-agent evidence yet.

## See also

- [[welcome]]
- [[Qwen--Qwen3.8-27B]]
- Source: https://huggingface.co/LoyalAI/loyal-6gb
