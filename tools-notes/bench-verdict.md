# Bench Verdict — repo notes

## The problem

A restorer measures a 40-year-old electrolytic and cannot answer "is this actually bad?" ESR that is fatal for a 4700 µF filter cap is normal for a 1 µF/50 V part; a cap can read perfect capacitance and be dead on ESR, or perfect ESR and have lost 60% of its capacitance; leakage — the test that condemns coupling caps — is rarely checked because the pass limit is a formula, not a number.

Community evidence:

- Tube Maze Tech's recap guide (read in full during the Dec 27, 2026 research pass) states the failure plainly: *"half the 'bad caps' reported on forums are perfectly healthy 1 µF parts measured against a 0.1 Ω expectation,"* gives the working rules (3× new-part ESR = suspect, 10× = dead; check capacitance too), and warns in-circuit readings "are only trustworthy when they are *bad*." https://tubemaze.biz/recapping-vintage-gear-when-its-necessary-when-its-vandalism/
- An EEVblog thread shows three conflicting authorities for one 4.7 µF reading: the Blue ESR chart dismissed as "sucks," the Bob Parker Mk I value (~4 Ω) vs the Mk II revision (~2 Ω). https://www.eevblog.com/forum/beginners/how-to-test-if-a-capacitor-is-faulty/?action=printpage
- The research session surfaced at least six mutually inconsistent "typical ESR" web tables (DeepWiki C_ESR_METER, applied-ee, Specap, ExotElectronics, ElectricalFlux, PCBSync) — for 100 µF/25 V, "good" ranges from <0.5 Ω to <2–5 Ω depending on the page. That disagreement is the evidence.
- The Bob Parker chart printed on meter cases is a single static µF × V grid whose own manual says its values are *"generally 3 times the manufacturer's specs"* — a fail line routinely misread as a good line. It predates modern low-ESR series and covers no leakage, no capacitance drift, and no circuit role. Chart as reproduced at https://www.histo.cat/e/Bob-Parker-ESR ; manual statement via https://manuals.plus/m/86c1b3c3d83a8416627ba68a715bf8d0c05d39d40c4cfc89803d5b26f61bf84b

## What the tool does

Takes a capacitor's rating (µF, V), its circuit role, and the user's measured ESR, capacitance, and (optional) leakage, and returns a traffic-light verdict per parameter and overall — KEEP / SUSPECT (labelled "SUSPECT — RETEST LIFTED" when the readings were taken in circuit) / REPLACE — each with a one-line plain-language reason. The expected-new ESR is always shown as a range, never a single number. An optional per-cap measurement log (localStorage) and a printable result strip are included. Discharge-before-measuring safety framing appears at the top of the tool and again under the result; no verdict is ever presented as power-up clearance for a unit.

## Inputs, outputs, and the logic

Inputs:

- Designator/label (optional, log and print strip only)
- Rated capacitance (µF) and rated voltage (V) — required
- Circuit role: PSU filter / post-regulator / signal coupling / cathode bypass / crossover bipolar / timing
- Measured ESR (Ω), measured capacitance (µF) — each optional, but a blank is reported as NOT MEASURED and caps the overall verdict at SUSPECT
- Measured leakage (µA) and its test voltage (V) — optional; test voltage defaults to rated V
- Leakage coefficient preset: 0.01 / 0.02 / 0.03
- Measured in-circuit vs lifted toggle

ESR logic, exactly as implemented:

1. Look up the Parker chart value P for (rated µF, rated V) in the compiled grid below. Between grid points, interpolate on a log scale in both axes; across a row's blank cells, interpolate between that row's available voltage cells; outside the covered values, clamp to the nearest covered point and flag it in the output.
2. Typical-new estimate T = P ÷ 3 (because the Parker manual states the chart values are generally 3× the manufacturer's specs). Expected-new range shown = T ÷ 2 to T × 2 (reflecting the documented ~2× Mk I vs Mk II revision spread).
3. Ratio R = measured ESR ÷ T. Standard thresholds: R < 3 → KEEP; 3 ≤ R < 10 → SUSPECT; R ≥ 10 → REPLACE. Note the reconciliation: the 3× suspect line lands back on the Parker chart value itself, and the 10× replace line lands at ≈3.3× the chart value.
4. Role modifiers: **crossover bipolar** doubles both thresholds (suspect at 6×, replace at 20×); **signal coupling** caps the ESR verdict at SUSPECT — ESR alone never returns REPLACE for a coupling cap.

Capacitance logic, exactly as implemented:

- pct = measured ÷ rated × 100.
- pct < 80 → REPLACE (below 80% of rated is the end-of-life line; it fails the ±20% band regardless of ESR).
- 80 ≤ pct < 90 → SUSPECT (inside the band, in the low drift zone).
- 90 ≤ pct ≤ 120 → KEEP.
- pct > 120 → SUSPECT (over the +20% edge; an inflated reading is itself a fault sign).
- **Timing role tightens the band:** pct < 80 → REPLACE; pct < 90 or pct > 110 → SUSPECT; otherwise KEEP.

Leakage logic, exactly as implemented:

- Limit L = coeff × C × V + 3 µA, with C = rated µF, V = the entered test voltage (or rated V if none entered), coeff = the selected preset (default 0.01).
- Measured leakage ≤ L → KEEP; > L → REPLACE.
- If leakage was not measured, the computed limit is still displayed. For the coupling role, unmeasured leakage caps the overall verdict at SUSPECT, because leakage is the decisive test for that role.

Overall verdict: the worst of the measured per-parameter verdicts, with two overrides — (a) any core parameter (ESR or capacitance) unmeasured caps the overall at SUSPECT; (b) in-circuit toggle: if the overall would be KEEP or SUSPECT, it is bannered INCONCLUSIVE ("in-circuit readings are only trustworthy when they are bad") and a KEEP is raised to SUSPECT — RETEST LIFTED; if the overall is REPLACE, the banner states that a bad in-circuit reading can stand.

Worked example shipped on the page: 1 µF/50 V, coupling role, lifted, ESR 4 Ω, capacitance 0.94 µF (94%), leakage 0.8 µA at 50 V (limit 3.5 µA). Parker lookup ≈ 5.1 Ω → typical-new ≈ 1.7 Ω, range ≈ 0.85–3.4 Ω; ratio ≈ 2.3× → KEEP on all three parameters → overall KEEP. Against a flat 0.1 Ω expectation the same part looks 40× "bad" — the canonical false condemnation from the research.

## Data sources and their limits

- **ESR grid** — Bob Parker typical-ESR chart (µF rows 1–10,000 × voltage columns 10/16/25/35/63/160/250 V, ohms), as publicly reproduced at https://www.histo.cat/e/Bob-Parker-ESR , compiled 2026-12-27, reproduced in the page exactly as published, including its blank cells and its non-monotonic cells (e.g. 4.7 µF/25 V reads 6 Ω, higher than its neighbours). NOT verified against a physical Parker meter case or the AnaTek manual directly; the "generally 3 times the manufacturer's specs" statement is taken from the manual as quoted in the Dec 27, 2026 research file. The grid predates modern low-ESR series; the tool never condemns a low reading.
- **Multiplier rule** (3× suspect / 10× dead), the coupling-ESR caution, the 1 µF/50 V 5–15 Ω observation, and the in-circuit rule — Tube Maze Tech recap guide, read in full Dec 27, 2026 (URL above).
- **Capacitance end-of-life line** (replace below 80% of rated) and the 80–90% drift zone — Specap, *Advanced Capacitor Testing Beyond Multimeter*, https://specap.com/resources/blog/advanced-capacitor-testing-beyond-multimeter , via the research file.
- **Leakage formula** I ≤ 0.01·C·V + 3 µA — the form printed across Nichicon-family datasheets found in the research session; worked check cross-verified against LCR-Reader (470 µF/25 V → 0.01 × 470 × 25 = 117.5 µA), https://www.lcr-reader.com/blog/detect-leaky-electrolytic-capacitors/ . Coefficient variants 0.02 / 0.03 are offered as presets because series differ. Labelled on the page: "typical modern spec — series vary." No per-series datasheet was verified for any specific part a user might enter.
- **What was NOT verified:** the histo.cat reproduction against the original printed chart cell-by-cell (it is a third-party reproduction); modern-series sanity-banding against Nichicon PW / Panasonic FR datasheets was recommended in the research but is not compiled into v1.0 — the grid is Parker-only, and the page says so.

## Offline use

Download `tool-bench-verdict.html` from the repo (the page's "Take it offline" block links the raw file). It is the whole tool: one file, all CSS/JS/data inline, zero external requests — it works identically from the site, from GitHub, or from a local disk with the network off. The measurement log is stored in the browser's localStorage under the key `benchVerdictLogV1`, on the user's machine only; clearing the log from the page removes it. Nothing is uploaded, ever. External links on the page (sources, this notes file) are ordinary links — they load only when clicked and are not needed for the tool to run.

## Known limitations

- The compiled grid is irregular and dated (see Data sources). Ranges and the multiplier rule mitigate false precision; they do not create accuracy the source doesn't have.
- Crossover ESR relaxation (thresholds doubled) and timing capacitance tightening (±10% suspect band) implement the *direction* the research documents ("relaxes" / "tightens"); the sources give no factor, so the factors are this tool's choice and are labelled as such on the page.
- Leakage over-limit returns REPLACE directly (no intermediate band): the sources give a spec limit, not a multiplier rule, for leakage.
- ESR varies with measurement frequency and temperature; in-circuit readings are corrupted by parallel paths. The tool warns and refuses to certify a good in-circuit reading; it cannot correct the readings.
- The tool judges one capacitor's measurements. It does not certify a unit, and no output is a power-up clearance.

## Version

v1.0 — 2026-12-27
