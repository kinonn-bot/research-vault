---
title: "Open-weight LLM Weekly Recap — week of 2026-12-21–2026-12-27"
date: 2026-12-26
week_start: 2026-12-21
week_end: 2026-12-27
release_count: 5
tracker_total: 128
tags: [research, llm, open-weight, weekly-recap]
source: /home/pi/projects/llm-tracker/releases.md
---

## Open-weight LLM week of 2026-12-21–2026-12-27 (5 releases)

### Headline

Zhipu's GLM-5.4 is the week's structural bet: a ~750B-class Loop Transformer that loops 28 weight-shared middle layers twice instead of scaling depth, posting an independent AA Intelligence Index of 37 at Max and 46.5% on Terminal-Bench 4.1 (vs GLM-5.3's 40.9%). The rest of the week is efficient post-training on existing bases — a capability–safety agent pair from Ant Group, a dense Sage sibling that beats its Qwen base on 16 of 18 vendor rows — plus a small decision model and a looped-recurrence 4B.

### Releases (ranked by impact)

#### Zhipu (Z.ai) GLM-5.4 (~750B-class MoE Loop Transformer, 78 layers with 28 looped ×2, hidden 6144, sparse attention, 1M ctx, text+image+video in, GLM-5.4 License MIT-style, 2026-12-23)

- Key benchmarks: AA Intelligence Index 37 independent at Max (27 at low; vs GLM-5.3 32, DeepSeek V4.1-Flash-1214 ~41) · Terminal-Bench 4.1 46.5% AA / 44.2% Claude Code (vs GLM-5.3 40.9%) · FrontierCode-AA 2.0 28.2 · AutomationBench-AA 57.6–69.4 by harness · BenchLM 65.7/100 #41/227 (Coding #35)
- Beats: its predecessor GLM-5.3 on AA Index (37 vs 32) and TB-4.1 (46.5 vs 40.9). Loses to: DeepSeek V4.1-Flash-1214 on AA Index (~41) and TB-4.1 (61.1, Dec 14 snapshot)
- Why it matters: First Loop-Transformer flagship — gated progressive updates plus hybrid KV and sparse-index reuse cut effective depth cost while keeping a 1M-context multimodal surface. API since Nov 23, weights landed Dec 23 at $1.40/$4.40 per M tokens; no vendor GPQA/MMLU in the card (blog table is image-only).
🔗 [HF: zai-org/GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) · [BF16](https://huggingface.co/zai-org/GLM-5.4-BF16) · [Blog](https://z.ai/blog/glm-5.4) · [AA](https://artificialanalysis.ai/models/glm-5-4) · [BenchLM](https://benchlm.ai/models/glm-5-4)

#### Ant Group (inclusionAI) Agent-Venus-35BA3B / 125BA6B (35B 3B-active MoE on Qwen4-35B-A3B base, Apache 2.0 / 125B 6B-active on Qwen3.8-Flash-Next base, Qwen Community 1.0; multimodal, 256K ctx, 2026-12-22)

- Key benchmarks: 20-bench capability mean 64.3 (35B) / 68.2 (125B) vs DeepSeek-V4.1-Flash-1017 64.7, Qwen4-35B-A3B base 57.3 · MCP-Atlas 85.7 / 89.8 (vs 83.9) · OSWorld-Verified 83.1 / 85.9 (vs 75.2) · Terminal-Bench 2.1 86.7 / 88.8 (vs 87.6) · Behavioral safety 81.6 / 85.6 (vs 80.5 best baseline) · AA Safety Index 75.8 / 77.9 (vs 68.2 GLM-5.3-Flash)
- Beats: DeepSeek-V4.1-Flash-1017 on capability mean at 125B (68.2 vs 64.7) and on safety (77.9 vs 68.2 AA Safety). Loses to: no independent rows yet — vendor same-harness table plus AA Safety reproduction only
- Why it matters: Explicit capability–safety co-optimization for tool/file/browser/GUI agents — safety is trained as a frontier objective, not an afterthought, and the 125B still clears the DeepSeek reference mean it is compared against.
🔗 [HF 35B](https://huggingface.co/inclusionAI/Agent-Venus-35BA3B) · [HF 125B](https://huggingface.co/inclusionAI/Agent-Venus-125BA6B) · [Project page](https://www.inclusion-ai.org/Agent-Venus/) · [GitHub](https://github.com/inclusionAI/Agent-Venus)

#### Shanghai AI Lab (InternScience) Sage-A1.5-27B (27B dense multimodal, Qwen3.8-27B backbone, 262K ctx → 512K YaRN, Apache 2.0, 2026-12-22)

- Key benchmarks: GAIA 93.2 (vs Qwen3.8-27B 87.4, Kimi K3 92.2) · BrowseComp 85.6 (vs 80.3 / 91.2) · DeepSWE 61.1 (vs 42.2 / 67.5) · SWE-bench Pro 62.9 (vs 61.7 / 63.3) · MLE-Lite 77.3 ties GPT-5.6-sol (vs 65.9) · IFBench 73.5 (vs 79.5)
- Beats: its Qwen3.8-27B base on 16 of 18 vendor rows, including DeepSWE +18.9. Loses to: Kimi K3 on BrowseComp (85.6 vs 91.2) and DeepSWE (61.1 vs 67.5)
- Why it matters: Dense sibling to the Oct 15 Sage-A1.5 35B-MoE — subagent orchestration plus in-CoT verification lifted a 27B dense model past several larger systems on agent/science rows, at Apache 2.0.
🔗 [HF: InternScience/Sage-A1.5-27B](https://huggingface.co/InternScience/Sage-A1.5-27B) · [Homepage](https://alpha-innovator.github.io/Sage-A1.5-27B/) · [Tech report](https://arxiv.org/abs/2610.28578)

#### SenseTime (SenseNova) SenseNova-Decision-4B (4B multimodal decision model, Qwen3.5-4B vision-language backbone, text+image+video in, 256K ctx, Apache 2.0, 2026-12-23)

- Key benchmarks: Decision Index 0.4.1 Text Public 75.80 · Vision Public 79.02 (#1 among 4B-scale) · Tools & Automation 90.15 · Knowledge & Reasoning 65.30 · RefCOCO Acc@0.5 90.97% / mIoU 82.71
- Beats: prior 4B-scale decision models on the public Decision Index suites. Loses to: no independent board entry yet — vendor-reported public suites
- Why it matters: Decision models keep shrinking without giving up the frontier — a 4B one-forward-pass JSON/bbox/temporal-grounding model (~6GB VRAM GGUF-Q8) posts the top 4B-scale public scores, extending the Sage-Decision-1.5 / Clef-2 line from last week.
🔗 [HF: sensenova/SenseNova-Decision-4B](https://huggingface.co/sensenova/SenseNova-Decision-4B) · [GitHub](https://github.com/OpenSenseNova/SenseNova-Decision)

#### NVIDIA Nemotron-Labs Dory2.0-4B (4B dense looped, hybrid gated-delta-product + attention, 14-layer input + 24-layer shared block looped ×k≤4 + 14-layer output, 256K ctx, OpenMDW-1.1, 2026-12-22)

- Key benchmarks: At K=4 loops — SWE-bench Verified 65.5 (vs Dory1.0 4-loop 61.8, Qwen3.5-9B 61.0, Qwen3.6-35B-A3B 69.9) · AIME25 94.6 (vs 91.1 Dory1.0) · GPQA 75.6 (vs 72.2 Dory1.0, 85.4 Qwen3.6) · Terminal-Bench 2.1 30.1 (vs 22.2 Dory1.0) · IFBench 76.0 · AA-LCR 73.0 best of chart
- Beats: Dory1.0 on every looped row and Qwen3.5-9B on SWE-bench Verified at under half the parameters. Loses to: Qwen3.6-35B-A3B on SWE-bench Verified (65.5 vs 69.9) and GPQA (75.6 vs 85.4)
- Why it matters: Elastic Latent Recurrence — 1→4 loops from one checkpoint, −44% output tokens, KV held at the 1-loop footprint via last-loop caching. Compute-per-token becomes a runtime dial instead of a model swap; successor to the Oct 16 Dory1.0-4B.
🔗 [HF BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16) · [NVIDIA labs blog](https://research.nvidia.com/labs/nemotron/dory2.0/) · [arXiv 2610.12582](https://arxiv.org/abs/2610.12582)

### Trends this week

- Recurrence is the architecture story at both ends of the scale ladder: GLM-5.4 loops 28 shared layers ×2 at ~750B, and Dory2.0-4B loops a shared block up to ×4 at 4B — weight sharing traded for depth in both cases.
- Four of five releases are post-training on someone else's base (Qwen4, Qwen3.8, Qwen3.5): Ant Group, Shanghai AI Lab, and SenseTime all ship Apache-2.0 fine-tunes rather than new pretraining runs.
- Decision models compounded again (SenseNova-Decision-4B joins Sage-Decision-1.5 and Clef-2), and safety became a headline metric — Agent-Venus leads its vendor table on AA Safety Index, not just capability.

### Looking ahead

No rumored releases were noted in the tracker this week. The two Dec 17 Mistral 5 previews (Nano 95B-A7B, Flash 422B-A24B) are still marked preview, so a GA drop there, and DeepSeek's expected V4.1-Pro tier, remain the most likely near-term follow-ons.

Tracker: 128 total · file at /home/pi/projects/llm-tracker/releases.md

## See also

- [[welcome]]
- Tracker: `/home/pi/projects/llm-tracker/releases.md`
