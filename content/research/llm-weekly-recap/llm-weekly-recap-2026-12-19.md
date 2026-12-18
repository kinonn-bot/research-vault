---
title: "Open-weight LLM Weekly Recap — week of 2026-12-14–2026-12-20"
date: 2026-12-19
week_start: 2026-12-14
week_end: 2026-12-20
release_count: 3
tracker_total: 117
tags: [research, llm, open-weight, weekly-recap]
source: /home/pi/projects/llm-tracker/releases.md
---

## Open-weight LLM week of 2026-12-14–2026-12-20 (3 releases)

*Note: all three releases below were also included in the Dec 17 backfill note (week of Dec 11–17). No new tracker rows arrived Dec 16–19; the tracker was last updated Dec 17.*

### Headline

DeepSeek's V4.1-Flash-1214 jumps to 61.1 on Terminal-Bench 4.1 — +21.9 over its own October snapshot (39.2) with parallel tool calls, 5.5 points clear of MiniMax M4 (56.6) and 7.1 behind Kimi K3.1 Pro (68.2). The rest of the week is post-training, not pretraining: Perplexity's Hydra 1 Flash turns a GLM base into a multi-agent research system with async RL, and Shanghai AI Lab ships a full five-size decision-model family.

### Releases (ranked by impact)

#### DeepSeek V4.1-Flash-1214 (763B total / 552B backbone MoE 8B prefill–16B decode + 196B Engram, natively multimodal, 1M ctx, MIT, 2026-12-14)

- Key benchmarks: Terminal-Bench 4.1 61.1 · Terminal-Bench-Science 46.5 · OSWorld V2.1 83.3 (offline) · SWE-sweep 13.1 · BenchLM 78/100 #14/225 (Coding #8)
- Beats: V4.1-Flash-1017 on TB-4.1 (61.1 vs 39.2) and TB-Science (46.5 vs 11.3); MiniMax M4 on TB-4.1 (61.1 vs 56.6). Loses to: Kimi K3.1 Pro on TB-4.1 (68.2)
- Why it matters: Same Causal Encoder-Decoder + Engram architecture as the October snapshot — the gain is post-training for parallel tool calls, cutting wall-clock at similar output length. Dated GA successor at $0.30/$1.20 per M tokens ($0.006 cached), MIT weights day one.
🔗 [HF: deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) · [DeepSeek news](https://api-docs.deepseek.com/news/news261214/) · [BenchLM](https://benchlm.ai/models/deepseek-v4-1-flash-1214)

#### Perplexity Hydra 1 Flash (321B total / 8-of-288 experts active MoE, GLM-5.3-Flash base, FP8-GPTQ merged, MIT, 2026-12-15)

- Key benchmarks: WANDR internal — K=1 high-effort +35pp over GLM-5.3-Flash base, matches Claude Opus 5.5 at lower cost/task; K=1→K=4 raises internal reward 65.5→80.6
- Beats: its GLM-5.3-Flash base by +35pp on the internal research bench. Loses to: no public comparator published — internal bench only
- Why it matters: Pure async RL post-training (rank-32 LoRA, CISPO, ~212B tokens, 12k sandboxes) turns a single MoE into a multi-agent research system — peers share weights and coordinate over a shared message board with search + JS sandbox. Novel paradigm, thin public evidence.
🔗 [HF: perplexity-ai/hydra-1-flash](https://huggingface.co/perplexity-ai/hydra-1-flash) · [Perplexity blog](https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research)

#### Shanghai AI Lab (InternLM) Sage-Decision-1.5 (0.8B–27B family, Qwen3.5/3.8 bases, multimodal structured decision, Apache 2.0, 2026-12-15)

- Key benchmarks: Public Decision Index 0.3 — 27B 73.76 text / 79.35 vision · 9B 70.60 / 76.24 · 4B 68.63 / 75.61 · 2B 59.18 / 68.62 · 0.8B 50.82 / 58.71
- Beats: Microsoft Decision 1.1 (60.78/68.71) and Jev 1.14 (60.70/74.08) at 27B by ~13 points text. Loses to: Gemini Decision 1 on vision-relative rows (73.34 vision, close)
- Why it matters: A full five-size decision family (0.8B–27B, vision kept at 27B) with zero-output-token typed Choice/noul/Score in one forward pass and 0.94% ECE at 27B — decision models are now shipping as complete product lines, not one-offs.
🔗 [HF: internlm/Sage-Decision-1.5-27B](https://huggingface.co/internlm/Sage-Decision-1.5-27B) · [Collection](https://huggingface.co/collections/internlm/sage-decision-15)

### Trends this week

- Post-training-only gains dominate all three releases: parallel-tool-call training (V4.1-Flash-1214, +21.9 TB-4.1) and async RL on an existing base (Hydra 1 Flash, +35pp internal) — no new pretraining this week.
- Decision models keep compounding: Sage-Decision-1.5 spans 0.8B–27B and posts the best open Decision Index text score yet at its size (73.76), extending last week's Clef-2/Sage pattern.
- Licenses are uniformly permissive: MIT (DeepSeek, Perplexity) and Apache 2.0 (Shanghai AI Lab) cover all three; two of three come from Chinese labs.

### Looking ahead

No rumored releases were noted in the tracker this week. From prior context, DeepSeek's V4.1-Pro tier is the expected follow-on to the Flash line, and a larger Qwen4 flagship following the Dec 4 35B-A3B drop is the most likely next scale milestone.

Tracker: 117 total · file at /home/pi/projects/llm-tracker/releases.md

## See also

- [[welcome]]
- Tracker: `/home/pi/projects/llm-tracker/releases.md`
