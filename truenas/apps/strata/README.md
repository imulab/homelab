# Strata deployment runbook

One Strata endpoint on the TrueNAS box, now targeting **Strata 0.2.44** with the
published `ghcr.io/niko1221/strata:0.2.44-rocm-gfx120x` image. It serves
**Mistral 5 Nano / NemoChonk-Nano-95B-A7B at `GSQ-RCO-IQ2_XXS`** at **131072**
context on one Radeon AI PRO R9700 (RDNA4, gfx1201) in Docker. The model is
pre-seeded on the Optane and mounted read-only at `/models/nemochonk-iq2_xxs`;
the 128 GB of host RAM is no longer needed to hold experts, because IQ2_XXS is
100% VRAM-resident.

**Preflight status (2026-12-27):** image `0.2.44-rocm-gfx120x` is pulled on the
box (digest `sha256:cac4d1f20af63aca2fe333fffe33a0aaf78a425554ff4e1dc91c14c717507014`),
and the image contains `strata-nemochonk` **0.1.96** for `gfx1200/gfx1201`
(`rocm7.14.1`). NemoChonk IQ2_XXS, DMTP-5, Vision and tokenizer are pre-seeded
on the Optane at `/mnt/cistern/apps/strata/models/nemochonk-iq2_xxs` and
mounted read-only at `/models/nemochonk-iq2_xxs`. The running container is
still **0.2.17 / Swift 1.5 IQ3_S** until the stack is manually redeployed in
Dockhand.

| | |
|---|---|
| Model | Mistral 5 Nano / `NemoChonk-Nano-95B-A7B` (Preview), pre-seeded on cistern |
| Quant | `GSQ-RCO-IQ2_XXS` (26.21 GiB, 95.8% base quality) |
| Context | 131072 (start; 64K is the measured release context) |
| KV | bf16 (NemoChonk takes bf16, q8_0 or q4_0; int8 is Qwen-only) |
| Vision | cpu (no VRAM) |
| Drafting | DMTP-5 (`STRATA_DRAFTING=mtp` on first start) |
| Image | `ghcr.io/niko1221/strata:0.2.44-rocm-gfx120x` |
| Engines | main `strata` 0.1.94; `strata-nemochonk` 0.1.96 |
| API key | mandatory, unchanged |
| Auto-start | yes (`restart: unless-stopped`) |
| Host port | `192.168.20.11:27182 -> 8080` |

## Why NemoChonk IQ2_XXS

NemoChonk is a 95.2B-total / 6.7B-active MoE with 1M native context, tool
calling and vision. IQ2_XXS is the build that fits the full model on the 32 GB
card:

| On R9700 32 GB | IQ2_XXS | IQ3_S (quality fallback) |
| --- | ---: | ---: |
| Size | 26.21 GiB | 37.22 GiB |
| Base quality | 95.8% | 99.9% |
| VRAM residency | **100%, 0 expert misses** | 98.5% cache hit @ 64K |
| Short decode T=1.0 | **144–174 tok/s** | 126–177 tok/s |
| T=1.0 @ 60K | **139 tok/s** | 118 tok/s |
| Drafted T=0 | **153–196 tok/s** | 141–177 tok/s |
| Prompt reading | **3,117 tok/s** | 2,579–2,722 tok/s |

The previous abliterated Swift 1.5 IQ3_S stack measured roughly **68–98 tok/s**
(typical ~75–87) on this box with ~90% expert-cache hits. IQ2_XXS trades the
last quality points for full VRAM residency, faster prompt reading and a
steady >100 tok/s target. IQ3_S remains the fallback if fuzzy media queries
need more quality; it needs the RAM expert spill and is slower.

`GSQ-RCO-IQ2_S` (31.71 GiB, 98.7%) is between them and is marked "Balanced" by
Strata, but has no R9700 measurement in the reviewed release tables. Validate
it before replacing IQ2_XXS if IQ2_XXS quality is insufficient.

## What changed from 0.2.17 / Swift

- Image bumped from `0.2.17-rocm-gfx120x` to `0.2.44-rocm-gfx120x`. No local
  compile; the image bundles the model shape engines.
- Default family/model changed from `swift` / `IQ3_S` to `nemochonk` / `IQ2_XXS`.
- Context starts at **131072** instead of 262144. Raise it only after
  validating VRAM headroom; Hermes `context_length` must match.
- `STRATA_MODEL_PATH` now defaults to `/models/nemochonk-iq2_xxs`, the
  pre-seeded Optane folder. The previous default
  (`/models/sc117-swift-IQ3_S`) would silently override the new family/model
  and serve Swift.
- `STRATA_DRAFTING` defaults to `mtp` so the pre-seeded DMTP-5 drafter is
  used; `auto` never downloads a drafter.
- `PRESET` defaults to `nemochonk`. The old Swift launch lives at
  `state/strata/launch/docker.json`; Strata refuses to overwrite one model's
  saved launch with another, so the new stack uses its own preset name and
  keeps `docker` for rollback.
- Vision defaults to `cpu` on the 32 GB card (no VRAM cost). Set `off` if
  image input is not needed.
- The Swift pre-seed remains untouched on `/mnt/cistern/apps/strata/models`
  for rollback. The new NemoChonk pre-seed sits beside it at
  `nemochonk-iq2_xxs/`.

## Preflight and Dockhand deployment

The image pull, image verification and model prefetch were automated on
2026-12-27:

```sh
sudo docker pull ghcr.io/niko1221/strata:0.2.44-rocm-gfx120x
sudo docker image inspect ghcr.io/niko1221/strata:0.2.44-rocm-gfx120x \
  --format '{{.Id}} {{.Created}} {{.Size}}'
sudo docker run --rm --entrypoint sh ghcr.io/niko1221/strata:0.2.44-rocm-gfx120x \
  -c 'ls -1 /opt/strata/components/shapes/nemochonk/engine'
# 0.1.96-linux-x86_64-hip-rx9070

sudo find /mnt/cistern/apps/strata/models/nemochonk-iq2_xxs -maxdepth 2 \
  -printf '%s %p\n' | sort -nr
# NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-IQ2_XXS.gguf  28141301344
# NemoChonk-Nano-95B-A7B-Vision.strata                1742110720
# NemoChonk-Nano-95B-A7B-DMTP5.strata                 1075544064
# tokenizer/...                                         ~56 MB
```

Manual redeploy steps in Dockhand:

1. Update the stack source in Dockhand from this repo (compose/README/.env.example).
2. Set the env panel to the values in `.env.example`:
   ```dotenv
   STRATA_IMAGE_TAG=0.2.44-rocm-gfx120x
   PRESET=nemochonk
   STRATA_FAMILY=nemochonk
   STRATA_MODEL=IQ2_XXS
   STRATA_CONTEXT=131072
   STRATA_KV=bf16
   STRATA_VISION=cpu
   STRATA_DRAFTING=mtp
   STRATA_MODEL_PATH=/models/nemochonk-iq2_xxs
   ```
   Preserve the existing `STRATA_API_KEY`, `STRATA_BIND_ADDRESS`,
   `STRATA_PUBLISHED_PORT=27182`, `STRATA_RENDER_GID=107`,
   `STRATA_DATA_PATH=/mnt/puddle/apps/strata`,
   `STRATA_MODELS_PATH=/mnt/cistern/apps/strata/models`, and `TZ`.
3. **Stop the old container first** and wait for its memory to release. On
   2026-12-27 the box had 251 GiB total but only 24 GiB available while Swift
   held 101.5 GiB:
   ```sh
   sudo docker stop strata          # may take up to 120 s
   free -h
   sudo docker ps --filter name=strata
   ```
4. Deploy the stack in Dockhand. First start reads the pre-seeded IQ2_XXS,
   DMTP-5, Vision and tokenizer from `/models/nemochonk-iq2_xxs` and loads the
   model into VRAM; no model download is expected. `docker ps` shows `starting`
   during the load; the healthcheck start period is 2 h.
5. Watch:
   ```sh
   sudo docker logs -f strata
   ```
   Expected: NemoChonk engine 0.1.96, model verify/load, 100% VRAM residency,
   DMTP-5 active, `Ready`.

## Data layout

| Path | Contents |
| --- | --- |
| `/data/Strata-data` | run state and any converted tokenizer (`tokenizer-serve`) |
| `/data/state` | presets, tuning, the API key |
| `/data/install` | run settings, logs |
| `/data/home` | app home |
| `/models` | read-only mount of `/mnt/cistern/apps/strata/models`; holds the NemoChonk pre-seed and the Swift rollback pre-seed |

The old `Strata-data` contents (Swift pack, Swift MTP, 32 GB of conversation
spill) remain in place after the upgrade. They are not used by NemoChonk and
can be cleaned up after rollback is no longer needed.

## Access

The API key is the whole access control. Every `/v1` request needs
`Authorization: Bearer <key>`. Only `GET /health` is open without it.

Caddy injects the key for `https://strata.absurdlab.dev` via the compose
label. Direct LAN clients on host port 27182 need the key too. Keep the key
unchanged across the upgrade so Caddy and Hermes do not need a rotation.

Hermes reaches Strata at `http://strata:8080/v1` over the external `proxy`
network. After the redeploy, update Hermes `config.yaml`:

```yaml
model:
  provider: custom
  base_url: "http://strata:8080/v1"
  default: "nemochonk-gsq-rco-iq2_xxs"   # confirm exact id from /v1/models
  context_length: 131072
  supports_vision: true
```

Keep the same API key in Hermes. Restart Hermes after editing: `sudo docker
restart hermes`.

## Verify

```sh
sudo docker ps
curl -s http://192.168.20.11:27182/health
# expect model ~ nemochonk-gsq-rco-iq2_xxs, max_context 131072, loaded true

KEY=$(sudo cat /mnt/puddle/apps/strata/state/api-key)
curl -s -H "Authorization: Bearer $KEY" http://192.168.20.11:27182/v1/models
sudo docker exec strata strata monitor --once
```

Engine and placement:

```sh
sudo docker logs strata 2>&1 | \
  grep -iE 'Engine|NemoChonk|IQ2_XXS|VRAM|hybrid|expert|DMTP|draft|context|error|warn' | tail -120
sudo docker exec strata sh -lc \
  'ls -1 /opt/strata/components/shapes/nemochonk/engine; strata monitor --once'
```

Expect `0.1.96-linux-x86_64-hip-rx9070`, 100% VRAM expert placement, and
DMTP-5 enabled. Host memory should drop sharply from the old 101.5 GiB
container / 227 GiB host usage:

```sh
free -h
sudo docker stats --no-stream strata
```

Caddy and Hermes:

```sh
curl -sS https://strata.absurdlab.dev/health
sudo docker exec hermes hermes config get model --json
```

## Benchmark

The old Swift IQ3_S baseline on 2026-12-27 was **68–98 tok/s decode** at
23K–44K prompts, with typical ~75–87 tok/s. After the switch, run 1K / 8K /
32K / 60K prompts and read:

```sh
sudo docker logs strata 2>&1 | grep 'strata serve: prompt' | tail -20
```

The line reports `prompt P tokens = C reused + N read in R ms (X tok/s),
G generated in M ms (Y tok/s)`. `X` is prefill and `Y` is decode. Target:
144–174 tok/s short, 139 tok/s at 60K, with no RAM expert spill. Use
`TUNE=quick` only after a baseline exists.

## Rollback

The Swift pre-seed on cistern, old `Strata-data` pack/MTP files, and the old
`0.2.17-rocm-gfx120x` image remain. Rollback is configuration-only:

```dotenv
STRATA_IMAGE_TAG=0.2.17-rocm-gfx120x
PRESET=docker
STRATA_FAMILY=swift
STRATA_MODEL=IQ3_S
STRATA_CONTEXT=262144
STRATA_KV=int8
STRATA_VISION=cpu
STRATA_DRAFTING=auto
STRATA_MODEL_PATH=/models/sc117-swift-IQ3_S
```

Restore the 0.2.17 `compose.yaml` (it had the Swift `MODEL_PATH` default), or
redeploy with the rollback env values above so they override the new
NemoChonk defaults. (Swift uses `KV=int8`; NemoChonk takes `bf16`/`q8_0`/`q4_0`.)
Restore Hermes to `default: swift-1.5-iq3_s` and `context_length: 262144`;
restart Hermes. The old `strata-hip:local` image and
`/mnt/puddle/apps/strata/models-archive/swift-IQ3_XXS` also remain as the
older rollback tier.

## Day-2 and known risks

- **ComfyUI exclusivity.** This stack and ComfyUI both want the one GPU. Stop
  one before starting the other.
- **Known gfx1201 Linux ROCm crash report.** Issue #11502 reports a SIGSEGV
  in the bundled `libamdhip64.so.7` for 0.1.94 packages on gfx1201; the 0.2.44
  image ships NemoChonk 0.1.96 with ROCm 7.14.1. If the new container
  SIGSEGVs before ready, roll back and wait for a fixed package.
- **TrueNAS 26.0.0-BETA.3.** Do not combine this stack upgrade with an OS
  upgrade; kernel 6.18 is the known working gfx1201 baseline.
- **Vision toggle.** `VISION=cpu` uses ~1.6 GiB host RAM and no VRAM. Set
  `off` if image input is not needed.
- **Engine bump.** Change `STRATA_IMAGE_TAG` in the env panel, then Deploy.
  Pin the tag; do not drift on `latest-rocm-gfx120x`.
- **Route tail skip.** Off by default because it changed answers.
  `STRATA_SET="STRATA_ROUTE_TAIL_SKIP=7"` opts back in at a quality cost.
- **Cleanup later.** After the new stack is stable, remove the old
  `strata-hip:local` image (22.5 GB), the old 0.2.17 image (2.7 GB), the 72 GB
  `models-archive/swift-IQ3_XXS` directory, and the 32 GB Swift-specific
  `conversation-spill` files. Keep them until the rollback window closes.
