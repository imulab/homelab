# Strata on R9700 for daily chores: files, media lookup, general agent work

> Compiled 2026-12-27 from the Strata v0.2.44 / v0.2.42 release tables, `research/strata-r9700-coding-model-100tps.md`, the Mistral 5 Nano and Qwen4 model cards, and independent agent/tool benchmarks. Target: one AMD Radeon AI PRO R9700 (32 GB, gfx1201) + 128 GB DDR4 ECC; daily work is chores (sorting files, finding a movie, small scripts, tool-driven lookups), not coding implementation; target 100+ tok/s for one stream.

## TL;DR

- **Use Mistral 5 Nano / `NemoChonk-Nano-95B-A7B` at `GSQ-RCO-IQ2_XXS`** for daily chores: 26.21 GiB, **100% VRAM-resident** on the 32 GB card, 95.8% base quality, and R9700 measured **144–174 tok/s** short / **139 tok/s at 60K**, with DMTP-5 drafting **153–196 tok/s** and prompt reading **3,117 tok/s**.
- **Why the smaller quant now:** chores are simpler than coding implementation, so the extra 4.1 quality points of IQ3_S are less valuable than having zero expert misses over PCIe and the fastest prompt/decode. 128 GB host RAM is no longer needed for experts; it is there for conversation cache and context headroom.
- **Keep reasoning low:** `reasoning_effort: "low"` for ordinary chores; `none`/`off` for deterministic commands like “move all `*.mkv` into `Movies/`”; `high` only for ambiguous media queries or multi-step cleanup. NemoChonk accepts `low | high | max`; `medium` maps to `high`.
- **Alternative for computer-use / script-heavy chores: Qwen4-35B-A3B Balanced.** It is fully VRAM-resident, 1M context, multimodal, purpose-built for long-horizon agentic work, and measured 125.8 tok/s code / 134.5 short with `STRATA_R9700_Q4_MTP_TREE=0`. Its general intelligence is lower (AA ~24 vs NemoChonk ~34), so it is a second choice for movie-title ambiguity but reasonable for OS/file automation.
- **Do not use Inkling-2-Mini for file chores without strict sandboxing:** despite 140.3 tok/s code in one R9700 config, the model card warns about reasoning loops and destructive tool actions; agentic quality is lower.
- **Muse Glimmer 1.5** remains the quality leader for coding but does not hit 100+ on the R9700 HIP path today (15–24 tok/s direct / 44.9 median chat; llama.cpp 74.1 tok/s).

## Decision table

| Setting | Choice |
| --- | --- |
| Strata | v0.2.44, engine 0.1.96 |
| Model | Mistral 5 Nano / `NemoChonk-Nano-95B-A7B` (Preview) |
| Quant | **`GSQ-RCO-IQ2_XXS`** (26.21 GiB, 95.8% base quality, 100% VRAM) |
| Drafting | DMTP-5 on (default in 0.2.44) |
| Context | 64K–128K; the 64K R9700 numbers are measured, 128K should be validated |
| Reasoning | `low` default; `none` for mechanical file operations; `high` for ambiguous lookups |
| Launch | `strata launch --family nemochonk --model GSQ-RCO-IQ2_XXS --context 64k --yes --no-tui` |

## Why IQ2_XXS beats IQ3_S for chores

| Metric on R9700 32 GB | IQ2_XXS | IQ3_S |
| --- | ---: | ---: |
| Size | 26.21 GiB | 37.22 GiB |
| Base quality | 95.8% | 99.9% |
| VRAM residency | **100%** (`0` misses) | 98.5% expert-cache hit at 64K |
| Short decode T=1.0 | **144–174 tok/s** | 126.2–176.9 tok/s |
| Decode T=1.0 @ 60K | **139 tok/s** | 118.1 tok/s |
| Drafted T=0 short | **153–196 tok/s** | 141–177 tok/s |
| Prompt reading | **3,117 tok/s** | 2,579 tok/s @ 60K / 2,722 @ 64K |

Sources: [Strata v0.2.44](https://github.com/Niko1221/Strata/releases/tag/v0.2.44), [v0.2.42](https://github.com/Niko1221/Strata/releases/tag/v0.2.42), [daily-coding note](strata-r9700-coding-model-100tps.md).

The trade is quality vs. locality. IQ2_XXS keeps the whole model on the card, so every token is served at VRAM speed and prompt reading is ~20% faster. For “find the movie with the guy from that heist film” the IQ3_S extra quality could help, but IQ2_XXS is still 95.8% recovery of a model with AA Intelligence Index ~34 and strong automation/agent scores. Keep IQ3_S as the quality fallback if you see ambiguous-title misses; `GSQ-RCO-IQ2_S` (31.71 GiB, 98.7%, Balanced badge) is between them but has no R9700 measurement in the reviewed tables.

## NemoChonk is still the right family for chores

The model is a 95.2B-total / 6.7B-active MoE with 1M context, text + image input, tool calling, and tunable reasoning. Mistral’s model card reports:

- AA Intelligence Index v5.0.2: **35.6** (AA independent page: **34**)
- AA-Briefcase v1.1: **54.6**
- AutomationBench-AA: **70.2**
- Terminal-Bench 4.1: **32.8**
- AA Coding Agent Index v2.1: **31.1**

For daily chores, AutomationBench and AA-Briefcase are the more relevant rows. Qwen4-35B-A3B is lower on both (AutomationBench 57.9, AA-Briefcase 49.4), while NemoChonk is higher on general intelligence. [Mistral model card](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview), [AA model page](https://artificialanalysis.ai/models/mistral-5-0-nano).

## Qwen4-35B-A3B as the script/computer-use alternative

Qwen4-35B-A3B is a 35B / 3B-active multimodal MoE with a 1M context and explicit long-horizon agentic/OS-work focus. On R9700 Balanced:

- code 125.8 tok/s default, **180.7 tok/s** with `STRATA_R9700_Q4_MTP_TREE=0`
- short answer 99.1 default, **134.5 tok/s** with the same switch
- email 112.4 default, **153.5 tok/s** with the switch
- prompt reading ~3.9K tok/s at 4K, ~3.9K at 16K without MTP (2.5K–2.8K with MTP)
- fully fit in 32 GB VRAM

It is a good choice if your chores are mostly **OS/desktop automation and small scripts** and you want a smaller, faster-loading model with native tool calling. It is weaker at open-ended world knowledge and reasoning (AA ~24), so “find a movie” by fuzzy description is more likely to need NemoChonk. Sources: [Qwen4 model card](https://huggingface.co/Qwen/Qwen4-35B-A3B), [issue #11525](https://github.com/Niko1221/Strata/issues/11525), [PR #7814](https://github.com/Niko1221/Strata/pull/7814).

## Inkling-2-Mini: faster but not the right tool for chores

Inkling-2-Mini can exceed 100 tok/s on R9700 in one configuration: Strata 0.2.23 reports SQ-20 v2 defaults (DFlash-2 + fast mode) at **code 140.3 / counting 150.2 / JSON 136.7 tok/s**. Draft-off single-stream is ~70–78 tok/s. But its agentic/tool-use profile is the problem: AA Index 20.1, DeepSWE 48.2%, Terminal-Bench 4.0 5.6%, and the model card warns about repetitive reasoning loops and destructive actions such as overwriting files without confirmation. For sorting files, that risk is unacceptable without a sandbox and confirmation gate. Sources: [v0.2.23](https://www.stratat.com/en/releases/v0.2.23), [issue #7081](https://github.com/Niko1221/Strata/issues/7081), [model card](https://huggingface.co/thinkingmachines/Inkling-2-Mini).

## Operational notes

- **Keep the model out of raw file deletion.** Expose narrow tools (`list_dir`, `search_files`, `move_file`, `rename_file`) or require dry-run/confirmation. The `saysdone` honesty benchmark found both NemoChonk and Qwen4 near 21/22 solved tasks, but local agents can still falsely claim completion; verify on disk. [saysdone](https://pypi.org/project/saysdone/)
- **Vision is CPU by default on ≤32 GB discrete cards** for NemoChonk, so if a chore requires image/poster recognition, expect CPU latency; Qwen4 may be preferable if visual lookup is frequent.
- **Linux gfx1201 ROCm caveat** from issue #11502 still applies to the bundled hip-rx9070 package; verify the 0.1.96 package or use system ROCm 10.2. [issue #11502](https://github.com/Niko1221/Strata/issues/11502)
- **Use `--vision off`** if no image input is needed, to avoid downloading/loading the 1.62 GiB Vision shard and its CPU memory use.

## Sources

- [Strata v0.2.44](https://github.com/Niko1221/Strata/releases/tag/v0.2.44)
- [Strata v0.2.42](https://github.com/Niko1221/Strata/releases/tag/v0.2.42)
- [Strata v0.2.23](https://www.stratat.com/en/releases/v0.2.23)
- [Strata issue #11525](https://github.com/Niko1221/Strata/issues/11525)
- [Strata issue #11502](https://github.com/Niko1221/Strata/issues/11502)
- [Strata issue #7081](https://github.com/Niko1221/Strata/issues/7081)
- [Mistral 5 Nano model card](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)
- [Mistral 5 Nano on Artificial Analysis](https://artificialanalysis.ai/models/mistral-5-0-nano)
- [Qwen4-35B-A3B model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- [Inkling-2-Mini model card](https://huggingface.co/thinkingmachines/Inkling-2-Mini)
- [saysdone honesty benchmark](https://pypi.org/project/saysdone/)
- [Coding-focused note](strata-r9700-coding-model-100tps.md)
