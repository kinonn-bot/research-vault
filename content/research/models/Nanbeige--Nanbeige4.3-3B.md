---
title: "Nanbeige/Nanbeige4.3-3B"
org: Nanbeige
model_id: Nanbeige/Nanbeige4.3-3B
date: 2026-12-10
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - looped-transformer
  - thinking
  - long-context
downloads: 8
likes: 355
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/Nanbeige/Nanbeige4.3-3B
params: 3B non-embedding
context: 524288
architecture: "looped transformer (custom NanbeigeForCausalLM, trust_remote_code)"
---

# Nanbeige/Nanbeige4.3-3B

**One-line:** Nanbeige's 3B agentic distill of the 4.3-33B teacher via On-Policy Distillation — SWE-bench Pro 67.85 and Terminal-Bench 2.1 68.57 at 3B scale, topping 9–15B baselines across the card's 41-bench grid.

> Release date: repo `createdAt` 2026-12-08T01:40Z (~42h before this run's 2026-12-09T20Z slot — included via soft boundary: established lab + 355 likes + weights live day one + published agentic evals, DeepSeek-0731 precedent). `lastModified` 2026-12-09T08:48Z. Apache-2.0, not gated. FP8/INT8/INT4/DFlash2/GGUF siblings from the origin lab shipped the same day.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | — |
| HumanEval+ | — | — |
| MBPP | — | — |
| LiveCodeBench v6 | *80.15* | *lab* |
| Aider polyglot | — | — |
| SWE-bench Verified | — | — |
| SWE-bench Multilingual | — | — |
| SWE-bench Pro | *67.85* | *lab (vs MiniCPM5-15B-A2.5B 45.55, Qwen3.5-9B 33.80)* |
| DeepSWE | *21.24* | *lab (all ≤15B baselines ≤0.88)* |
| Terminal-Bench 2.1 | *68.57* | *lab (vs Spark-X2.6-4B 65.17, Ornith-1.5-9B 55.06)* |
| Terminal-Bench 4.1 | *12.15* | *lab (all baselines ≤1.52)* |
| NL2Repo | *39.11* | *lab* |
| SciCode | *42.61* | *lab* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | — |
| τ-Bench | — | — |
| ToolACE | — | — |
| GAIA | — | — |
| Toolathlon-verified | *64.80* | *lab* |
| SkillsBench | *50.68* | *lab* |
| Claw-Eval | *71.97* | *lab* |
| AutomationBench | *57.17* | *lab* |
| DeepPlanning | *35.80* | *lab* |
| ALE-CLI v1.1 | *10.30* | *lab* |
| APEX-Agents v1.1 | *20.80* | *lab* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | — |
| GPQA Diamond | *89.40* | *lab* |
| MATH | — | — |
| AIME 2026 | *95.08* | *lab* |
| HMMT | *82.81* | *lab* |
| IMO | *75.94* | *lab* |

## Efficiency

- **Active params:** 3B non-embedding (hidden 3072, 22 layers, 48Q/8KV GQA, looped)
- **Context length:** 524288 tokens
- **VRAM (fp16 rough):** ~7 GB (BF16 safetensors; FP8/INT4 origin-lab siblings for tighter budgets)

## What makes it notable

Distills the 4.3-33B teacher into 3B via On-Policy Distillation (dense token-level reverse-KL plus response-level reward weighting, curated on teacher-wins/student-fails turns) between SFT and RL — and the card claims it beats every ≤4B baseline on all 41 benches plus larger 9–15B models overall, with hard long-horizon tasks (DeepSWE, TB 4.1, OfficeQA-Pro v2) unlocking where baselines stall near zero. Cross-harness generalization (CodeBuddy Code, DeepSeek harness, Claude Code) plus a fast Non-Thinking mode fit local agent loops. Two caveats: every number above is lab-reported (no AA/Aider/BFCL rows yet), and the custom `nanbeige` model type ships `configuration_nanbeige.py` — stock transformers will not load it without `trust_remote_code`, so local runners likely want the origin-lab GGUF.

## See also

- [[welcome]]
- [[Nanbeige--Nanbeige4.3-33B]]
- Source: https://huggingface.co/Nanbeige/Nanbeige4.3-3B
