# Strata 0.2.44 update plan — TrueNAS `192.168.20.11`

> Compiled 2026-12-27 from a live read-only SSH inspection of `imulab@192.168.20.11`, the Dockhand stack at `/mnt/.ix-apps/app_mounts/dockhand/data/stacks/Home Lab/strata/`, and Strata v0.2.44 docs. Target: upgrade the running **0.2.17 / engine 0.1.63 / Swift 1.5 IQ3_S** stack to **0.2.44 / NemoChonk IQ2_XXS** for daily chores, with a tested rollback to the current Swift stack.

**Preflight status (2026-12-27):** automated preflight is done. `ghcr.io/niko1221/strata:0.2.44-rocm-gfx120x` is pulled on the TrueNAS box (digest `sha256:cac4d1f20af63aca2fe333fffe33a0aaf78a425554ff4e1dc91c14c717507014`), and the image was inspected: main engine 0.1.94, NemoChonk shape engine **0.1.96** for `gfx1200/gfx1201` (`rocm7.14.1`). The NemoChonk IQ2_XXS model, DMTP-5, Vision and tokenizer are pre-seeded on the Optane at `/mnt/cistern/apps/strata/models/nemochonk-iq2_xxs` and SHA-256 verified against the pinned upstream sizes/hashes. The running `strata` container is still 0.2.17 / Swift 1.5 IQ3_S; no container was stopped or recreated. The homelab config in this repo is updated for 0.2.44 / NemoChonk IQ2_XXS and pushed to `main`. **Pending:** manual Dockhand redeploy by the operator.

## TL;DR

- **Current:** `strata` is healthy on `ghcr.io/niko1221/strata:0.2.17-rocm-gfx120x` (engine 0.1.63), serving abliterated **Swift 1.5 IQ3_S** at **262144** context on the R9700, with `VISION=cpu`, `KV=int8`, `batch 4`, MTP drafting, and a mandatory API key. Observed decode is roughly **68–98 tok/s** (typical ~75–87), below the 100+ target.
- **Target:** `0.2.44-rocm-gfx120x` plus **Mistral 5 Nano / NemoChonk-Nano-95B-A7B, `GSQ-RCO-IQ2_XXS`** — 26.21 GiB, 100% VRAM-resident on the 32 GB card, 95.8% base quality, R9700-measured **144–174 tok/s short / 139 tok/s at 60K**, **153–196 tok/s drafted**, prompt reading **3,117 tok/s**.
- **Biggest configuration traps:** the old compose hard-defaults `MODEL_PATH` to `/models/sc117-swift-IQ3_S`; `STRATA_MODEL_PATH` was absent from `.env.dockhand`; `STRATA_KV=int8` is a Qwen format and is ignored by NemoChonk; `STRATA_DRAFTING=auto` never downloads the DMTP-5 shard; and Hermes is pinned to `swift-1.5-iq3_s` at `context_length: 262144`. The repo config now sets `MODEL_PATH=/models/nemochonk-iq2_xxs`, `STRATA_KV=bf16`, `STRATA_DRAFTING=mtp`.
- **Memory/disk:** host has 251 GiB RAM but only **24 GiB available** while Swift is loaded; stop the old container first and wait for memory release. Puddle has 37.1T free; cistern now has **67G free** after the ~29 GB NemoChonk pre-seed (IQ2_XXS + DMTP-5 + Vision + tokenizer).
- **Decision needed before cutover:** current model is **abliterated**; the recommended NemoChonk IQ2_XXS is the official (non-abliterated) model. If uncensored behavior is required, use the CHiPS-Abliterated NemoChonk `.strata` builds and re-evaluate speed, or keep Swift.

## Current environment — verified

| Item | Value |
|---|---|
| Host | `truenas`, TrueNAS **26.0.0-BETA.3**, kernel `6.18.42-production+truenas` |
| Uptime | 36 days, 2 h |
| CPU | AMD EPYC 7551P, 32C/64T, 4 NUMA nodes |
| RAM | 251 GiB total; **227 GiB used**, **24 GiB available**; 28 GiB mlocked; no swap |
| GPU | Radeon AI PRO R9700 32 GB (`1002:7551`, gfx1201) at `23:00.0`; also ASPEED `02:00.0` and Intel Arc A380 `43:00.0` |
| KFD | gfx1201 node 4; render GID **107**; `/dev/kfd` + `/dev/dri/renderD128/129` mapped into container |
| Container | `strata`, image `ghcr.io/niko1221/strata:0.2.17-rocm-gfx120x`, healthy, up 4 weeks |
| Engine | `com.strata.engine=0.1.63-linux-x86_64-hip-rx9070` |
| Model | Swift 1.5 IQ3_S, abliterated (SC117), `swift-1.5-iq3_s` |
| Context / KV | `262144` / `int8`; `batch 4`; `--kv-resident 32768`; MTP `--spec 4` |
| Vision | `VISION=cpu` (actual env; CPU reader, ~900 MB process) |
| Port | `192.168.20.11:27182 -> 8080`; Caddy `strata.absurdlab.dev` |
| API key | present, unchanged; `/data/state/api-key` and Dockhand env contain it |
| Container memory | **101.5 GiB** (`docker stats`); host `MemAvailable` 24 GiB |
| Storage | `puddle/apps/strata` 112G used / 37.1T avail; `cistern/apps/strata/models` 158G used / 95.4G avail at inspection, **67G free after the NemoChonk pre-seed** |
| `Strata-data` | `packs` 2.9G; `mtp` 6.5G; `conversation-spill` **32G / 23 files** |
| Archives | `models-archive/swift-IQ3_XXS` 72G; old `strata-hip:local` image 22.5G |
| Docker root | `/mnt/puddle/ix-apps/docker` 43G used; 54G of images reclaimable |

### Current model performance from the engine log

Recent requests on Swift IQ3_S (2026-12-27):

- prompt 23.5K → 34 read, **81.4 tok/s decode**; prompt 33.8K → **83.5 tok/s**; 35.6K → **86.7 tok/s**; 36.0K → **74.5–87.3 tok/s**; 38.8K → **81.4 tok/s**
- expert cache hit rate ranged **74.6–96.0%** (typically ~90%); KV streaming **99.3–99.7% VRAM**
- decode is below the 100 tok/s target and is the main reason to switch.

### Dockhand stack facts

- Stack source: `/mnt/.ix-apps/app_mounts/dockhand/data/stacks/Home Lab/strata/`
- `compose.yaml` currently defaults to:
  - image `0.2.17-rocm-gfx120x` (because `STRATA_IMAGE_TAG` is absent from `.env.dockhand`)
  - `FAMILY=swift`, `MODEL=IQ3_S`, `CONTEXT=262144`, `VISION=on` (but env overrides to `cpu`)
  - `MODEL_PATH=${STRATA_MODEL_PATH:-/models/sc117-swift-IQ3_S}`
  - `DRAFTING=${STRATA_DRAFTING:-auto}`
- `.env.dockhand` currently has no `STRATA_IMAGE_TAG` and no `STRATA_MODEL_PATH`; it has `STRATA_FAMILY=swift`, `STRATA_MODEL=IQ3_S`, `STRATA_CONTEXT=262144`, `STRATA_VISION=cpu`, `STRATA_KV=int8`.
- `hermes` points at `http://strata:8080/v1` with `default: swift-1.5-iq3_s`, `context_length: 262144`, `supports_vision: true`, using the same Strata API key. Its `provider_models_cache.json` still lists `swift-1.5-iq3_xxs`.

## Target state

| Setting | Target |
|---|---|
| Strata image | `ghcr.io/niko1221/strata:0.2.44-rocm-gfx120x` |
| Model family | `nemochonk` |
| Model | `IQ2_XXS` (`GSQ-RCO-IQ2_XXS`, 26.21 GiB, 95.8% base quality) |
| Model ID expected | `nemochonk-gsq-rco-iq2_xxs` (verify from `/v1/models`) |
| Context | **131072** first (64K is the measured release context; 262K is unmeasured) |
| KV | `bf16` (NemoChonk takes `bf16`, `q8_0` or `q4_0`; old `int8` is Qwen-only and ignored) |
| Vision | `cpu` (keep; no VRAM cost; ~1.6 GiB RAM if loaded) |
| Drafting | **`mtp`** to use the pre-seeded DMTP-5 shard |
| Model path | `/models/nemochonk-iq2_xxs` (read-only pre-seed on cistern) |
| Data | `/mnt/puddle/apps/strata` (37.1T free) |
| Models mount | `/mnt/cistern/apps/strata/models:/models:ro` (NemoChonk pre-seed + Swift rollback) |
| API key | unchanged |
| Memory expectation | host usage drops sharply from ~101 GiB container / 227 GiB host to a few GiB host + ~26 GiB VRAM; verify |
| Speed expectation | **144–174 tok/s short, 139 @ 60K, 153–196 drafted**, prompt ~3.1K tok/s |

Pre-seed layout on `/mnt/cistern/apps/strata/models/nemochonk-iq2_xxs/` (all SHA-256 verified):

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-IQ2_XXS.gguf` | 28,141,301,344 | `b989bc6f1353aae89e4678e8c46031fb3d699c4a245674e8d875a4c1f46b7906` |
| `NemoChonk-Nano-95B-A7B-Vision.strata` | 1,742,110,720 | `61441ddcea8bba6e78495407f3e85ce6b2d04b9c15a16012b664d32c4b7259bf` |
| `NemoChonk-Nano-95B-A7B-DMTP5.strata` | 1,075,544,064 | `af6e03223b72cf7533fee38bd378751f35c94bb081b6051ea75d68ab227aa86a` |
| `tokenizer/` | 8 files | matches `nemochonk_family.TOKENIZER_FILES` |

Strata 0.2.44's plan mode validated the folder: model detected as `GSQ-RCO-IQ2_XXS` (`nemochonk-gsq-rco-iq2_xxs`), tokenizer detected, DMTP5 and Vision companions detected, and "Nothing to download: your model files are used where they are."

## Pre-flight

1. **Confirm maintenance window** and pause Hermes/other Strata clients. Current requests are all short, but stop is clean.
2. **Confirm ComfyUI is stopped** (not currently running; it is mutually exclusive with Strata on the GPU).
3. **Take ZFS snapshots** (read-only, no downtime):
   ```sh
   sudo zfs snapshot puddle/apps/strata@pre-0.2.44-20261227
   sudo zfs snapshot cistern/apps/strata/models@pre-0.2.44-20261227
   ```
4. **Back up the Dockhand stack definition** (contains the API key in `.env.dockhand`; keep the archive mode 0600):
   ```sh
   sudo tar -C "/mnt/.ix-apps/app_mounts/dockhand/data/stacks/Home Lab" \
     -czf /mnt/puddle/apps/strata/dockhand-strata-pre-0.2.44.tgz strata
   sudo chmod 600 /mnt/puddle/apps/strata/dockhand-strata-pre-0.2.44.tgz
   ```
5. **Record current image digest and engine version**:
   ```sh
   sudo docker image inspect ghcr.io/niko1221/strata:0.2.17-rocm-gfx120x \
     --format '{{index .RepoDigests 0}}'
   sudo docker inspect strata --format '{{index .Config.Labels "com.strata.engine"}}'
   ```
6. **Free memory safely before the new container starts.** Host has only 24 GiB available while Swift holds 101.5 GiB:
   ```sh
   sudo docker stop strata          # may take up to 120 s (stop_grace_period: 2m)
   watch -n 2 'free -h; sudo docker ps --filter name=strata'
   ```
   Wait until the old container is gone and `MemAvailable` is comfortably above ~40 GiB before deploying.
7. **Pull the new image** (can be done before or after the stop; Docker root has 37T free):
   ```sh
   sudo docker pull ghcr.io/niko1221/strata:0.2.44-rocm-gfx120x
   ```
   The image's main-engine label is `0.1.94-linux-x86_64-hip-rx9070` because 0.2.44 only bumped NemoChonk to 0.1.96. Verify the NemoChonk shape engine inside the image:
   ```sh
   sudo docker run --rm --entrypoint sh ghcr.io/niko1221/strata:0.2.44-rocm-gfx120x \
     -c 'ls -1 /opt/strata/components/shapes/nemochonk/engine'
   ```
   Expected: a `0.1.96-linux-x86_64-hip-rx9070` directory.

## Repo changes to make before deploying

Update the local source of truth, then sync the same `compose.yaml` into the Dockhand stack source.

### `truenas/apps/strata/compose.yaml`

```diff
-    image: ghcr.io/niko1221/strata:${STRATA_IMAGE_TAG:-0.2.17-rocm-gfx120x}
+    image: ghcr.io/niko1221/strata:${STRATA_IMAGE_TAG:-0.2.44-rocm-gfx120x}
@@
-      FAMILY: ${STRATA_FAMILY:-swift}
-      MODEL: ${STRATA_MODEL:-IQ3_S}
-      CONTEXT: ${STRATA_CONTEXT:-262144}
+      FAMILY: ${STRATA_FAMILY:-nemochonk}
+      MODEL: ${STRATA_MODEL:-IQ2_XXS}
+      CONTEXT: ${STRATA_CONTEXT:-131072}
@@
-      VISION: ${STRATA_VISION:-on}
+      VISION: ${STRATA_VISION:-cpu}
@@
-      MODEL_PATH: ${STRATA_MODEL_PATH:-/models/sc117-swift-IQ3_S}
-      DRAFTING: ${STRATA_DRAFTING:-auto}
+      # Optane pre-seed of NemoChonk IQ2_XXS, read-only at /models. Keep this
+      # pointed at the NemoChonk folder: a Swift path would silently override
+      # FAMILY/MODEL and serve Swift instead.
+      MODEL_PATH: ${STRATA_MODEL_PATH:-/models/nemochonk-iq2_xxs}
+      # `mtp` uses the pre-seeded NemoChonk DMTP-5 shard; `auto` never
+      # downloads a drafter.
+      DRAFTING: ${STRATA_DRAFTING:-mtp}
```

Keep the `/models` mount, data mount, devices, render GID 107, port 27182, labels, API key handling, `stop_grace_period: 2m`, `memlock: -1`, `shm_size: 2g`, and network unchanged.

The env panel also sets `PRESET=nemochonk` (compose default). The old Swift launch
at `/data/state/strata/launch/docker.json` must stay untouched for rollback;
using the same `docker` preset for NemoChonk is refused with code 6 because the
two models resolve to the same profile name.

### Dockhand env panel (`.env.dockhand` via UI, not direct edit)

Set/replace:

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

Preserve:

```dotenv
STRATA_API_KEY=<unchanged>
STRATA_BIND_ADDRESS=192.168.20.11
STRATA_PUBLISHED_PORT=27182
STRATA_RENDER_GID=107
STRATA_DATA_PATH=/mnt/puddle/apps/strata
STRATA_MODELS_PATH=/mnt/cistern/apps/strata/models
TZ=Asia/Shanghai
```

### Runbook / `.env.example`

Update `truenas/apps/strata/README.md`, `.env.example`, and the comment header to describe 0.2.44 / NemoChonk IQ2_XXS, the pre-seeded cistern path, the DMTP-5 shard, and the Swift rollback path.

## Rollout

1. Pull the latest config into Dockhand (the repo changes are committed/pushed).
2. Ensure the Dockhand stack source uses the new `compose.yaml` and set the env panel values above.
3. In Dockhand, set the env panel values above and click **Deploy / Recreate**.
   - Because the old container is already stopped, this is a start-only operation.
   - Watch the first start:
     ```sh
     sudo docker logs -f strata
     ```
   - Expected sequence: engine verification → validate the pre-seeded model/companions → load into VRAM → `Ready`. No model download is expected.
   - The healthcheck start period is 2 h; `starting` is expected during the load.
4. If the container exits or SIGSEGVs before ready, **stop and roll back** (see below) rather than retrying blindly. Check for the known gfx1201 bundled-ROCm fault ([issue #11502](https://github.com/Niko1221/Strata/issues/11502)).

## Verification

1. **Health and model id**
   ```sh
   curl -s http://192.168.20.11:27182/health
   # expect model nemochonk-gsq-rco-iq2_xxs, max_context 131072, loaded true
   ```
2. **Engine and VRAM placement**
   ```sh
   sudo docker logs strata 2>&1 | grep -iE 'Engine|NemoChonk|IQ2_XXS|VRAM|hybrid|expert|DMTP|draft|context|error|warn' | tail -120
   sudo docker exec strata sh -lc 'ls -1 /opt/strata/components/shapes/nemochonk/engine; strata monitor --once'
   ```
   Confirm the NemoChonk engine is 0.1.96, expert placement is 100% VRAM (no SSD/RAM expert spill), and DMTP-5 is active.
3. **Host memory drop**
   ```sh
   free -h
   sudo docker stats --no-stream strata
   ```
   Expect a large drop from the current 101.5 GiB container / 227 GiB host used.
4. **API and tool call**
   ```sh
   KEY=$(sudo cat /mnt/puddle/apps/strata/state/api-key)
   curl -s -H "Authorization: Bearer $KEY" http://192.168.20.11:27182/v1/models
   ```
   Send a short chat and a tool-calling smoke test (dry-run file listing / no destructive actions).
5. **Speed**
   Run the three-prompt benchmark at 1K / 8K / 32K and a 60K prompt; read:
   ```sh
   sudo docker logs strata 2>&1 | grep 'strata serve: prompt' | tail -20
   ```
   Target: short/60K generation above 100 tok/s; compare against the current Swift baseline (68–98 tok/s). Confirm no PCIe expert misses if IQ2_XXS is fully VRAM-resident.
6. **Hermes**
   Update `/mnt/puddle/apps/hermes/data/config.yaml` (backup first):
   ```yaml
   model:
     provider: custom
     base_url: "http://strata:8080/v1"
     default: "nemochonk-gsq-rco-iq2_xxs"   # confirm exact id from /v1/models
     context_length: 131072                 # must not exceed Strata context
     supports_vision: true
   ```
   Restart Hermes (`sudo docker restart hermes`) and test a normal chat plus a tool call. Keep the same API key.
7. **Caddy**
   ```sh
   curl -sS https://strata.absurdlab.dev/health
   ```
   The existing Caddy `header_up` key injection is unchanged.
8. **Installed preset**
   Check `/data/state/strata/launch/docker.json` no longer references `/models/sc117-swift-IQ3_S`; it should reference the NemoChonk model/pack and the new context. Also check `/data/install/` for the new run config.

## Rollback

The old model shards remain untouched on `cistern`; old `packs`/`mtp` remain under `Strata-data`; the new model is in a separate pre-seed folder. Rollback is configuration-only:

1. Stop/recreate the stack in Dockhand with:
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
   Restore the backed-up `0.2.17` `compose.yaml` (it has the Swift `MODEL_PATH` default).
2. Restore Hermes `default: swift-1.5-iq3_s` and `context_length: 262144`; restart Hermes.
3. Verify `/health` returns `swift-1.5-iq3_s`, context **262144**, loaded true; check the engine log for the old cached expert hit rate (~90%) and decode (~80 tok/s).
4. If you need an even older rollback: `strata-hip:local` and `/mnt/puddle/apps/strata/models-archive/swift-IQ3_XXS` still exist as documented in the 0.2.17 runbook.

## Deferred cleanup (do not do during cutover)

After 1–2 weeks stable on IQ2_XXS:

- `strata-hip:local` image (22.5 GB) and old `0.2.17-rocm-gfx120x` image (2.7 GB) can be removed.
- `models-archive/swift-IQ3_XXS` (72 GB) can be removed once rollback is no longer needed.
- `conversation-spill` (32 GB / 23 files) is Swift-specific; new model uses a different fingerprint, so old spills are dead weight. Archive or delete after confirming no one needs those chats.
- Old Swift packs/mtp under `Strata-data` can be removed after rollback is closed.
- Keep the Swift shards on `cistern` until the new stack has passed acceptance; cistern has 67G free after the pre-seed.

## Risks and open decisions

| Risk / decision | Handling |
|---|---|
| **Abliterated vs official** | Current model is SC117 abliterated. IQ2_XXS is official Mistral/NemoChonk. If uncensored behavior is required, evaluate `CHiPS-Ultra`/`CHiPS-Compact` (NemoChonk abliterated `.strata` builds) and expect different speed/memory; or keep Swift. Decide before cutover. |
| **Known Linux gfx1201 ROCm SIGSEGV** | Issue #11502 reports bundled `libamdhip64.so.7` crashes on gfx1201 for 0.1.94 packages. Verify 0.1.96 startup; if it crashes, roll back and wait for a fixed package. Current 0.2.17 image works on this host. |
| **Low available RAM before cutover** | Stop old container first and wait for `MemAvailable` to rise; do not start the new container alongside Swift. |
| **`STRATA_MODEL_PATH` default** | Repo compose default is now `/models/nemochonk-iq2_xxs`; set the Dockhand env explicitly to the same path. Do not leave the old Swift path. |
| **DMTP-5 shard** | `DRAFTING=auto` never downloads; `DRAFTING=mtp` uses the pre-seeded shard. |
| **KV format** | NemoChonk takes `bf16`, `q8_0` or `q4_0`; `int8` is ignored. Config uses `bf16`. |
| **Preset name collision** | Old Swift launch is `docker`; use `PRESET=nemochonk` (repo default) so the new model gets its own launch file and the Swift preset stays for rollback. |
| **Context mismatch** | Strata 131072 vs Hermes 262144 would cause Hermes to send oversized requests. Update Hermes context_length. |
| **Image label vs engine** | `com.strata.engine` on the image is 0.1.94 (main engine); NemoChonk shape engine should be 0.1.96. Verify inside the container rather than trusting the image label alone. |
| **TrueNAS 26.0.0-BETA.3** | Leave the OS alone during this change; kernel 6.18 is the known working gfx1201 baseline. |
| **Model quality for media lookup** | IQ2_XXS is 95.8% recovery; if fuzzy movie queries suffer, move to IQ2_S (31.71 GiB, 98.7%, ~95% VRAM) or IQ3_S (37.22 GiB, 99.9%, 98.5% hit) and re-benchmark; both require host-RAM expert spill and are slower than IQ2_XXS. |
| **Vision** | Keep `cpu` if movie posters/OCR are needed; NemoChonk's CPU vision uses ~1.6 GiB host RAM and no VRAM. Set `off` if image input is not used to skip the 1.62 GiB download/RAM. |
| **ComfyUI exclusivity** | Do not start ComfyUI while Strata is loaded; both need the single R9700. |

## Sources

- Live SSH inspection of `192.168.20.11` (2026-12-27): `docker ps/inspect/stats`, `free -h`, `zpool list`, `df -hT`, `lspci`, `/sys/class/kfd`, `docker logs`, `docker inspect hermes`, Dockhand stack files.
- [Strata v0.2.44 release](https://github.com/Niko1221/Strata/releases/tag/v0.2.44)
- [Strata v0.2.44 release page](https://www.stratat.com/en/releases/v0.2.44)
- [Strata v0.2.42 release](https://github.com/Niko1221/Strata/releases/tag/v0.2.42)
- [Strata Docker docs](https://github.com/Niko1221/Strata/blob/v0.2.44/docs/DOCKER.md)
- [NemoChonk docs](https://github.com/Niko1221/Strata/blob/v0.2.44/docs/NEMOCHONK.md)
- [Issue #11502](https://github.com/Niko1221/Strata/issues/11502)
- [Daily-chores model note](strata-r9700-daily-chores-model-100tps.md)
- [Coding model note](strata-r9700-coding-model-100tps.md)
