# Digital Tanpura (`Pạ – Sa – Sa – Sạ`)

A browser-based traditional concert digital tanpura built with the **Web Audio API** (zero recorded audio files), inspired by the control layout of the [Anubodh Virtual Live Tanpura](https://www.anubodh.com/tanpura.php) and defaulting to **`Pạ – Sa – Sa – Sạ` (`PSSS`)**.

---

## Project Documents

| File | Purpose |
| :--- | :--- |
| [`index.html`](./index.html) | Standalone browser-runnable Digital Tanpura (`Web Audio API`) |
| [`README.md`](./README.md) | Project overview, setup notes, and step-by-step build log |
| [`WORKBOOK.md`](./WORKBOOK.md) | Living change log, verification tracker, and open tasks |
| [`ADR.md`](./ADR.md) | Architecture Decision Records (technical, acoustic, and UI decisions) |
| [`.gitignore`](./.gitignore) | Git ignore rules for OS, editor, and temporary files |

Original interactive prototype artifact:
- [`digital_tanpura.html`](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/767db496-4592-4cde-a168-06603e4e4dde/digital_tanpura.html)

---

## Step-by-Step Build Log

### Step 1 — Domain Research: Tanpura Fundamentals
- Documented the role of the tanpura as a continuous harmonic drone (*shruti* anchor) in Hindustani and Carnatic classical music.
- Recorded standard 4-string tuning conventions (`Pa–Sa–Sa–Sa`, `Ma–Sa–Sa–Sa`, `Ni–Sa–Sa–Sa`, `Dha–Sa–Sa–Sa`) and relative tuning to the performer's tonic (`Sa`).
- Captured key construction details that shape the sound:
  - Hollow resonator (*tumba* / *kudam*) and slightly convex soundboard (*tabli*)
  - Curved flat bridge (*ghuraj* / *jawari*) creating evolving overtones
  - Cotton threads (*jiva*) for overtone tuning
  - Fine-tuning beads (*manka*) for microtonal adjustments

### Step 2 — Audio API & Approach Evaluation
- Evaluated options for generating a `Sa – Sa – Sa – Sa` drone without relying on a cloud/REST audio API (since continuous drones require zero latency and seamless looping):
  - **Web / Browser:** Native **Web Audio API**, Tone.js, Howler.js
  - **Mobile:** AVAudioEngine / AudioKit (iOS), Oboe / SoundPool (Android), Flutter / React Native audio plugins
  - **Desktop / DSP:** Python (`sounddevice` + `NumPy`, `pyo`), JUCE, SuperCollider, Csound, Faust
  - **Sample Sourcing (optional future path):** Freesound API
- Selected the native **Web Audio API** for the first version (zero dependencies, real-time parameter control, sample-accurate scheduling).

### Step 3 — Reference UI Analysis (`anubodh.com/tanpura.php`)
- Inspected the documented controls on the [Anubodh Virtual Live Tanpura](https://www.anubodh.com/tanpura.php):
  - **SA** selector (12 chromatic notes, `C`–`B`, reference `A = 440 Hz`)
  - **Pattern** selector (site defaults to `PSSS`; our requirement defaults to **`SSSS`**)
  - **Volume** slider
  - **Tempo** slider
- Noted constraint: the remote browser preview could not load the target site's live CSS/images (`ERR_TUNNEL_CONNECTION_FAILED`), so visual layout matched the documented controls and will be refined once a reference screenshot or design tweaks are provided.

### Step 4 — Build Interactive Web Audio API Prototype (`digital_tanpura.html`)
- Implemented a self-contained HTML/CSS/JS prototype with:
  - **12-note `SA` selector** (`C` through `B`) with `A = 440 Hz` reference
  - **Octave range selector**: `Low (C3–B3)`, `Mid (C4–B4)` *(default)*, `High (C5–B5)`
  - **Pattern selector**: **`SSSS` (`Sa–Sa–Sa–Sạ`)** default, plus `PSSS`, `MSSS`, `NSSS`
  - **Controls**: `Volume`, `Tempo` (`24–84 BPM`), `Jawari` shimmer (`15–100%`)
  - **Interactive 4-string `<canvas>` visualizer**: vibrates on each pluck and supports clicking individual strings to pluck manually
  - **Keyboard shortcut**: `Space` to Play/Stop
- Built the 3-band Web Audio synthesis engine:
  - Band 1: warm fundamental + octave (`PeriodicWave`)
  - Band 2: delayed blooming mid-harmonics simulating curved-bridge resonance
  - Band 3: upper harmonics shaped through an asymmetric `WaveShaperNode` (*jawari* buzz)
  - Soft filtered-noise fingertip brush transient
  - Programmatically generated stereo `ConvolverNode` impulse response (hollow *tumba* gourd reverb)
  - `DynamicsCompressorNode` + subtle per-string stereo panning (`-0.24`, `-0.08`, `+0.08`, `+0.24`)
  - Look-ahead scheduler using `audioContext.currentTime` with asymmetric cadence `[1.32, 0.96, 0.96, 1.26]`
- Verified JS syntax, DOM ID bindings (19/19), and caught/fixed a negative `exponentialRampToValueAtTime` bug on String 3 detune (changed to `linearRampToValueAtTime`).

### Step 5 — Project Documentation Setup
- Created `digital-tanpura/` documentation suite:
  - `README.md` (this file)
  - `WORKBOOK.md` (change log & verification workbook)
  - `ADR.md` (Architecture Decision Records)

### Step 6 — Git Repository & Standalone `index.html`
- Copied the interactive prototype into `index.html` with built-in light/dark `:root` CSS fallback variables so it runs directly in any browser without host theme tokens.
- Added `.gitignore` and initialized a local Git repository on branch `main` with the initial commit (`e133bfc`).

### Step 7 — Push to GitHub (`tanpura-web-audio`)
- Created private GitHub repository [`AlokSingh8489/tanpura-web-audio`](https://github.com/AlokSingh8489/tanpura-web-audio).
- Connected `origin` remote and pushed branch `initial-setup` (set as default branch on GitHub).

### Step 8 — Traditional Concert Tanpura Upgrade (`v0.2`)
- Switched default tuning from `SSSS` to **`PSSS` (`Pạ – Sa – Sa – Sạ`)**, matching traditional concert practice and the reference Anubodh layout.
- Added **`DSSS` (`Dhạ – Sa – Sa – Sạ`, just-intonation ratio `5/6`)** alongside `MSSS`, `NSSS`, and `SSSS`.
- Added **`A4` concert pitch calibration** (`432 Hz`, `440 Hz`, `442 Hz`).
- Softened the stop fade-out (`0.32s` time constant) so the drone settles naturally on stage.
- Synced updates to both `index.html` and the inline preview artifact `digital_tanpura.html`.

### Step 9 — Simplify Controls (`v0.2.1`) *(Current)*
- Removed the **Jawari** slider from the UI so the main control row stays clean and matches Anubodh's core controls (`Pattern`, `Volume`, `Tempo` evenly spaced across 3 columns).
- Kept *jawari* harmonic modeling active inside the Web Audio synthesis engine at a fixed concert default (`state.jawari = 0.60`).

---

## Next Planned Steps
- [x] Create a standalone browser-runnable `index.html` inside `digital-tanpura/` with CSS `:root` theme fallbacks (no host token dependency).
- [x] Connect a GitHub remote and push the repository (`AlokSingh8489/tanpura-web-audio`, private).
- [x] Switch default tuning to traditional concert **`PSSS` (`Pạ – Sa – Sa – Sạ`)** and add `A4` pitch calibration.
- [ ] Compare/match visual styling directly against a screenshot of the target UI (colors, string orientation, tanpura graphic, button styling).
- [ ] Refine audio realism based on listening feedback (decay time, *jawari* curve, optional per-string *manka* fine-tuning cents controls).
- [ ] Optional: Add toggle between synthesized Web Audio mode and real sample playback (`AudioBufferSourceNode`).
