---
title: "Thinking Machines TML-d24-varloop-research"
org: thinkingmachines
model_id: thinkingmachines/TML-d24-varloop-research
date: 2026-11-29
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - moe
  - vl
  - instruct
  - long-context
  - research
downloads: 5594
likes: 218
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/thinkingmachines/TML-d24-varloop-research
params: 3.4B active (26.4B total)
context: 1000000
architecture: "moe (looped variable 1-5 passes; custom inkling2 code; VL-native)"
---

# Thinking Machines TML-d24-varloop-research

**One-line:** Thinking Machines' variable-loop research sibling of Inkling-2-Mini (3.4B active / 26.4B total, 1M context, Apache-2.0) — *SWE-bench Verified 78.7, SWE-Pro v2 Hard 78.9, DeepSWE 47.4 at 3 passes* (all lab-reported); the loop-scaling curve (SWE-V 56.3 at 1 pass → 79.6 at 5) is the research contribution.

> Released 2026-11-20 per the card (repo created 11-18, card finalized ~11-24). `pipeline_tag: image-text-to-text`, so VL — included per the VL-with-coding-evals rule. Apache-2.0, not gated. Shares pretraining + first midtraining stage with Inkling-2-Mini, then midtrained with 1–5 loop passes (1:2:6:2:1 sampling) and post-trained at 3 passes — headline numbers below are the 3-pass column unless noted. All numbers *lab-reported* (card eval table; no independent verification yet).

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | — | not published |
| Aider polyglot | — | not published |
| SWE-bench Verified | *78.7* | *lab (bash only, 3 passes; 79.6 at 5 passes)* |
| SWE-bench Multilingual | *71.8* | *lab (bash only, 3 passes; 72.8 at 4 passes)* |
| SWE-bench Pro v2 (Hard) | *78.9* | *lab (mini-swe-agent v2.4.6, 3 passes)* |
| SWE-bench Multimodal v2 | *34.8* | *lab (mini-swe-agent vals, 3 passes)* |
| DeepSWE v1.1 | *47.4* | *lab (mini-swe-agent v2.4.6, 3 passes; 48.2 at 5 passes)* |
| PMPP-Hard (AUC, 0–10h) | *401.8* | *lab (pi v0.83.0, 3 passes; Inkling-2-Mini 455.8)* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |
| MCP Atlas (Public) | *79.4* | *lab (3 passes; Inkling-2-Mini 82.7)* |
| BrowseComp (no ctx mgmt) | *65.7* | *lab (3 passes; Inkling-2-Mini 76.0)* |
| DeepSearchQA (w/ compaction) | *78.9* | *lab (3 passes; Inkling-2-Mini 85.3)* |
| JobBench | *63.8* | *lab (3 passes; Inkling-2-Mini 49.6 — varloop leads here)* |
| EnterpriseOps-Gym | *36.6* | *lab (LangChain ReAct loop, 3 passes)* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| GPQA Diamond | *84.2* | *lab (3 passes; Inkling-2-Mini 86.6)* |
| HLE (text only) | *24.9* | *lab (3 passes)* |
| HLE-Diamond | *9.5* | *lab (3 passes)* |
| LongBench v2 | *66.5* | *lab (3 passes; Inkling-2-Mini 66.9)* |
| MMLU / MMLU-Pro | — | not published |
| MATH | — | not published (MathVision *86.6* at 3 passes) |
| AIME 2025 | — | not published (Apex 2025 *19.8* at 3 passes) |

## Efficiency

- **Active params:** 3.4B at 1 pass (~+1.0B effective per extra pass: 5.4B at 3, 7.4B at 5); 26.4B total
- **Context length:** 1000000 tokens
- **VRAM (fp16 rough):** ~20GB native checkpoint (expert layers NVFP4, last four MXFP8, rest BF16 — trained precision, no further quant needed); single 32GB-GPU machine per the card (RTX 5090 / DGX Spark / 32GB Mac)

## What makes it notable

Matches Inkling-2-Mini (SWE-V 79.2) at 3–5 passes while letting inference-time loop count trade compute for accuracy on one weight set — the 1-pass SWE-V collapse to 56.3 vs 5-pass 79.6 is the cleanest published loop-scaling curve on agentic coding to date. Practically it is Inkling-2-Mini-class performance (SWE-Pro-Hard 78.9 actually edges the Mini's 77.9) in a 20GB local checkpoint, but the card cautions against direct Mini comparisons since later training stages differ, and JobBench is the only suite where varloop clearly leads (63.8 vs 49.6).

## See also

- [[welcome]]
- Source: https://huggingface.co/thinkingmachines/TML-d24-varloop-research
