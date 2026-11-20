---
title: "InternLM Sage-S2.1-Flash"
org: internlm
model_id: internlm/Sage-S2.1-Flash
date: 2026-11-21
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - moe
  - vl
  - instruct
  - long-context
downloads: 1068
likes: 228
license: mit
pipeline: text-generation
source: https://huggingface.co/internlm/Sage-S2.1-Flash
params: 18B active / 321B total MoE
context: 1048576
architecture: moe (custom `Glm5NextForConditionalGeneration` — needs repo model code; VL/scientific multimodal)
---

# InternLM Sage-S2.1-Flash

**One-line:** Shanghai AI Lab's 321B/18B-active scientific multimodal MoE (MIT, 1M context) with first-class published agent evals — *Terminal-Bench 2.1 87.9, MLE-bench Lite 90.3, BFCL V4 75.5* — but a rack-tier custom-arch checkpoint, not a local runner.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | — | not published |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published (lab uses SWE-Pro/DeepSWE harness family instead) |
| SWE-bench Multilingual | — | not published |
| SWE-bench Pro | *60.6* | *lab* (vs DeepSeek-V4.1-Flash-1017 61.8, Qwen3.8-Max 65.3, Claude Opus 5 76.5) |
| DeepSWE | *67.9* | *lab* (vs DeepSeek-V4.1-Flash-1017 73.9, Claude Opus 5 72.6) |
| Terminal-Bench 2.1 | *87.9* | *lab* (vs DeepSeek-V4.1-Flash-1017 87.6, Qwen3.8-Max 89.6, Claude Opus 5 90.2) |
| NL2Repo-Bench | *57.2* | *lab* |
| MLE-bench Lite | *90.3* | *lab* (1st of 6 incl. DeepSeek-V4.1-Flash-1017 89.2, Claude Opus 5 88.0) |
| PostTrainBench | *39.2* | *lab* (1st of 5 reporting) |
| PaperBench | *88.0* | *lab* |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | *75.5 (BFCL V4)* | *lab* (vs Claude Opus 5 80.6, GLM-5.3-Flash 71.7) |
| τ-Bench | *45.4 (τ³-bench Banking)* | *lab* (main suite not published) |
| ToolACE | — | not published |
| GAIA | — | not published |
| WebArena-Verified | *67.6* | *lab* |
| OSWorld-Verified | *85.2* | *lab* |
| BrowseComp | *91.2* | *lab* |
| DeepSearchQA | *94.4* | *lab* |
| AutomationBench | *56.7* | *lab* (vs DeepSeek-V4.1-Flash-1017 57.8) |
| SpreadsheetBench 2 | *37.1* | *lab* (1st of 6) |
| OfficeQA Pro | *72.2* | *lab* (1st of 6) |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | not published |
| GPQA Diamond | — | not published |
| MATH | — | not published |
| AIME 2025 | — | not published |

## Efficiency

- **Active params:** 18B active (321B total: 288 routed + 1 shared experts/layer × 45 layers, 8 active/token; GLM-5-next lineage)
- **Context length:** 1,048,576 tokens (1M)
- **VRAM (fp16 rough):** ~640 GB bf16 — ⚠ large / rack tier, not a local runner (FP8 sibling repo `Sage-S2.1-Flash-FP8` exists)
- **Custom architecture:** `model_type` is `Glm5NextForConditionalGeneration` — stock transformers will NOT load it; scientific inputs additionally need the Sage-SciPerception projector pipeline (`--enable-prompt-embeds` on vLLM)

## What makes it notable

Scientific-multimodal flagship from Shanghai AI Lab (InternLM org): a unified representation architecture (Sage SciPerception projectors) that folds 10+ scientific input types — molecular graphs, crystal structures, protein sequences/3D — into the same reasoning space as code and tool use. On the lab's 15-benchmark comp set it leads on MLE-bench Lite (90.3, ahead of DeepSeek-V4.1-Flash-1017), OfficeQA Pro, SpreadsheetBench 2 and PostTrainBench, and sits within ~1pp of the best open row on Terminal-Bench 2.1 (87.9) and DeepSWE (67.9). MIT license is unusually permissive for the 300B class. Caveats: (1) every number is lab-reported — no Artificial Analysis / Vals / leaderboard replication found yet; (2) no SWE-bench Verified, Aider, or τ-Bench main-suite numbers, so cross-lab comparison to the coding-agent frontier is harness-mismatched; (3) scientific modality needs the separate projector + encoder stack, not just the weights. Released 2026-11-15 (HF repo created; card + FP8 sibling 11-16); surfaced via trending window (lastModified 11-16, 1,068 downloads).

## See also

- [[welcome]]
- Source: https://huggingface.co/internlm/Sage-S2.1-Flash
- FP8 sibling: https://huggingface.co/internlm/Sage-S2.1-Flash-FP8
- Official site: https://internlm.github.io/Sage-S2.1-Flash/
- Deployment guide: https://huggingface.co/internlm/Sage-S2.1-Flash/blob/main/deployment_guide.md
