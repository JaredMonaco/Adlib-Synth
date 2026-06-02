# AdLib Synth — Single Voice (OPL2)

An interactive, in-browser re-creation of **one voice** of the AdLib sound card. Expose the real FM-synthesis parameters, change them with sliders, and play a keyboard.

Open **`index.html`** in any modern browser (Chrome/Edge/Firefox/Safari). No install, no server — just double-click. Click **Power On** once to enable audio, then play.

---

## The card and its chip

- **Card:** AdLib Music Synthesizer Card — Ad Lib Inc. (Quebec, Canada), released **1987**. The first PC sound card to gain wide game-developer support.
- **Sound chip:** **Yamaha YM3812**, marketed as **OPL2** ("FM Operator Type-L 2"), paired with a **YM3014B** serial DAC.
  - An early AdLib prototype used the **YM3526 (OPL)**; production cards shipped the **YM3812 (OPL2)**, which added selectable waveforms.
- **Synthesis method:** **FM (frequency modulation)** — not digital samples.

## How a voice works

OPL2 has **9 channels**, each made of **2 operators** (sine-family oscillators, each with its own envelope).

- **FM mode:** Operator 1 (the **modulator**) modulates the pitch of Operator 2 (the **carrier**) → rich, evolving harmonics.
- **AM mode:** the two operators are simply summed.

This app is exactly **one** such channel (monophonic, last-note priority — true to a single OPL channel).

## Parameters you can set

**Per operator (×2):**

| Parameter | Range | What it does |
|---|---|---|
| Waveform | Sine / Half / Abs / Quarter | The 4 OPL2 oscillator shapes |
| Freq Multiplier | ×0.5 … ×15 | Operator pitch ratio vs. the played note |
| Total Level | 0–63 | Output level (0 = loud, 63 = silent); on the modulator = FM depth |
| Attack / Decay / Sustain / Release | 0–15 | The ADSR envelope shaping each note |
| Key Scale Level (KSL) | 0–3 | Higher notes get quieter |
| Sustain (EGT) | on/off | Hold at sustain (organ) vs. decay away (percussive) |
| Tremolo (AM) | on/off | Low-frequency amplitude wobble |
| Vibrato | on/off | Low-frequency pitch wobble |
| KSR | on/off | Higher notes get faster envelopes |

**Per channel:**

| Parameter | Range | What it does |
|---|---|---|
| Feedback | 0–7 | Operator 1 modulating itself (grit/edge) |
| Connection | FM / AM | The algorithm linking the two operators |

## Playing

- **Computer keys:** `A W S E D F T G Y H U J K` (white + black keys, C → C).
- **Octave:** `Z` down, `X` up.
- Or click the on-screen piano.
- Try the **preset** buttons (Electric Piano, Brass, Bell, Organ, Wood Bass, Buzzy Lead) as starting points.

## Play the Ultima VI intro

Click **♪ Play Ultima VI Intro**. The button's code:

1. **Reads a separate song file**, [`ultima6-intro.json`](ultima6-intro.json) — a simple, standard JSON "score".
2. **Plays it through this one voice** in real time, **moving the operator sliders on screen** whenever the song changes its sound (it starts on an organ-like AM patch, switches to a brighter FM brass patch, then returns).
3. **Lights up each key** as it sounds, so you can watch the melody being played.

Press the button again (now **■ Stop**) to stop early; it auto-stops at the end.

### The song file format

`ultima6-intro.json` is plain text you can open and edit:

- `tempo` — speed in beats per minute.
- `events` — a time-ordered list. Each event has a `beat` (when it happens):
  - `{"beat":2,"type":"note","note":"A4","dur":2}` — play note **A4** for 2 beats. Notes use standard names (`C4`, `D#5`, `Bb3`).
  - `{"beat":16,"type":"patch","params":{...}}` — change the operators mid-song (the `params` are the same slider names used in the app, e.g. `tl1`, `fb`, `conn`).

Because the music lives entirely in this file, **you can correct or replace the tune by editing it** — no programming needed.

> The included melody is a **single-voice arrangement** (the lead line) of the Ultima theme, hand-entered as a best-effort approximation. The original game played a fuller multi-channel version; this one voice carries the melody.

## Accuracy note

The audio engine faithfully reproduces the OPL2 **voice model** (2 operators, 4 waveforms, FM/AM algorithms, feedback, ADSR, KSL/KSR, tremolo/vibrato) using the browser's Web Audio engine. It is **not** a cycle-exact hardware emulator — envelope timings are reasonable approximations — so it sounds AdLib-ish while letting you explore every real parameter.
