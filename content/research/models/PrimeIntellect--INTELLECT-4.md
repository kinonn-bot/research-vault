---
title: "PrimeIntellect INTELLECT-4"
org: PrimeIntellect
model_id: PrimeIntellect/INTELLECT-4
date: 2026-12-26
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - moe
  - reinforcement-learning
  - instruct
downloads: 3587
likes: 278
license: mit
pipeline: text-generation
source: https://huggingface.co/PrimeIntellect/INTELLECT-4
params: "13B active / 284B total"
context: "1048576 (1M)"
architecture: "moe (DeepseekV4ForCausalLM), RL post-train of DeepSeek-V4-Flash-Base"
---

# PrimeIntellect INTELLECT-4

**One-line:** Prime Intellect's agentic RL post-train of DeepSeek-V4-Flash-Base (284B total / 13B active, MIT) — DeepSWE 1.1 58.0 and Terminal-Bench 2.1 81.0 lab-reported with best-of-table AutomationBridge scores; no public SWE-bench Verified number. ⚠ large.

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

> *Lab-reported agentic scores (card): DeepSWE 1.1: 58.0 · Terminal-Bench 2.1: 81.0 · PI-AutomationBench 89.5 (best of table) · AutomationBench v1.0.6: 74.5 (best of table) · ProgramBench resolved 16.5 (best of table) · SWE-sweep 2.35 (best of table). Comparison columns on the card are unnamed in the extracted table; no SWE-bench Verified / Aider / BFCL numbers published.*

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | — |
| GPQA Diamond | — | — |
| MATH | — | — |
| AIME 2025 | — | — |

## Efficiency

- **Active params:** 13B (total 284B MoE, MXFP8 tagged)
- **Context length:** 1,048,576 tokens (1M, compressed RoPE)
- **VRAM (fp16 rough):** ~568 GB total weights — quant required locally

## What makes it notable

Prime Intellect (open RL collective) post-trains DeepSeek-V4-Flash-Base specifically for long-running agentic work (Prime-RL/Verifiers/Prime-Agent/RLM tags). On its own comparison table it trails the strongest column on DeepSWE 1.1 (58.0 vs 72.1) and Terminal-Bench 2.1 (81.0 vs 84.3) but leads the table on AutomationBench, PI-AutomationBench, ProgramBench and SWE-sweep — i.e. a workflow-automation strength profile rather than a pure SWE-bench one. MIT license, vLLM-native. The missing SWE-bench Verified number keeps it below the DeepSeek-V4.1-Flash incumbents for repo work until independently measured.

## See also

- [[welcome]]
- Source: https://huggingface.co/PrimeIntellect/INTELLECT-4
