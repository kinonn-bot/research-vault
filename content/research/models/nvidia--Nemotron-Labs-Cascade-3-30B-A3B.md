---
title: "NVIDIA Nemotron-Labs Cascade-3-30B-A3B"
org: nvidia
model_id: nvidia/Nemotron-Labs-Cascade-3-30B-A3B
date: 2026-12-20
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - moe
  - nemotron
  - tool-use
downloads: 1392
likes: 216
license: openmdw-1.1
pipeline: text-generation
source: https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B
params: "3B active / 30B total"
context: 1048576
architecture: moe
---

# NVIDIA Nemotron-Labs Cascade-3-30B-A3B

**One-line:** *30B/3B-active MoE post-trained from Nemotron-3-Nano-30B-A3B-Base with Cascade RL + MOPD — SWE-bench Verified 75.7, SWE Multilingual 73.1, SWE Pro V2 95.3, LiveCodeBench v6 84.2, all lab-reported; NVIDIA's third Cascade iteration, trained on ~1M agentic-coding environments.*

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | *84.2 (v6)* | *lab* |
| Aider polyglot | — | not published |
| SWE-bench Verified | *75.7* | *lab* |
| SWE-bench Multilingual | *73.1* | *lab* |
| SWE Pro V2 | *95.3* | *lab* |
| SWE Pro V2 (Hard) | *79.2* | *lab* |
| DeepSWE v1.1 | *55.4* | *lab* |
| Terminal-Bench 2.1 | *85.3* | *lab* |
| Terminal-Bench 4.0 | *19.1* | *lab* |
| NL2Repo | *55.6* | *lab* |
| CyberGym | *74.5* | *lab* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | *72.9 (Tau3)* | *lab* |
| ToolACE | — | not published |
| GAIA | — | not published |
| BrowseComp | *70.5* | *lab* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | not published |
| GPQA Diamond | *84.8* | *lab* |
| MATH | — | not published |
| AIME 2026 | *93.8* | *lab* |
| HLE (no tool) | *15.4* | *lab* |

*All numbers lab-reported (model card benchmark table). No independent Artificial Analysis page verified at time of writing.*

## Efficiency

- **Active params:** 3B (total 30B)
- **Context length:** 1,048,576 tokens (config max_position_embeddings)
- **VRAM (fp16 rough):** ~60 GB total weights; quantize for consumer GPUs

## What makes it notable

Cascade-3 is NVIDIA's strongest small-active agentic-coding checkpoint yet: at 3B active it posts SWE-bench Verified 75.7 — within ~3.5 pts of Inkling-2-Mini's 79.2 lab number and ahead of Muse Glimmer-30B's 76.0 neighborhood — with standout Terminal-Bench 2.1 (85.3) and SWE Pro V2 (95.3). The recipe (Cascade RL + multi-domain on-policy distillation over ~1M SWE/terminal/frontend/cyber/3D environments, post-trained on Nemotron-3-Nano-30B-A3B-Base) is a genuine novel-post-training case under the tracker rules, not a generic SFT. Practical notes: custom `nemotron_h` architecture requires current Transformers/vLLM support, and license is OpenMDW-1.1 (frontmatter `license_name`), not gated.

## See also

- [[welcome]]
- Source: https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B
