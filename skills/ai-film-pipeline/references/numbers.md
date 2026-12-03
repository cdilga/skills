# Numbers worth knowing

These were measured on the reference project (late 2026). Prices and speeds change, so treat them as orders of magnitude and **re-measure on your own first real run.** The source film was a 20-minute script that cut down to an 18.5-minute film, with about 180 rendered takes at 24 fps (~27,800 frames).

## Cost

| Item | Cost |
|---|---|
| Drafts and tests on rented GPUs (several full drafts at small size) | ~US$18 |
| Final render, every shot at full size, plus retakes | ~US$17 |
| One clip at draft size (896×512) | ~1 US cent |
| One clip at final size (1344×768) | ~4–6 US cents on-demand |
| The whole film once at draft size | ~3.5 GPU hours, ~US$2 |
| 4K upscale, 30 dubs and all encodes on home GPUs | power only (~7 kWh) |
| Image tools, dubbing models, upscaler | free |

## Rented GPU (96 GB workstation-class card)

| What | Speed |
|---|---|
| Draft render, 896×512, 8-step turbo LoRA | 0.38–0.46 s/frame |
| Final render, 1344×768 | 0.9–1.3 s/frame |
| Rental to first job, before the startup fixes | 14.5 min |
| Rental to first job, after them (pinned stock image, first model's weights first, warm worker) | 4–10 min |
| First job's download (image, packages, weights) | ~47 GB, so host bandwidth matters |
| Model switch inside a warm worker | ~35 s (sort jobs by model) |
| Pricing | bids from ~US$0.47/h; on-demand ~US$1.3–1.7/h |
| VRAM peak at draft size | ~24 GB, so a 32 GB consumer card would likely do drafts more cheaply (untested) |

## 4K upscale (FlashVSR+-class diffusion upscaler, 8 GB Turing card, tiled)

| Step | s/frame |
|---|---|
| Out of the box (once it ran at all) | 6.7 |
| fp32 RoPE with cached tables instead of fp64, GPU colour correction in chunks, pinned weights, cuDNN autotune, `torch.compile` on small ops | ~3.5 |
| **Warm queue** (model loaded once, clips fed as files) | **2.1** |
| The same upscaler, untiled, on a rented 96 GB card | ~2.9 |

The whole film took 16–18 h unattended, overlapping the render. At this budget a free home GPU beat renting. Rendering at 1344×768 and then upscaling beat upscaling the small drafts. Frame upscalers (ESRGAN family) only sharpened edges, and a model's own two-phase upscaler **changed a real person's face**.

## Encoding the 4K film (10-bit HEVC, ~13 GB master)

| Route | Speed | Wall time |
|---|---|---|
| Laptop CPU, x265 | ~3.5 fps | ~2 h 10 min |
| A second, older machine's CPU, x265, 2 pieces in parallel | ~7–10 fps | ~1–1.5 h |
| **Home GPU NVENC, 3 pieces in parallel** (CQ 14, no B-frames) | ~15–30 fps (CPU decode is the limit) | **~12–20 min** |

On test pieces NVENC matched x265 at SSIM 0.997 / PSNR 53.5 dB. For the bitrate-constrained downloads, x265 CRF still gave better quality per byte, so it ran on a free CPU while the GPU did other work.

## Dubs (30 language tracks × 165 lines, voice cloning + voice conversion)

| What | Number |
|---|---|
| Share of each language's time spent in voice conversion | ~94% |
| Voice-conversion diffusion steps 30 → 15 | **~43% faster**; speech-to-text 20/20 and speaker similarity within run-to-run noise. Tonal languages stayed at 30 |
| Per line on a Turing 8 GB card | clone ~0.5 s, convert ~2.2 s |
| Per line on a Pascal 8 GB card in fp32 | clone ~6 s, convert ~10 s (~4x slower) |
| The same Pascal card in fp16 | convert ~48 s (**5x slower than fp32**) |
| All 30 tracks, two machines with claims and work-stealing | ~5 h |
| A 3-minute test of all 30 tracks | ~45 min |
| Re-mix of 29 tracks after a music change (no re-synthesis) | ~4.5 min |

## Delivery

| What | Number |
|---|---|
| Home upload | 13–16 Mb/s (6–7 GB/h), which set the upload order |
| Top HLS rung | HEVC Main10 2160p at ~15 Mb/s; H.264 1080p–360p below it; AV1 added after release |
| Downloads | 4K HEVC ~3.5–4 GB, 1080p ~1 GB, master MKV ~13 GB (uploaded last, overnight) |
| Blu-ray (BD-25) | 1080p24 H.264, CRF ~14 within a VBV of ~38 Mb/s; 25.0 GB = 23.3 GiB, so check the real total first |
| Loudness targets | web −16 LUFS, disc −24 LKFS, trailer −14 LUFS; true peak ≤ −1 dBTP |

## Time, idea to release

| Stage | Time |
|---|---|
| Story and look | 3 days |
| Script and concept board | 1 day |
| First full set of stills | 2 days, then a fix round most days |
| Drafts | 3 days |
| Final render | ~10–12 h |
| Upscale (overlapping the render) | ~18 h |
| Subtitles | ~2 h |
| Dubs | ~5 h |
| Delivery | an evening, plus an overnight upload |
