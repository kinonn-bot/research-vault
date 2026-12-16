---
title: "Open-weight LLM Weekly Recap — week of 2026-11-30–2026-12-06"
date: 2026-12-05
week_start: 2026-11-30
week_end: 2026-12-06
release_count: 9
tracker_total: 101
tags: [research, llm, open-weight, weekly-recap]
source: /home/pi/projects/llm-tracker/releases.md
---

🗓 Open-weight LLM week of 2026-11-30–2026-12-06 (9 releases)

## Headline

Amazon shipped its first flagship-scale open-weights model: Ergo (1.1T, 55B active) takes best-open on FrontierSWE v2 and serves at 400+ tok/s on Bedrock — a hyperscaler entering the open-weights frontier race directly.

## Releases (ranked by impact)

───────────────
**Amazon Ergo** (1.1T / 55B active MoE, Amazon Ergo Open-Weights License, 2026-12-01)
• Key: DeepSWE 74.2 · FrontierSWE v2 31.5 (best open) · TB-4.0 46.2 · GDPval-AA 86.2
• Beats: Kimi K3.1 Pro on FrontierSWE v2 (31.5 vs 29.3); Loses to: Kimi K3.1 Pro on TB-4.0 (46.2 vs 63.3) and DeepSWE (74.2 vs 77.9)
• Why it matters: First Amazon open-weights model at frontier scale, MXFP4 626GB, text-only agent specialist.
🔗 [HF: Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) · [Launch post](https://www.aboutamazon.com/amazon-ergo)

───────────────
**InfiX InfiX-V1-base** (209B / 14B active MoE, MIT, 2026-12-01)
• Key: Pretrain beats DeepSeek-V4-Flash-Base + MiMo-V2.5-Base overall; post-trained variant ≈ DS-V4.1-Flash-1017 in core domains
• Beats: DeepSeek-V4-Flash-Base on overall pretrain; Loses to: nothing claimed at same compute — claim is efficiency, not SOTA
• Why it matters: Frontier-class quality claimed at ~$1M train cost on 13.36T tokens via PACE progressive-growth recipe — arch + training data open.
🔗 [HF: InfiX-ai/InfiX-V1-base](https://huggingface.co/InfiX-ai/InfiX-V1-base) · [Launch post](https://infix.io/news/infix-v1-launch)

───────────────
**Ant Group SingVL S1** (27B + 4B multimodal decision models, Apache 2.0, 2026-12-01)
• Key: Decision Index 0.3: 74.50 text · 84.50 vision · BFCL 97.4 · BANKING77 94.8
• Beats: Most open decision models on vision DI (84.50); Loses to: nothing in its decision-model class this week — top of the DI board tier
• Why it matters: Multimodal (text/JSON + ≤4 images) zero-output-token decision model with elite tool-use rows — decision-model wave keeps accelerating.
🔗 [HF: SingVL_S1_27B](https://huggingface.co/inclusionAI/SingVL_S1_27B) · [Collection](https://huggingface.co/collections/inclusionAI/singvl-s1)

───────────────
**Allen AI DR Tulu 2 4B** (4B deep-research agent, Apache 2.0, 2026-12-01)
• Key: SOTA open DR agent on 9/10 benches (+9.7 avg vs Tongyi DeepResearch); beats Nemotron 3 Super 120B agent by 8+ pts
• Beats: Nemotron 3 Super 120B-A12B agent by 8+ pts at ~1/30 the params; Loses to: none among open DR agents
• Why it matters: Pure-RL (no SFT/distill) agent with fully open weights + DR-Anything env framework + sim corpora — reproducible agentic RL recipe.
🔗 [HF: allenai/DR-Tulu2-4B](https://huggingface.co/allenai/DR-Tulu2-4B) · [HF blog](https://huggingface.co/blog/allenai/dr-tulu2)

───────────────
**T-Tech T-Decision-1 family** (0.8B / 2B / 4B / 9B / 27B decision models, Apache 2.0, 2026-12-01)
• Key: T Decision Index (Russian): 27B 74.30 (vs Qwen3.8 base 64.30); 9B 71.60
• Beats: Best external Copernicus-57B on the 9B track (+0.36); Loses to: SingVL S1 on English-language DI breadth
• Why it matters: Full 0.8B→27B decision-model ladder (27B keeps vision) on Jev-compatible interface — decision models are now a stocked shelf, not a novelty.
🔗 [HF: 27B](https://huggingface.co/t-tech/T-Decision-1-27B) · [Collection](https://huggingface.co/collections/t-tech/t-decision-1)

───────────────
**Allen AI Olmicro suite** (275M / 450M / 810M / 1.4B / 2.7B hybrid base, Apache 2.0, 2026-11-30)
• Key: OlmoBaseEval avg 56.5 (2.7B, vs SmolLM3 3B 56.7 on <½ the tokens); HELMET/RULER lead at 32K
• Beats: SmolLM3 3B on token efficiency (5.27T vs 11.2T tokens at parity); Loses to: SmolLM3 3B narrowly on raw avg (56.5 vs 56.7)
• Why it matters: Fully open (data + code + 1,707 checkpoints), 64K ctx in 1.55GiB — a science artifact as much as a model release.
🔗 [HF blog](https://huggingface.co/blog/allenai/olmicro) · [GitHub](https://github.com/allenai/olmicro)

───────────────
**IBM Granite Vision 5.0 4B** (4B VLM + Docling V2 + Embedding R2 siblings, Apache 2.0, 2026-11-30)
• Key: Top avg across 7 chart/table/KV-extraction benches incl. frontier models; beats open models up to 6× size
• Beats: Open models up to 6× size on doc extraction; Loses to: generalist VLMs outside extraction tasks (specialist by design)
• Why it matters: Chart-to-CSV + table extraction specialist for enterprise document agents, with conversion and embedding siblings.
🔗 [HF: granite-vision-5.0-4b](https://huggingface.co/ibm-granite/granite-vision-5.0-4b) · [IBM Research blog](https://research.ibm.com/blog/new-granite-models-help-agents-put-enterprise-documents-to-work)

───────────────
**Soket AI EKA-1** (26.3B hybrid MoE RASLNet, Apache 2.0, 2026-12-01)
• Key: Vendor card rows vs Qwen3.8-27B + Sarvam-30B on GSM8K/MATH500/coding; 8.93T tokens; 64K ctx
• Beats: unassessed — vendor-reported only, no independent rows yet; Loses to: unassessed
• Why it matters: From-scratch India-built hybrid (Mamba-2 + MoE + MLA) with 256K Unigram Indic tokenizer, 22 scheduled langs — IndiaAI Mission compute story.
🔗 [HF: soketlabs/EKA-1](https://huggingface.co/soketlabs/EKA-1)

───────────────
**ZenteiQ Dhir 2B / 5B** (2.03B dense / 5.09B MoE, Apache 2.0, 2026-12-01)
• Key: Vendor 41-bench protocol: Overall 61.4 (2B) / 64.6 (5B); Indic 53.7/51.2; Agentic 85.9/87.2
• Beats: Every 4B model on Indic (2B first-in-class 13/15); Loses to: larger peers on code/math in absolute terms
• Why it matters: From-scratch on TPUs in India, edge/offline down to Pi 4 — small-model Indic + agentic play.
🔗 [Site](https://zenteiq.ai/dhir/) · [HF collection](https://hf.co/collections/zenteiq-ai/dhir)

## Trends this week

• Decision models are now a category, not a curiosity: 3 of 9 releases (SingVL S1, T-Decision-1 family, plus DR-adjacent Tulu) ship zero-output-token decision interfaces.
• Indic-language push: EKA-1 (26B) and Dhir (2B/5B) both from-scratch builds from India in the same week.
• License trend holds permissive: 8 of 9 releases Apache 2.0 or MIT; only Amazon Ergo uses a bespoke open-weights license.

## Looking ahead

Kimi K3.1-Pro set a new open-weights AA high (55) in early November — watch for K3.1 follow-ups and a full Hy4 to succeed the Hy4-preview; no deep research done beyond the tracker.

**Tracker:** 101 total · file at /home/pi/projects/llm-tracker/releases.md

## See also

[[welcome]] · Tracker: `/home/pi/projects/llm-tracker/releases.md`
