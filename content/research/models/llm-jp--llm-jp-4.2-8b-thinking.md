---
title: "llm-jp/llm-jp-4.2-8b-thinking"
org: llm-jp
model_id: llm-jp/llm-jp-4.2-8b-thinking
date: 2026-12-28
tags:
  - huggingface
  - text-generation
  - coding
  - agentic
  - instruct
  - japanese
  - reasoning
downloads: 1308
likes: 21
license: apache-2.0
pipeline: text-generation
source: https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking
params: 8.59B
context: 65536
architecture: dense
---

# llm-jp/llm-jp-4.2-8b-thinking

⚠ Lab-reported benchmarks are published only as chart images on the card; per-benchmark numbers could not be machine-read this run (vision backend unavailable), so cells stay `—`. Card prose gives overall 67.14 (vs Qwen3.5-9B 67.02) and agent-category +19.89 vs the 4.1 predecessor. Lab card states these are R&D models, "not intended for direct use in production services."

**One-line:** Japanese-first 8.6B dense thinking model (NII/LLMC) with a genuinely agent-oriented post-training stack — per-domain RL experts (math/code/SWE) merged via Task Arithmetic + MOPD distillation, interleaved tool-loop reasoning traces — overall score on par with Qwen3.5-9B on the lab's own 5-category suite; coder/agent numbers exist (HumanEval+, LiveCodeBench v6, SWE-bench Verified, BFCL V4, Terminal-Bench 2.1) but are image-only on the card.

## Coding benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| HumanEval | — | *lab (image-only chart)* |
| HumanEval+ | — | *lab (image-only chart)* |
| MBPP | — | |
| LiveCodeBench | — | *lab v6 (image-only chart)* |
| Aider polyglot | — | |
| SWE-bench Verified | — | *lab (image-only chart)* |
| SWE-bench Multilingual | — | |

## Agentic / tool-use benchmarks

| Benchmark | Score | Source |
|:---|---:|:---|
| BFCL | — | *lab V4 (image-only chart)* |
| τ-Bench | — | |
| ToolACE | — | |
| GAIA | — | |
| Terminal-Bench 2.1 | — | *lab (image-only chart)* |

## Reasoning (context only)

| Benchmark | Score | Source |
|:---|---:|:---|
| MMLU / MMLU-Pro | — | *lab MMLU-ProX JA/EN (image-only chart)* |
| GPQA Diamond | — | *lab (image-only chart)* |
| MATH | — | *lab MATH-500 (image-only chart)* |
| AIME 2025 | — | *lab AIME 2024/2025/2026 (image-only chart)* |
| Overall (5-category mean) | 67.14 | *lab* |

## Efficiency

- **Active params:** 8.59B total, dense (32 layers, hidden 4096, 32 heads; 805M embedding + 7,785M non-embedding)
- **Context length:** 65,536 tokens
- **VRAM (fp16 rough):** ~17 GB — quantization not needed on a 24 GB card; first-party GGUF and FP8 variants published (plus an Eagle3 speculative drafter)
- **Tokenizer note:** Unigram byte-fallback, llm-jp-tokenizer v4.0 vocab; chat template targets OpenAI Harmony format but must use the repo tokenizer (`llmjp4_harmony.py`). Stock llama.cpp/transformers load path is standard (Llama arch), but Harmony-style tool calls may need the repo's harmony code — verify before wiring into an agent harness.

## What makes it notable

NII's LLM-jp-4.2 post-training is more agent-serious than most 8B releases: SFT on ~35B tokens including gpt-oss-120b-generated terminal/SWE trajectories (mini-swe-agent + OpenCode harnesses, 57,776 verified trajectories), then per-domain RL (Math/Code/SWE experts) merged with Task Arithmetic and distilled back via MOPD, with an "interleaved" reasoning-history chat template designed for multi-call tool loops. On the lab's own suite it matches Qwen3.5-9B overall (67.14 vs 67.02) with higher instruction-following and lower reasoning; the agent category jumped +19.89 over 4.1 on the same base checkpoint. Caveats: Japanese-first training mix (en/ja), per-benchmark numbers locked in chart images, and the lab itself flags the models as R&D-only. Worth a local look for a small Japanese-capable agent model; not yet proven against independent SWE-bench/BFCL leaderboards.

## See also

- [[welcome]]
- Source: https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking
- Lab blog (JA): https://llmc.nii.ac.jp/llm-jp/blog/llm-jp-4-2-8b/
