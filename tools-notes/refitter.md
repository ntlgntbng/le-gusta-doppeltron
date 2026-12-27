# Device-Fit Refitter — repo notes

## The problem

People receive a 10-band AutoEq / oratory1990 preset and own hardware that cannot take it verbatim: 5-band dongles, 9-band DSP cables, devices with ±12 dB limits against presets reaching ±16 dB, devices with no preamp at all, shelves unsupported. The usual workflow is manual truncation or silent clamping — delete bands 6–10, clamp the gain, drop the shelf — and the result is no longer the intended curve, with no error shown.

Community evidence:

- GitHub issue on the Viby player, 26 Dec 2026 — https://github.com/psrisuphan/viby/issues/370 — AutoEq allows gains to ±16 dB and does not limit preamp; the player's validator accepts only ±12 dB; **19 of 100 strongly-coloured simulated headphones hard-failed** with only "Couldn't apply EQ settings."
- Contour EQ guide, "AutoEQ and squig.link profiles in your dongle" — https://contoureq.app/autoeq-to-dongle/ — per-device band/gain/preamp limits must be checked per model; on a preamp-less dongle "a PEAK boost that needs a preamp still blocks the send"; refitting exists only inside its own Android app, at send time, with no exportable error report.
- Contour device page for Moondrop MAY — https://contoureq.app/devices/moondrop-may/ — 9 bands, −12 to +12 dB, Q 0.2 to 10 (shelves capped differently), no preamp.
- Head-Fi, Audeze LCD-5 thread — a user asks in public how to convert an oratory preset "into 5 bands" for an RME ADI-2. Thin (one thread), but it is exactly the refit question.

Existing tools do not cover this: AutoEq generates *from a measurement* with a chosen config and does not refit an *existing* preset file; Contour refits only inside its app, only for its supported dongles, only at send time, with no downloadable refitted file and no published error number; format converters change formats and report limits but do not re-optimise filter values to recover the curve after bands are removed.

## What the tool does

Takes an existing PEQ preset (pasted, file-uploaded and read locally, or typed into an editable table), a target constraint set (a compiled-in device, or fully custom), refits the preset's combined response curve to that constraint set, recomputes the preamp from the refitted curve, and returns: an overlay plot (source vs refitted vs error), weighted RMS error, max error with its frequency, a plain-English loss report generated from the actual error curve, and a downloadable Equalizer APO-format export. If a preamp-less target still boosts after refitting, the tool hard-stops with an explanation and exports nothing.

## Inputs, outputs, and the logic

### Inputs

- **Preset text** in Equalizer APO / AutoEq `ParametricEq.txt` / Squiglink `Filters.txt` form. The parser reads:
  - `Preamp: <value> dB` lines (recorded for reference; never carried into the refit — the preamp is always recomputed).
  - Filter lines containing a type token and `Fc <Hz>`, `Gain <dB>`, `Q <value>` fields, e.g. `Filter 1: ON PK Fc 105 Hz Gain -2.0 dB Q 1.41`.
  - A bare fallback form `TYPE fc gain q` (whitespace/comma separated) when the `Fc`/`Gain` fields are absent.
  - Comment lines starting with `#` or `//` are skipped.
- **Typed-table entry**: rows of type / Fc / gain / Q, plus a source-preamp field, converted to the same internal filter list.
- **File upload**: read with the browser `FileReader` API, locally. No network request is made.
- **Target**: a device from the compiled table (which fills the constraint fields), or custom values for: max bands (1–20), gain min/max (dB), Q min/max, shelves supported (yes/no), preamp present (yes/no), preamp step (dB). Editing any field after choosing a device makes the target a custom set.
- **Sample rate**: 44,100 Hz or 48,000 Hz (default 48,000 Hz), used for all biquad calculations.

### Filter type vocabulary

`PK`/`PEQ`/`PEAK`/`BELL` → peak; `LSQ`/`LSC`/`LS`/`LOWSHELF` → low shelf; `HSQ`/`HSC`/`HS`/`HIGHSHELF` → high shelf; `LP`/`LPF`/`LOWPASS` → low-pass; `HP`/`HPF`/`HIGHPASS` → high-pass; `NO`/`NOTCH` → notch; `APF`/`AP` → all-pass; `BP` → band-pass (constant 0 dB peak gain). All are RBJ Audio EQ Cookbook designs.

### Response calculation (exactly as implemented)

- **Grid**: log-spaced frequencies `f_i = 20 · 2^(i/48)` Hz for `i = 0 … 478` — 48 points per octave, 479 points, 20 Hz to ≈19.9 kHz (the last grid point below 20 kHz; the nominal range is stated as 20 Hz–20 kHz).
- **Per-filter magnitude**: RBJ coefficients are computed at the selected sample rate `fs` (standard Cookbook formulae: `w0 = 2π·Fc/fs`, `α = sin(w0)/(2Q)`, `A = 10^(Gain/40)` for peak/shelf types), normalised by `a0`, and the magnitude response in dB is `10·log10( |B(e^{jw})|² / |A(e^{jw})|² )` evaluated directly from the coefficients at each grid frequency. Only magnitude is modelled; phase is not refitted.
- **Combined curve**: the sum, in dB, of all filters' magnitude responses at each grid point. The source preamp is *not* included in the target curve — the refit fits the filter shape, then derives a fresh preamp (below).
- **Weighting**: `w(f) = 1` for `f ≤ 8 kHz`, tapering linearly in log-frequency to `0.5` at 20 kHz. Weighted RMS error is `sqrt( Σ w·(refit − source)² / Σ w )` over the grid. This mirrors AutoEq's practice of treating the top octave as an average rather than a precise target.
- **Why sample rate matters little**: the RBJ magnitude depends on `fs` through `w0`; for typical gains/Q the 44.1 vs 48 kHz curves differ by under ~0.05 dB below 10 kHz and diverge mainly near 20 kHz. The selector exists so the user can match their playback chain; it is not hidden.

### Refit algorithm (exactly as implemented)

1. **Seed.** Source filters whose type the target allows (shelves are disallowed if shelf support is off) are clamped to the target ranges — Fc to [20, 20000] Hz, gain to [gain min, gain max], Q to [Q min, Q max] — sorted by descending |gain|, and the first `bands` are kept. If the source already satisfies the target, the seed *is* the source, so an identity refit returns ~0 error (see self-tests).
2. **Greedy residual-peak placement.** While fewer than `bands` filters are used: compute the residual (source − current) on the grid, find the grid point maximising `|residual| · w(f)`; stop if that value is below 0.15 dB. Add a peak filter at that frequency with gain = residual there, and Q = 3.5 if |residual| > 3 dB else 1.4 (Q = 0.7 instead for edge frequencies below 60 Hz or above 14 kHz when shelves are unsupported, to approximate a shelf step with a wide peak). Clamp the new filter to the target ranges and repeat.
3. **Iterative coordinate refinement.** Four passes with shrinking step sizes — (frequency ×/÷ 1.25, gain ±1.0 dB, Q ×/÷ 1.6), then (1.12, 0.5, 1.3), (1.06, 0.25, 1.15), (1.03, 0.1, 1.07). In each pass, for each filter, each single-parameter perturbation (clamped) is tried; a change is kept only if the weighted RMS error strictly decreases. Each pass repeats until no improvement or 14 sweeps. Filter *type* is never changed during refinement — type is a constraint choice, not a tuning knob.
4. **Prune.** Filters ending with |gain| < 0.05 dB are dropped, except low-pass/high-pass filters (whose gain field is not their effect).
5. **Preamp recompute.** `B` = maximum of the refitted combined curve on the grid. If `B ≤ 0.05 dB`, preamp = 0.0 dB. Otherwise, if the target has a preamp: preamp = `floor(−B / step) · step` — rounded *down* (further from zero) to the target's step size, so rounding can never leave a positive remainder. If the target has **no** preamp and `B > 0.05 dB`: **hard stop** — a message states the residual boost and its frequency and the blocked refit's RMS error, and no export is produced. The curve is never silently clamped.
6. **Error reporting.** Max error = the signed error (refitted − source) of largest absolute value on the grid, reported with its grid frequency. The loss report additionally reports, per region (below 100 Hz; 100–500 Hz; 500 Hz–2 kHz; 2–6 kHz; 6–10 kHz; 10–20 kHz), the largest absolute error in that region; the count of grid points within 0.4 dB; a band-reduction note when the source used more bands than the refit; a shelf-approximation note when shelves were dropped for a shelf-less target; and the preamp sentence with the numbers used. No humour is used in the loss report or in error output.

### Outputs

- Overlay plot (inline SVG): source curve, refitted curve, and dashed error curve on a shared −18…+18 dB axis, log frequency axis labelled at 100 Hz / 1 kHz / 10 kHz.
- Weighted RMS error (dB), max error (dB, signed), frequency of the worst point, new preamp (dB).
- Refitted filter table and an Equalizer APO-format text export (`Preamp:` line only when a preamp cut is required, then `Filter N: ON <TYPE> Fc <Hz> Hz Gain <dB> dB Q <value>` lines), downloadable as `refitted-preset.txt` via a local Blob URL.

### Self-test results (run against the shipped code, 48 kHz, 2026-12-27)

| Test | Setup | Result |
|---|---|---|
| (a) Identity | 5-band preset (LSQ 105 Hz +3.0 dB Q 0.71; PK 500 Hz −2.0 dB Q 1.5; PK 2500 Hz +4.0 dB Q 2; PK 6000 Hz −3.0 dB Q 3; HSQ 11000 Hz +2.0 dB Q 0.71) refit to 5 bands, ±12 dB, Q 0.5–10, shelves on | RMS error **0.0000 dB**; all five source filters recovered with identical Fc/gain/Q (listed in |gain| order) |
| (b) Single peak | One PK, 100 Hz, +6.0 dB, Q 1.41, refit to 5 bands | Refit = one band at **100 Hz, +6.0 dB, Q 1.41**; RMS **0.0000 dB**; max error below 500 Hz **0.0000 dB** |
| (c) Preamp | One PK, 1000 Hz, +4.2 dB, Q 1.0; step 0.1 dB | Refitted max boost **+4.200 dB** → preamp **−4.20 dB** |
| (d) Hard stop | Test (b) preset aimed at a preamp-less target | Refitted max boost **+5.998 dB** with no preamp available → hard-stop branch taken; no export (verified in the page logic: the export block is only populated after the preamp check passes) |
| Demo | Bundled 10-band demo preset → custom 5-band target | RMS **0.601 dB**, max error **−1.83 dB at ≈1500 Hz**, 5 bands used |

## Data sources and their limits

Device constraints were compiled **2026-12-27** from `research-modern-digital.md` and the sources it cites. Only devices documented there appear in the table; everything else is served by the custom-constraint mode. Fields marked † in the page table were **not** stated in the cited source — the tool fills an editable starting value and flags it on screen; those values are unverified and must be checked against the device before the export is relied on.

| Target | Bands | Gain | Q | Shelves | Preamp | Source |
|---|---|---|---|---|---|---|
| Moondrop MAY | 9 | −12 to +12 dB | 0.2–10 (shelves capped differently on device) | Yes | **None** | Contour EQ device page for Moondrop MAY, via research file, 2026-12-27 |
| Qudelix-5K (10-band config) | 10 (LSC + 8×PK + HSC) | ±12 dB | 0.1–7 | Yes (fixed shelf positions in the documented config) | Yes, 0.1 dB step † (step not in source) | AutoEq Qudelix-5K equaliser config via seotaro.com blog, via research file, 2026-12-27 |
| FiiO JA11 | 5 | ±12 dB † | 0.5–10 † | Yes † | Yes, 0.1 dB step (Moondrop/FiiO group) | AuraPEQ README (band count); Contour guide (preamp step group), via research file, 2026-12-27 |
| Moondrop FreeDSP | 9 | ±12 dB † | 0.5–10 † | Yes † | Yes †, 0.1 dB step † | AuraPEQ README (band count), via research file, 2026-12-27 |
| ddHiFi DSP cable | 8 | ±12 dB † | 0.5–10 † | Yes † | Yes †, 0.1 dB step † | AuraPEQ README (band count), via research file, 2026-12-27 |
| Viby player validator | 10 † | ±12 dB | 0.5–10 † | Yes † | Yes † | GitHub issue psrisuphan/viby#370, 2026-12-26, via research file, 2026-12-27 (only the ±12 dB limit is documented in the issue) |
| RME ADI-2 | 5 + shelves | ±12 dB † | 0.5–10 † | Yes | Yes † | Research report tool #10 target list + Head-Fi LCD-5 thread, via research file, 2026-12-27 |
| Savitech / Walkplay (generic) | 10 † | ±12 dB † | 0.5–10 † | Yes † | Yes, **1.0 dB step** | AuraPEQ README (preamp precision by chipset), via research file, 2026-12-27 |

What was NOT verified: no device was measured or sent a profile during the build; no firmware version was checked; shelf-specific gain/Q caps (e.g. the MAY's differing shelf caps) are noted but not modelled separately — the single gain/Q range applies to all types, and any resulting error appears in the error curve. The RBJ formulae are from the Audio EQ Cookbook (https://www.w3.org/TR/audio-eq-cookbook/); no destination engine's non-RBJ Q definition is simulated — this tool refits within the RBJ definition only.

## Offline use

Download `tool-refitter.html` from the repo (the "Take it offline" block on the page links the raw file) and open it from disk. Everything works offline: all CSS and JS are inline, there are no external requests of any kind (no fonts, no images, no fetch/XHR), preset files are read locally via `FileReader`, and the export is generated as a local Blob download. The tool stores nothing — no localStorage, no cookies; reloading the page resets it to the bundled demo preset.

## Known limitations

- The optimiser is a local (greedy + coordinate-descent) search. It does not guarantee the global optimum; a different filter set within the same budget with slightly lower RMS may exist. The reported RMS/max errors are exact for the filters actually exported.
- Seeding keeps the largest-|gain| source bands when over budget; a small but narrow source band can be dropped in seeding and only approximately recovered by the greedy stage. Its loss is visible in the error curve.
- The greedy stage only adds peak filters (plus wide peaks at the edges for shelf approximation); it never invents a new shelf, notch, or pass filter during placement.
- Grid resolution is 48 points/octave; a notch narrower than the grid spacing can be under-resolved in the reported max error. The preamp maximum is the grid maximum, not a continuous maximum — for very high-Q boosts the true peak can sit slightly above the grid value; the step-rounding-down rule absorbs small differences but is not a substitute for a headroom margin on loud material.
- GraphicEQ / fixed-frequency targets are out of scope for v1.
- Device limits age with firmware; the table date is the source date, not a promise about current firmware.

## Version

v1.0 — 2026-12-27
