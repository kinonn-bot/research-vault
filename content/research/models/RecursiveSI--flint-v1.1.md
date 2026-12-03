---
title: "RecursiveSI/flint-v1.1"
org: RecursiveSI
model_id: RecursiveSI/flint-v1.1
date: 2026-12-04
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - moe
downloads: 693
likes: 124
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/RecursiveSI/flint-v1.1
params: 40B-A2.5B
context: 262144
architecture: moe
---

# RecursiveSI/flint-v1.1

**One-line:** Post-training update of Recursive's 40B-A2.5B coding-agent MoE — SWE-V 76.6 with near-zero tool-call errors across six agent harnesses.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | — |
| HumanEval+ | — | — |
| MBPP | — | — |
| LiveCodeBench | — | — |
| Aider polyglot | — | — |
| SWE-bench Verified | *76.6* | *lab (mini-swe-agent, mean pass@1 over 5)* |
| SWE-bench Multilingual | — | — |
| SWE-bench Pro v2 | *91.5* | *lab* |
| Terminal-Bench 2.1 | *64.5* | *lab (Terminus 2)* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | — |
| τ-Bench | — | — |
| ToolACE | — | — |
| GAIA | — | — |
| MCP-Atlas (filtered) | *66.8* | *lab (407/500 subset)* |
| WideSearch (Item F1) | *66.6* | *lab* |
| Tool-call errors | *≤0.4%* | *lab (6 harnesses, 200 tasks each: Pi, Mini-SWE-Agent, Claude Code, Cline, Codex)* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | — |
| GPQA Diamond | — | — |
| MATH | — | — |
| AIME 2025 | — | — |
| IFEval | *96.2* | *lab* |

## Efficiency

- **Active params:** 2.5B (39.8B total MoE, 256 routed experts × 6 active + shared)
- **Context length:** 262144 tokens
- **VRAM (fp16 rough):** ~80 GB (per card; 4-bit NVFP4 variant loses only ~1.2 pts)

## What makes it notable

Same pretrained base as Flint (2026-10-21) with a new post-training run aimed at cross-harness tool-use generalization rather than raw benchmark peaks. Stands out for tool-call reliability (≤0.4% unexecutable calls across harnesses including renamed-arg variants) and quantization robustness. No stock-transformers support yet — SGLang serving kit only, one B300/H200 per replica.

## See also

- [[welcome]]
- Source: https://huggingface.co/RecursiveSI/flint-v1.1
