---
title: "InternScience Sage-A1.5-27B"
org: InternScience
model_id: InternScience/Sage-A1.5-27B
date: 2026-12-23
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - vlm
  - dense
  - tool-use
  - scientific-agents
downloads: 92
likes: 11
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/InternScience/Sage-A1.5-27B
params: "27B dense (text) + vision encoder (model-visual.safetensors); Qwen3_5ForConditionalGeneration"
context: 262144
architecture: dense
---

# InternScience Sage-A1.5-27B

**One-line:** Shanghai AI Lab's 27B dense scientific-agent model post-trained from Qwen3.8-27B — DeepSWE 61.1 (+18.9 vs its Qwen3.8-27B base), SWE-bench Multilingual 78.6, GAIA 93.2, all lab-reported; agentic orchestration with parallel subagents + opt-in Verification Mode. Weights 2026-12-22, caught by the org sweep (invisible to Stream A — top-100 newest text-gen only reaches back a few hours).

> ⚠ All numbers below are **lab-reported** (Agents-A1 evaluation framework, github.com/InternScience/Agents-A1). The card's comparison table mixes original-report scores for other models with same-protocol runs where missing. No independent evaluation as of 2026-12-23 (Artificial Analysis / BenchLM have no entry for a 16h-old model). SWE-bench Verified, HumanEval, LiveCodeBench, Aider, BFCL, τ-Bench and ToolACE are **not published** — the coding signal rests on SWE-bench Pro/Multilingual (mini-SWE-agent, temp 1.0, 200K context, auto-compaction) and DeepSWE.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | — | not published |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published |
| SWE-bench Pro | *62.9* | *lab (mini-SWE-agent, 200K ctx) — vs Qwen3.8-27B 61.7, Kimi-K3 63.3, GLM-5.3 64.6* |
| SWE-bench Multilingual | *78.6* | *lab (mini-SWE-agent, 200K ctx) — vs Qwen3.8-27B 73.8, GLM-5.3 81.3* |
| DeepSWE | *61.1* | *lab — vs Qwen3.8-27B 42.2 (+18.9), GLM-5.3 66.9, Kimi-K3 67.5, GPT-5.6-sol 72.7* |
| SciCode | *44.8* | *lab — vs Qwen3.8-27B 41.2, GLM-5.3 59.0* |
| MLE-Lite | *77.3* | *lab — ties GPT-5.6-sol 77.3 for first* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | *93.2* | *lab / original reports — vs Qwen3.8-27B 87.4, Kimi-K3 92.2, GLM-5.3 92.2, GPT-5.6-sol 88.3* |
| BrowseComp | *85.6* | *lab — vs Qwen3.8-27B 80.3, Kimi-K3 91.2* |
| ALE-CLI (Agents' Last Exam) | *26.2* | *lab — vs Qwen3.8-27B 16.0 (+10.2)* |
| IFBench | *73.5* | *lab* |
| AA-LCR | *83.2* | *lab* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | not published |
| GPQA Diamond | — | not published |
| MATH | — | not published |
| AIME 2025 | — | not published |
| HLE with tools | *60.5* | *lab — vs Qwen3.8-27B 34.3 (+26.2)* |
| FrontierScience-Olympiad | *80.0* | *lab* |
| FrontierScience-Research | *43.4* | *lab — vs Qwen3.8-27B 10.0* |
| CMT | *76.0* | *lab — vs Qwen3.8-27B 12.0* |
| MatTools | *59.1* | *lab — leads all six models* |

## Efficiency

- **Active params:** 27B dense (text tower) + vision encoder
- **Context length:** 262,144 tokens
- **VRAM (fp16 rough):** ~56 GB (27B x 2 bytes + vision tower); first-party GGUF quants same-day (F16/Q8_0/Q6_K/Q4_K_M), FP8 checkpoint also published

## What makes it notable

Post-trained from Qwen3.8-27B for long-horizon scientific research with tool use — agentic orchestration (parallel subagents, each with its own context) plus an opt-in Verification Mode that appends a self-review protocol to the system message. Outperforms its own base on 16 of 18 benchmarks, with the coding-relevant gains concentrated in DeepSWE (+18.9) and SWE-bench Multilingual (+4.8). Positioned as a comparable-scale rival to much larger models on scientific/agent tasks (leads the six-model table on MatTools and ties GPT-5.6-sol on MLE-Lite), but within the coding/agent tracker it lacks SWE-bench Verified/HumanEval/BFCL numbers, so agent-loop suitability for repo work rests on the SWE-Pro/DeepSWE rows alone — lab-reported, unverified independently.

## See also

- [[welcome]]
- Source: https://huggingface.co/InternScience/Sage-A1.5-27B
