---
title: "Amazon Ergo BF16"
org: Amazon-FMR
model_id: Amazon-FMR/Ergo-bf16
date: 2026-12-02
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - moe
downloads: 43
likes: 13
license: Amazon Ergo Open-Weights License ($20M MaaS revenue cap)
pipeline: text-generation
source: https://huggingface.co/Amazon-FMR/Ergo-bf16
params: 55B active (1.1T total)
context: 1000000
architecture: moe
---

# Amazon Ergo BF16

**One-line:** Amazon's debut open-weights frontier model — 1.1T MoE (55B active) built for software engineering and long-horizon agentic work. ⚠ *lab-reported numbers only, released <24h ago — no independent evals yet.*

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | — |
| HumanEval+ | — | — |
| MBPP | — | — |
| LiveCodeBench | — | — |
| Aider polyglot | — | — |
| SWE-bench Verified | — | — |
| SWE-bench Multilingual | — | — |
| DeepSWE | *74.2* | *lab* |
| FrontierSWE v2 | *31.5* | *lab* |
| Terminal-Bench 4.0 | *46.2* | *lab* |
| ProgramBench | *23.5* | *lab* |
| FMR-Bench AI SWE (internal) | *65.4* | *lab* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | — |
| τ-Bench | — | — |
| ToolACE | — | — |
| GAIA | — | — |
| Terminal-Bench Science 0.1 | *21.3* | *lab* |
| AutomationBench-AA | *70.0* | *lab (AA-run)* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | — |
| GPQA Diamond | — | — |
| MATH | — | — |
| AIME 2025 | — | — |

## Efficiency

- **Active params:** 55B (1.1T total; 256 routed experts, 8 active/token + 1 shared)
- **Context length:** 1000000 tokens (max output 128K)
- **VRAM (fp16 rough):** ~2.2TB BF16 (repo size 2.22TB); MXFP4 sibling ([Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo), 626GB) is the runnable entry point; MXFP8 sibling also ships

## What makes it notable

Amazon's first open-weights model, released 2026-12-01 with weights + card in a single "Amazon Ergo release" commit on both the BF16 and MXFP4 repos. Lab table claims first-among-US-open-weights on 7 coding rows, but its own columns show Kimi K3.1 Pro ahead on DeepSWE (77.9 vs 74.2) and Terminal-Bench 4.0 (63.3 vs 46.2) — independent coverage (mlq.ai) flags the same gap. No SWE-bench Verified / Aider / BFCL numbers published; agent-loop suitability rests on the harder agentic stand-ins (DeepSWE, FrontierSWE v2, TB 4.0) until third parties replicate. License permits commercial use including fine-tune/redistribute, with a $20M-revenue Model-as-a-Service cap (internal/product use exempt) plus an acceptable-use policy. SGLang and vLLM support from day one. At 1.1T total this is datacenter-only — ⚠ large, not a local runner.

## See also

- [[welcome]]
- Source: https://huggingface.co/Amazon-FMR/Ergo-bf16
- Launch: https://www.aboutamazon.com/amazon-ergo
