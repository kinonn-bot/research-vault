---
title: "Sarvam-105B-1711"
org: sarvamai
model_id: sarvamai/sarvam-105b-1711-bf16
date: 2026-12-01
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - moe
  - mla
  - tool-calling
  - custom-architecture
downloads: 1257
likes: 18
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/sarvamai/sarvam-105b-1711-bf16
params: 10.3B active (105B total)
context: 163840
architecture: "moe (SarvamMLAForCausalLM, custom code - needs trust-remote-code)"
---

# Sarvam-105B-1711

**One-line:** Sarvam AI's agentic post-train of its own Sarvam-105B MoE (10.3B active / 105B total, 164K, Apache-2.0) — *LiveCodeBench v6 75.3, τ²-Bench 85.5, BFCL v4 62.4, GDPval-S 66.9* (all lab-reported); ⚠ large, custom MLA arch, NVFP4-first distribution.

> Surfaced via `author=sarvamai` sweep + web confirmation (announced 2026-11-22). Repo created 2026-11-15, lastModified 2026-11-23 ~13:12Z — ~7h outside the 7d window and invisible to all three stream fetches (Stream C depth + org-list gap), the first successful run to report it. The primary repo `sarvamai/sarvam-105b-1711` ships the NVFP4 build; this note tracks the BF16 sibling as canonical full precision. Benchmark table below is the BF16 column; every number is lab-reported ("all scores are from our own runs").

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench v6 | *75.3* | *lab (BF16; NVFP4 74.7; vs Qwen3.8-27B 79.4, Gemma-4-31B 81.9)* |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published |
| SWE-bench Multilingual | — | not published |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL v4 (overall) | *62.4* | *lab (BF16; NVFP4 62.7; vs Qwen3.8-27B 71.6, Gemma-4-31B 68.8)* |
| τ-Bench (τ²-Bench) | *85.5* | *lab (BF16; vs Qwen3.8-27B 85.8, Gemma-4-31B 81.1)* |
| ToolACE | — | not published |
| GAIA | — | not published |
| GDPval-S | *66.9* | *lab (BF16; vs Qwen3.8-27B 46.0, Gemini 3.5 Flash-Lite 73.0)* |
| BrowseComp | *41.4* | *lab (BF16; search-agent eval; vs Gemini 3.5 Flash-Lite 42.9)* |
| IFEval / IFBench | *96.5 / 82.5* | *lab (BF16; instruction-following, agent-relevant)* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU-Pro | *85.2* | *lab (BF16)* |
| GPQA Diamond | *80.4* | *lab (BF16)* |
| MATH | — | not published |
| AIME 2025 | *87.9* | *lab (BF16)* |
| AIME 2026 | *89.7* | *lab (BF16)* |
| Humanity's Last Exam | *12.3* | *lab (BF16)* |

## Efficiency

- **Active params:** 10.3B (105B total MoE, 32 layers, 8 experts/token, MLA)
- **Context length:** 163,840 tokens
- **VRAM (fp16 rough):** ~210 GB BF16 — ⚠ large: 4×80GB, or the NVFP4 build (~105 GB + overhead, fits 2×80GB); custom `SarvamMLAForCausalLM` requires trust-remote-code; vLLM 0.33.0 tested per card (RTX PRO 6000 Blackwell single-GPU serving numbers published)

## What makes it notable

Sarvam AI's second-generation 105B line: same MoE base as March's Sarvam-105B, post-trained for tool calling, instruction following, agentic tasks, and Indic languages (Indic Suite 79.1, best of the compared set). Against the coding-agent frontier it is a mixed card — τ²-Bench 85.5 essentially ties Qwen3.8-27B (85.8) and GDPval-S 66.9 beats it by 20pp, but BFCL v4 62.4 trails Qwen by ~9pp and LCB-v6 75.3 trails by ~4pp. For agent loops that live on multi-turn tool reliability and Indic-language tasks it is a credible open-weight option; for pure code-gen precision Qwen3.8-27B remains ahead on the lab's own table. No SWE-bench or Aider numbers published — repo-level agentic suitability is still unverified by third parties.

## See also

- [[welcome]]
- Source: https://huggingface.co/sarvamai/sarvam-105b-1711-bf16
- NVFP4 build (primary repo): https://huggingface.co/sarvamai/sarvam-105b-1711
- Announcement: https://www.sarvam.ai/blogs/sarvam-105b-1711
