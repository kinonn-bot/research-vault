---
title: "XingChen-AGI Xing4.1-Preview"
org: XingChen-AGI
model_id: XingChen-AGI/Xing4.1-Preview
date: 2026-11-26
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - moe
  - mla
  - long-context
  - thinking
  - tool-calling
  - custom-architecture
  - from-scratch
downloads: 3711
likes: 196
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/XingChen-AGI/Xing4.1-Preview
params: 17B active (285B total)
context: 1000000
architecture: "moe (MLA + DeepSeek Sparse Attention, 45 layers; custom code - needs trust-remote-code)"
---

# XingChen-AGI Xing4.1-Preview

**One-line:** China Telecom's 285B/17B MoE for agentic coding, trained on 8,192 Ascend 910C chips with MindSpore — *SWE-Bench Pro V2 Hard 74.5, Terminal-Bench 2.1 80.8, AutomationBench 52.3* (all lab-reported); ⚠ large, custom serving stack.

> Repo created 2026-11-25 00:56Z; weights are converted PyTorch safetensors (native format is MindSpore). `pipeline_tag` is unset in the API but the card is text-in/text-out with function-calling support — qualifies as text-generation per the known-lab widening rule. Apache-2.0, not gated. All numbers below are lab-reported; comparison cells marked †/‡ are third-party/AA re-runs per the card's own footnotes.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | — | not published |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published (lab uses SWE-Pro V2 instead) |
| SWE-bench Multilingual | — | not published |
| SWE-Bench Pro V2 Hard51 | *74.5* | *lab — vs DeepSeek-V4-Flash-0731 60.8, GLM-5.3-Flash 72.7, DeepSeek-V4.1-Flash-1017 88.2* |
| SWE-Atlas v1.0-QA / RF | *51.2 / 41.4* | *lab, mini-swe-agent* |
| SciCode | *53.95* | *lab* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench (τ3-Banking) | *41.5* | *lab* |
| ToolACE | — | not published |
| GAIA | — | not published |
| Terminal-Bench 2.1 | *80.8* | *lab (terminus-2 harness; vs GLM-5.3-Flash 84.3†, V4.1-Flash-1017 87.6§)* |
| Terminal-Bench 4.0 | *28.7* | *lab, mini-swe-agent* |
| Terminal-Bench-Science 0.1 | *12.9* | *lab* |
| AutomationBench v1.0.6 | *52.3* | *lab* |
| Agent's Last Exam | *20.2* | *lab, OpenCode harness* |
| WorkspaceBench (text-only) | *56.5* | *lab, Claude Code harness* |
| Claw-Eval (text-only) | *80.58* | *lab* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU-Pro | *85.2* | *lab* |
| GPQA Diamond | *89.34* | *lab* |
| AIME 2026 | *92* | *lab* |
| HLE diamond (w/ tools) | *52.3* | *lab, OpenCode harness* |

## Efficiency

- **Active params:** 17B (285B total; 45 layers, hidden 4096)
- **Context length:** 1,000,000 tokens native
- **VRAM (fp16 rough):** ~570 GB BF16 — ⚠ large: 8×80GB (`--tensor-parallel-size 8`); custom `configuration_deepseek.py` requires `--trust-remote-code`; vLLM via out-of-tree plugin, SGLang on main branch; llama.cpp/KTransformers support the Xing4.0 series only, NOT 4.1

## What makes it notable

Hardware-software co-design story: architecture (MLA + DeepSeek Sparse Attention, wide-and-shallow 45 layers, agent/coding-optimized tokenizer) was chosen for Ascend 910C Cube-unit strengths rather than ported. Against DeepSeek-V4.1-Flash-1017 it trails on the coding rows (SWE-Pro 74.5 vs 88.2, TB-2.1 80.8 vs 87.6) but is competitive on agent rows (AutomationBench 52.3 vs 60.5, WorkspaceBench 56.5 vs 64). Evaluated with Codex, OpenCode, Pi, Claude Code and WorkBuddy harnesses. For local agent loops the 8-GPU requirement puts it in the rack tier; the interesting part for this tracker is the DSA sparse-attention recipe, not deployability.

## See also

- [[welcome]]
- Source: https://huggingface.co/XingChen-AGI/Xing4.1-Preview
- Technical report: https://huggingface.co/papers/2611.22115
