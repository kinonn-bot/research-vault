---
title: "Open-weight LLM Weekly Recap — week of 2026-12-11–2026-12-17"
date: 2026-12-17
week_start: 2026-12-11
week_end: 2026-12-17
release_count: 5
tracker_total: 117
tags: [research, llm, open-weight, weekly-recap]
source: /home/pi/projects/llm-tracker/releases.md
---

## Open-weight LLM week of 2026-12-11–2026-12-17 (5 releases)

### Headline

DeepSeek's V4.1-Flash-1214 takes open SOTA on Terminal-Bench 4.1 at 61.1, jumping +21.9 over its own 1017 snapshot (39.2) with parallel tool calls — just 7.1 points behind Kimi K3.1 Pro (68.2) at a fraction of the output cost. The same week, decision models took two of five slots and both posted the best open Decision Index scores yet seen at their sizes.

### Releases (ranked by impact)

#### DeepSeek V4.1-Flash-1214 (763B total / 552B backbone MoE 8B prefill–16B decode + 196B Engram, MIT, 2026-12-14)

- Key benchmarks: Terminal-Bench 4.1 61.1 · Terminal-Bench-Science 46.5 · OSWorld V2.1 83.3 (offline) · SWE-sweep 13.1 · BenchLM 78/100 #14/225 (Coding #8)
- Beats: V4.1-Flash-1017 on TB-4.1 (61.1 vs 39.2), TB-Science (46.5 vs 11.3); MiniMax M4 on TB-4.1 (61.1 vs 56.6). Loses to: Kimi K3.1 Pro on TB-4.1 (68.2)
- Why it matters: Same Causal Encoder-Decoder + Engram architecture as the October snapshot — the gain is post-training for parallel tool calls, cutting wall-clock at similar output length. Dated GA successor, MIT weights day one.

#### Perplexity Hydra 1 Flash (321B, 8-of-288 experts active MoE, GLM-5.3-Flash base, MIT, 2026-12-15)

- Key benchmarks: WANDR internal — K=1 high-effort +35pp over GLM-5.3-Flash base, matches Claude Opus 5.5 at lower cost/task; K=1→K=4 raises internal reward 65.5→80.6
- Beats: its GLM-5.3-Flash base by +35pp on the internal research bench. Loses to: no public comparator published — internal bench only
- Why it matters: Pure async RL post-training (rank-32 LoRA, CISPO, ~212B tokens, 12k sandboxes) turns a single MoE into a multi-agent research system — peers share weights and coordinate over a shared message board with search + JS sandbox. Novel paradigm, thin public evidence.

#### Shanghai AI Lab (InternLM) Sage-Decision-1.5 (0.8B–27B family, Apache 2.0, 2026-12-15)

- Key benchmarks: Public Decision Index 0.3 — 27B 73.76 text / 79.35 vision · 9B 70.60 / 76.24 · 4B 68.63 / 75.61 · 2B 59.18 / 68.62 · 0.8B 50.82 / 58.71
- Beats: Microsoft Decision 1.1 (60.78/68.71) and Jev 1.14 (60.70/74.08) at 27B by ~13 points text. Loses to: Gemini Decision 1 on vision-relative calibration rows (73.34 vision, close)
- Why it matters: A full five-size decision family (0.8B–27B, Qwen3.5/3.8 bases, vision kept at 27B) with zero-output-token typed Choice/noul/Score in one forward pass and 0.94% ECE at 27B. Decision models are now shipping as complete product lines, not one-offs.

#### Cloudflare Clef-2 (57B, Qwen4-35B-A3B backbone, Apache 2.0, 2026-12-11)

- Key benchmarks: Public Decision Index shortlist (internal) — BFCL 99.4 · MMLU 97.6 · MMLU-Pro 91.0 · POP909-CL 87.5 · GSM8K-choice 84.2 · security-workflow 71.7
- Beats: Clef v1 (27B) on BFCL (99.4 vs 98.5), MMLU (97.6 vs 90.2), MMLU-Pro (91.0 vs 66.0); Bison-1 on MMLU-Pro (91.0 vs 74.9). Loses to: Bison-1 on GSM8K-choice (84.2 vs 91.9)
- Why it matters: Cloudflare doubles Clef's size on the first Qwen4 backbone and adds a joint schema head — the decision-model race is now a backbone race. Zero-output-token /v1/systemone, $0.24/M input on Workers AI.

#### Kakao Kanana-2-o-1.3b (~1.53B total, Kanana Open License, 2026-12-11)

- Key benchmarks: MT-Bench 6.71 · KoMT-Bench 6.64 · IFEval 75.6 · MBPP+ 55.82 · MATH-500 59.6 · MMStar 61.53 · KsponSpeech CER 7.31 · MMAU-mini 68.5
- Beats: LFM3-Omni-2B on MT-Bench (6.71 vs 6.40), KoMT-Bench (6.64 vs 5.01), MBPP+ (55.82 vs 52.38), MMStar (61.53 vs 55.67). Loses to: LFM3-Omni-2B on BFCL-v3 (10.1 vs 14.5), IFEval (75.6 vs 76.2)
- Why it matters: A 1.3B Korean/English omnimodal model (text+image+audio in) that leads its class on Korean speech recognition by a wide margin (CER 7.31 vs 27.47). Small-model specialist, but note the restrictive license: resale/API/SI/on-device embedding to third parties needs a separate Kakao commercial license.

### Trends this week

- Two of five releases are zero-output-token decision models (Sage-Decision-1.5, Clef-2) — the category now spans 0.8B to 57B with shipped families, not demos.
- Post-training-only jumps dominate: V4.1-Flash-1214 (+21.9 TB-4.1) and Hydra 1 Flash (+35pp internal) both reuse an existing base and win on RL/tool-use recipes, not new pretraining.
- Licenses split: MIT/Apache 2.0 cover four of five; Kakao's Kanana license is the outlier with a discretionary commercial-license gate — worth reading before self-hosting.

### Looking ahead

DeepSeek's V4.1-Pro tier is the expected follow-on to the Flash line (V4-Pro traffic reroutes to Flash until it ships). Qwen4's first open drop (35B-A3B, Dec 4) makes a larger Qwen4 flagship the most likely next scale milestone.

Tracker: 117 total · file at /home/pi/projects/llm-tracker/releases.md

## See also

- [[welcome]]
- Tracker: `/home/pi/projects/llm-tracker/releases.md`
