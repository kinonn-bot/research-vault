---
title: "baidu ERNIE-5.5-Flash-Preview"
org: baidu
model_id: baidu/ERNIE-5.5-Flash-Preview
date: 2026-11-26
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - moe
  - long-context
  - thinking
  - tool-calling
  - preview
downloads: 1193
likes: 301
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview
params: 14B active (280B total)
context: 1048576
architecture: "moe (37x HCA + 6x MLA-DSA, 43 layers, 512 routed experts top-10 + 1 shared)"
---

# baidu ERNIE-5.5-Flash-Preview

**One-line:** Baidu's 280B/14B MoE first post-train of ERNIE 5.5 Flash Base — *Terminal-Bench 4.0 46.5, DeepSWE 71.2, Toolathlon-Verified 75.0, MCP-Atlas 84.6* (all lab-reported); ⚠ large and explicitly a Preview ("training is not finished").

> Repo created 2026-11-23 09:00Z; first post-trained model on ERNIE-5.5-Flash-Base. Apache-2.0, not gated, `pipeline_tag=text-generation` with `agent` tag. Default repo ships the canonical QAT checkpoint (routed experts MXFP4/W4A8, rest blockwise FP8, FP8 KV) — origin-lab canonical precision, not a third-party quant; BF16 and FP8 siblings exist (start fine-tunes from BF16). All numbers below are lab-reported from the card's 20-row table; `*` cells are Baidu's own re-runs of competitors.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | — | not published |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published |
| SWE-bench Multilingual | — | not published |
| DeepSWE v1.1 | *71.2* | *lab — vs Hy4 74.9, DeepSeek-V4.1-Flash-1017 77.0, GLM-5.3-Flash 63.4* |
| NL2Repo-Bench | *64.8* | *lab* |
| ProgramBench (Almost Solved) | *29.5* | *lab* |
| Terminal-Bench-Science 0.1 | *21.0* | *lab* |
| CookieBench | *88.2* | *lab* |
| BlenderWorld (text-only) | *79.0* | *lab* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |
| Terminal-Bench 4.0 | *46.5* | *lab — vs Hy4 44.4/42.4*, DeepSeek-V4.1-Flash-1017 42.3/40.9*, GLM-5.3-Flash 35.8/37.9** |
| AutomationBench | *61.9* | *lab* |
| APEX-Agents 1.1 | *64.2* | *lab* |
| Toolathlon-Verified | *75.0* | *lab* |
| MCP-Atlas | *84.6* | *lab* |
| BrowseComp | *87.4* | *lab* |
| Agents' Last Exam (CLI) | *29.0* | *lab* |
| SkillsBench 1.1 (text-only) | *73.5* | *lab* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| HLE (w/o tools) | *46.4* | *lab* |
| AA-Omniscience-Public | *25.2* | *lab* |
| AA-LCR v1.1 | *79.0* | *lab* |

## Efficiency

- **Active params:** 14B (280B total; 512 routed experts top-10 + 1 shared)
- **Context length:** 1,048,576 tokens (mid-training extended 128K → 1M)
- **VRAM (fp16 rough):** ~560 GB BF16-equivalent — ⚠ large; as shipped (FP4 experts + FP8) far less, deployable via SGLang cookbook or vLLM-ERNIE plugin with DSpark speculative decoding (draft head in weights, up to 7 draft tokens); HCA caches one entry per 128 tokens so KV stays small

## What makes it notable

Beats GLM-5.3-Flash on Terminal-Bench 4.0 (46.5 vs 35.8) and AutomationBench (61.9 vs 48.8), roughly matches Hy4 on TB-4.0 while trailing it on DeepSWE (71.2 vs 74.9). The serving story is the differentiator: W4A8 quantization-aware training plus a trained DSpark parallel-draft head, HCA-compressed KV, and tuned Mega Kernels — built for cheap long-agent-task decoding. Caveat in the card itself: intermediate post-training checkpoint, "some capabilities may still fall short because training is not finished" — track the official ERNIE 5.5 Flash release to supersede this note.

## See also

- [[welcome]]
- Source: https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview
- Blog: https://ernie.baidu.com/release/ernie-5-5-flash-preview/
