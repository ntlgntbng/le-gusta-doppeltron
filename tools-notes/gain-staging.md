# Full-Chain Gain-Staging Checker — repo notes

## The problem

Mixing consumer and pro gear — a streamer at 1 V or 2 Vrms, a DAC at +4 dBu or −10 dBV, a DSP box eating 20 dB, a power amp with 1.0–1.4 Vrms sensitivity — produces the two classic complaints: hiss at the seat (too much amp gain for the source level) and never reaching full power / clipping an input buffer (too little, or a hot source into a sensitive input). Forum threads on it contain contradictory advice because nobody lays the whole chain out in one set of units.

Community evidence (read in the Dec 27, 2026 research pass, `research-room-setup.md` Candidate 3):

- ASR, "Amp Gain, input/output sensitivities.. Different advice everywhere.. Help!!" — a WiiM Ultra owner (switchable 1 V / 2 V out) into amps of 1 V sensitivity, told opposite things about hiss and SNR, with a replier correcting that max gain on his amp is 32×, "definitely not unity gain" — https://www.audiosciencereview.com/forum/index.php?threads/amp-gain-input-output-sensitivities-different-advice-everywhere-help.70503/ (read in full)
- ASR, "Matching pre-/amp, input sensitivities, output voltage" — RME interface with +4 dBu / −10 dBV options into 1.4 Vrms (or 0.775 Vrms) sensitivity amps, ~20 dB of DSP attenuation in the chain; a reply has to explain that maximum output only occurs at 0 dBFS — https://www.audiosciencereview.com/forum/index.php?threads%2Fmatching-pre-amp-input-sensitivities-output-voltage.30760%2F (read via search extract)
- ASR, "Gain Staging?" — 5 Vrms max-output preamp vs. typical amp sensitivities; the thread has to untangle maximum vs. rated output first — https://www.audiosciencereview.com/forum/index.php?threads%2Fgain-staging.2527%2F (read via search extract)
- ASR, "Amplifier hiss with Denon x3700h preout" — hiss traced to an amp whose gain was listed as 28 dB but measured 35.7 dB single-ended, sensitivity unpublished — https://www.audiosciencereview.com/forum/index.php?threads/amplifier-hiss-with-denon-x3700h-preout.64506/ (read via search extract)
- Reference framing (read): consumer nominal −10 dBV = 0.316 Vrms; pro +4 dBu = 1.228 Vrms; 0 dBV = 1 Vrms, 0 dBu = 0.7746 Vrms; a 100 W/8 Ω amp outputs 28.3 Vrms, so 1.0 V sensitivity ⇒ 29 dB gain — https://cinemaconfig.com/reference/gain-staging
- The site owner's own design documents contained a "+14.26 dBu = 1.4 Vrms" error (1.4 V ≈ +5.1 dBu) that survived until a full review — the unit-conversion failure this tool is built to make impossible.

Existing solutions fail because Sengpielaudio-class converters convert one hop between dBu/dBV/Vrms/dBFS and conclude nothing; the user still chains 4–5 conversions by hand and must know what to conclude. Sengpiel itself notes there is no decibel-to-dBFS converter without a stated converter calibration.

## What the tool does

Takes up to five stages — source maximum output, DSP/digital attenuation typically used, optional preamp (gain + maximum output), power amp (any two of sensitivity / gain / rated power + load), and an optional speaker tail — and produces:

1. A chain table (plus a flow strip) showing every stage in Vrms, dBu and dBV, at full scale and at programme nominal, with the limit at each interface and the headroom at full scale.
2. A **first-clip verdict**: which interface clips first, and the source level (in dBFS relative to full scale, and as an absolute source output) at which it does.
3. A **hiss-risk verdict**: excess gain in dB, with LOW / MODERATE / HIGH bands, or a shortfall verdict (percentage of rated power reachable) when there is no excess.
4. **Prescriptive answers** where the numbers support them — e.g. the source maximum output that would make the amp reach full power exactly at full scale, with the switchable-step advice ("choose the step at or just below…").
5. An optional **maximum-SPL-at-seat estimate** from the speaker tail, at full power and at programme nominal.

## Inputs, outputs, and the logic

Formulas, exactly as implemented (reference constant 0.7746 Vrms):

- dBu = 20·log₁₀(Vrms / 0.7746); dBV = 20·log₁₀(Vrms / 1.0); Vrms = 0.7746 · 10^(dBu/20)
- Stage gain (dB) = 20·log₁₀(Vout / Vin); levels propagate in dBu through the chain: source max → minus DSP attenuation → plus preamp gain (if enabled) → amp input → plus amp gain → amp output.
- Full-power output voltage V_full = √(P · R). Sensitivity from gain & power: sensitivity = √(P · R) / 10^(G/20). Gain from sensitivity & power: G = 20·log₁₀(V_full / sensitivity). Power from gain & sensitivity: P = (sensitivity · 10^(G/20))² / R.
- The amp stage accepts any two of {sensitivity, gain, rated watts + load} and derives the third. Sensitivity entered directly is treated as published. Sensitivity derived from gain + rated power is flagged **ESTIMATE** everywhere it appears. With fewer than two, the tool shows a missing-input notice, stops the table at the amp input, and withholds the verdicts.
- **First clip:** for each downstream limit (preamp maximum output; amp sensitivity at the amp input), the tool computes the source offset s at which that limit is reached: s = limit (dBu) − level at that interface at full scale (dBu). The smallest s is the first clip. If the smallest s ≥ 0, the verdict states that no downstream stage clips at or below full scale and names the headroom above full scale instead.
- **Excess gain (hiss risk):** E = amp-input level at full scale (dBu, chain as set, including the user's typical DSP attenuation and preamp gain) − sensitivity (dBu). Bands, stated on the page as this tool's rule of thumb: E ≤ 0 no excess (a shortfall verdict is given instead when E < −0.05); 0 < E ≤ 3 LOW; 3 < E ≤ 10 MODERATE; E > 10 HIGH.
- **Prescription:** ideal source maximum = sensitivity · 10^((DSP attenuation − preamp gain)/20) — the source level that reaches full power exactly at full scale through the chain as set. A separate preamp prescription fires when the preamp is the binding limit, giving the maximum usable preamp gain for the entered source/DSP settings.
- **Speaker tail:** a sensitivity quoted at 2.83 V is converted to the 1 W basis as sens_1W = sens_2.83V − 10·log₁₀(8.0089 / R_speaker) (2.83 V is 1 W only into 8 Ω; into 4 Ω the correction is −3.01 dB). Max SPL at seat = sens_1W + 10·log₁₀(P_rated) − 20·log₁₀(distance m). Nominal SPL uses the actual amp output voltage at programme nominal (capped at full-power voltage), not a blanket subtraction — an early version of this build double-counted attenuation in overdriven chains and was caught in self-test (83.5 dB shown vs. 89.5 dB correct for the worked example) and fixed.
- **Nominal convention (stated on screen, in a notice above the results):** full scale = source maximum rated output (0 dBFS for a digital source); programme nominal = full scale − 14 dB by default, selectable −12 / −14 / −18 / −20 dB. The nominal selector moves only the nominal column and the nominal SPL. First-clip and excess-gain verdicts are referenced to full scale by design, and the page says so.
- **dBFS rule (hard):** a source entered as "dBFS only — no calibration published" produces a missing-input refusal and no analogue numbers. The "0 dBFS = +X dBu" mode converts only via the user-supplied calibration point X.

Self-test anchors, run against the built page's own script (Node, DOM stub), 2026-12-27:

- 2 Vrms → +8.24 dBu ✓; 1.4 Vrms → +5.14 dBu ✓ (the tool never produces +14.26 for 1.4 V); 1 Vrms → +2.2185 dBu, displayed +2.22 dBu at two decimals. Note: the build brief quoted +2.21 dBu for 1 Vrms; with the brief's own stated reference of 0.7746 Vrms the exact figure is +2.2185, which rounds to +2.22 (+2.21 is the value obtained with a 0.775 V reference or by truncation). The tool uses the stated 0.7746 constant consistently rather than bending one conversion; the difference is 0.01 dB.
- 100 W into 8 Ω with 29 dB gain → V_full = √800 = 28.28 Vrms; derived sensitivity = 28.28 / 10^(29/20) = 1.004 Vrms ≈ 1.00 Vrms ✓, flagged ESTIMATE.
- Worked example (2 Vrms source, 1 Vrms sensitivity, 100 W/8 Ω, no preamp, no DSP cut): first clip = amp input at −6.02 dBFS; excess gain = 6.02 dB, MODERATE; prescription = set the source to 1.00 Vrms; max SPL at 3 m from an 87 dB/1 W/1 m speaker = 97.5 dB, 89.5 dB at programme nominal ✓.
- 2.83 V trap: 87 dB at 2.83 V / 1 m into 4 Ω → 83.98 dB at 1 W / 1 m ✓.
- dBFS-without-calibration mode: refusal shown, results hidden ✓. Preamp scenario (2 V source, +10 dB preamp, 5 V preamp max, 1 V amp sensitivity): amp input clips first at −16.02 dBFS, preamp output next at −2.04 dB ✓ (hand-checked).

## Data sources and their limits

- **Compiled-in data is constants and reference levels only** — no device database. Preset/reference table (compiled 2026-12-27, stamped on the page): 0 dBu = 0.7746 Vrms; +4 dBu = 1.228 Vrms; −10 dBV = 0.316 Vrms; AVR pre-out presets 1.2 / 1.4 Vrms and common DAC/streamer outputs 1 / 2 Vrms, all from the reference framing at cinemaconfig.com/reference/gain-staging as cited in the research. Every device number in any given run is typed by the user.
- **What was NOT verified:** no specific device's published specs were checked at build time (by design — the tool has no device table); the WiiM Ultra's 1 V / 2 V switchable output and the thread amps' 1 V sensitivity are as reported in the ASR thread as read in research, not re-verified against WiiM's current documentation. The hiss-band thresholds (3 / 10 dB) are this tool's disclosed rule of thumb, not a sourced standard.

## Offline use

The page `tool-gain-staging.html` is the whole tool: all CSS and JavaScript inline, zero external requests (verified by inspection — the only external URLs in the file are ordinary `<a href>` links to the ASR threads, the reference page, and the two GitHub links in the download block; there are no external stylesheets, scripts, fonts, images, or fetches). Download it from the repo (the page's own "Take it offline" block links the raw file) and open it from a local disk with the network off; it behaves identically. Nothing is stored: no localStorage, no cookies — close the page and the numbers are gone.

## Known limitations

- The DSP stage's own input limit and internal boost clipping are not modelled — the inputs for them are not spec-sheet numbers most owners have. A chain showing headroom here can still clip inside a boosting DSP; the page states this.
- Headroom and clip figures are level arithmetic from the numbers entered. A spec-sheet gain can be wrong in the real unit (the Denon case: 28 dB listed, 35.7 dB measured); a sensitivity derived from rated power inherits the maker's test conditions for that power rating. Derived sensitivity is flagged ESTIMATE for exactly this reason.
- Hiss risk is a gain-structure statement, not a noise measurement. Actual hiss at the seat also depends on the amp's own noise floor, speaker sensitivity, and distance.
- SPL is a single-speaker estimate using the standard distance law, with no room gain, no second-speaker summation, and no boundary reinforcement.
- The preamp model is gain + maximum output only; a preamp's maximum *input* level is not an input field, so a preamp that clips at its input before reaching its maximum output is outside the model.
- Programme nominal is a stated convention (default −14 dB below full scale), not a property of any device; other conventions exist and are selectable.

## Version

v1.0 — 2026-12-27
