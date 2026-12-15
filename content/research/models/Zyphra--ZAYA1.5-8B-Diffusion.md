---
title: "Zyphra ZAYA1.5-8B-Diffusion"
org: Zyphra
model_id: Zyphra/ZAYA1.5-8B-Diffusion
date: 2026-12-16
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - moe
  - diffusion
  - tool-calling
  - reasoning
downloads: 2530
likes: 212
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion
params: 1.3B active (8.8B total + 0.67B draft heads)
context: 131072
architecture: diffusion-moe hybrid
---

# Zyphra ZAYA1.5-8B-Diffusion

**One-line:** Self-speculative diffusion LM (1.3B active) that verifies 7 drafted tokens per pass for ~2x decode speedup — SWE-bench Verified 61.1, SWE-Pro v2 58.3, Terminal-Bench 2.1 27.7, level with 24–33B models at a third of the size.

> All numbers lab-reported (card table, Hermes/Pi/Terminus-2 harnesses, temp 0.6 top-p 0.95 thinking forced on). LiveCodeBench v6 77.3 is a 100-prompt subset, not the full set — not comparable to full-LCB numbers. Technical report to follow.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench v6 | 77.3 (100-prompt subset) | lab |
| Aider polyglot | — | not published |
| SWE-bench Verified | 61.1 | lab (Hermes harness) |
| SWE-bench Pro v2 | 58.3 | lab (Pi harness) |
| SWE-bench Multilingual | — | not published |
| Terminal-Bench 2.1 | 27.7 | lab (Terminus-2) |
| WorkBuddy Coding | 54.6 | lab |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |
| Workspace-Bench Lite | 33.2 | lab (rubric pass rate) |
| JobBench Easy | 33.5 | lab |
| IFBench (prompt-level strict) | 68.5 | lab |
| Tool-use support | OpenAI-format tool calls via `zaya` parser, hybrid thinking | card |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | not published |
| GPQA Diamond | — | not published |
| MATH | — | not published |
| AIME 2025 | — | not published |

## Efficiency

- **Active params:** 1.3B (8.8B total + 0.67B diffusion draft heads; 9.5B checkpoint)
- **Context length:** 131,072 tokens
- **VRAM (fp16 rough):** ~19 GB BF16; FP8 measured on B200 (decode-only); GGUF siblings for local runs
- **Runtime:** ⚠ custom decoding — needs `vllm/vllm-openai:zaya` image with `--speculative-config`; stock transformers loads as `ZayaForCausalLM` but decodes autoregressively (no speedup)

## What makes it notable

First diffusion LM in the tracker with genuine agent-loop numbers rather than perplexity charts: SWE-V 61.1 beats Ling-3.0-Tiny, Qwen3.5-4B and LFM2.5-24B-A2B on the lab's shared harness, and the 2.1x self-speculative speedup directly cuts agent wall-clock time. Weak spot is long-context reasoning (AA-LCR 57.7, trails smaller models). For local runs the GGUF path is the practical one — the fast path requires the vendor vLLM image on Blackwell/H200/DGX Spark/MI355X.

## See also

- [[welcome]]
- Source: https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion
- Prompt packet: https://huggingface.co/datasets/Zyphra/prompt-packet
