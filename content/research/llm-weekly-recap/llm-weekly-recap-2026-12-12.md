---
title: "Open-weight LLM Weekly Recap — week of 2026-12-07–2026-12-13"
date: 2026-12-12
week_start: 2026-12-07
week_end: 2026-12-13
release_count: 6
tracker_total: 117
tags: [research, llm, open-weight, weekly-recap]
source: /home/pi/projects/llm-tracker/releases.md
---

## Open-weight LLM week of 2026-12-07–2026-12-13 (6 releases)

### Headline

No frontier-scale flagship this week — the news is breadth: a from-scratch 266B base (Nex-N3) topping 17 screened benches on prompted evals alone, two self-improvement-flavoured post-training stories (Sage-Evolve's self-evolution loop, Nanbeige4.3's on-policy distillation), and the first diffusion-LM checkpoint to beat its autoregressive peers on SWE-bench Verified.

### Releases (ranked by impact)

#### Nex-AGI (SII) Nex-N3-266B-Base (+ Phase3) (265.4B total / 13.8B active MoE, Apache 2.0, 2026-12-08)

- Key benchmarks: Prompted base avg 80.63 across 17 screened benches (#1; vs Hy4-Flash-Base 80.47, DS-V4-Flash-Base 80.05, MiMo-V2.5-Base 79.17); Tiny-SFT leads 5/6 agentic benches (JobBench 43.91, NL2Repo 45.01, CyberGym 68.94); Lean 4 FATE-H 93% / Putnam 93.6% (above fully post-trained peers)
- Beats: every screened base model on prompted avg; Loses to: nothing in the screened set post-trained — vendor-reported, no independent rows yet
- Why it matters: From-scratch base on 15.8T tokens with native 1M context and two checkpoints (post-annealing Base + pre-annealing Phase3) plus ~514B tokens of verified pretrain data with L0→L5 traces — a serious open base-model release, not a fine-tune.
🔗 [HF: nex-agi/Nex-N3-266B-Base](https://huggingface.co/nex-agi/Nex-N3-266B-Base) · [Phase3](https://huggingface.co/nex-agi/Nex-N3-266B-Phase3) · [GitHub](https://github.com/sii-nex/Nex-N3-266B-Base) · [arXiv 2612.19608](https://arxiv.org/abs/2612.19608)

#### Ant Group (inclusionAI) Ling-3.2-flash (560B total / 25B active MoE, MIT, 2026-12-07)

- Key benchmarks: AA Intelligence Index v5.0.2 33 (independent; vs Ling-3.1-flash 30, DS-V4.1-Flash-1017 32, Qwen3.8-Max 34); DeepSWE 72.1 (vs Ling-3.1-flash-1019 59.7); Terminal-Bench-Science 0.1 19.1 (vs 4.3); OmniDocBench 1.5 92.1 (best of 7); AA-Briefcase Elo 1534 (vs GLM-5.3-Flash 1448)
- Beats: its 3.1 predecessor on every listed bench; Loses to: Qwen3.8-Max narrowly on AA Intelligence Index (33 vs 34)
- Why it matters: A same-shape successor (560B/25B) that gains almost entirely from post-training — +12.4 on DeepSWE over the 1019 snapshot — while keeping native multimodal (text+image+video) at 262K context. FP8 weights ~575GB.
🔗 [HF: inclusionAI/Ling-3.2-flash](https://huggingface.co/inclusionAI/Ling-3.2-flash) · [AA](https://artificialanalysis.ai/models/ling-3-2-flash) · [BenchLM](https://benchlm.ai/models/ling-3-2-flash)

#### Nanbeige Nanbeige4.3-3B (~4.2B total, Apache 2.0, 2026-12-08)

- Key benchmarks: Terminal-Bench 2.1 68.57; SWE-bench Pro 67.85 (vs Spark-X2.6-4B 54.30, MiniCPM5-15B-A2.5B 45.55, Qwen3.5-9B 33.80); GPQA-D 89.40; BrowseComp 48.83; LiveCodeBench v6 80.15 (vs MiniCPM5-15B 88.55)
- Beats: models 2–5× its size on SWE-bench Pro; Loses to: MiniCPM5-15B on LiveCodeBench v6 (80.15 vs 88.55)
- Why it matters: A 3B-class model (on-policy distillation from Nanbeige4.2-3B, arXiv 2612.22025) posting 67.85 on SWE-bench Pro at 512K context — the small-agentic end of the curve moved again. Vendor-reported; BenchLM not yet ranked.
🔗 [HF: Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) · [arXiv 2612.22025](https://arxiv.org/abs/2612.22025) · [AA](https://artificialanalysis.ai/models/nanbeige4-3-3b)

#### Shanghai AI Lab (InternLM) Sage-Evolve-35B (35B total / 3B active MoE, MIT, 2026-12-08)

- Key benchmarks: IFBench 84.20 (vs Qwen3.8-27B 76.39, GLM-5.3-Flash 76.63, Qwen3.6-35B-A3B 59.20); LiveCodeBench v6 86.86 (vs Qwen3.6 71.43, GLM-5.3-Flash 88.00); LiveCodeBench Pro 81.16 (vs 60.91 / 79.04); AdvancedIF 70.26 (best of 7) — vendor same-harness 14-bench table, ranks #1 on 10/14
- Beats: Qwen3.8-27B and GLM-5.3-Flash on IFBench by ~8 points; Loses to: GLM-5.3-Flash narrowly on LiveCodeBench v6 (86.86 vs 88.00)
- Why it matters: Black-box dynamic-observation self-evolution loop (diagnosis→planning→data→training→validation) as the post-training recipe — no independent rows yet, so treat the table as vendor-claimed until third-party evals land.
🔗 [HF: internlm/Sage-Evolve-35B](https://huggingface.co/internlm/Sage-Evolve-35B) · [GitHub](https://github.com/InternLM/Sage-Evolve) · [arXiv 2612.24800](https://arxiv.org/abs/2612.24800)

#### Zyphra ZAYA1.5-8B-Diffusion (8.8B total / 1.3B active, Apache 2.0, 2026-12-10)

- Key benchmarks: SWE-bench Verified 61.1 (vs Qwen3.5-4B 51.1, Laguna-XS-2.1 60.2, Nemotron-Lightning 54.9); 16-eval avg 49.5 (ties Nemotron 3.5 Lightning 30B); LiveCodeBench v6 (100-prompt) 77.3; IFBench 68.5
- Beats: every listed autoregressive peer on SWE-bench Verified; Loses to: nothing listed — single-forward draft+verify up to 2.1× decode (1,215 tok/s single-request B200)
- Why it matters: A self-speculative diffusion LM (8.8B total, 1.3B active + 0.67B diffusion draft heads, 131K ctx) matching a 30B dense model on the 16-eval average — diffusion decoding is now competitive on coding evals, not just a speed curiosity. Vendor-reported; vLLM day-0.
🔗 [HF: Zyphra/ZAYA1.5-8B-Diffusion](https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion) · [Zyphra blog](https://zyphra.com/our-work/zaya1.5-8b-diffusion)

#### Grafana Labs O11y-1 Flash (27B VLM, Apache 2.0, 2026-12-09)

- Key benchmarks: IFBench 79 (vs Qwen3.8-27B base 79.5); HLE 30.2 (vs 30.8) — base capability retained within noise after 11,976-turn Grafana Assistant SFT
- Beats: nothing general-purpose — purpose-built specialist; Loses to: its own base −0.5 IFBench / −0.6 HLE (within noise, by design)
- Why it matters: An observability-agent specialist (dashboard/query/incident agents via Grafana MCP, 131K training ctx) that keeps base capability intact — tracked for the observability-agent niche, not general-purpose rankings. Vendor-reported.
🔗 [HF: grafanalabs/o11y-1-flash](https://huggingface.co/grafanalabs/o11y-1-flash) · [Grafana blog](https://grafana.com/blog/introducing-grafana-o11y-1-flash/)

### Trends this week

• Post-training is the story at every scale: Ling-3.2-flash (+12.4 DeepSWE over its own snapshot), Nanbeige4.3 (on-policy distillation), and Sage-Evolve (self-evolution loop) all gain without new pretraining — the only from-scratch base is Nex-N3.
• Self-improving recipes shipped twice in one week (Sage-Evolve's black-box loop, Nanbeige's on-policy distillation) — both vendor-reported, awaiting independent evals.
• License: all six releases Apache 2.0 or MIT. No bespoke open-weights license this week.
• Niche specialists keep branching off general bases: O11y-1 Flash (observability agents) is a fine-tune that deliberately preserves base capability.

### Looking ahead

Watch for independent evals of Nex-N3-266B-Base and Sage-Evolve-35B (both vendor-reported only so far), and for a third-party BenchLM ranking of Nanbeige4.3-3B. No deep research done beyond the tracker.

**Tracker:** 117 total · file at /home/pi/projects/llm-tracker/releases.md

*Backfill note: this recap was written 2026-12-17 after the daily monitor's Dec 10/14/17 failures were backfilled into the tracker. Cloudflare Clef-2 and Kakao Kanana-2-o-1.3b (both 2026-12-11) are covered in the Dec 17 note, not here.*

## See also

[[welcome]] · Tracker: `/home/pi/projects/llm-tracker/releases.md`
