---
title: "InclusionAI Ling-3.3-flash"
org: inclusionAI
model_id: inclusionAI/Ling-3.3-flash
date: 2026-12-27
tags:
  - huggingface
  - coding
  - agentic
  - vl
  - moe
  - multimodal
  - long-context
downloads: 1283
likes: 329
license: mit
pipeline: image-text-to-text
source: https://huggingface.co/inclusionAI/Ling-3.3-flash
params: "25B active / 560B total"
context: 1048576
architecture: "hybrid moe VL (bailing_moe_v3_vl, KDA linear + CSA sparse attention)"
---

# InclusionAI Ling-3.3-flash

**One-line:** Native multimodal MoE successor to Ling-3.2-flash (560B total / 25B active, MIT, weights 2026-12-24) — Artificial Analysis Intelligence Index 41 (up 11 from 30), Terminal-Bench 4.1 61.1 and FrontierCode-AA 2.0 23.9 (AA independent); no SWE-bench Verified published. ⚠ large — 560B total, FP8-native checkpoint, datacenter serving only. Custom architecture (`bailing_moe_v3_vl`) — needs repo model code / SGLang/vLLM support, not stock llama.cpp.

> ⚠ Provenance: the model card's full benchmark chart is image-only (HF CDN + alipay CDN). Vision reading was unavailable in the 2026-12-27 run (vision backend error), so image-only cells stay `—` below rather than invented. Numbers listed here are from the card's markdown text and Artificial Analysis (independent). All lab-reported numbers are italicized.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published in readable text |
| HumanEval+ | — | not published in readable text |
| MBPP | — | not published in readable text |
| LiveCodeBench | — | not published in readable text |
| Aider polyglot | — | not published in readable text |
| SWE-bench Verified | — | not published in readable text |
| SWE-bench Multilingual | — | not published in readable text |
| FrontierCode-AA 2.0 | 23.9 | Artificial Analysis |
| Terminal-Bench 4.1 | 61.1 | Artificial Analysis |
| Terminal-Bench-Science 0.1 | *39.0* | *lab* (also AA) |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published in readable text |
| τ-Bench | — | not published in readable text |
| ToolACE | — | not published in readable text |
| GAIA | — | not published in readable text |
| AutomationBench-AA v1.5 | 78.7 | Artificial Analysis |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | not published in readable text |
| GPQA Diamond | — | not published in readable text |
| MATH | — | not published in readable text |
| AIME 2025 | — | not published in readable text |
| HLE-Diamond | 37.1 | Artificial Analysis |
| AA Intelligence Index v5.1.1 | 41 | Artificial Analysis |

*Card text also reports (lab, AA-compiled): GDP.pdf 38.0% all-requirements met (Ling-3.2-flash: 24.8%); AA-Omniscience accuracy 34.0% / hallucination 20.8% (34.7% → 20.8%). Card footnotes describe ProgramBench (Claude Code harness, Almost Solved), SWE-Marathon v1.2 (Claude Code), FrontierSWE v2 (Claude Code), Toolathlon, BrowseComp (single-agent, 200k compression), SkillsBench and OfficeQAPro v2 — scores for these are in the image-only chart and were not readable this run.*

## Efficiency

- **Active params:** 25B (total 560B; 72 layers: 63 KDA linear-attention + 9 CSA sparse-attention, 512 routed experts, 8 activated + 1 shared, hidden 4096, vocab 157,184)
- **Context length:** 1,048,576 tokens (native 1M; text/image/video native multimodal)
- **VRAM (fp16 rough):** ⚠ large — 560B total params; FP8 checkpoint (53 shards, BF16/F8_E4M3/F32 tensors) still requires datacenter serving (card recipes: 8× H200/B200 TP8, or 4× GB300/B300). Not locally runnable on consumer hardware. Custom architecture — `trust_remote_code` required (SGLang/vLLM recipes published by the lab).

## What makes it notable

Ling-3.3-flash is InclusionAI/Ant Group's December 24 successor to Ling-3.2-flash at the same 560B/25B scale, and the gain is concentrated in agentic evaluation: Artificial Analysis scores it 41 on the Intelligence Index v5.1.1 (Ling-3.2-flash: 30), with Terminal-Bench 4.1 at 61.1 (2nd among open models in AA's listing, behind only Kimi K3.1 Pro) and FrontierCode-AA 2.0 at 23.9. It is a VL model (`image-text-to-text`), included here because it publishes coding/agentic evals — but the classic agent-loop numbers this tracker sorts on (SWE-bench Verified, Aider, BFCL) are locked in an image-only chart this run could not read, so its Telegram score line stays `—` until a readable source publishes them. Practically it is datacenter-only (560B total, custom `bailing_moe_v3_vl` code); the sibling `Ling-3.3-flash-dspark` is a speculative-decoding drafter for it, not a standalone release.

## See also

- [[welcome]]
- Source: https://huggingface.co/inclusionAI/Ling-3.3-flash
