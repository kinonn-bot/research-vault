---
title: "Perplexity Hydra 1 Flash"
org: perplexity-ai
model_id: perplexity-ai/hydra-1-flash
date: 2026-12-26
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - moe
  - reinforcement-learning
  - deep-research
  - multi-agent
downloads: 2815
likes: 387
license: mit
pipeline: text-generation
source: https://huggingface.co/perplexity-ai/hydra-1-flash
params: "8 active / 321B total (288 experts, FP8-GPTQ)"
context: "1048576 (1M)"
architecture: "moe (Glm5NextForConditionalGeneration), async-RL post-train of zai-org/GLM-5.3-Flash"
---

# Perplexity Hydra 1 Flash

**One-line:** Perplexity's first open-weight model (2026-12-15) — 321B MoE (8/288 active) async-RL post-train of GLM-5.3-Flash for single/multi-agent web research; +35pp over base on its WANDR harness (K=1→K=4: 65.5→80.6%), #1 open-weight on Vals Legal Research Bench v2. ⚠ large.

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

> *Lab/third-party reported (not SWE/BFCL-comparable): WANDR mean reward (K=1 vs GLM-5.3-Flash base) +35pp at matched effort; K=1→K=4 at high effort 65.5%→80.6% with modeled latency 97→69.3 min, low/medium/high scaling figure-only (wandr_scaling.png — text in card body only). Independent (Vals AI, external harness): Legal Research Bench v2 55.77% (#1 open-weight as of 2026-12-16; base 47.60%) · Finance Agent v2.1 63.52% (base 60.59%).*

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | — |
| GPQA Diamond | — | — |
| MATH | — | — |
| AIME 2025 | — | — |

## Efficiency

- **Active params:** 8 per token (total 321B MoE, 288 experts/layer; merged FP8-GPTQ weights)
- **Context length:** 1,048,576 tokens (1M)
- **VRAM (fp16 rough):** ~642 GB total weights at fp16; FP8-GPTQ ≈ 321 GB — server-class only

## What makes it notable

Perplexity's debut open-weight release: pure async-RL (rank-32 LoRA, CISPO, ~212B trained tokens over 12,000 sandboxes / 1,000 GB300s) on GLM-5.3-Flash to teach multi-agent web research — peers share weights, search + execute JS in a sandbox, and coordinate over a shared message board via the open Hydra Rust harness. The independent Vals AI numbers are the credible signal (Legal Research 55.77% vs base 47.60%, #1 open-weight); the WANDR scaling curve is lab-harness. This is a research-agent model, not a coding agent — no SWE/Aider/BFCL numbers exist. MIT, arXiv 2612.35149.

## See also

- [[welcome]]
- Source: https://huggingface.co/perplexity-ai/hydra-1-flash
