# Strata on R9700: model and quantization for 100+ tok/s coding

> Compiled 2026-12-27 from the Strata v0.2.44 release notes, `docs/NEMOCHONK.md`, the v0.2.42 NemoChonk tables, GitHub issues #7081/#10977/#11502/#11525, PR #7814, the Inkling-2-Mini model card, and independent coding benchmarks. Target: one AMD Radeon AI PRO R9700 (32 GB, gfx1201) with 128 GB DDR4 ECC dedicated to inference; daily work is coding implementation (not planning or design); target throughput is 100+ tok/s.

## TL;DR

- **Latest release: Strata v0.2.44 (2026-12-25), engine 0.1.96.** It is the current AMD HIP / gfx1201 release and specifically improves NemoChonk/Mistral 5 Nano on the R9700; other model families are untouched in this release.
- **Deploy Mistral 5 Nano (`NemoChonk-Nano-95B-A7B`) at `GSQ-RCO-IQ3_S`** (37.22 GiB, 99.9% base quality), with **DMTP-5 drafting on** (the 0.2.44 default), **64K context**, and **`reasoning_effort: "low"`** for implementation work.
- **R9700 measurements for IQ3_S:** 2,579 tok/s prompt at 60K and 2,722 tok/s at 64K; 81.5 tok/s plain decode; 126.2–176.9 tok/s T=1.0 short chat; 118.1 tok/s T=1.0 at 60K; 141–177 tok/s T=0 drafted short; 120.9 tok/s T=0 drafted at 60K. Drafting is what clears 100 tok/s; plain decode alone does not.
- **Memory fit:** 128 GB host RAM holds the entire 37.22 GiB pack, while the 32 GB R9700 gets a **98.5% expert-cache hit at 64K**. Only the remaining ~1.5% expert misses cross PCIe.
- **Speed-first fallback:** `GSQ-RCO-IQ2_XXS` (26.21 GiB, 95.8% quality; 144–174 tok/s T=1.0 short, 139 at 60K, 153–196 drafted, 3,117 tok/s prompt). `GSQ-RCO-IQ2_S` (31.71 GiB, 98.7%) is the balanced build but has no R9700 measurement in the tables reviewed.
- **Inkling-2-Mini rejected for daily coding:** it is fully GPU-resident and the 0.2.23 default (DFlash-2 + fast mode) reported 140.3 tok/s code on R9700, but draft-off single-stream is ~70–78 tok/s, its coding-agent/tool-use quality is lower, and the model card warns about reasoning loops and destructive tool actions. Useful only as a low-VRAM/high-concurrency option.
- **Launch (terminal):** `strata launch --family nemochonk --model GSQ-RCO-IQ3_S --context 64k --yes --no-tui`. For the published container: `ghcr.io/niko1221/strata:0.2.44-rocm-gfx120x` (tag verified present).

## Decision

| Setting | Choice | Reason |
| --- | --- | --- |
| Strata | **v0.2.44 / engine 0.1.96** | Current release; ships the R9700 NemoChonk gains and DMTP-5 defaults. |
| Model | **Mistral 5 Nano / `NemoChonk-Nano-95B-A7B`** | 95.2B total, 6.7B active; highest practical coding quality on this hardware at the target speed. |
| Quantization | **`GSQ-RCO-IQ3_S` (37.22 GiB)** | “Smartest GGUF” at 99.9% base quality; fits in 128 GB host RAM and still exceeds 100 tok/s with drafting. |
| Drafting | **DMTP-5 on** | 100% lossless speculative drafting, default in 0.2.44. Turns 81.5 plain decode into 126.2–176.9 short-chat and 118.1–120.9 at 60K. |
| Context | **64K** | This is the context at which the upstream R9700 figures were measured. Validate 128K/256K locally before using them. |
| Reasoning effort | **`low`** | Implementation work is an edit/build/test loop, not design. Valid levels are `low`, `high`, and `max`; `none`/`off` disables thinking; `medium` maps to `high`, so avoid `medium` when you want low. |
| Host memory | **128 GB ECC dedicated** | Holds the full 37.22 GiB IQ3_S pack in RAM; only ~1.5% expert misses go over PCIe at 64K. |

**Why this combination.** IQ3_S is the quality-first quant that still clears the throughput target. It is larger than IQ2_S and IQ2_XXS, but 128 GB of dedicated host RAM makes capacity a non-issue, and the R9700’s 32 GB VRAM is enough to keep 98.5% of expert accesses on-card at 64K. The only misses are served from host RAM over PCIe, not from SSD, so DDR4 bandwidth is not the primary bottleneck at this context. In practice the 100+ tok/s target is a **drafted-decode** target: plain decode is 81.5 tok/s, while both sampled and greedy drafted runs are above 118 tok/s at 60K and above 126 tok/s at short context.

**Why `low` reasoning.** For implementation tasks, extra thinking tokens mostly add latency per edit/compile/test cycle. `low` preserves a thinking pass without paying the high/max budget; `none`/`off` is reasonable for mechanical edits. Do not select `medium` expecting the middle setting: it maps to `high`.

## Evidence

### Release lineage relevant to this decision

| Release | Engine | What matters here |
| --- | ---: | --- |
| **v0.2.44** (2026-12-25) | 0.1.96 | NemoChonk/Mistral 5 Nano performance and reliability release; DMTP-5 drafting on by default across vendors; R9700 figures below; other model families untouched. |
| v0.2.43 (2026-12-25) | 0.1.95 | Native Tencent Hy4.1-Flash GGUF engine; R9700 measured at only 10–19 tok/s. |
| v0.2.42 (2026-12-24) | 0.1.94 | NemoChonk GSQ-RCO support and 23-GPU tables; IQ3_S 37.22 GiB / 99.9%, IQ2_XXS 26.21 GiB / 95.8%, IQ2_S 31.71 GiB / 98.7%. |
| v0.2.39 (2026-12-23) | 0.1.91 | DeepSeek-V4.1-Flash-1214 support; R9700 measured at 24–28 tok/s plain and 40–45 tok/s drafted. |

Sources: [Strata 0.2.44 release page](https://www.stratat.com/en/releases/v0.2.44), [v0.2.44 GitHub release](https://github.com/Niko1221/Strata/releases/tag/v0.2.44), [v0.2.42 GitHub release](https://github.com/Niko1221/Strata/releases/tag/v0.2.42), [Strata 0.2.43 release page](https://www.stratat.com/en/releases/v0.2.43), [Strata 0.2.39 release page](https://www.stratat.com/en/releases/v0.2.39).

### NemoChonk builds: capacity and quality

| Build | Size | Quality recovery | R9700 measurement status |
| --- | ---: | ---: | --- |
| **`GSQ-RCO-IQ3_S`** | 37.22 GiB | 99.9% | Full R9700 figures; 98.5% expert-cache hit at 64K on 32 GB. |
| `GSQ-RCO-IQ2_XXS` | 26.21 GiB | 95.8% | Speed-first R9700 rows reported; no full context table in the summary reviewed. |
| `GSQ-RCO-IQ2_S` | 31.71 GiB | 98.7% | No R9700 row in the summary reviewed; validate before choosing it. |

Quality is the upstream “base quality” recovery reported by Strata/ISTA-DASLab, not an independent local evaluation. Sizes and quality are from the [v0.2.42 GitHub release](https://github.com/Niko1221/Strata/releases/tag/v0.2.42).

### R9700 speed: IQ3_S vs IQ2_XXS

| Metric | IQ3_S | IQ2_XXS |
| --- | ---: | ---: |
| Prompt reading | 2,579 tok/s @ 60K; **2,722 tok/s @ 64K** | 3,117 tok/s |
| Plain decode | 81.5 tok/s | Not reported in summary |
| T=1.0 short chat (OOTB) | 126.2–176.9 tok/s | 144–174 tok/s |
| T=1.0 at 60K | 118.1 tok/s | 139 tok/s |
| T=0 drafted, short | 141–177 tok/s | 153–196 tok/s |
| T=0 drafted at 60K | 120.9 tok/s | Not reported in summary |
| Expert-cache hit at 64K on 32 GB | 98.5% | Not reported in summary |

`T=1.0` is the sampled chat default; `T=0` is greedy; “drafted” means with DMTP-5 speculative decoding. The IQ3_S R9700 numbers are the out-of-the-box 64K-context figures in the [0.2.44 release](https://www.stratat.com/en/releases/v0.2.44) and [GitHub notes](https://github.com/Niko1221/Strata/releases/tag/v0.2.44). IQ2_XXS figures are from the [v0.2.42 release](https://github.com/Niko1221/Strata/releases/tag/v0.2.42).

**How the 37.22 GiB pack runs on a 32 GB card.** The model is larger than VRAM, so this is a hybrid placement: 128 GB host RAM holds the full pack, the 32 GB card caches the hot experts, and the measured 98.5% hit rate at 64K means about 1.5% of expert accesses miss VRAM and are fetched from host RAM over PCIe. That is why the card can sustain 118–121 tok/s at 60K with drafting even though the weights do not fit wholly in VRAM. The architecture is documented as 95.2B total / 6.7B active in [`docs/NEMOCHONK.md`](https://raw.githubusercontent.com/Niko1221/Strata/v0.2.44/docs/NEMOCHONK.md).

### Inkling-2-Mini (Thinking Machines)

**What it is.** Inkling-2-Mini is a 26.4B-total / 3.4B-active (5.4B looped-active) MoE with 24 layers (the middle 12 looped ×3), 128 experts top-8, 1M context, and Apache 2.0 licensing. Strata ships five builds, all small enough to be fully GPU-resident on a 32 GB card: **SQ-20** (19.4 GB), **SQ-15** (14.3 GB), **SQ-10** (10.5 GB), **GSQ-RCO IQ3_S** (11.4 GB), and **Unsloth UD-Q4_K_XL** (17.6 GB), plus a 0.55 GB DFlash-2 drafter (and a 0.64 GB Vision v2 shard). That leaves plenty of VRAM and host RAM headroom, which makes it attractive for capacity or concurrency, not for maximum single-stream coding quality. Sources: [Inkling-2-Mini model card](https://huggingface.co/thinkingmachines/Inkling-2-Mini), [Strata `docs/MODELS.md`](https://raw.githubusercontent.com/Niko1221/Strata/v0.2.44/docs/MODELS.md), [Strata 0.2.23 release](https://www.stratat.com/en/releases/v0.2.23).

**Quality and agentic behavior.** The model card reports an Artificial Analysis Intelligence Index v5.0 of **20.1** — below Qwen4-35B-A3B (24), Muse Glimmer 1.5 (31), and Mistral 5 Nano (~33–34). Coding-agent results are uneven: SWE-bench Verified 79.2%, but **DeepSWE v1.1 48.2%** (Muse 74.1, Qwen4 63.0, Qwen3.8 58.7) and **Terminal-Bench 4.0 5.6%** (Qwen3.8 24.2, Muse 34.8, Qwen4 21.2). The model card also warns of repetitive reasoning loops, unreliable tool use, and destructive actions without confirmation. For daily implementation work the agentic/tool-use gap is the decisive problem, independent of raw benchmark rank. Source: [Inkling-2-Mini model card](https://huggingface.co/thinkingmachines/Inkling-2-Mini).

**R9700 Linux speed.** Issue [#7081](https://github.com/Niko1221/Strata/issues/7081) measured SQ-20 at 131,072 context with drafting off on engine 0.1.67: single-stream decode ~70.9 mean / 69.7 median tok/s; code 69.4; file_edit 70.6; prefill ~750–780 tok/s up to 16K and ~680 at 50K. Aggregate throughput scaled 62.8 / 88.2 / 116.5 / 131.8 tok/s at 1/2/4/8 slots, while per-request throughput fell to 67.4 / 47.4 / 31.4 / 17.8. DSpark drafting was net zero and added TTFT, matching the issue’s recommendation to leave it off. Strata 0.2.25 lists R9700 Linux Inkling SQ-10 at **77.9 tok/s** with the draft layer off. Strata 0.2.23 replaced DSpark with DFlash-2 on RDNA4/R9700, and its release table reports R9700 SQ-20 v2 defaults at **code 140.3, counting 150.2, JSON 136.7 tok/s** — the only ≥100 single-stream R9700 Inkling figure found in this review. That figure is with the 0.2.23 default drafting/fast mode, which can change exact wording slightly; 0.2.44 did not touch Inkling, and the draft-off baseline remains below 100. Sources: [issue #7081](https://github.com/Niko1221/Strata/issues/7081), [Strata 0.2.25 release](https://www.stratat.com/en/releases/v0.2.25), [Strata 0.2.23 release](https://www.stratat.com/en/releases/v0.2.23).

**Verdict.** Reject for daily coding implementation. It does clear 100 tok/s in one R9700 configuration (0.2.23 default with DFlash-2 + fast mode, code 140.3 tok/s; fast mode can slightly change wording), and draft-off single-stream is below the target. More importantly, the agentic coding quality, tool-use reliability, and destructive-action warnings are worse than NemoChonk. It is a useful niche option only for low-VRAM/high-concurrency serving or when aggregate throughput matters; it is fully GPU-resident and leaves most of the 128 GB host RAM free. Sources: [issue #7081](https://github.com/Niko1221/Strata/issues/7081), [Inkling-2-Mini model card](https://huggingface.co/thinkingmachines/Inkling-2-Mini).

### Rejected and alternate options

| Model / build | Why considered | R9700 / local evidence | Verdict |
| --- | --- | --- | --- |
| **Muse Glimmer 1.5 30B** | Best coding quality among the local options: AA Intelligence Index 31; Terminal-Bench 4.1 34.8%; FrontierCode-AA 2.0 26.2%; DeepSWE 74.1%. | HIP decode issue [#10977](https://github.com/Niko1221/Strata/issues/10977) measured 15–24 tok/s direct and 44.9 tok/s median real chat; the llama.cpp path is 74.1 tok/s. Still below 100+ and below NemoChonk’s drafted speed. | Rejected for the 100+ target; quality fallback if the speed bar drops. See [AA article](https://artificialanalysis.ai/de/articles/meta-muse-glimmer-1-5), [GSQ-RCO GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF), [local benchmark repo](https://github.com/ekamioka/llm-opensource-benchmark), and [RTX 4090 coding comparison](https://github.com/Howard159357/rtx4090-local-vs-cloud-coding-benchmark). |
| **Qwen4-35B-A3B Balanced** | Fast newer MoE; R9700 code measured 125.8 tok/s default / 180.7 tok/s with `STRATA_R9700_Q4_MTP_TREE=0` ([#11525](https://github.com/Niko1221/Strata/issues/11525)); 110.7 tok/s coding-agent follow-up with MTP ([PR #7814](https://github.com/Niko1221/Strata/pull/7814)). | Meets the speed target, but artificial-analysis quality is lower: AA 24 vs NemoChonk’s 33–34. | Rejected on quality vs NemoChonk; speed alone is not the constraint. |
| **Qwen3.8-Flash-Next** | Proven on this host; IQ3_S holds 50 GB of experts in RAM; older R9700 code measurement ~95 tok/s. | Still usable, but older and lower quality than the current NemoChonk option. Strata 0.2.44 leaves this family untouched. | Rejected for a new deployment; keep as a known-good baseline/rollback. See [`docs/MODELS.md`](https://raw.githubusercontent.com/Niko1221/Strata/v0.2.44/docs/MODELS.md) and [`docs/QUANTS.md`](https://raw.githubusercontent.com/Niko1221/Strata/v0.2.44/docs/QUANTS.md). |
| **Tencent Hy4.1-Flash** | Large native model; dedicated Hy4 engine added in 0.2.43. | R9700 measured at 10–19 tok/s decode. | Rejected: far below the 100+ target. [v0.2.43 release](https://www.stratat.com/en/releases/v0.2.43). |
| **DeepSeek-V4.1-Flash-1214** | Large 1M-context model; supported in 0.2.39. | R9700 measured at 24–28 tok/s plain and 40–45 tok/s drafted. | Rejected: too slow for daily implementation. [v0.2.39 release](https://www.stratat.com/en/releases/v0.2.39). |
| **Inkling-2-Mini (Thinking Machines)** | 26.4B total / 3.4B active; 1M context; five small builds (SQ-20 19.4 GB, SQ-15 14.3 GB, SQ-10 10.5 GB, IQ3_S 11.4 GB, UD-Q4_K_XL 17.6 GB) plus 0.55 GB DFlash-2; fully GPU-resident on 32 GB. | Draft-off R9700 SQ-20: ~70.9 mean tok/s, code 69.4; 0.2.25 draft-off SQ-10: 77.9 tok/s; 0.2.23 default with DFlash-2: code 140.3 tok/s. Quality: AA 20.1, DeepSWE 48.2%, Terminal-Bench 4.0 5.6%; model card warns of reasoning loops and unreliable/destructive tool use. | Rejected for daily implementation: agentic quality/tool-use risk outweighs the low VRAM use; useful only as a low-VRAM/high-concurrency option. [issue #7081](https://github.com/Niko1221/Strata/issues/7081), [0.2.23](https://www.stratat.com/en/releases/v0.2.23), [0.2.25](https://www.stratat.com/en/releases/v0.2.25), [model card](https://huggingface.co/thinkingmachines/Inkling-2-Mini). |
| **NemoChonk `GSQ-RCO-IQ2_XXS`** | Speed-first NemoChonk build; 26.21 GiB, 95.8% quality. | 144–174 tok/s T=1.0 short, 139 at 60K, 153–196 drafted, 3,117 tok/s prompt. | Fallback if IQ3_S misses 100+ on the actual host or if RAM pressure appears; quality drops 4.1 points vs IQ3_S. [v0.2.42 release](https://github.com/Niko1221/Strata/releases/tag/v0.2.42). |
| **NemoChonk `GSQ-RCO-IQ2_S`** | Balanced NemoChonk build; 31.71 GiB, 98.7% quality. | No R9700 measurement in the summaries reviewed. | Not selected: IQ3_S is only 5.5 GiB larger, fits in 128 GB RAM, and has higher quality; validate IQ2_S only if IQ3_S misses the target. [v0.2.42 release](https://github.com/Niko1221/Strata/releases/tag/v0.2.42). |

## Caveats and checks

- **Linux gfx1201 ROCm packaging risk.** Issue [#11502](https://github.com/Niko1221/Strata/issues/11502) reports a SIGSEGV in the bundled `libamdhip64.so.7` for the Linux `hip-rx9070` 0.1.94 packages on gfx1201; system ROCm 10.2 was the working workaround. Verify the 0.1.96 package on this host (or fall back to system ROCm) before treating the upstream speed numbers as guaranteed.
- **64K, not 128K/256K.** The R9700 figures are 64K-context figures. Longer contexts increase KV memory and pressure the expert cache; measure 128K/256K locally if the coding agent needs them.
- **Drafting must actually be on.** The 100+ tok/s result depends on DMTP-5 speculative decoding. Check the startup log after launch; plain decode is 81.5 tok/s. Both T=1.0 sampled and T=0 greedy drafted runs are above 100 tok/s at short and 60K contexts in the upstream table.
- **Release scope.** Strata 0.2.44 changes NemoChonk/Mistral 5 Nano and leaves Hy4.1-Flash, Qwen4, DeepSeek, Muse-Glimmer, Inkling-2-Mini, and Ling-3.2 untouched. Do not expect this release to fix the other models’ R9700 speeds.
- **Version numbering is not aligned.** The app is 0.2.44 while the engine and Control are 0.1.96; component engines for untouched model families can remain on earlier 0.1.x builds.
- **Upstream measurements, not this box.** The 2,579/2,722 prompt and 81.5/118–177 decode figures are Strata’s published R9700 measurements. They do not yet replace a local benchmark on this exact host/OS/ROCm stack.
- **Preview status and quality metric.** `NemoChonk-Nano-95B-A7B` is documented by Strata as a preview checkpoint; “99.9% base quality” is the upstream recovery metric, not an independent evaluation.

## Sources

- [Strata 0.2.44 release page](https://www.stratat.com/en/releases/v0.2.44)
- [Strata v0.2.44 GitHub release](https://github.com/Niko1221/Strata/releases/tag/v0.2.44)
- [Strata v0.2.42 GitHub release](https://github.com/Niko1221/Strata/releases/tag/v0.2.42)
- [Strata 0.2.43 release page](https://www.stratat.com/en/releases/v0.2.43)
- [Strata 0.2.39 release page](https://www.stratat.com/en/releases/v0.2.39)
- [Strata `docs/NEMOCHONK.md` at v0.2.44](https://raw.githubusercontent.com/Niko1221/Strata/v0.2.44/docs/NEMOCHONK.md)
- [Strata `docs/MODELS.md` at v0.2.44](https://raw.githubusercontent.com/Niko1221/Strata/v0.2.44/docs/MODELS.md)
- [Strata `docs/QUANTS.md` at v0.2.44](https://raw.githubusercontent.com/Niko1221/Strata/v0.2.44/docs/QUANTS.md)
- [Strata issue #10977 (Muse Glimmer R9700 HIP decode)](https://github.com/Niko1221/Strata/issues/10977)
- [Strata issue #7081 (Inkling-2-Mini R9700 speculative decoding and concurrency)](https://github.com/Niko1221/Strata/issues/7081)
- [Strata issue #11502 (Linux gfx1201 bundled ROCm lib crash)](https://github.com/Niko1221/Strata/issues/11502)
- [Strata issue #11525 (Qwen4 R9700 code numbers)](https://github.com/Niko1221/Strata/issues/11525)
- [Strata PR #7814 (Qwen4 R9700 coding-agent follow-up)](https://github.com/Niko1221/Strata/pull/7814)
- [Strata 0.2.23 release page](https://www.stratat.com/en/releases/v0.2.23)
- [Strata 0.2.25 release page](https://www.stratat.com/en/releases/v0.2.25)
- [Inkling-2-Mini model card](https://huggingface.co/thinkingmachines/Inkling-2-Mini)
- [Muse Glimmer 1.5 30B GSQ-RCO GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF)
- [Artificial Analysis: Muse Glimmer 1.5](https://artificialanalysis.ai/de/articles/meta-muse-glimmer-1-5)
- [ekamioka/llm-opensource-benchmark](https://github.com/ekamioka/llm-opensource-benchmark)
- [Howard159357/rtx4090-local-vs-cloud-coding-benchmark](https://github.com/Howard159357/rtx4090-local-vs-cloud-coding-benchmark)
