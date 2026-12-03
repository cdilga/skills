---
name: ai-film-pipeline
description: End-to-end process for making a short AI film with spoken dialogue — script and cast, style references, start stills with likeness, video renders on rented GPUs, automated clip checks, the cut, 4K upscale, subtitles and dubs in many languages, and delivery as stream, downloads and disc. Use whenever someone plans or runs an AI-generated film, short, series episode or music video with dialogue, rents GPUs (vast.ai, RunPod) to render video models, upscales AI video, dubs or subtitles a film, or packages one for web, a media server or Blu-ray — even if they only ask about one stage, because the gates, the tooling to build first and the time-and-money pitfalls here apply to every stage.
---

# AI film pipeline

A high-level map for making a short film with AI video models, real or cast actors, dialogue, many languages and a proper release. It was distilled from a 20-minute dialogue comedy that went from idea to 4K film in 30-odd languages in nine days, for about US$35 of rented GPU time plus home GPUs. The stage detail lives in `references/`.

## Principles

1. **Script it, don't click it.** Any step you will run more than twice becomes a script that rebuilds its output from data files (shooting script, cast file, cut list, per-language line files). Never fix an output by hand: the next rebuild silently undoes the fix.
2. **One source of truth.** Use one repo, one canonical plan file that every agent and person reads, a dated decision log, a run log and a known-defects list. Prompts, prices, measured speeds and decisions go into files, not only into chat.
3. **Gates before money.** Nothing reaches a paid GPU until the stage before it has passed its gate. The cheapest render is the one you didn't need.
4. **Reuse what is fine.** Redo only stills and clips with a *named* fault, allow at most one retake per fault, and say up front what is being reused.
5. **A fault that comes back gets a check in code**, not a reminder in a note.
6. **Decide delivery early** (formats, languages, burn-in or not, disc or not). Late format changes cost whole re-encodes.

## The pipeline

| # | Stage | Gate before moving on |
|---|---|---|
| 1 | **Script and cast.** Write a fixed-format shooting script (scenes, shot ids, picture, action, sound and dialogue per shot) and a single cast file that every prompt copies word for word. A validator times and checks the script. | Validator clean and runtime on target; the director approves |
| 2 | **Look.** About 20 concept stills, one per scene, with at most two visual styles. | The director says "that's the film". These become the style references |
| 3 | **References.** Two or three clear photos of each actor, and **30 s of clean speech from everyone who speaks.** | Collected before anything else: a weak voice reference weakens every dub |
| 4 | **Start stills.** One still per shot, made with likeness refs attached. Show "the moment before" the action, count the objects in frame and spell out any visible text. A council of 2 or 3 model judges reviews them; fix them in rounds. | Every still approved after its last change, with a hash recorded; the job builder refuses unapproved stills |
| 5 | **Draft renders.** Render the whole film at small size on a rented GPU (pennies a clip), cut it and show it to cold viewers. | Cold viewers (a model given only the frames and words, then people) can retell the story. Then **picture lock** |
| 6 | **Final renders.** Full size, one take per shot. Automatic checks run on each clip as it lands. | Every take passes its checks; retakes go only to named faults |
| 7 | **Cut.** A cut list (JSON) goes through your own FFmpeg cutter, which writes picture, captions and stems (dialogue, effects, music). Apply the line-end rules: every line runs at least 0.35 s past its last word, and no voice bleeds into the next scene. | Clipped-word and overrun checks clean |
| 8 | **Upscale.** Upscale each clip as soon as it lands and passes its checks, staying 10-bit throughout. Record each clip's trim so the 4K cut lines up. | Every clip upscaled; the 4K cut matches the review cut frame for frame |
| 9 | **Languages.** Build subtitles from one keyed source, timed from the cut's own word timings. Dub over the edit's own music-and-effects stem, cloning each character's voice. | Every track has its full line count and clean first words; nothing stale; speaker similarity and loudness checked |
| 10 | **Delivery.** Adaptive stream (HLS), downloads, media server and disc, from one master with soft subtitles and every audio track. | A manifest with size and SHA-256 for every file; uploads verified against it; a new version never overwrites an old one |
| 11 | **Release.** Consent from everyone in the film, recorded. Then a private keyed link, and the version shown on every copy. | Everyone has signed off on the *final* cut |

Overlap stages wherever the hardware allows: upscale while renders land, and encode downloads on one machine while dubs run on another. Never put two GPU jobs on one card.

## Build the tooling first

Before the first paid render, have the following in place. What each one is and why it matters: `references/tooling-to-build.md`.

- **A run driver** with plan, tick/watch, retake and a **live progress page** (clips done, checks, spend, ETA).
- **Automatic clip checks:** words (speech-to-text against the script), lips, frame drift, clipped words, lead-ins and loudness.
- **A GPU-rental CLI** (offers, start, lease, pull, down, reap) with a dead-man switch on the box.
- **A manifest with checksums** for stills, takes and releases, plus **verified uploads**.
- **Per-task claims** (an atomic `mkdir` per task) so several machines and agents can fan out without doubling work.
- **Detached long jobs** (`setsid nohup … > log`) on the machine doing the work, never driven from a laptop over ssh.
- **Rebuilders:** script → shot list, cut list → film, line files → subtitles and dubs, master → every deliverable.

## Where time and money get wasted

The full list with what happened and the fix: `references/pitfalls.md`. The ones that cost the most:

- **Rented GPUs:**
  - Not failing closed. Use a lease with a dead-man switch, destroy the box as soon as the last clip is pulled, and never rent just to test tooling.
  - Renting before the bundle is ready. Debugging on the meter wastes paid time.
  - Ignoring the model licence's excluded regions when choosing hosts.
  - Using interruptible bids for long runs. They get outbid; rent on-demand for anything longer than a handful of clips.
- **Old consumer GPUs:** check the precision path before committing. fp16 on Pascal ran **5x slower** than fp32.
- **Changing course mid-run.** A parallel port to a second machine was abandoned once the main one finished: finish the plan you have.
- **Clipped line ends** at cuts: eaten last consonants, and the trailer re-cut repeated the fault. Enforce the rule in code everywhere you cut.
- **Test material passing as final.** A stale smoke-test dub looked done. Gate delivery on full line counts.
- **Prompt leakage in voice cloning.** An accent prompt cut mid-word made the cloner speak a burst before every line.
- **Mixing by peak level.** Level-match by perceived loudness (BS.1770 / LUFS), and keep dialogue well above the music.
- **Machine failures:** a reboot killed jobs driven over ssh, disks filled, and network mounts lost their credentials after a reboot.
- **Not measuring upload bandwidth early.** It decides what goes online and in what order. Don't upload the disc image.

## Numbers that shaped the plan

Measured speeds, costs and before/after optimisations are in `references/numbers.md`. Feed measured speeds back into the estimator. Never plan on guesses once a number has been measured.

## Every session

1. Read the plan file, the run log and the known-defects list, and pull any reviewer notes.
2. Check GPU rentals: run `status` first. Reap orphaned boxes only when no other session holds a live lease.
3. State the stage, the next concrete action, and the batch size and cost of anything paid.
4. Write down what you measured and decided before you stop.
