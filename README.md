# video-teardown

Reverse engineer a video into a reusable structural template.

A good ad's value is not its pixels, it is the pacing and message architecture
someone spent weeks tuning. This tool decomposes a reference video into beats an
agent can actually read, so that structure can be studied and re-skinned for a
different product.

Ships as a Claude Code skill plus a standalone Python script. The script is
useful on its own.

## Install

Requires `ffmpeg` and `ffprobe` on PATH, plus Python 3.8+ with `numpy` and
`Pillow`.

```bash
git clone https://github.com/<you>/video-teardown
pip install numpy pillow
```

As a Claude Code skill:

```bash
ln -s "$PWD/video-teardown" ~/.claude/skills/video-teardown
```

Then ask Claude to "tear down this ad" and point it at a file.

## Use

```bash
python3 teardown.py ad.mp4
```

Writes `ad.teardown/` next to the video:

```
manifest.json          all measurements: scenes, beats, timing, motion, palette, audio
sheets/shots_00.jpg    labeled contact sheet, one cell per beat
timeline.png           motion energy + loudness with cut markers
frames/S04b2_mid.jpg   full-width stills, three per beat
audio.wav              16 kHz mono, ready to transcribe
```

A 46 second 720p ad takes about 8 seconds and produces 2 contact sheets covering
24 beats. An agent can read the entire structure from those 2 images, then open
individual stills only where it needs detail.

Drill into a range when beat resolution is too coarse, which is normally the case
for transitions:

```bash
python3 teardown.py ad.mp4 --zoom 8.2:10.1 --zoom-every 0.15
```

Put a coordinate grid on a frame to read component layout, so element boxes can
be quoted as fractions of the frame instead of estimated:

```bash
python3 teardown.py ad.mp4 --inspect 20.6
```

## Beats, not shots

Shot detection alone fails on motion graphics. These pieces hold one camera for
ten seconds while the message changes underneath, so a scene detector reports one
shot where a human sees five beats.

So detection runs in two layers. Hard cuts and dissolves come from peaks in the
whole-video frame-difference signal. Then any scene longer than `--max-beat` is
re-analyzed against its own local noise floor to find the internal content
changes: text swaps, a UI typing itself, a card flying in. Those are the units of
pacing, and they are what the manifest calls beats.

Beats are ided `S04b2`, meaning scene 4, beat 2. A single-beat scene is `S04`.

## Options

| Flag | Default | Effect |
| --- | --- | --- |
| `--sample-fps` | 10 | analysis sampling rate, raise for very fast cutting |
| `--sensitivity` | 4.0 | cut detection z-threshold, lower finds more cuts |
| `--floor` | 0.035 | minimum frame difference to count as a cut |
| `--min-shot` | 0.35 | shorter shots merge into the previous one |
| `--max-beat` | 2.5 | scenes longer than this get subdivided |
| `--min-beat` | 0.6 | minimum spacing between beats within a scene |
| `--beat-sensitivity` | 2.2 | beat z-threshold, lower finds more beats |
| `--frames-per-shot` | 3 | stills per beat: in, mid, out |
| `--frame-width` | 960 | still width in pixels |
| `--sheet-cols/rows` | 4 / 3 | contact sheet grid |
| `--zoom START:END` | | dense strip over one range, then exit |
| `--inspect T` | | one large still at T with a coordinate grid, then exit |
| `--grid-step` | 0.1 | grid spacing as a fraction of the frame |
| `--no-beats` | | hard cuts only, no subdivision |
| `--no-audio` | | skip audio analysis |

## What the manifest gives you

Per beat: start, end, duration, motion mean/max and a class (static, subtle,
moderate, high), mean brightness and contrast, a five color palette with
population shares, the transition out and its duration, mean loudness in dBFS,
and the distance to the nearest audio onset. That last field is how you tell
whether the edit is cut to the music: values under about 0.1s mean it is.

Top level `pacing` summarizes scene and beat counts, median and extreme beat
durations, beats per second, and the hard cut versus transition split.

## Renderer neutral by design

Output is a spec, not code. Durations are in seconds and motion is described
semantically, so the result can be rebuilt in Remotion, HyperFrames, After
Effects, or anything else. The skill's step 4 converts a teardown into a
`template.json` with brand specifics replaced by slots, which is the artifact you
actually reuse.

## Limits

- Timing resolution is `1 / --sample-fps`, so 0.1s by default. Raise it if you
  need frame exact boundaries.
- Easing curves are inferred by eye from stills, not measured. The skill requires
  that inferences be labeled as such.
- Crossfades between visually similar frames can be missed, and a hard camera
  move can read as a cut. Check `timeline.png` against the contact sheets.
- No OCR. Copy is read by the agent looking at the stills.

## License

MIT
