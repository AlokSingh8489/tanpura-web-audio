# Architecture Decision Records (ADR) — Digital Tanpura

> **Note:** This file records key architectural, acoustic, and UI decisions for the Digital Tanpura project using standard **ADR** (Architecture Decision Record) format. *(Created in response to the request for a "decision ARD file".)*

---

## Index

| ID | Title | Status | Date |
| :--- | :--- | :--- | :--- |
| [ADR-0001](#adr-0001-use-client-side-web-audio-api-synthesis) | Use client-side Web Audio API synthesis | Accepted | 2026-12-29 |
| [ADR-0002](#adr-0002-default-to-ssss-tuning-with-just-intonation-and-lower-octave-kharaj) | Default to `SSSS` tuning with just intonation and lower-octave *kharaj* | Superseded by [ADR-0007](#adr-0007-switch-default-tuning-to-traditional-concert-psss-with-dsss-and-a4-calibration) | 2026-12-29 |
| [ADR-0003](#adr-0003-three-band-periodicwave-synthesis-with-waveshaper-jawari-and-convolver-reverb) | Three-band `PeriodicWave` synthesis with `WaveShaperNode` *jawari* and `ConvolverNode` reverb | Accepted | 2026-12-29 |
| [ADR-0004](#adr-0004-ui-control-set-modeled-on-anubodh-virtual-live-tanpura) | UI control set modeled on Anubodh Virtual Live Tanpura | Accepted (UI polish pending) | 2026-12-29 |
| [ADR-0005](#adr-0005-look-ahead-scheduler-with-asymmetric-tanpura-cadence) | Look-ahead scheduler with asymmetric tanpura cadence | Accepted | 2026-12-29 |
| [ADR-0006](#adr-0006-single-file-zero-dependency-html-prototype-first) | Single-file, zero-dependency HTML prototype first | Accepted | 2026-12-29 |
| [ADR-0007](#adr-0007-switch-default-tuning-to-traditional-concert-psss-with-dsss-and-a4-calibration) | Switch default tuning to traditional concert `PSSS` with `DSSS` and `A4` calibration | Accepted | 2026-12-29 |
| [ADR-0008](#adr-0008-keep-jawari-active-in-engine-remove-slider-from-ui) | Keep *Jawari* active in engine, remove slider from UI | Accepted | 2026-12-29 |

---

## ADR-0001: Use Client-Side Web Audio API Synthesis

- **Status:** Accepted
- **Date:** 2026-12-29
- **Context:** The reference site ([anubodh.com/tanpura.php](https://www.anubodh.com/tanpura.php)) uses pre-recorded audio files. The user wants to replace recordings with an API-driven audio approach for a `Sa–Sa–Sa–Sa` digital tanpura. Continuous drones require zero latency, seamless looping, instant pitch changes, and offline reliability.
- **Options Considered:**
  1. **Cloud/REST audio generation API** — introduces network latency, buffering gaps, hosting costs, and no standard public "tanpura API" exists.
  2. **Recorded samples + playback API** (e.g., Howler.js or `AudioBufferSourceNode` with Freesound-sourced `.wav`/`.mp3` files) — very authentic tone, but requires bundling/licensing audio assets and limits live *jawari* control.
  3. **Client-side native Web Audio API synthesis** — zero external files, zero dependencies, instant pitch/tempo/*jawari* control, works completely offline in all modern browsers.
  4. **Tone.js wrapper over Web Audio API** — ergonomic scheduling helpers, adds bundle dependency.
- **Decision:** Use the native browser **Web Audio API** directly for the initial implementation. Keep the audio engine decoupled (`pluckString`, `scheduler`) so a sample-based backend can be swapped in later if desired.
- **Consequences:**
  - *Pros:* Zero audio asset weight, instant key changes, live *jawari* shaping, works offline with zero latency.
  - *Cons:* Synthesized sound requires careful harmonic modeling to avoid sounding electronic compared to acoustic recordings.

---

## ADR-0002: Default to `SSSS` Tuning with Just Intonation and Lower-Octave *Kharaj*

- **Status:** Superseded by [ADR-0007](#adr-0007-switch-default-tuning-to-traditional-concert-psss-with-dsss-and-a4-calibration)
- **Date:** 2026-12-29
- **Context:** The user explicitly requested the notes `Sa, Sa, Sa, Sa`. Playing four identical unison oscillators produces a flat, phase-locked tone that lacks the depth of a real tanpura. Additionally, laptop/phone speakers attenuate very deep bass (`< 80 Hz`).
- **Options Considered:**
  1. Four identical `Sa` fundamentals in the same octave.
  2. Strings 1–3 at middle `Sa` (`1.0x`), String 4 (*kharaj*) one octave lower (`0.5x`), defaulting to `Mid (C4–B4)` (`C4 = 261.6 Hz`, `C3 = 130.8 Hz`).
  3. Equal temperament ratios vs. pure just-intonation ratios for optional patterns (`PSSS`, `MSSS`, `NSSS`).
- **Decision:**
  - Default pattern is **`SSSS`**: Strings 1–3 at tonic `Sa` (`ratio: 1.0`) with subtle micro-detuning (`+0.8`, `0.0`, `-0.9` cents), String 4 (*kharaj*) at `0.5x` (`Sạ`).
  - Default octave range is **`Mid (C4–B4)`**, with `Low (C3–B3)` and `High (C5–B5)` selectable.
  - Optional patterns (`PSSS`, `MSSS`, `NSSS`) use pure just-intonation ratios (`3/4`, `2/3`, `15/16`) relative to `A = 440 Hz` tonic `Sa`.
- **Consequences:**
  - *Pros:* Rich chorus-like shimmer on middle `Sa`, audible warm bass anchor on small speakers, pure beatless intervals in alternate patterns.
  - *Cons:* Users expecting a very deep `C2` *kharaj* must manually switch the octave selector to `Low (C3–B3)`.

---

## ADR-0003: Three-Band `PeriodicWave` Synthesis with `WaveShaperNode` *Jawari* and `ConvolverNode` Reverb

- **Status:** Accepted
- **Date:** 2026-12-29
- **Context:** Real tanpura strings owe their signature cascading overtone bloom to the curved flat bridge (*jawari*) and hollow gourd resonator (*tumba*). Simple sine/triangle/sawtooth oscillators sound sterile and harsh.
- **Options Considered:**
  1. Single oscillator + low-pass filter (too simple, sounds organ-like).
  2. Full Karplus-Strong / curved-bridge physical modeling inside `AudioWorklet` (high authenticity, higher complexity and CPU cost).
  3. **Three-band custom `PeriodicWave` synthesis**: fundamental body, delayed-bloom mid harmonics, and upper *jawari* shimmer through an asymmetric `WaveShaperNode` + filtered noise fingertip transient + procedurally generated stereo `ConvolverNode` gourd impulse.
- **Decision:** Use the three-band `PeriodicWave` architecture routed through a peaking body EQ (`240 Hz`, `1450 Hz`), `DynamicsCompressorNode`, and stereo gourd `ConvolverNode`.
- **Consequences:**
  - *Pros:* Realistic delayed harmonic bloom, smooth CPU footprint, direct user control of shimmer via the `Jawari` slider, no separate worklet file required (keeps prototype single-file).
  - *Cons:* Still an approximation of physical string-bridge collision; can be upgraded to an `AudioWorklet` or hybrid samples later if more realism is needed.

---

## ADR-0004: UI Control Set Modeled on Anubodh Virtual Live Tanpura

- **Status:** Accepted (visual styling polish pending)
- **Date:** 2026-12-29
- **Context:** The user referenced [anubodh.com/tanpura.php](https://www.anubodh.com/tanpura.php) as the target UI. Text/DOM extraction succeeded, exposing `SA` (12 notes, `A = 440 Hz`), `Pattern`, `Volume`, and `Tempo`, while the remote browser sandbox could not load the page's live CSS/images (`ERR_TUNNEL_CONNECTION_FAILED`).
- **Decision:** Implement the verified core controls (`SA` 12-note grid, `Pattern` defaulting to `SSSS`, `Volume`, `Tempo`) plus two helpful additions (`Jawari` shimmer control and octave dropdown), paired with an interactive 4-string `<canvas>` visualizer where strings can be plucked manually. Keep the interface theme-aware and compact (`< 450px` tall).
- **Consequences:**
  - *Pros:* Functionally complete and faithful to the reference site's controls right away.
  - *Cons:* Visual layout/palette may differ from the original Anubodh widget until reviewed against a screenshot.

---

## ADR-0005: Look-Ahead Scheduler with Asymmetric Tanpura Cadence

- **Status:** Accepted
- **Date:** 2026-12-29
- **Context:** Naive `setInterval` timers drift under browser load and produce audible jitter. Equal 1-2-3-4 spacing sounds robotic compared to a live tanpura player.
- **Decision:** Use a 45 ms look-ahead `setTimeout` loop scheduling plucks up to 140 ms ahead on `audioContext.currentTime`, with asymmetric step weights `[1.32, 0.96, 0.96, 1.26]` and subtle humanization (±11 ms timing jitter, ±7% gain variance). Use `linearRampToValueAtTime` (not `exponentialRampToValueAtTime`) for detune pitch envelopes so negative cent offsets never throw a `RangeError`.
- **Consequences:**
  - *Pros:* Tight, jitter-free timing even in backgrounded tabs; natural breathing cadence.
  - *Cons:* Changing tempo mid-cycle takes effect starting from the next scheduled pluck.

---

## ADR-0006: Single-File, Zero-Dependency HTML Prototype First

- **Status:** Accepted
- **Date:** 2026-12-29
- **Context:** Fast interactive listening tests matter most before committing to a full frontend framework (React/Next.js/Vite) or mobile stack.
- **Decision:** Start with a single self-contained HTML artifact (`digital_tanpura.html`) using inline CSS/JS and the Web Audio API. Defer framework scaffolding until UI design, target platform, and acoustic engine choices are finalized.
- **Consequences:**
  - *Pros:* Instant preview inside chat and zero build pipeline overhead.
  - *Cons:* Prototype relies on host CSS theme tokens (`--card`, `--foreground`, `--primary`, etc.) until exported with standalone `:root` fallback values.

---

## ADR-0007: Switch Default Tuning to Traditional Concert `PSSS` with `DSSS` and `A4` Calibration

- **Status:** Accepted *(supersedes [ADR-0002](#adr-0002-default-to-ssss-tuning-with-just-intonation-and-lower-octave-kharaj))*
- **Date:** 2026-12-29
- **Context:** After confirming the difference between standard **`Pạ – Sa – Sa – Sạ`** and the initial **`Sa – Sa – Sa – Sạ`** default, the user clarified the goal: *"build a traditional tanpura that can be used in concert."*
- **Decision:**
  - Set **`PSSS` (`Pạ – Sa – Sa – Sạ`)** as the default pattern using just intonation (`Pạ = 3/4`, `Sa = 1.0` with `+0.7`/`-0.7` cents micro-detuning, `Sạ = 0.5`).
  - Retain `MSSS` (`2/3`), `NSSS` (`15/16`), and `SSSS` as selectable patterns, and add **`DSSS` (`Dhạ = 5/6`)** for traditional raga coverage.
  - Add **`A4` reference calibration** (`432 Hz`, `440 Hz`, `442 Hz`) so performers can match harmonium, bansuri, or stage ensemble tuning.
  - Increase stop fade-out time constant (`0.18s` → `0.32s`) for a smoother concert ring-out.
- **Consequences:**
  - *Pros:* Immediately ready for traditional concert accompaniment across ragas; matches the reference Anubodh `PSSS` convention out of the box.
  - *Cons:* Neutral `SSSS` practice mode now requires selecting `SSSS` from the Pattern dropdown.

---

## ADR-0008: Keep *Jawari* Active in Engine, Remove Slider from UI

- **Status:** Accepted
- **Date:** 2026-12-29
- **Context:** Traditional concert performers rarely adjust *jawari* mid-performance, and the reference Anubodh interface keeps controls focused on `SA`, `Pattern`, `Volume`, and `Tempo`.
- **Decision:** Remove the `Jawari` slider from the UI (expanding `Pattern`, `Volume`, and `Tempo` to equal 3-column width) while keeping `state.jawari = 0.60` active inside the Web Audio synthesis engine so the drone retains its authentic harmonic shimmer.
- **Consequences:**
  - *Pros:* Simpler, less distracting stage UI closer to Anubodh.
  - *Cons:* Users cannot tweak harmonic brightness live from the UI unless a hidden/advanced preset toggle is added later.
