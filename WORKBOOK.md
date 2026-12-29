# Digital Tanpura — Change Workbook

This workbook tracks every iteration, change, bug fix, verification check, and open item across the Digital Tanpura project.

> **Convention:** Append a new row/entry whenever requirements, UI, audio synthesis, or documentation change.

---

## Summary Status

| Metric | Value |
| :--- | :--- |
| Current Stage | Concert Tanpura v0.2.1 (Clean UI) |
| Default Tuning | `PSSS` (`Pạ – Sa – Sa – Sạ`), `A4` selectable (`432 / 440 / 442 Hz`), Mid (`C4–B4`) |
| Audio Engine | Live Web Audio API synthesis (zero recorded audio files; fixed *jawari* `0.60`) |
| Last Updated | 2026-12-29 |

---

## Change Log

| ID | Date | Step / Area | Type | Change Description | Files / Artifacts | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| CHG-001 | 2026-12-29 | Discovery | Research | Researched tanpura definition, 4-string tunings, overtones, and physical construction (*tumba*, *jawari*, *jiva*, *manka*). | Conversation notes | Done |
| CHG-002 | 2026-12-29 | Audio API | Research | Evaluated synthesis/playback APIs across Web, Mobile, Desktop/DSP, and sample APIs (Freesound). Selected Web Audio API for MVP. | Conversation notes, `ADR.md` (`ADR-0001`) | Done |
| CHG-003 | 2026-12-29 | UI Reference | Analysis | Browsed `anubodh.com/tanpura.php` text/DOM metadata to extract core controls (`SA`, `Pattern`, `Volume`, `Tempo`, `A=440Hz`). Live CSS/visual preview blocked by `ERR_TUNNEL_CONNECTION_FAILED`. | Conversation notes, `ADR.md` (`ADR-0004`) | Done (partial — no screenshot) |
| CHG-004 | 2026-12-29 | Prototype | Feature | Built initial self-contained Web Audio API tanpura widget with `SSSS` default, 12-note `SA` selector, `PSSS`/`MSSS`/`NSSS` alternates, `Volume`, `Tempo`, `Jawari`, and interactive 4-string `<canvas>`. | `digital_tanpura.html` (artifact) | Done |
| CHG-005 | 2026-12-29 | Audio / Tuning | Adjustment | Changed default octave from `C3–B3` to `Mid (C4–B4)` (`C4 = 261.6 Hz`, 4th *kharaj* string `C3 = 130.8 Hz`) and updated dropdown labels (`Low C3–B3`, `Mid C4–B4`, `High C5–B5`) so bass resonance stays audible on small speakers. | `digital_tanpura.html` (artifact) | Done |
| CHG-006 | 2026-12-29 | UI / Canvas | Enhancement | Added `ResizeObserver` on `#stringCanvas` so DPR scaling remains sharp when embedded frame or viewport resizes. | `digital_tanpura.html` (artifact) | Done |
| CHG-007 | 2026-12-29 | Audio Engine | Bug Fix | Fixed potential Web Audio `RangeError` on String 3: `oscLow.detune.exponentialRampToValueAtTime(cfg.detuneCents + 0.01, ...)` could receive a negative target (`-0.89`). Switched to `linearRampToValueAtTime(cfg.detuneCents, ...)`. | `digital_tanpura.html` (artifact) | Done |
| CHG-008 | 2026-12-29 | Documentation | Docs | Initialized `README.md`, `WORKBOOK.md`, and `ADR.md` inside `/home/antigravity/digital-tanpura/`. | `README.md`, `WORKBOOK.md`, `ADR.md` | Done |
| CHG-009 | 2026-12-29 | Prototype | Feature | Copied prototype to standalone `index.html` with light/dark `:root` CSS fallback variables and centered layout for direct browser use. | `index.html` | Done |
| CHG-010 | 2026-12-29 | Repository | Setup | Initialized local Git repository (`main` branch), added `.gitignore`, and created the initial commit. | `.gitignore`, `.git/` | Done |
| CHG-011 | 2026-12-29 | Repository | Setup | Created private GitHub repo `AlokSingh8489/tanpura-web-audio`, added `origin` remote, and pushed `initial-setup` branch. | `README.md`, `WORKBOOK.md` | Done |
| CHG-012 | 2026-12-29 | Audio / Tuning | Feature | Switched default pattern to traditional concert **`PSSS` (`Pạ – Sa – Sa – Sạ`)**, added **`DSSS` (`Dhạ – Sa – Sa – Sạ`, ratio `5/6`)**, added **`A4` calibration (`432 / 440 / 442 Hz`)**, and softened stop fade-out (`0.32s`). Synced both `index.html` and artifact. | `index.html`, `digital_tanpura.html` | Done |
| CHG-013 | 2026-12-29 | Documentation | Docs | Updated `README.md` (Step 8), `WORKBOOK.md`, and added `ADR-0007` superseding `ADR-0002`. | `README.md`, `WORKBOOK.md`, `ADR.md` | Done |
| CHG-014 | 2026-12-29 | UI | Simplification | Removed `Jawari` slider from UI and spaced `Pattern`, `Volume`, and `Tempo` evenly (`sm:col-span-4`). Kept `state.jawari = 0.60` active inside the Web Audio engine. | `index.html`, `digital_tanpura.html`, `README.md`, `ADR.md` | Done |

---

## Verification Matrix

| Check ID | Area | Verification Performed | Result | Date |
| :--- | :--- | :--- | :--- | :--- |
| VER-001 | JavaScript Syntax | Parsed inline `<script>` via Node `new Function(...)` | Pass (`Syntax OK`, 837 lines, 35,475 bytes) | 2026-12-29 |
| VER-002 | DOM Bindings | Cross-checked all `getElementById(...)` calls against HTML `id="..."` attributes | Pass (19 checked, 0 missing) | 2026-12-29 |
| VER-003 | Web Audio Ramps | Audited all `exponentialRampToValueAtTime` calls via `rg` to ensure strictly positive targets | Pass (all targets `> 0`) | 2026-12-29 |
| VER-004 | Visual UI Fidelity vs. Anubodh | Pending user screenshot or side-by-side review (remote site failed to load in sandbox browser) | Pending | — |
| VER-005 | Listening / Acoustic Tuning Test | Pending user ear test for warmth, *jawari* balance, tempo feel, and volume levels | Pending | — |
| VER-006 | v0.2 Concert Upgrade Checks | Verified JS syntax, 21/21 DOM IDs, and `pattern: 'PSSS'` default in both `index.html` and `digital_tanpura.html` | Pass | 2026-12-29 |
| VER-007 | v0.2.1 UI Simplification Checks | Verified JS syntax, 19/19 DOM IDs, zero `jawariSlider`/`jawariVal` refs, and `jawari: 0.60` kept active in engine | Pass | 2026-12-29 |

---

## Open Decisions & Backlog

- [ ] **UI Fidelity:** Confirm whether strings should be horizontal (current) or vertical (like an upright tanpura), and confirm target color theme (traditional warm wood/amber vs. neutral system theme).
- [x] **Workspace App Copy:** Export a standalone `digital-tanpura/index.html` with built-in light/dark `:root` fallback CSS variables so it runs cleanly outside the Antigravity artifact host.
- [ ] **Tuning Controls:** Decide if per-string fine-tuning (*manka*, ±25 cents) or `A4` reference calibration (`432 Hz` / `440 Hz` / `442 Hz`) is needed.
- [ ] **Audio Source Option:** Decide whether to stay 100% synthesized or add an optional sample-playback engine (e.g., recorded `Sa` `.wav`/`.mp3` files loaded via `AudioBufferSourceNode`).
- [ ] **Mobile / Packaging:** Confirm target deployment (static web page, PWA with offline caching, React/Next.js app, or mobile app).

---

## Entry Template (Copy for Future Changes)

```markdown
| CHG-00X | YYYY-MM-DD | Area | Feature / Bug Fix / Docs / UI / Audio | Short description of what changed and why | files | Done / In Progress |
```
