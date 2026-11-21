---
title: "Thinking Machines Inkling-2-Mini"
org: thinkingmachines
model_id: thinkingmachines/Inkling-2-Mini
date: 2026-11-22
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - moe
  - vl
  - instruct
  - long-context
downloads: 7944
likes: 2108
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/thinkingmachines/Inkling-2-Mini
params: 5.4B active / 26.4B total MoE (looped)
context: 1000000
architecture: moe (looped; custom `inkling2` — needs repo model code; VL-native)
---

# Thinking Machines Inkling-2-Mini

**One-line:** Thinking Machines' laptop-class looped MoE (5.4B active / 26.4B total, 1M context, Apache-2.0) — *SWE-bench Verified 79.2*, SWE-Pro v2 Hard 77.9, DeepSWE 48.2, TB2.1 71.6, all *lab-reported*; leads every open-weight model under 100B total params on the lab's coding/autoresearch suite.

> Released 2026-11-17 (HF repo; launch blog + HN week of 11-20). `pipeline_tag: image-text-to-text`, so VL — included per the VL-with-coding-evals rule. Apache-2.0, not gated. All numbers below are *lab-reported* (launch table + model card; no independent AA/BenchLM verification runs yet — BenchLM mirrors the lab rows only).

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | — | not published |
| Aider polyglot | — | not published |
| SWE-bench Verified | *79.2* | *lab (bash only)* |
| SWE-bench Multilingual | *73.7* | *lab (bash only)* |
| SWE-bench Pro v2 (Hard) | *77.9* | *lab (mini-swe-agent v2.4.6, 51-task Hard split)* |
| DeepSWE v1.1 | *48.2* | *lab (mini-swe-agent v2.4.6)* |
| Terminal-Bench 2.1 | *71.6* | *lab (pi v0.83.0 harness)* |
| Terminal-Bench 4.0 | *5.6* | *lab (mini-swe-agent v2.4.6)* |
| Vibe Code Bench v1.1 | *77.9* | *lab (openhands vals harness)* |
| FrontierCode v2.0 | *15.1* | *lab* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published (τ-family not in launch table) |
| ToolACE | — | not published |
| GAIA | — | not published |
| MCP Atlas (Public) | *82.7* | *lab* |
| BrowseComp (w/ compaction) | *79.0* | *lab* |
| DeepSearchQA (w/ compaction) | *85.3* | *lab* |
| PMPP-Hard (AUC, 0–10h) | *455.82* | *lab (pi v0.83.0)* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — / — | not published in launch table |
| GPQA Diamond | — | not published in launch table (see HLE below) |
| HLE-Diamond | *15.2* | *lab* |
| ARC-AGI (v1 / v2) | *84.5 / 49.3* | *lab* |
| LongBench v2 | *66.9* | *lab* |
| Vals Index (v2.2) | *46.5* | *lab* |
| AA Index (v5.0) | *20.1* | *lab card row* |

## Efficiency

- **Active params:** 5.4B active / 26.4B total (looped MoE — variable loop count trades latency for reasoning; no-CoT time horizon grows 16s at 1 pass → 37s at 3 passes)
- **Context length:** 1,000,000 tokens
- **VRAM (fp16 rough):** ~53 GB full precision — lab positions it as laptop-runnable, which implies a quant (unsloth GGUF published day one); plan Q4+ for local runs

## What makes it notable

Second-gen Inkling distilled to laptop scale: same looped architecture as Inkling-2-Small (594B/17B) at ~1/22nd the total params, yet within a few points of it on SWE-Pro Hard (77.9 vs 86.3) and ahead of Qwen3.8-27B on SWE-Verified (79.2 vs 77.8, *lab-reported*). The honest caveat is in the lab's own table: knowledge scores (AA-Omniscience −8.6, HLE-Diamond 15.2) trail size-matched dense models, and the model is explicitly positioned as closing that gap with search/tools rather than weights. For agent loops with a search/browser harness it is the strongest sub-30B open option on paper; without tool access, prefer a denser model.

## See also

- [[welcome]]
- Source: https://huggingface.co/thinkingmachines/Inkling-2-Mini
- Launch post: https://thinkingmachines.ai/news/inkling-2-mini/
- Sibling: [[thinkingmachines--Inkling-2-Small]] (594B flagship, same family)
