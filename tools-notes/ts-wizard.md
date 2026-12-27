# Multimeter-Only T/S Wizard — repo notes

## The problem

An owner has a mystery or refoamed driver and needs Thiele-Small parameters to know what box it belongs in. They own a multimeter and an amp — the classic constant-current / series-resistor method needs nothing more — but the published procedure is a wall of formulae where one mis-identified frequency (f1/f2) silently wrecks Q, and the only calculator its main source offers is a downloadable spreadsheet with no step sequencing and no sanity checks.

Community evidence (all read during the 2026-12-27 research pass; see `research-speaker-repair.md` §2 in the build research):

- Elliott Sound Products, "Measuring Loudspeaker Driver Parameters" — promises measurement "without any expensive or specialised equipment" for "the beginner and DIY enthusiast," then buries the user in r0/√r0 derivations with the warning that f1/f2 readings "are critical, and even a small error will cause large deviations"; its only calculator is a downloadable .xls. https://www.sound-au.com/tsp.htm
- SB Acoustics technical note (Midwest Audio Club PDF) — confirms manufacturers use the added-mass method and lists the procedural traps: break-in first (Fs drops ~10–15%), driver vertical, pole vent unblocked, Re needs better than ±0.1 Ω care. https://diy.midwestaudio.club/uploads/editor/es/bbluggvjic9d.pdf
- Dayton DATS V3 solves the problem for $149.98 at Parts Express with Windows-only software. https://www.parts-express.com/Dayton-Audio-DATS-V3-Computer-Based-Audio-Component-Test-System-390-807
- REW is free but its T/S window works only from impedance measurements REW itself made, which require building and calibrating a soundcard jig (with warnings about damaging soundcard inputs). https://www.roomeqwizard.com/help/help/html/thielesmall.html
- A DIYAudio poster with second-hand Seas/Vifa/Peerless drivers and no T/S data bought a DATS V3 and still could not interpret the sweep (snippet-level evidence — labelled thin in the research file).

## What the tool does

A guided stepper (one reading per screen) implementing the Elliott / Brian Steele series-resistor method end to end:

0. **Prep checklist** — break-in, driver vertical in free air (~600 mm clearance), vent unblocked, driver measured alone (no crossover), kit list (solid-state amp ~1–10 W, output impedance <0.1 Ω, no valve amp; ~10 Ω test resistor; meter flat 20 Hz–10 kHz). All boxes must be ticked to proceed.
1. **Re and Rs** — both entered as *measured* values, with the lead-resistance subtraction instruction and the ±0.1 Ω care warning.
2. **Drive level Vs** — set at the amp's own terminals, ~100 Hz, 0.5–1.0 V; the tool rejects Vs outside 0.1–1.0 V (linear-region rule) and shows Is live.
3. **Fs and Vm** — null hunt with the meter across Rs; Im, Zmax (Rm) and r0 computed live; Vm ≥ Vs is rejected as a wiring/null error.
4. **f1/f2 hunt** — the tool computes and displays the exact target meter voltage Vr; the user hunts down from Fs for f1 and up through Fs for f2. f1 < Fs < f2 is enforced.
5. **Sanity gate** — √(f1·f2) must ≈ Fs within the larger of 1 Hz and 2% of Fs (Elliott's "within 1 Hz or less" check, with a small proportional allowance). On failure the Next button is disabled and the user is sent back to re-measure; **no Q values are produced past a failed gate.**
6. **Vas** — two paths: added mass (mass to 0.1 g; ~½ expected Mms guidance per REW; placed near the voice coil; Elliott's 5 g / 10 g / 20 g starting points by driver size; ≥10% Fs drop required for trust) or test box (total Vb including cut-out and cone volume; driver mounted outside the box; empty unlined box; Fb must exceed Fs). Both paths require the effective cone diameter.
7. **Results** — full parameter set, a plausibility panel, and a copyable results block for forum posts that carries the formula variant with it.

Plus an in-page **WebAudio tone generator** (sine oscillator, 10–2,000 Hz, level control, "send frequency to current step") so a phone running this page is the signal source. It generates audio locally; there are no audio files.

## Inputs, outputs, and the logic

Inputs: Re (Ω), Rs (Ω, measured), Vs (V RMS), Fs (Hz), Vm (V across Rs at Fs), f1 (Hz), f2 (Hz), effective cone diameter (mm), and either (added mass M1 in g + Fs′ in Hz) or (box volume Vb in litres + Fb in Hz).

Formulae exactly as implemented (Elliott Sound Products, updated June 2018; Brian Steele, The Subwoofer DIY Page — the sources label this the −6 dB method in current Elliott text; Steele's page labels the same geometric-mean current the −3 dB current — the arithmetic is identical, only the label differs between editions):

- Reference current: `Is = Vs / (Re + Rs)`
- Resonance current: `Im = Vm / Rs`
- Impedance at resonance: `Rm = (Vs − Vm) / Im` (= Zmax)
- Reference ratio: `r0 = Is / Im` — **this is the series-resistor method's r0. It is NOT `Zmax / Re`.**
- Hunt target: `Ir = √(Im × Is)`; `Vr = Ir × Rs` — the voltage across Rs at f1 and f2.
- Sanity gate: `√(f1 · f2) ≈ Fs`, tolerance `max(1 Hz, 0.02 · Fs)`.
- Mechanical Q: `Qms = Fs · √r0 / (f2 − f1)`
- **Electrical Q — headline variant (implemented as primary): `Qes = (Qms / (r0 − 1)) × (Re / (Rs + Re))`** — Elliott's "Alternate" formula, which is Brian Steele's original formula.
- Electrical Q — secondary variant (always computed, printed alongside when it diverges >10%): `Qes = Qms / (r0 − 1)` — Elliott's "Original" formula.
- Total Q (per variant): `Qts = Qms · Qes / (Qms + Qes)`
- Effective area (Elliott convention — diameter includes **half the surround**): `Sd = π · (d/2)²`
- Added mass: `Mms = M1 / ((Fs / Fs′)² − 1)` (Mms in g when M1 in g)
- Compliance: `Cms = 1 / ((2π · Fs)² · Mms)` with Mms in kg, giving Cms in m/N (displayed in mm/N)
- Added-mass Vas: `Vas = Cms · ρ · c² · Sd²`, ρ = 1.204 kg/m³, c = 345 m/s (Elliott's constants), Sd in m², result converted to litres. This reproduces Elliott's published worked example exactly: Fs 27 Hz, d 200 mm, M1 45.8 g, Fs′ 23 Hz → Mms 121.14 g, Cms 0.287 mm/N, Vas 40.57 litres.
- Test-box Vas (Elliott Method 1): `Vas = Vb · ((Fb / Fs)² − 1)`. On this path Cms is recovered from Vas (`Cms = Vas / (ρ · c² · Sd²)`) and Mms from Cms and Fs, so both paths yield the full set.
- Bl estimate: `Bl = √(2π · Fs · Mms · Re / Qes)` using the **headline** Qes variant (so stated on the results screen and in the copy block).
- EBP: `EBP = Fs / Qes` (headline variant; the Original-variant EBP is printed when the variants diverge).

**Why the Alternate/Steele variant is the headline:** with this method's r0 (= Is/Im, measured through a series resistor comparable to Re), the uncorrected formula systematically reads high — Elliott notes exactly this ("many have found it gives Qes that's much too high"), and Steele's original published formula includes the Re/(Rs+Re) factor. The labelling requirement from the research is honoured by naming the variant on the results screen and printing both Qes (and both Qts) values whenever they diverge by more than 10%.

**Do not mix methods:** Dick Pierce's constant-current (1 kΩ "impedometer") worked example (Re 6.5 Ω, Fs 32 Hz, Zmax 42 Ω, f1 22.6 Hz, f2 45.3 Hz → Qms 3.58, Qes 0.66) uses `r0 = Zmax / Re = 6.46` and `Qes = Qms / (r0 − 1)` with no correction factor. Those formulae are correct *for that r0 definition* and wrong for this tool's r0. The tool never computes Zmax/Re as r0.

Plausibility panel rules: Qts (headline) > 1 → recheck f1/f2, Re, break-in; Qts (Original) > 1 while headline ≤ 1 → variant-gap explanation; r0 < 1.3 → recheck Vm/null; added-mass Fs drop < 10% → add mass; Vas implausibly large for the entered diameter (thresholds: >120 L at ≤8.6″ effective, >300 L at ≤12.6″, >600 L above) or < 2 L → recheck diameter/mass/Fs′ (or Vb/Fb); Bl outside 2–30 T·m → recheck Qes/Mms; Fs outside 15–200 Hz → confirm the null was the main resonance.

Worked example on the page: a clearly labelled **synthetic** walkthrough driver. Its added-mass leg is Elliott's published example verbatim (above); its electrical leg (Re 6.40 Ω, Rs 10.00 Ω, Vs 1.00 V, Vm 0.208 V, f1 21.84 Hz, f2 33.38 Hz) was constructed to be internally consistent with Fs 27 Hz (gate: √(21.84 × 33.38) = 27.00 Hz) and yields Qms 4.00, Qes 0.81 (headline) / 2.08 (Original), Qts 0.67, Bl ≈ 12.7 T·m, EBP 33. No physical driver was measured; the page says so.

## Data sources and their limits

- Elliott Sound Products, "Measuring Loudspeaker Driver Parameters" (© Rod Elliott, updated June 2018) — method, formulae, both Qes variants and their dispute, added-mass and test-box Vas, cone-diameter convention, air constants, worked added-mass example. Read in full at build time (2026-12-27). https://www.sound-au.com/tsp.htm
- Brian Steele, The Subwoofer DIY Page, "Measurements" — the original form of the same method (Is definition, single Qes formula with the correction factor). Read in full at build time. https://www.diysubwoofers.org/measure.html
- Dick Pierce method via the DIY speakers mailing-list archive / epanorama summary — constant-current variant and its worked example, used only as a cross-check and as the do-not-mix warning. https://www.epanorama.net/documents/audio/speaker_parameters.html
- SB Acoustics technical note (Midwest Audio Club PDF) — break-in (~10–15% Fs drop), vertical mounting, vent, ±0.1 Ω Re care. Cited in the research file from a search result; the note itself was not re-opened at build time — **flagged as not independently re-verified during the build.**
- REW T/S help — added-mass guidance (~½ expected Mms, near the voice coil, 0.1 g scale). Opened in full during research. https://www.roomeqwizard.com/help/help/html/thielesmall.html
- DATS V3 price ($149.98, Parts Express) and Windows-only note — from the research file's listing read, 2026-12-27; prices move and the page presents it as dated evidence, not a live claim.
- No dataset is compiled into the tool beyond the two air constants (ρ, c) above. Everything else is the user's own readings.

## Offline use

Download `tool-ts-wizard.html` (the "Take it offline" block on the page links the raw file in this repo) and open it in any modern browser. Everything works offline: the stepper, all maths, the plausibility panel, the copy block, and the WebAudio tone generator (audio is synthesised in the browser; no audio files exist). The file makes zero external requests — no fonts, no scripts, no images, no analytics. State is kept in page memory only: nothing is written to localStorage or anywhere else, so closing the page discards the readings by design. Copy the results block before closing if you want to keep them.

## Known limitations

- Method variance is real and is stated on the page: expect agreement with a swept measurement (DATS/REW) in the first digit or two of Q, not beyond. The gate certifies internal consistency of the readings, never their accuracy — a wrong Rs or an unbroken-in driver passes the gate.
- The gate tolerance (max of 1 Hz, 2% of Fs) follows Elliott's "within 1 Hz or less"; very low-Fs drivers get the 1 Hz floor, which is proportionally looser.
- Qes variant dispute is unresolved in the sources themselves (Elliott changed the calculation in 2014 and reverted it in 2018). The tool's answer is labelling + dual printing, not a claim to have settled it.
- Added-mass Vas is sensitive to scale accuracy and the half-surround diameter measurement; Elliott judges the test-box method probably more accurate. Bl is a derived estimate, not a measurement.
- Air constants are fixed at Elliott's values (≈24 °C); temperature extremes move Vas slightly and the tool does not correct for them.
- The tone generator's frequency accuracy is the phone/browser's; a frequency-reading meter remains the authority, as the page states.
- Small-signal parameters only. The tool says nothing about power handling or excursion limits and must not be read as clearing a driver for anything beyond box design.

## Version

v1.0 — 2026-12-27
