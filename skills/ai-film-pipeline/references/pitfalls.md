# Pitfalls: where time and money went, and the fix

Each item is something that really happened on the reference project. The fix is what to do from day one.

## Contents

1. Rented GPUs
2. Home and older GPUs
3. Planning and course changes
4. Stills and renders
5. The cut and the mix
6. Languages
7. Machines, disks and networks
8. Parallel agents
9. Delivery

## 1. Rented GPUs

- **No dead-man switch.** A box that outlives the session bills until someone notices. Fix: the box's first process is a watchdog that self-destroys on a stale lease, an idle worker or a hard time cap. Only the live agent session renews the lease, and nothing else (cron, CI, a server) holds the account key.
- **Reaping someone else's box.** A cleanup command that destroys every instance on the account killed another session's live upscale box. Fix: check status first, and make `reap` refuse while any lease is running.
- **Renting to test tooling.** One rental only to time a startup change cost little money, taught almost nothing and wasted the slot. Fix: test changes in a free local container dry run, and let the next *wanted* render be the test. Measure there and write the numbers down.
- **Debugging on the meter.** A box idles while you think. Fix: write every prompt, approve every still and build every job file **before** renting. Rent, queue and walk away.
- **Choosing hosts on price alone.** The video model's licence excluded some regions, and the cheapest hosts that answered were in them. Fix: filter offers by allowed country first, then rank on price.
- **Interruptible bids for long runs.** One bid box was outbid after 13 minutes, another stopped before rendering, and several hosts never answered ssh. Fix: use bids for a handful of clips at most, on-demand for real runs, and pull clips every ~30 s. Blocklist hosts that fail.
- **Estimates from guesses.** Offers were first ranked on a guessed render time. Fix: keep a `speeds.json` of measured seconds per frame and download sizes, and rank on total cost including the wait for the first frame (a fast line beats a slow one at the same price).
- **Keeping the box after the last clip.** Fix: `down` as soon as the last clip is pulled, and confirm the account has no instances.
- **Retake spirals.** Fix: one retake per *named* fault, each with its cost logged. A shot that fails twice falls back to its upscaled draft take.
- **Stale assets on the box.** An asset merge copied older bundles over newer ones, so two takes rendered from old stills. Fix: merge in name order with fix bundles last, and check still hashes against approvals.

## 2. Home and older GPUs

- **fp16 on Pascal (GTX 10-series).** Half precision looked right, but the non-matmul maths runs at a fraction of the fp32 rate: voice conversion took 48 s/line in fp16 against ~10 s in fp32 (**5x**), and voice cloning was **3x** slower. Fix: benchmark both precision paths on one item before committing a machine, and force fp32 on Pascal.
- **Kernel compilers and precision on Turing.** One upscaler's Triton kernels failed or ran 100x slower on newer Triton versions, and the default tile needed more shared memory than the card has. Fix: pin the toolchain that works (torch + Triton versions), patch the tile size, and record the lockfile.
- **fp64 in upstream code.** The upscaler rotated q/k in float64, and consumer cards run fp64 at 1/32 rate. Fix: profile one warm item first and look for fp64, needless re-computation and CPU↔GPU copies before buying speed.
- **Two GPU jobs on one card.** An NVENC encode started beside the upscaler (7.1 of 8 GB in use) failed for lack of memory, and two dub engines at once ran out as well. Fix: one GPU job per card, scheduled in sequence.
- **Orphaned GPU workers.** Stopping a run left a worker process (parent PID 1) holding 6.7 GB, so the next run ran out of memory. Fix: kill engine workers by PID, then check `nvidia-smi` before relaunching.

## 3. Planning and course changes

- **A parallel detour mid-run.** Porting the upscaler to a second, older GPU took effort, and the port ended up ~4x slower. It was stopped unused once the main machine finished. Fix: add a machine mid-run only if it passes parity and speed on one clip *and* finishes meaningfully before the main plan would.
- **Deciding formats late.** A copy was specified with burned-in captions against the standing no-burn-in rule, and a "master-quality" stream rung was added and dropped the same evening. Fix: write the delivery rules once in the plan file (no burn-in, every language in every version, no per-language copies, frame rate, disc or no disc) and check every new spec against them.
- **Starting too late.** The project ran nine days with long sessions. Fix: plan for 3 days of story and look, 1 of script, 2 of stills, 3 of drafts, then ~1–2 days of final render, upscale, languages and delivery, overlapping.

## 4. Stills and renders

- **Stills that show the punchline.** The clip then starts after the joke. Most still fixes (over nine rounds) were this, plus object counts, hands, badges, which side the steering wheel was on, and sign text. Fix: prompt "the moment before" the action, count objects in the prompt, and spell out visible words.
- **Reference mode ghosting.** A video model's reference mode (photos plus voice) laid the reference pictures over the scene, and at full size the picture slid 120–240 px. Fix: use first-frame mode for every shot. For lip-synced shots of real people, render a draft in reference mode with a single face card on grey, then video-to-video over that draft at full size.
- **Spare seconds in a clip.** With room left, the model invents words or says the line twice. Fix: fit the clip length to the line (~2.5 words/s plus a second).
- **Figures of speech in action text.** These get read aloud ("picture of innocence"). Fix: write actions literally, and strip sentences about speech from reference-mode prompts in code.
- **Video-to-video inherits its guide's faults** (ghosts, bands). Fix: trim guides like stills, and keep a first-frame alternate for any shot whose guide is flawed.
- **A weak voice reference.** One actor's only clean clip was 9 s of shouting over rain, and that actor is the weakest voice in every dub. Fix: record 30 clean seconds from every speaker before anything else.

## 5. The cut and the mix

- **Clipped line ends.** Cutting 0.1 s short with an 80 ms fade ate last consonants ("earn that noi-"), and 56 stretches needed fixing. The **trailer, cut later to music bars, repeated the same fault** on 11 lines. Fix: one shared function in every cutter. Every line runs past its last word + 0.35 s (or to the clip's end with a short fade and a held frame), with L-cuts so sound runs on under the next shot. Check first words too.
- **Voices bleeding into the next scene.** Fix: an overrun check that lists voices heard after their shot ends.
- **Mixing by peak level.** Fix: level-match by perceived loudness (ITU-R BS.1770 / EBU R128): about −16 LUFS for web, −24 LKFS for disc broadcast-style, and −14 LUFS for a trailer. Keep **dialogue well above the music** and duck music under speech. The trailer shipped with speech too low under the music in every language, even though each dub line matched the English level.
- **Separating stems you could have written.** Fix: the cutter writes clip, bed and music stems, so the music-and-effects track for dubs is exact.

## 6. Languages

- **Test material passing as final.** A language track that was an 8-line smoke test looked finished. Fix: gate delivery on the **full line count** for every track, and name test output so it can't be mistaken for final.
- **Prompt leakage in voice cloning.** An accent prompt clip ended mid-word, and its transcript didn't match its audio, so the cloner "finished" the prompt at the start of 67 of 165 lines. Fix: cut prompt clips on a clean word boundary with an exact transcript, and check every track's first words with speech-to-text before muxing.
- **Stale cues after late script changes.** Fixes stored as absolute film seconds went stale after a re-cut. Fix: store hand-set times relative to their shot, and rebuild subtitles and dubs after every cut change.
- **Using subtitle timing for dubs.** Subtitles hold lines on screen longer than they are spoken. Fix: fit dubs to speech timing.
- **Pulling every intermediate home.** Per-line dub takes filled the laptop disk. Fix: keep intermediates on the GPU machine, and pull only final tracks.

## 7. Machines, disks and networks

- **A reboot killed jobs driven over ssh.** One laptop reboot killed a dub sweep, a progress watcher, a network mount and the temp directory with its scripts. Fix: run long jobs detached on the machine doing the work (`setsid nohup … > log`), keep scripts in the repo rather than temp, and make jobs resumable (skip finished items).
- **Disks filled.** This happened more than once on the laptop, and the GPU box's home filled before an upscale. 4K 10-bit masters run 0.3–1 MB/frame (15–25 GB for 20 min). Fix: check free space before every long job, and build big outputs on the NAS or the GPU machine.
- **Network mounts lost their credentials.** A CIFS mount's credentials file lived in tmpfs and vanished at reboot, so files went the slow way through the laptop at a quarter of the speed. Fix: check mounts at session start and keep credentials somewhere persistent.
- **CPU-bound "GPU" encodes.** NVENC sat at 10–21% busy while the CPU decoded 10-bit sources. Fix: run several pieces in parallel (`--jobs`).

## 8. Parallel agents

- **Claims.** Use `mkdir claims/<task>` per language or clip, so two machines never take the same task. Fast machines steal unclaimed tasks at the end.
- **One owner per resource:** one session per rental account, one job per GPU, one editor of a shared catalogue (edit it from its live copy, since others add to it).
- **A delegate that disappears.** A sub-session driving a remote machine over ssh died with the laptop. Fix: delegates start detached remote jobs and report log paths, so another session can pick them up.

## 9. Delivery

- **Not measuring upload bandwidth early.** Home upload was 13–16 Mb/s (6–7 GB/h), and that set the plan. Fix: measure it on day one, then put the stream up first (it plays and notifies people), smaller downloads next and the big master overnight. **Don't upload the disc image.** It stays local with its checksum for burning.
- **Overwriting a published release.** Fix: a new version always goes in a new folder. Segments are immutable and cached. Show the version in the player, the download page and the disc menu.
- **HLS rendition names.** Many tracks shared a language code, and players pick renditions by NAME. Fix: give every rendition a unique NAME in its group.
- **Mezzanines in MKV.** MKV rounds frame times, so segments don't align. Fix: use MP4 mezzanines with a keyframe exactly every 2 s (48 frames at 24 fps).
- **A UHD Blu-ray nobody can play.** Many 4K players refuse burned discs. Fix: make a 1080p Blu-ray, with the 4K master on it as a file.
- **Derived documents going stale** (a script PDF after a line change). Fix: rebuild everything derived at release time.
