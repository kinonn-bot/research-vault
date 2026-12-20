---
title: "GeneralReasoning Relic-Y2K-20B-Chat"
org: GeneralReasoning
model_id: GeneralReasoning/Relic-Y2K-20B-Chat
date: 2026-12-21
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - dense
  - point-in-time
  - historical
downloads: 1697
likes: 291
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat
params: "20B dense"
context: 131072
architecture: dense
---

# GeneralReasoning Relic-Y2K-20B-Chat

**One-line:** First point-in-time open model — 20B dense trained only on pre-2000 text (1T tokens) with 1999-configured sandbox agentic traces; a forecasting-research instrument, not a modern coding model (HumanEvalY2K 20.6, MBPPY2K 31.2 on its own in-era harness).

> ⚠ All post-training numbers are **lab-reported** on General Reasoning's own harness ("Because the harness, prompts and graders are ours, these scores are not comparable with published figures" — card). No SWE-bench / Aider / BFCL / τ-Bench numbers published. Artificial Analysis / BenchLM: no entry (404 checked 2026-12-21). Knowledge cutoff 31 Dec 1999 by design — no post-1999 libraries, APIs, or ecosystem knowledge.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | 6.7 (Base) | lab — card suite (published figures for Llama cols) |
| HumanEval+ | — | not published |
| MBPP | 18.6 (Base) | lab — card suite |
| HumanEvalY2K | 20.6 | lab (Chat; own in-era harness) |
| MBPPY2K | 31.2 | lab (Chat; own in-era harness) |
| LiveCodeBench | — | not published |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published |
| SWE-bench Multilingual | — | not published |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |
| 1999-environment agent suite | see note | lab — card "1999 environments" table (custom; scores not comparable to standard suites) |

Tool support: ChatML template with Qwen-style tool calling (tools listed in system turn), `<think>` reasoning blocks; vLLM reasoning parser supported. Mid-training includes 6.2B tokens of agentic traces from modern models solving pre-2000 maths/coding tasks (real pre-2000 OSS commits) in 1999-configured sandboxes, leakage-filtered.

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU | 57.6 (Chat) / 54.5 (Base) | lab |
| GPQA Diamond | — | not published |
| MATH | 48.2 (Chat) / 21.2 (Base) | lab |
| AIME 2025 | — | not published |
| GSM8K | 79.2 (Chat) / 57.1 (Base) | lab |
| IFBench | 20.1 | lab |

## Efficiency

- **Active params:** 20B dense (all active)
- **Context length:** 131,072 tokens
- **VRAM (fp16 rough):** ~40 GB BF16 — quant needed for 24GB cards
- **Architecture:** 50 layers, every 5th global attention + 4 sliding-window (1024) layers, 64Q/8KV GQA, head_dim 128, vocab 131,072, bf16. Custom `relic` code (trust_remote_code family); no standard fast-path guarantee.

## What makes it notable

A genuine from-scratch research release (1T pre-2000 tokens + 28.2B mid-training + RL across 74 environments incl. Perl 5.005/C/Pascal code ported to 1999) whose value is methodological — verifiable forecasting against known history (Y2KBench, ForecastY2K) — not capability. On its own in-era coding rows it trails even Llama 3.1 8B Instruct (HumanEvalY2K 20.6 vs 31.3), and by construction it cannot idiomatic post-1999 code. Track it as an ecosystem first (point-in-time models), not as an agent-loop candidate. Weights 2026-12-17; Trending-window qualifier (dl 1,697, lm in 7d).

## See also

- [[welcome]]
- Source: https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat
- Announcement: https://gr.inc/releases/relic
