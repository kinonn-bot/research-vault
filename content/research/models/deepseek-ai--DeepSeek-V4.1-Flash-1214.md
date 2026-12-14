---
title: "DeepSeek-V4.1-Flash-1214"
org: deepseek-ai
model_id: deepseek-ai/DeepSeek-V4.1-Flash-1214
date: 2026-12-15
tags:
  - huggingface
  - image-text-to-text
  - coding
  - agentic
  - moe
  - deepseek-v4-1
  - million-token-context
  - vl
  - reasoning
  - instruct
  - fp8
downloads: 0
likes: 1695
license: mit
pipeline: image-text-to-text
source: https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
params: "763B on disk (48 safetensors shards; FP8-native)"
context: "1,000,000 (1M tokens)"
architecture: "moe VL (deepseek_v41 / DeepseekV41ForCausalLM)"
---

# DeepSeek-V4.1-Flash-1214

**One-line:** Dated December GA of DeepSeek-V4.1-Flash (weights uploaded 2026-12-14) that fixes the 1017 build's weakest spots — Terminal-Bench 4.1 **61.1** (was 39.2) and Terminal-Bench Science **46.5** (was 11.3) — with parallel tool calling for shorter wall-clock time, at 1M context and MIT. ⚠ large: 763B params — multi-GPU serving only, no local path.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | not published |
| HumanEval+ | — | not published |
| MBPP | — | not published |
| LiveCodeBench | — | not published |
| Aider polyglot | — | not published |
| SWE-bench Verified | — | not published (lab uses Terminal-Bench / SWE-sweep instead) |
| SWE-bench Multilingual | — | not published |
| Terminal-Bench 4.1 | 61.1 | lab (Claude Code harness) — vs 39.2 for 1017, Kimi K3.1 Pro 68.2, GPT 6.2 Sol 61.5, Opus 5.5 66.4, Minimax M4 56.6 |
| Terminal-Bench Science 0.1 | 46.5 | lab — vs 11.3 for 1017, GPT 6.2 Sol 67.1, Opus 5.5 63.3 |
| SWE-sweep | 13.1 | lab — vs 4.9 for 1017, GPT 6.2 Sol 11.6, Opus 5.5 10.1 |
| DeepSWE v1.1 | — | not published for 1214 (chart only shows Pareto frontier vs 1017, no number) |
| THU-ResearchMath | 65.7 | lab (private Tsinghua 65-problem set) — vs 42.7 for 1017 |

*All numbers lab-reported (card benchmark table, 2026-12-14). Independent confirmation of the release (not the scores): the-decoder coverage 2026-12-14, Reddit r/LocalLLM thread noting TB-Science 11.3 → 46.5. No Artificial Analysis page yet (expected 404 for a day-old dated GA — recheck). SWE-bench Verified / BFCL / τ-Bench absent, as with the 1017 build.*

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | not published |
| τ-Bench | — | not published |
| ToolACE | — | not published |
| GAIA | — | not published |
| OSWorld V2.1 | 83.3 | lab (offline 82-task subset; Claude Code harness) — vs 74.9 for 1017, Minimax M4 80.0, Opus 5.5 87.2 |

*Headline change is parallel tool calling: comparable total output length to 1017 with far fewer tool-call round trips (lab Pareto chart on DeepSWE v1.1 + TB 4.1). No BFCL/τ-Bench number to compare against tool-use specialists.*

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | not published |
| GPQA Diamond | — | not published |
| MATH | — | not published |
| AIME 2025 | — | not published |

## Efficiency

- **Active params:** undisclosed for 1214 (family: 384 routed + 1 shared expert, 6 active — see 1017 note)
- **Context length:** 1,000,000 tokens
- **VRAM (fp16 rough):** ~1.5 TB — FP8-native checkpoint (~763 GB on disk); multi-GPU serving only

## What makes it notable

Third dated GA of the V4.1-Flash line in five months (Flash → 1017 → 1214), and the first where the agentic numbers jump rather than inch: TB-Science 4x (11.3 → 46.5) and TB 4.1 +22pp. Positions as the fastest open-weight agent loop (parallel tool calls, `deepseek-recipe` Rust prompt-encoding toolkit released alongside). Still trails Opus 5.5 / GPT 6.2 Sol on science + research-math. Same deployment story as 1017: MIT weights, 1M context, but 763B means API or datacenter — evaluate via API, not locally.

## See also

- [[deepseek-ai--DeepSeek-V4.1-Flash-1017]]
- Source: https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
