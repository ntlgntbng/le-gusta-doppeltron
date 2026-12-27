# SpecLedger — repo notes

## The problem

For one value — a capacitor, a bias current, a fuse, a rail — the manual's parts list, its schematic, a service bulletin, a forum post, a vendor kit doc, and the part actually fitted in the unit disagree. Restorers pick a winner from memory or mix values from two designs. No existing tool lines the claimants up with provenance, computes the unit traps, and records which value governs and why — with "unresolved" as a legitimate, visible end state.

Community evidence (read 2026-12-27, full detail in the research files):

- HiFi Engine's FAQ concedes published data varies and says the library publishes *"a representative figure"* where documents differ — i.e. it flattens conflicts away, deleting the losing claimants and their provenance: https://www.hifiengine.com/faq.shtml
- Allegro Sound's manual guide treats service bulletins as the documents *"explaining why your unit differs from the schematic"* — disagreement between documents is structural, not rare: https://allegrosound.com/manuals.html
- Analog Revivalist's service-manual guide prescribes comparing model suffix, serial range, board numbers and revision markings before measuring, and finding the correct revision rather than forcing the circuit to match the wrong chart — as prose advice, with no tooling: https://analogrevivalist.com/2026/07/29/how-to-read-a-vintage-audio-service-manual-what-the-specs-mean-and-how-to-use-th
- The site owner's own bench records (the primary exhibit in the research): a capacitor position (C622/C623) where parts list vs schematic vs digest disagree and no fitted cap has ever been meter-read; a forum resistor value of 68 Ω against a schematic's 680 Ω (a 10× error caught only by cross-checking); a manual contradicting itself on a fuse (AGC 10 A vs parts-list 250 V 1 A); a vendor kit with a 325 mA vs 350 mA bias conflict; a design document equating "+14.26 dBu" with 1.4 Vrms (1.4 Vrms ≈ +5.14 dBu); and a hand-built 29-item discrepancy register (F-01…F-29) that this tool generalises.

Why existing solutions fail: model pages delete the losing claimants; forum corrections live in post #47 of unrelated threads; spreadsheets hold the table but do no unit math and enforce no governing/superseded/unresolved discipline; vendor kit docs are themselves claimants.

## What the tool does

SpecLedger (`tool-specledger.html`) reconciles **one disputed value at a time**:

1. The user names the unit (make/model, serial, optional board) and the item (designator + quantity type).
2. The user enters 2–6 claims, each with value + unit, source type, source detail, and date.
3. The tool normalises all comparable claims to a common unit, flags traps, and classifies the spread.
4. The user crowns one claim **Governing** with a written reason, or the item stays **UNRESOLVED** in red. Unresolved is a legitimate end state; the tool never auto-resolves, never averages conflicting claims, and never rewrites an item already entered in the register.
5. Items accumulate into a one-page **Discrepancy Register** per unit, exportable as JSON and as Markdown, persisted in localStorage, with JSON import.

A worked example is pre-loaded on first open: a measured claim of 1.4 Vrms against a document claim of +14.26 dBu for the same level, labelled as an example. The computed conversions show they are not the same level (see formulas below), the classification is Genuine conflict, and the item sits UNRESOLVED until the user crowns a claim.

## Inputs, outputs, and the logic

### Inputs

- Unit identity: make/model, serial, board/assembly (free text; serial exists so two near-identical units never merge into one register).
- Item: designator (free text) + quantity type — voltage, resistance, capacitance, current, power, fuse rating, bias, level/dB.
- Claims (2–6): numeric value; unit (dropdown scoped to the quantity, see below); source type — Parts list / Schematic / Service bulletin / ECO / Fitted-part read / Measured / Forum / Vendor kit / Seller / Design document / Other; source detail (free text); date.
- Governing selection (optional) + reason (required if a claim is selected).

### Unit sets and normalisation (exactly as implemented)

| Quantity | Units offered | Normalised to | Conversion |
|---|---|---|---|
| Voltage | V, mV, µV, kV | V | mV ×0.001, µV ×1e-6, kV ×1000 |
| Resistance | Ω, kΩ, MΩ, mΩ | Ω | kΩ ×1000, MΩ ×1e6, mΩ ×0.001 |
| Capacitance | pF, nF, µF, mF, F, V (rating), WVDC (rating) | µF | pF ×1e-6, nF ×0.001, mF ×1000, F ×1e6; rating units do not convert (see T4) |
| Current | A, mA, µA | A | mA ×0.001, µA ×1e-6 |
| Power | W, mW, kW | W | mW ×0.001, kW ×1000 |
| Fuse rating | A, mA, V (rating) | A | mA ×0.001; V entry does not convert (see T5) |
| Bias | mA, A, µA (current family); mV, V (voltage family) | mA and mV, separately | current: A ×1000, µA ×0.001 → mA; voltage: V ×1000 → mV. Families are never converted into each other (see T9) |
| Level / dB | Vrms, mVrms, dBu, dBV | Vrms (dBu and dBV also computed and displayed) | see formulas below |

Level formulas (computed, never typed):

- `dBu = 20 · log10(Vrms / 0.7746)` and `Vrms = 0.7746 · 10^(dBu / 20)` — 0 dBu = 0.7746 Vrms.
- `dBV = 20 · log10(Vrms / 1.000)` and `Vrms = 10^(dBV / 20)` — 0 dBV = 1.000 Vrms.
- mVrms ÷ 1000 = Vrms.
- dBm is deliberately **not** offered: it is a power unit (0 dBm = 1 mW) and equals 0.7746 Vrms only into 600 Ω.

Verification anchors (recomputed at build time, 2026-12-27): 1.4 Vrms = **+5.14 dBu**; +14.26 dBu = **4.00 Vrms**; 0.3162 Vrms = **−10.00 dBV = −7.78 dBu**; −10 dBV = 0.3162 Vrms; +4 dBu = 1.228 Vrms. All pass in the shipped code.

### Trap rules (the compiled-in library, T1–T9)

Stamp shown on the page: *"Compiled 2026-12-27 from standard references."*

- **T1 — SI prefix steps (1000×):** V/mV/µV, A/mA/µA, Ω/kΩ/MΩ, W/mW step by 1000×. Handled by normalisation; the converted column is displayed side by side.
- **T2 — Capacitance prefix steps (1000× per step):** pF → nF → µF → mF → F. If raw values differ by a power of ten but normalised values agree (within 1%), the flag reads "Unit trap, resolved by normalisation."
- **T3 — Power-of-ten value-class errors:** for every pair of comparable claims, if the normalised ratio is within ±3% of 10^k (k ≥ 1) — e.g. 68 Ω vs 680 Ω — the pair is flagged as a suspected dropped/added digit or value-class slip. The tool never averages the pair.
- **T4 — Capacitor rating-vs-value:** a capacitor carries a value (µF) and a voltage rating (V / WVDC); the rating is a limit, not a value. Capacitance (and fuse) items accept a "V (rating)" / "WVDC (rating)" unit so the claim can be recorded as made; any such claim classifies the item **Rating-vs-value confusion** and is excluded from the value spread. The reverse case is named in the library text: a filter cap's 125 V rating is not a 125 V rail.
- **T5 — Fuse rating-vs-value and acting speed:** a fuse carries a current rating (A) and a voltage rating (V); a V entry is flagged as a rating. Acting speed is scanned from the source-detail text: slow keywords (`slow`, `slo-blo`, `time-delay`, `MDL`, `MDG`) vs fast keywords (`fast`, `quick-acting`, `AGC`, `FFC`, `GMA`). If both speeds appear, a speed-conflict flag is raised and the classification cannot be Agree or Rounding.
- **T6 — dBu/dBV references:** 0 dBu = 0.7746 Vrms; 0 dBV = 1.000 Vrms; the references differ by 2.21 dB. Level claims in different units generate an explicit "conversion applied" flag showing each claim in Vrms and dBu.
- **T7 — Recognisable reference levels:** consumer −10 dBV = 0.3162 Vrms = −7.78 dBu; pro +4 dBu = 1.228 Vrms = +1.78 dBV. Printed in the library so a claim can be recognised as a standard level or as neither.
- **T8 — dBm exclusion:** see above.
- **T9 — Bias families:** bias stated as current (mA) and as voltage across a resistor (mV) are normalised separately and flagged not directly comparable; conversion would require the resistor value (I = V / R), which the tool does not assume. Mixed-family items classify as "Cannot classify yet — mixed bias units."

### Classification (exactly as implemented)

Spread = (largest ÷ smallest) across the comparable claims in the main comparable group, all normalised. Bands — **SpecLedger's stated convention, printed on the page; not an industry standard**:

- Spread ≤ 1.01× → **Agree**
- Spread ≤ 1.10× → **Rounding**
- Spread > 1.10× → **Genuine conflict**
- Any rating-unit claim → **Rating-vs-value confusion** (overrides the bands)
- Fuse acting-speed conflict → overrides Agree/Rounding to **Genuine conflict**
- Fewer than two comparable claims, non-positive values that defeat a ratio, or mixed bias families → **Cannot classify yet** (stated, not guessed)

### Governing / unresolved discipline

- Default state is UNRESOLVED, displayed in red, in the tool and in the register.
- Crowning a claim requires a written reason before the item can be added to the register; the tool blocks the add and says why.
- An item can be registered as UNRESOLVED with no reason — that is the C622/C623 pattern: the register records the conflict honestly until a fitted-part read or a measurement settles it.
- Register entries are snapshots. Editing the draft afterwards does not alter entered items; an entered item is changed by removing and re-entering it. Register IDs (SL-01, SL-02, …) are allocated as max-existing + 1 so removals never cause a duplicate ID.

### Outputs

- Normalised comparison table (claim as entered, source, normalised value, computed dBu/dBV for level claims).
- Classification banner + trap-flag list.
- Discrepancy Register table: ID, item + unit, quantity, claimants (with normalised values), classification, governing value + claim or UNRESOLVED, reason.
- Exports: JSON (`specledger-register.json`, with tool name, version, export date, and full item records including flags) and Markdown (`specledger-register.md`, one section per item with a claims table). JSON import restores a register.

## Data sources and their limits

- **No model database, no fetched data.** All claimants are user-supplied; that is why the tool works for obscure gear and why it cannot catch a claim typed with the wrong source.
- **Compiled-in data is only the conversion/trap library (T1–T9)**, compiled 2026-12-27 from standard references: SI prefix definitions, the dBu (0.7746 Vrms) and dBV (1.000 Vrms) voltage references, and fuse acting-speed conventions (AGC-class fast-acting vs MDL-class slow-blow). These are textbook-stable. No device specs, prices, or per-model values are compiled in — none were needed and none were invented.
- **Worked-example provenance:** the "+14.26 dBu = 1.4 Vrms" error pattern is real (caught in review of a design document in the site owner's bench records, per the 2026-12-27 research). The two claims as loaded in the tool are an illustrative reconstruction and are labelled "example" in the unit name, the designator, and both source details. What was NOT done: presenting the reconstruction's source types/dates as the original document's actual provenance.
- **Community sources** for the problem statement are the three links in "The problem" above, read during the 2026-12-27 research pass. The HiFi Engine and Allegro Sound characterisations are quoted from that research; the Analog Revivalist article is a single-author guide, useful as evidence of the prose workaround, not as community consensus.

## Offline use

- Download `tool-specledger.html` from the repo (the page's "Take it offline" block links the GitHub raw URL) and open it from disk. The file is the whole tool: markup, styles, trap library, and logic in one file, with **zero external requests** — no fonts, no CDN, no images, no analytics, no fetch. Verified at build time by scanning the file (no `src=`, `<link>`, `url()`, `fetch`, or `http://` resource references; the only `https://` strings are anchor links a reader may choose to click) and by a headless-browser load in which the only network request was the file itself.
- Everything works offline, including exports (generated as local file downloads) and import.
- Storage behaviour: the draft and register persist in the browser's localStorage under the key `specledger-v1`, on that machine and browser only. localStorage is per-origin: the copy saved from the website and a copy saved from a local file are separate stores. Export JSON to move a register between them, and export before clearing browser data — browser storage is not an archive.

## Known limitations

- Trap detection is arithmetic, not mind-reading. A power-of-ten flag means the spread matches the *shape* of a digit/unit error; it does not prove which claim carries the error. That judgement stays with the user and is recorded as theirs.
- The classification bands (1.01× / 1.10×) are this tool's stated convention. Under them, a 325 mA vs 350 mA pair (1.077×) classifies as Rounding; a user who knows the two figures come from different measurement legs should crown neither and register the item unresolved with that reason. The bands are printed on the page so they can be argued with.
- Fuse acting-speed detection only sees keywords written in the source-detail field. A speed nobody typed is a speed the tool cannot know.
- Bias claims in mixed families, and any item with fewer than two comparable claims, cannot be classified — the tool says so instead of forcing a verdict.
- Negative or zero values defeat ratio-based spread; such items classify as "Cannot classify yet."
- Nothing in a register entry certifies a unit, part, or value as safe or correct. The tool reconciles documents; it does not clear hardware, and its safety note states the discharge-and-verify rule for any claim that came from measuring inside a unit.

## Version

v1.0 — 2026-12-27
