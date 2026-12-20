---
title: "nerkyor Qwen4-35B-A3B-Agentic387"
org: nerkyor
model_id: nerkyor/Qwen4-35B-A3B-Agentic387
date: 2026-12-21
tags:
  - huggingface
  - image-text-to-text
  - coding
  - agentic
  - instruct
  - moe
  - multimodal
  - reasoning
  - speculative-decoding
downloads: 10801
likes: 11
license: apache-2.0
pipeline: image-text-to-text
source: https://huggingface.co/nerkyor/Qwen4-35B-A3B-Agentic387
params: "3B active / 35B trunk (+20.5B PLE, 0.9B MTP, 0.5B vision; 56.9B stored)"
context: 1048576
architecture: "hybrid moe VL (GDN+QSA sparse MoE, PLE lookup, MTP head)"
---

# nerkyor Qwen4-35B-A3B-Agentic387

**One-line:** nerkyor post-train (STEP9) of Qwen/Qwen4-35B-A3B — LiveCodeBench 82/100 (100-problem subset) and GPQA-Diamond 88.9 on the vendor's 798-item seed-locked parity protocol, +2.6pp macro-mean over the official base; ships full BF16/FP8/INT8/NVFP4/GGUF/MLX matrix in one repo with built-in MTP draft heads.

> ⚠ All numbers are **vendor-reported** (single-author parity harness, `seed=20260519`, `reasoning_effort=xhigh`, 102.4K context / 94K generation cap). LCB here is a 100-problem subset scored by the vendor's `grade_v2` judge — not the official LiveCodeBench leaderboard number, and not comparable to full-set scores. No SWE-bench Verified, Aider, BFCL, or τ-Bench numbers published. Artificial Analysis / BenchLM: no entry (404 checked 2026-12-21). The card itself advises against using this sparse-MoE line as a primary heavy-coding model (use the dense 27B Coder390 instead).

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | *82.0 (100-problem subset)* | lab — 798-item parity protocol (official base 79.0 same protocol) |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published |
| SWE-bench Multilingual | — | not published |
| AIME (30-problem subset) | *28/30* | lab — parity protocol |

Quant-tier LCB (same protocol): Block128-FP8 80.0 · NVFP4-NInfer 76.0 · GGUF UD-IQ4_XS 78.0 · UD-Q5_K_XL 81.0 · INT8 W8A8 78.0.

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |

Positioning is agentic (SFT + RLOO rounds on Kimi-K3.1-Pro teacher trajectories, truncation-halving 11→6 caps), but no standard tool-use/agent suite is published — suitability for agent loops is unproven beyond the vendor's reasoning suites.

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU | *90.6 (500-problem subset)* | lab — parity protocol (base 88.8) |
| GPQA Diamond | *88.9 (198-problem)* | lab — parity protocol (base 85.9) |
| MATH | — | not published |
| AIME 2025 | — | not published (30-problem subset 28/30 above) |

798-item macro-mean 87.16% vs official base 84.55% (+2.61pp) — the "387" naming datum.

## Efficiency

- **Active params:** ~3B active compute / 35.0B trunk; 56.85B stored total (35.04B trunk + 20.48B static Layer-2 PLE table + 0.88B MTP head + 0.45B vision tower)
- **Context length:** 1,048,576 (vendor evals at 102.4K)
- **VRAM (fp16 rough):** BF16 repo 113.7GB (full precision, ~228GB fp16-equiv with PLE resident); practical tiers: GGUF UD-IQ4_XS 18.6 GiB GPU / UD-IQ3_XXS 14.1 GiB / NVFP4-NInfer 21.3 GiB (PLE-offload options documented)
- **Runtime:** single repo, six subdirs (BF16/FP8/INT8/NVFP4-NInfer/GGUF/MLX); GGUFs embed the MTP speculative head (`--spec-type draft-mtp`), MLX tiers offline-converted (vision unbenchmarked on Apple Silicon per card).

## What makes it notable

The most complete single-repo quant matrix in this run's window (lossless BF16 master + five deployment tiers, each parity-benchmarked at matched seed/context) on top of a genuinely new post-training run (350-sample five-gate SFT + short-horizon online RLOO; the card's failure log shows longer RL destroys the GDN recurrence state — a real architectural finding). Ranked on LCB only because SWE-V is unpublished; subset scores say "small gain over base", not "leaderboard-class". Use it as a well-packaged Qwen4-35B-A3B agent-ish variant; for heavy coding the vendor itself points to Coder390. Weights 2026-12-10, lm 2026-12-19 — Trending-window qualifier (dl 10,801).

## See also

- [[welcome]]
- [[Qwen--Qwen4-35B-A3B]]
- [[nerkyor--Qwen3.8-27B-Coder390-EfficientThink-Opus5.5-GPT6Astra-Grok4.7-DSV4Pro-K3-SFT-RLOO-MTP-DFlash2]]
- Source: https://huggingface.co/nerkyor/Qwen4-35B-A3B-Agentic387
