# Tooling to build up front

These tools paid for themselves on the reference project. Most are one Python file of a few hundred lines, written early and then reused at every stage. The pattern behind all of them: **data files are the source and outputs are rebuilt from them.** A fix made by hand to an output is a fix that the next rebuild deletes.

## Contents

1. Data files (the sources)
2. Script and stills
3. Rented GPU rendering
4. Clip checks
5. Run driver and progress page
6. Cut and finishing
7. Languages
8. Delivery
9. Running work across machines and agents

## 1. Data files (the sources)

| File | Holds | Rebuilt from it |
|---|---|---|
| Shooting script (Markdown, strict format) | scenes, shot ids (`12B`), picture, action, sound and dialogue per shot, a running-gag table, music prompts | shot list JSON, the review page, still prompts, render prompts |
| Cast file | one look line, voice text and reference photos per character, copied word for word into every prompt; names there are final | every prompt that mentions a person |
| Render bundle (`prompts.json`) | resolution, seed, people block (refs and voice clip in/out), one entry per shot | GPU job files, plus the `sent_prompts.json` record of what was actually sent |
| Cut list (`cut.json`) | takes, in/out points, captions, cards, beds, music, ducking, stems on/off, output size | every cut: 720p review, 4K master, audio only |
| Subtitle source | one keyed cue per line, with the text in each language in `lang/<tag>/lines.json` | every subtitle file, the dub text, the on-screen captions |
| Plan file | the current delivery plan, one copy, that everyone (people and agents) reads | none: it *is* the contract |
| Decision log / run log / known defects | dated decisions; what ran, where and how long; every fault let through, per shot | the next session's starting point |

Have the builders find timings from each take's **word timings** (a speech-to-text word JSON), never from fixed seconds, so a fix survives a new take.

## 2. Script and stills

- **A script validator** (`check`): format, shot ids, gag-table counts, and timing (about 2.5 words a second plus a second per talking shot). Its job is to make the runtime target checkable before anything is rendered.
- **A still prompt builder** that composes prompts from the script, the cast file and a corrections list, so remakes are reproducible.
- **Browser automation for image tools** (one batch at a time: two concurrent batches saved each other's pictures under the wrong names), with exact prompts and refs recorded.
- **A trimmer** that removes black bands and rounded corners on save, plus a gate that refuses any still that still has them. Otherwise a band ends up in every frame of the clip.
- **Contact sheets and a judge council:** 2 or 3 vision models score each still against the script, and a tally lists the disagreements for a person to look at.
- **An approval record** (the still's hash at approval). The job builder refuses any still changed since it was approved.
- **A cold-viewer test:** give a model only frames and spoken words, and ask it to retell the scene. This catches story-flow problems cheaply before a full render.

## 3. Rented GPU rendering

A small CLI around the provider's API. The commands that mattered:

- `offers`: ranked by **total cost including the wait for the first frame** (download size ÷ host bandwidth, valued at something like US$2/h of waiting), using *measured* speeds from a `speeds.json`. Also filters by the **model licence's allowed regions** and a host blocklist.
- `start <bundle>`: rent, provision and queue in one go, with no idle gaps between steps.
- `lease`: renews a lease file on the box every ~45 s as a child of the agent session. The box's first process is a **watchdog** that destroys the box when the lease is ~10 min stale, when the worker has been idle ~10 min, or at a hard time cap.
- `pull`: fetches finished clips every ~30 s so an interrupted box loses almost nothing.
- `down`: destroys the box and confirms the account has no instances left.
- `reap` (orphan cleanup at session start): refuses while any lease process is alive on the machine, because another session may own that box.
- A **local container dry run** of the provisioning, which tests changes without renting anything.

Box setup that cut the time from rental to first frame from 14.5 min to 4–10 min:

- a stock image that already has the right torch and CUDA build, so nothing is re-downloaded;
- a shallow clone of the runner at a pinned commit;
- the **first job's model weights first**, with the rest fetched behind the first renders;
- unused VAEs skipped and LoRAs prefetched;
- a **warm worker** that keeps the model loaded, with jobs sorted by model so there is only one switch;
- stills sent as JPEG rather than PNG (8x smaller).

The account key stays in the OS keychain on the agent's machine. It never goes on the box, in git or in a cron job.

## 4. Clip checks (run on every clip as it lands)

| Check | How | Catches |
|---|---|---|
| Size and frame count | ffprobe | truncated or wrong-size renders |
| Words | speech-to-text against the script line | invented words, repeated lines, stage directions read aloud |
| Lips | mouth-opening signal against word timings | voice not on the face |
| Drift | motion against the guide video (fail over ~80 px) | sliding and ghosted reference frames |
| Frame sheet | 4 frames/s for the first 4 s, viewed by a person or a vision model | doubled or see-through objects, layout jumps (one frame every 2.5 s misses them) |
| Bands | black rows after frame 0 | bands inherited from a guide |
| Lead-ins | speech-to-text on the first second | stray words before the line (also used on dubs) |
| Loudness | BS.1770 integrated loudness | clips or dub lines out of level |

## 5. Run driver and progress page

One script owns a run. Its commands:

- `plan`: splits jobs between boxes and estimates cost and finish time from measured speeds;
- `tick` / `watch`: pulls new clips, runs the checks, queues upscales and updates state;
- `retake BOX JOB`: refuses a second retake of the same shot;
- `eye pass|fault`: records the human or vision-model verdict on the frame sheet.

It writes a **static progress page** (clips done, checks failed, spend so far, forecast, ETA, power drawn by the home GPUs). The director can watch the page instead of asking. State lives in one `run.json` in git.

## 6. Cut and finishing

- **Your own cutter** (Python + FFmpeg) reading `cut.json`:
  - Draws overlays on a fixed 1280×720 canvas and scales them, so the 720p and 4K cuts match exactly.
  - Writes **stems** (clip sound, beds, music) plus the mix. The dubs need an exact music-and-effects track, and stems beat separation.
  - Has an `--audio-only` mode, so a music change re-mixes without re-encoding the picture.
  - Accepts an encoder switch (x265 / NVENC) and `--jobs N` for pieces in parallel.
- **Line-end enforcement inside the builder:** last word + 0.35 s, never cutting into a word left out on purpose, and a J-cut when a first word starts before the cut. Use the same function for the trailer and the film.
- **Overrun and clipped-word checks** across the whole cut, before publishing.
- **An upscale queue** with the model loaded once, clips fed as files and a `pause` file honoured at batch boundaries. It records each clip's trim so the 4K cut can shift its in-points.

## 7. Languages

- **Subtitle builder:**
  - Takes the keyed source, the cut's word timings and the per-language lines, and writes SRT/ASS and the disc's bitmap (PGS) files.
  - A status command lists missing or stale cues per language.
  - A read-back check (translate back and compare) is logged.
- **Dub orchestrator** with an engine worker per model, each in its own pinned environment:
  - Its stages are `me` (music and effects from the stems), `refs` (voice references per character), `all` / `run <tag>`, `mix <tag>` (re-fit and re-mix without re-synthesis) and `table` (results).
  - It reports per track: line count, word error rate from a speech-to-text round trip, speaker similarity, lead-ins and loudness.
- **Timing from when words are spoken** (speech timing), not the subtitle timing, which holds lines on screen longer.

## 8. Delivery

- **One deliver script** with subcommands per output: media-server MKV, HLS ladder, downloads, disc folder and ISO, frame checks.
- **A release manifest** (in git): the size and SHA-256 of every deliverable, plus what it was built from (cut list hash, music version, each dub's hash).
- **A verified uploader** that compares remote sizes and hashes with the manifest, then uploads the catalogue **last**.
- **A finish tracker:** a progress page for the delivery steps, like the run page.

## 9. Running work across machines and agents

- **Claims:** `mkdir claims/<task>` is atomic. A machine or agent that fails to create the directory skips the task. Fast machines work-steal unclaimed tasks at the end, and no lock server is needed.
- **One owner per resource:** one process per GPU, one session per rental account, one editor of a shared catalogue (edit it from its live copy).
- **Detached jobs:** `setsid nohup bash job.sh > /shared/logs/job.log 2>&1 &` on the machine doing the work, with logs on shared storage. A laptop reboot or sleep then can't kill it.
- **Kill by PID**, not `pkill -f <script>`, which also kills any waiter whose command line names the script. After stopping a run, look for orphaned GPU workers (parent PID 1) still holding VRAM.
- **Smoke tests on one piece** (seconds) before every long run on a new machine or encoder.
