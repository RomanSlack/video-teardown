---
name: video-teardown
description: Reverse engineer a reference video (ad, promo, explainer, launch film) into a reusable structural template - beat-by-beat pacing, transitions, on-screen copy, motion and color - then optionally re-skin that template for a different company. Use when the user points at a video file or link and wants to understand how it works, clone its pacing, "make one like this", extract its structure, or turn it into a spec they can rebuild in Remotion, HyperFrames, After Effects, or any other renderer.
---

# Video Teardown

Turn a video you admire into a spec you can rebuild. The expensive part of a good
ad is not the rendering, it is the pacing and message architecture the original
team spent weeks tuning. This skill extracts that layer so it can be re-skinned.

Two outputs:

- `TEARDOWN.md` - the human-readable analysis of the source video
- `template.json` - the same structure with the brand specifics replaced by slots

## Step 1: run the analyzer

```bash
python3 <skill-dir>/teardown.py /path/to/video.mp4
```

Requires ffmpeg, ffprobe, numpy, Pillow. Runs in seconds. Writes
`<video-stem>.teardown/` next to the video containing:

| File | What it is |
| --- | --- |
| `manifest.json` | every measurement: scenes, beats, timings, motion, palette, audio |
| `sheets/shots_NN.jpg` | labeled contact sheets, one cell per beat. **Read these first** |
| `timeline.png` | motion energy and loudness over time with cut markers |
| `frames/<id>_{in,mid,out}.jpg` | full-width stills per beat, for reading fine type |
| `audio.wav` | 16 kHz mono, ready to transcribe |

The unit is the **beat**, not the shot. Motion-graphics ads hold one camera for
ten seconds while the message changes underneath, so the analyzer subdivides long
shots at the points where the content changes. Beats are ided `S04b2` meaning
scene 4, beat 2. A scene with a single beat is just `S04`.

## Step 2: read, do not guess

1. View every `sheets/shots_NN.jpg`. This is the whole video in two or three
   images and it establishes the narrative arc.
2. Read `manifest.json` for the numbers. Never estimate a duration you can look up.
3. View `timeline.png` to see where energy peaks and where the piece breathes.
4. Open individual `frames/` stills wherever the sheet cell is too small to read
   the type, the UI copy, or the layout.
5. If a beat is still too coarse, or you cannot tell what a transition does,
   drill in:
   ```bash
   python3 <skill-dir>/teardown.py video.mp4 --zoom 8.2:10.1 --zoom-every 0.15
   ```
   That writes one dense strip over that range and exits. Use it on every
   transition you intend to reproduce, because a transition is invisible at
   beat resolution.
6. If the video has voiceover, transcribe `audio.wav` and align the lines to
   beats. Copy that appears on screen is usually not the same as copy that is
   spoken, and both matter.

Tuning, if the defaults misread the video: `--sensitivity` lower finds more hard
cuts, `--beat-sensitivity` lower finds more beats inside a scene, `--max-beat`
sets how long a scene must be before it gets subdivided, `--sample-fps` higher
catches very fast cutting. Re-run is cheap.

## Step 3: write TEARDOWN.md

Write it next to the teardown directory. Structure:

**Header** - source, duration, resolution, fps, and the headline pacing numbers
from `manifest.pacing`.

**Arc** - the narrative spine in one short paragraph, then a table of acts with
their time ranges. Name the persuasion structure honestly, for example
problem, agitation, reveal, proof, capability tour, close.

**Beat table** - one row per beat: id, time range, duration, what is on screen,
the exact on-screen copy verbatim, the motion, and the transition into the next
beat. Verbatim copy matters. Paraphrase makes the template useless.

**Motion and transition vocabulary** - the recurring moves, each described
precisely enough to rebuild: what property animates, over roughly how long, with
what easing feel. A teardown that says "smooth transition" has failed.

**Design system** - palette with hex values from the manifest, type treatment,
scale relationships, layout grid, background treatment, any recurring texture or
grain.

**Sound** - music character, where it drops or lifts, whether cuts land on
onsets. `manifest.beats[].nearest_onset_delta` tells you this: values under about
0.1s mean the edit is beat locked.

**Why it works** - the handful of decisions doing the persuasive work. This is
the section that transfers.

## Step 4: abstract into template.json

Same beat structure, brand specifics replaced with slots. This is the artifact
that gets reused, so it must be renderer neutral: durations in seconds, not
frames, and motion described semantically.

```json
{
  "meta": {"source": "...", "duration": 46.4, "aspect": "16:9", "fps": 30},
  "slots": {
    "PRODUCT": "the product name",
    "CATEGORY": "the product category",
    "PAIN_STAT": "a credible number that frames the problem"
  },
  "beats": [
    {
      "id": "S00b0", "start": 0.0, "duration": 1.4,
      "role": "cold open",
      "copy": "{PAIN_STAT} of {CATEGORY} ever become a reality",
      "visual": "full bleed dark field, dot-matrix headline, centered",
      "motion": "characters resolve from noise, ~0.6s, ease out",
      "transition_out": "hard cut on music onset"
    }
  ]
}
```

Rules for a good template:

- Keep the timing. It is the part that was expensive to tune.
- Slot the nouns, not the sentence shape. `{PAIN_STAT} of {CATEGORY} ever become
  a reality` still carries the original rhetoric.
- Preserve the ratio of fast beats to held beats. Pacing is contrast, so a piece
  that is uniformly fast reads as frantic and one that is uniformly slow reads
  as dead.
- Mark which beats are structural and which are optional, so a shorter cut can
  be produced by dropping beats rather than by rushing all of them.

## Step 5: re-skin, when asked

Given a new company, fill the slots and adjust the design system to that brand
while keeping beat count, durations, and transition types. Then hand off to
whatever renderer the user works in. Do not silently redesign the pacing. If the
new product genuinely needs a different structure, for example it has no
capability tour to show, say so and propose the specific change rather than
quietly dropping beats.

## Honesty rules

- Quote on-screen copy exactly, or mark it `[unreadable]`. Do not invent copy.
- If beat detection clearly merged or split something wrongly, say so in the
  teardown rather than writing around it.
- Distinguish what you measured from what you inferred. Durations and palettes
  are measured. Easing curves and design intent are inferred, so label them.
