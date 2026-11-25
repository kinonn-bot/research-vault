---
title: "KRAFTON Raon-1-mini"
org: KRAFTON
model_id: KRAFTON/Raon-1-mini
date: 2026-11-26
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - moe
  - tool-calling
  - hybrid-attention
  - long-context
  - from-scratch
  - korean
downloads: 264
likes: 110
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/KRAFTON/Raon-1-mini
params: 4.3B active (28.8B total)
context: 262144
architecture: "moe (hybrid Raon Delta Attention 3 : gated MLA 1, 25 layers, 128 experts 6 routed + 1 shared; custom model_type raon1_mini)"
---

# KRAFTON Raon-1-mini

**One-line:** GA release of KRAFTON's from-scratch 28.8B/4.3B hybrid MoE (Apache-2.0, 256K) — *SWE-bench Verified 71.0, LiveCodeBench v6 81.7, AIME 2026 96.7, BFCL v4 61.6* (all lab-reported); every headline number up vs the preview vaulted 2026-10-24.

> Repo created 2026-11-24 13:17Z — the dated GA of `KRAFTON/Raon-1-mini-preview` (created 2026-10-21): same 28.8B/4.3B envelope, improved post-training. Columns in the GA card table are [GA, preview, Qwen3.6-35B-A3B, Gemma-4-26B-A4B, Flint, Inkling-2-Mini, Qwen3.8-27B, Muse-Glimmer-class dense]. Not gated, `pipeline_tag=text-generation`, custom `raon1_mini` model type requires `--trust-remote-code`. All numbers lab-reported, mini-SWE-agent harness for SWE-V.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench v6 | *81.7* | *lab (preview 81.6; vs Qwen3.6-35B-A3B 81.2, Gemma-4 83.4)* |
| Aider polyglot | — | not published |
| SWE-bench Verified | *71.0* | *lab, mini-SWE-agent (preview 70.8; vs Qwen3.6-35B-A3B 63.2, Qwen3.8-27B 74.6)* |
| SWE-bench Multilingual | — | not published |
| SciCode | *41.3* | *lab (preview 38.7)* |
| Terminal-Bench Lite | *52.0* | *lab (preview 47.0; trails Qwen3.6-35B-A3B 63.3)* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL v4 Overall | *61.6* | *lab (preview 59.8; vs Qwen3.6-35B-A3B 64.7, Gemma-4 65.8)* |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |
| MultiChallenge | *64.9* | *lab (preview 59.0; leads compared MoE group)* |
| BrowseComp Plus | *55.9* | *lab (preview 55.7)* |
| AutomationBench | *39.9* | *lab — public split only, not the official set (preview 29.7)* |
| GDPVal | *72.3* | *lab judge score, not Elo (preview 66.0)* |
| GDP.pdf | *7.7* | *lab, AA text-only version (preview 5.8)* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU-Pro | *82.7* | *lab (preview 76.5)* |
| GPQA Diamond | *86.0* | *lab (preview 84.3)* |
| AIME 2026 | *96.7* | *lab (preview 93.3)* |
| HMMT Feb 2026 | *87.1* | *lab (preview 84.1)* |
| IFBench | *84.9* | *lab (preview 84.2)* |

## Efficiency

- **Active params:** 4.3B (28.8B total; 128 experts, 6 routed + 1 shared per token)
- **Context length:** 262,144 tokens
- **VRAM (fp16 rough):** ~58 GB BF16; MXFP4/NVFP4 quants ship alongside — NVFP4 fits a single RTX 5090 (32 GB); DFlash2 draft model for speculative decoding; shipped tool-calling configs for Hermes Agent, OpenCode, Pi

## What makes it notable

The rare preview→GA where the GA is measurably better almost everywhere: AIME +3.4pp, MMLU-Pro +6.2pp, GDPVal +6.3, AutomationBench-public +10.2pp, TB-Lite +5.0pp. Still trails Qwen3.6-35B-A3B on BFCL (61.6 vs 64.7) and TB-Lite, but leads the MoE peer group on MultiChallenge, BrowseComp Plus, GDPVal and IFBench. At 4.3B active with 256K context and first-party Hermes Agent tool-calling configs, it remains the smallest from-scratch (non-distilled) model with a published SWE-V above 70 — supersedes the preview note for deployment decisions.

## See also

- [[welcome]]
- Source: https://huggingface.co/KRAFTON/Raon-1-mini
- Preview note: KRAFTON--Raon-1-mini-preview.md (same folder)
