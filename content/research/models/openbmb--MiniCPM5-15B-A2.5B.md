---
title: "openbmb/MiniCPM5-15B-A2.5B"
org: openbmb
model_id: openbmb/MiniCPM5-15B-A2.5B
date: 2026-12-05
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - moe
  - tool-calling
  - on-device
  - long-context
downloads: 15
likes: 652
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B
params: 2.5B active (15B total)
context: 524288
architecture: moe (custom minicpm5_moe, needs transformers 5.2 plus)
---

# openbmb/MiniCPM5-15B-A2.5B

**One-line:** OpenBMB's on-device agent MoE — 15B-A2.5B claiming SWE-V 68.4 and LCB-v6 82.1 with Codex/Claude Code harness support at 52 tok/s on a phone. ⚠ *only 15 HF downloads vs 652 likes — numbers below are lab-reported card SVGs unless marked AA.*

> Surfaced via `author=openbmb` sweep + unfiltered trendingScore (the pipeline-filtered streams never see it at 15 downloads). Created 2026-11-18, card/benchmarks refreshed 2026-12-03 — treated as eval-publication event (Nanbeige4.2-3B precedent). Custom `model_type: minicpm5_moe` (`MiniCPM5MoEForCausalLM`) — stock transformers will NOT load it; card states MiniCPM5 support lands in Transformers 5.2, otherwise use the GGUF/MLX siblings.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | — |
| HumanEval+ | — | — |
| MBPP | — | — |
| LiveCodeBench v6 | *82.1* | *lab (card SVG; vs Qwen3.6-35B-A3B 73.0)* |
| LCB-Pro 25Q2 (Easy / Medium) | *90.7 / 43.9* | *lab* |
| Aider polyglot | — | — |
| SWE-bench Verified | *68.4* | *lab (card SVG; vs Qwen3.6-35B-A3B 67.8)* |
| SWE-bench Multilingual | — | — |
| SWE-bench Pro Verified | *52.2* | *lab (card SVG)* |
| NL2Repo | *27.3* | *lab* |
| SciCode (wbg) | *43.5* | *lab* |
| Terminal-Bench 2.1 | *50.2* | *lab (card SVG) — ⚠ AA's newer TB4.0/4.1 runs score 0.0 (different harness version, BenchLeader via AA)* |
| FrontierCode-AA 2.0 | 2.8 | Artificial Analysis via BenchLeader (independent; lab publishes no value) |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL v4 | *65.1* | *lab (card SVG; vs Qwen3.6-35B-A3B 64.4)* |
| τ³-Bench Banking / Telecom / Airline / Retail | *27.6 / 96.9 / 86.0 / 81.6* | *lab* |
| ToolACE | — | — |
| GAIA | — | — |
| AutomationBench | 28.1 | Artificial Analysis via BenchLeader (independent; lab card SVG shows 26.2 on v1.0.6) |
| Claw-Gym | *73.2* | *lab* |
| QwenClaw | *52.0* | *lab* |
| AA-Briefcase v1.1 | 792 | Artificial Analysis via BenchLeader (independent) |
| GDPval-AA v2.1 | *36.7* | *lab (AA GDP.pdf is a different test at 4.4)* |
| AA Intelligence Index | 10.8 | Artificial Analysis via BenchLeader (independent; lab claims 11 — matches) |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU-Pro | *83.5* | *lab* |
| MMLU-Redux | *92.5* | *lab* |
| GPQA Diamond | *84.4* | *lab* |
| AIME 2025 / 2026 | *97.3 / 95.8* | *lab* |
| HMMT Feb / Nov 2026 | *90.0 / 94.8* | *lab* |
| IMO-Answer / IMO-Proof | *88.2 / 64.1* | *lab (CMO 2026 official gold, 123/126)* |
| HLE-Diamond | 8.2 | Artificial Analysis via BenchLeader (independent; lab SVG 8.0 — matches) |
| IFBench / Multi-IF / MultiChallenge | *64.3 / 80.7 / 53.5* | *lab* |
| LongBench v2 128K / GraphWalks 128K / AA-LCR | *51.1 / 92.3 / 76.0* | *lab* |

## Efficiency

- **Active params:** 2.5B (15B total MoE; 28 layers, GQA 32Q/2KV)
- **Context length:** 524288 tokens
- **VRAM (fp16 rough):** ~30 GB BF16 (6 shards); ~3 GB memory footprint claimed on iPhone 18 Pro Max at 30 tok/s via LES 1.0 prefetch-routing (52 tok/s unconstrained)

## What makes it notable

Top-performer-under-20B positioning with an unusual density story: lab table puts it ahead of Qwen3.6-35B-A3B on average (64.4) at less than half the total params, with IMO/CMO gold-level math backing the reasoning claims. Directly relevant to local agent loops: compatible with Codex, Claude Code, DeepSeek harness and WorkBuddy per the card, plus a personal-benchmark report of ~60 tok/s Q4-K-M on 24GB VRAM. Independent AA replication confirms the composite (Index 10.8 ≈ claimed 11) and knowledge rows, but AA's current-gen agentic harnesses (TB4.x 0.0, FrontierCode 2.8) are far harsher than the lab's TB2.1 50.2 — treat the coding-agent numbers as provisional until a third party replicates SWE-V/LCB. SFT/Base/Midtrain/GGUF/MLX/GPTQ/DSPark siblings all ship under the same org.

## See also

- [[welcome]]
- Source: https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B
- Demo: https://huggingface.co/spaces/openbmb/MiniCPM5-15B-A2.5B-Demo
