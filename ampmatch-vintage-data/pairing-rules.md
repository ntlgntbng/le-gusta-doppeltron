# AmpMatch Vintage — Pairing Verdict Rules

How the vintage section turns two dropdown picks (speaker + quantity, amp/receiver)
into a verdict: **Good**, **Bad**, or **Just Plain Wrong** — plus the written
overview explaining why. All math reuses the existing AmpMatch model in
`ampmatch.html` (SPL at ear = sensitivity + 10·log₁₀(power) − 20·log₁₀(distance);
peaks cost 100× the average power, i.e. +20 dB crest factor).

Data inputs come from `amps.json` and `speakers.json` in this folder. Every spec
there carries a source; fields that could not be verified are `null`. Most
entries flagged `"verified": false` carry full figures anyway (the TFM-45,
the Phonic MAX 1500 and the Snell Type E II among them) — the engine runs
verdicts on those figures with a "flagged unverified — treat as provisional"
warning; only entries whose figures could not be verified at all (e.g. the
KLH Model Twenty-Three) hold nulls across the board. **The rules below never invent a number:**
when a needed spec is null, the overview must say the data isn't published
rather than guessing, and the verdict leans on the specs that do exist.

---

## Step 0 — Effective load impedance

| Selection | Effective load seen by the amp |
|---|---|
| 1 pair | Speaker nominal impedance (use published minimum impedance instead, if one exists, for the amp-capability check — amps fail at the minimum, not the nominal) |
| 2 pairs, parallel (A+B on most receivers/amps) | Nominal ÷ 2 (e.g. two 8 Ω pairs = 4 Ω; two 4 Ω pairs = 2 Ω; two pairs of a speaker whose minimum is 3.2 Ω can dip near 1.6 Ω) |
| 2 pairs, series (e.g. Carver MXR-130 A+B, which is factory-wired in series — verified from the Carver service manual schematic, SP-508) | Nominal × 2. Safer for the amp, but the pairs share voltage, so dissimilar pairs won't level-match and each pair gets half the voltage (−6 dB). The overview must state which wiring the chosen amp actually uses if it's a known case (MXR-130 = series); otherwise the engine defaults to parallel. (The engine does not offer series as an alternative for other amps — that advice lives in this document only.) |

Quantity in the app means **pairs**. Two pairs on one stereo amp is the only
multi-pair case; do not model 3+ pairs.

## Step 1 — Can the amp drive the load at all? (the "Wrong" gate)

Compare the effective load (Step 0, using impedance minimum where published)
against the amp's rated minimum load (`min_load_ohms`) and its published
power at that impedance:

- **Effective load < amp's rated minimum load → Just Plain Wrong.**
  Example: two paralleled pairs of 4 Ω speakers (2 Ω, dipping lower) on a
  receiver rated for 6–8 Ω speakers only. The overview must say the amp is
  not rated for the load, protection/shutdown/damage is on the table, and
  suggest series wiring or a second amp.
- **Amp has no published rating at the effective load but is documented as
  stable there** (e.g. big Adcom/Crown/Phase Linear/Krell designs with a
  notes field saying so) → not Wrong, but the overview must flag that the
  maker never rated it there.
- **Amp is rated for the load but with restrictions** (many Japanese
  receivers: "4 Ω OK for one pair only, not A+B") → the catalogue holds
  no A+B restriction field, so the engine implements this as a **warning
  only** on two-pair verdicts (see Correction 7), not as a Bad verdict;
  the restriction is quoted in the overview where the entry records one.
- Tube amps with output taps (in this catalogue: Fisher, Scott and the
  McIntosh MC275 — the Quad II is not a catalogue entry): the engine has
  no tap selection; it assumes the correct tap and emits a callout naming
  the tap the verdict assumes (see Correction 7). A wrong-tap pairing
  therefore cannot be Bad on tap grounds in the engine; on the bench, a
  4 Ω speaker on the 8 Ω tap loses power and gains distortion, and the
  fix is to move the leads to the correct tap.

## Step 2 — Power delivered per pair vs the speaker's power window

Power delivered per channel into the effective load comes from the amp's
rating at that impedance (`watts_4` when the load is 4 Ω, `watts_8` at 8 Ω;
if the amp isn't rated at the load, use the nearest published rating and say
so). With two paralleled pairs, **each pair receives the full channel voltage
but the channel's power is shared** — for the per-pair power check, use
channel power ÷ 2 pairs as the sustained figure per pair (each speaker still
sees full voltage swing, so clipping behaviour follows the channel total).

Compare against the speaker's published window (`power_min_w` …
`power_max_w`):

- **Delivered power > 2× speaker max → over-power warning** (matches the
  existing app: `ampPower > powerHandling × 2` = "watch the volume knob").
  Not automatically Bad — a big amp on a small speaker is fine at sane
  levels — but the overview must carry the warning. It becomes **Bad** if
  the speaker is also fragile by design (Quad ESL-57's input-voltage limit:
  a high-power amp can arc the panels; that pairing is Bad with any amp
  that can swing far beyond ~33 V peak, and Just Plain Wrong with the
  biggest amps if the protection circuit is absent — state it as Bad/Wrong
  per the speaker's special-requirements note).
- **Delivered power < speaker's published minimum → Bad** (the maker itself
  says the speaker needs more; classic case: Magnepan and Thiel minimums).
- **No published window** (many classics never published one) → skip this
  step, rely on Step 3, and say in the overview that the maker never
  published a power rating.

## Step 3 — Headroom / loudness reality check (the AmpMatch math)

Using the existing model at the app's reference settings (3 m listening
distance, target = 105 dB peaks at the seat, i.e. 85 dB average + 20 dB
crest):

- Power needed for 105 dB peaks = 10^((105 − sensitivity + 20·log₁₀(3)) / 10),
  sensitivity from `speakers.json` (1 W/1 m basis; if the published figure
  is 2.83 V/1 m into a 4 Ω speaker, note it flatters the number by ~3 dB and
  adjust or flag it).
- **Amp's delivered power ≥ power needed for peaks → passes headroom.**
- **Amp reaches 85 dB average but not clean 105 dB peaks → Bad for
  high-volume use** ("will play loud, but peaks clip") — this is the
  classic documented failure mode (see Famous Pairings: receivers that
  "ran out of breath" on 901s).
- **Amp can't reach even moderate levels (say 95 dB peaks) → Bad**, and if
  combined with a Step 1 load violation → **Just Plain Wrong**.
- Very sensitive speakers (Klipsch, Cerwin-Vega, big JBL/Altec horns,
  ≥ 98 dB) invert the problem: almost any amp passes headroom, and the
  overview should pivot to noise/hiss and "you will never use the power"
  rather than pretending a 200 W amp is needed. A giant amp on a 105 dB
  Klipschorn is **Good** electrically but the overview should say the
  pairing is about finesse, not watts.

## Step 4 — Special-requirement overrides (checked before the final verdict)

These override or cap the verdict no matter how good Steps 1–3 look.
Implementation note (Dec 27, 2026, aligned to the shipped engine): dedicated
engine code exists for the Bose 901 series handling (item 1), the ESL-57 /
ESL-63 voltage gates (item 3) and the MXR-130 series wiring (Step 0). The
Kappa 9 outcome (item 2) emerges from the generic Step 1 load gate running
on its published impedance minimum — there is no Kappa-specific code. The
Magnepan outcome (item 4) emerges from the Step 3 headroom gate. Item 6
(amplifier stability into capacitive loads) is a warning, never a gate: the
engine does not Bad a pairing on stability grounds.

1. **Bose 901 (any series) — the Active Equalizer is MANDATORY.** The 901
   is not a complete speaker without its dedicated series-matched Active
   EQ in the chain (tape monitor loop or pre-out/main-in). Without it the
   sound is thin and wrong by design. The overview must always state this,
   and must check the amp side too: a receiver/amp **without** a tape loop
   or pre-out/main-in can't host the EQ properly → **Bad** (workaround:
   between source and amp input, at fixed level — mention it). The EQ's
   boost also eats headroom: the Bose 901 I & II service manual (©1998, Specifications p.4) specifies the Active Equalizer at **Maximum Gain: 18 dB @ 35 Hz** — a factory spec point, re-verified Dec 11, 2026 against the manual text after a challenge that the 35 Hz was unsourced; it is sourced, but no surviving EQ in this project has been measured against it (the manual test procedure allows 18 dB Series I / 19 dB Series II, ±3 dB)
   (Bose-published; the ~+14 dB treble figure attributed to Hirsch, 1968
   in earlier notes is unsourced in the owner's files — no Hirsch source
   text is held here, so no gate relies on that treble figure) — roughly a
   63× power multiplier at the lowest notes (10^(18/10) ≈ 63.1), so 1 W of
   35 Hz demand before the EQ becomes ~63 W after it, before any crest
   factor above that 1 W level is counted. Apply this as a headroom tax in
   Step 3 for all 901s: an amp that merely "passes" on paper can still
   clip on bass. Bose's own Series I window is 25 W minimum / 270 W max
   RMS. The ≥ 60 W/ch floor used here is **attributed to Hirsch in the
   owner's earlier notes but unsourced** — no Hirsch source text is held in
   the owner's files (searched Dec 11, 2026), so it is kept only as the
   owner's conservative engine floor against that EQ tax, not presented as
   verified Hirsch period advice or a Bose figure.
2. **Infinity Kappa 9** — published impedance dips to about 0.8 Ω in Extended
   mode. Only genuinely high-current amps pass Step 1; most receivers are
   **Just Plain Wrong** here. The overview must name the dip.
3. **Quad ESL-57** — capacitive load, impedance swings roughly 1.8 Ω–30 Ω+
   across the band, and a hard input-voltage ceiling of 33 V peak. The
   engine's voltage gate (added to this document Dec 27, 2026 — it was
   previously implemented but undocumented): peak swing at or under 33 V
   passes; over 33 V is **Bad**; over **66 V peak — double the ceiling —
   is Just Plain Wrong** outright. That doubling rule alone makes 7 of the
   102 catalogue amps Just Plain Wrong on the ESL-57 at one pair. The
   Quad 303/405 (designed for it, current-limited) and modest tube amps
   are the documented Good answers.
4. **Magnepan (all)** — near-pure 4–5 Ω resistive load, low sensitivity
   (~85–86 dB). Needs real 4 Ω current and watts; most receivers are
   **Bad** on Step 3 headroom even when they survive Step 1.
5. **Polk SDA models** — require the SDA interconnect cable between the
   pair and a **common-ground** amp. Non-common-ground and many bridged/
   dual-mono amps are **Just Plain Wrong** with SDA connected (per Polk's
   own documentation). Overview must state the cable + common-ground rule.
6. **Electrostatics generally (Quad ESL-63, Acoustat-type loads)** —
   capacitive dips at high frequencies; amps known to oscillate into
   capacitive loads get flagged Bad in notes when documented.

## Verdict assembly

- Any Step 1 failure, Step 4 "Wrong" case, or load the amp simply cannot
  survive → **Just Plain Wrong** (red).
- No Wrong trigger, but any Bad trigger (marginal load rating, below
  speaker minimum power, headroom shortfall for 105 dB peaks, EQ-hosting
  problem, documented owner reports of strain) → **Bad** (yellow/orange).
- Passes load, power window, and headroom with margin → **Good** (green),
  with the over-power warning appended when Step 2's 2× rule trips.

The overview text is assembled from the step results in plain language:
load math first (what the amp actually sees), then power vs the speaker's
window, then the headroom sentence with real numbers ("needs ≈X W for
105 dB peaks at 3 m; this amp delivers ≈Y W into that load"), then any
special-requirement callouts, then documented-pairing evidence when it
exists (below).

---

## Famous documented pairings & mismatches

Verified against the owner's research records (Dec 7, 2026 team research,
saved in `~/memory/2026-12-07.md`; each item below was re-checked against
that file before inclusion):

1. **Denon DRA-685 (100 W/ch receiver) — the budget receiver with proof on
   BOTH of the owner's speakers.** Owners document it driving Cerwin-Vega DX-9s
   "without breaking a sweat" and powering Bose 901s "great"; it has the
   tape-monitor/pre-out connections the 901 EQ needs and is rated for 4 Ω
   loads. It is the only sub-$300 receiver with documented success on both
   pairs. → DRA-685 + DX-9 = Good; DRA-685 + 901 = Good (EQ hosted
   properly). (memory/2026-12-07.md, budget-receiver findings)
2. **Adcom GFA-7400 (100 W/ch × 5) on Bose 901s — not enough.** The one
   documented owner report found for the owner's amp concluded the 901s
   "still required more power" at 100 W/ch — the Step 3 headroom failure
   in real life, driven by the EQ's bass boost. → GFA-7400 + 901 = Bad
   (headroom), despite passing load and window checks.
   (memory/2026-12-07.md, own-amps pairing findings)
3. **Marantz 2230 (30 W/ch) on Bose 901s — too small.** Period and owner
   consensus in the research: the 2230 is considered too small for 901s;
   its 30 W sits barely above Bose's 25 W floor and far below the
   ≥ 60 W/ch owner-rules floor (attributed to Hirsch in earlier notes,
   unsourced in the owner's files — see Step 4) once the EQ boost is
   accounted for. The bigger
   Marantz 2270 (70 W) also shows documented strain on 901s — owners
   reported lights dimming / running out of breath when pushed.
   → 2230 + 901 = Bad; 2270 + 901 = Bad at high volume, Good at moderate.
   (memory/2026-12-07.md, warm-amp and pairing findings)
4. **Adcom GFA-5500 on BOTH speakers — the documented all-rounder.** The
   only amp in the research with owner proof on both DX-9s and 901s,
   including running two pairs of DX-9s per channel (a 2 Ω load) — "this
   baby cranks," with the caveat that it runs hot and the owner uses a
   fan. → GFA-5500 + DX-9 (even ×2 pairs) = Good with a heat caveat;
   GFA-5500 + 901 = Good. (memory/2026-12-07.md)
5. **What owners actually run (the reality anchor for Step 3):** across 35
   documented 901 setups, the **median amp is 200 W/ch**; below 100 W
   every owner verdict was qualified. Across 25 documented DX-9 setups,
   the **median is ~325 W/ch into 4 Ω**, two-thirds run ≥ 200 W, and 19
   of 25 use separate power amps, not receivers. The overview for any
   receiver + 901 or receiver + DX-9 pairing should cite these medians
   when the selected amp falls well under them.
   (memory/2026-12-07.md, owner-wattage findings)

**Checked but NOT verified — excluded:** two further anecdotes in
circulation (a Marantz 2250B distorting on DX-9s; a Fisher receiver
blowing a speaker fuse on DX-9s) could not be located in the owner's saved
research files on re-check, so they are deliberately left out of the app
until a source is produced. The app never repeats a pairing story it
cannot point to.

---

## Worked example (the one the owner asked for)

**2 pairs of Bose 901 Series I on a Phonic MAX 1500** (280 W/ch @ 8 Ω,
450 W/ch @ 4 Ω — Phonic MAX 1500 Plus V1.2 manual figures, from the owner's
blueprint files):

- Load: 901s are 8 Ω nominal; two paralleled pairs = **4 Ω**. The MAX 1500
  is rated 450 W/ch into 4 Ω → Step 1 passes cleanly.
- Power per pair: 450 ÷ 2 = **225 W per pair**, against Bose's Series I
  window of 25–270 W → inside the window, near the top. Step 2 passes; no
  2× over-power trip (225 < 540 — the Step 2 test runs on per-pair watts,
  not channel watts).
- Headroom: Bose never published a Series I sensitivity, so Step 3 cannot
  be computed honestly — the overview must say so, then apply the EQ tax
  qualitatively: the mandatory Active EQ's 18 dB maximum gain at 35 Hz (service-manual spec point) means
  bass peaks demand ~63× the midband power, which is exactly what the
  450 W/ch is for. This pairing documents the owner's earlier 901 rig as recorded in the
  bench notes — it is not the current living-room system (consolidated to the DX-9 chain on
  Dec 23, 2026; see the Signal Chains page) — with the documented caveat from his own testing that distortion at
  volume traced to EQ boost eating headroom plus hot gain staging, not
  the amp running out of rating.
- **Verdict: Good** — with the mandatory-EQ callout front and centre, and
  the note that one EQ can feed both pairs via a line-level split into
  two amp channels if he ever separates them.

---

## Corrections, Dec 11, 2026 (site audit — these supersede the text above where they conflict)

1. **Documented pairings are pair-count specific.** The engine's overrides
   previously ignored quantity entirely: two DX-9 pairs in parallel (2 Ω)
   stamped GOOD on the 4 Ω-minimum Denon DRA-685, and two 901 pairs stamped
   GOOD at 50 W per pair, under the 60 W floor, because the documented
   single-pair case outranked every gate. Now a documented GOOD applies only
   at the documented pair count; a documented "not enough power" BAD carries
   to two pairs (each pair gets no more than the documented case); and no
   override crosses a hard load failure except the one case that IS that
   load — the owner-documented GFA-5500 running two DX-9 pairs per channel,
   now labelled owner-documented, not factory-blessed (Adcom published no
   2 Ω rating), fan and all.
2. **901 series are not interchangeable.** Series I/II share Bose's published
   specifications, so the +18 dB / ≈63× spec point and the 60 W owner-rules floor
   (attributed to Hirsch, unsourced — see Step 4) are applied to
   that pair and labelled. The ported Series VI (own 10–450 W window, own EQ;
   its drivers do not fit a Series I cabinet) no longer inherits the Series I
   numbers or the Series I/II documented pairings. It keeps a 60 W per pair
   floor explicitly labelled as extrapolation, because Bose's 10 W
   compatibility floor plus no published sensitivity would otherwise stamp a
   17 W amp GOOD. Every 901 callout now names the series-matched EQ.
3. **ESL-63 is gated at 40 V peak, not 55 V.** Both figures were already in
   `speakers.json`: 40 V peak maximum signal input (Audio, June 1985 — exactly
   Quad's 100 W into 8 Ω) and 55 V peak absolute maximum (Hi-Fi News
   manufacturer specification). The engine gated on the absolute maximum
   alone, and also ran the 105 dB wattage gate on it, which demanded ≈715 W
   into a 40 V speaker and failed every amp. Electrostatics are now judged on
   voltage only, with the protection-shorts-the-output warning printed.
4. **No published minimum load + a load under 4 Ω caps at BAD.** Five amps
   with no published minimum previously stamped GOOD on a 0.8 Ω Kappa 9.
   Kappa 9, one pair, is now 93 JUST PLAIN WRONG and 9 BAD of 102.
5. **Crown PT-3 minimum load is 4 Ω in this catalogue.** Its own entry said
   4–8 Ω stereo, 8–16 Ω bridge-mono, 2–4 Ω parallel-mono, while the field
   carried 2. AmpMatch models stereo. The TFM-45 entry also now carries the
   service-manual trace: no speaker relay, no DC disconnect, no rail fuses.
6. **Sensitivity distance corrections had both signs reversed.** A 3-foot
   figure reads high and corrects down (Magnepan MG-I 82 → ≈81.2 dB); a
   4-foot figure corrects up (Altec Model 14 95 → ≈96.7, Model 19 99 →
   ≈100.7 dB at 1 W/1 m). Unknown-basis sensitivities now carry a provisional
   warning instead of being run silently.
7. **Tube/autoformer taps, A+B restrictions, bridged mono.** The ten amps
   whose entries name output taps now get a callout naming the tap the
   verdict assumes (the page previously claimed this warning existed when it
   did not). Two-pair verdicts warn that the catalogue holds one minimum-load
   figure, not an A+B restriction. Amps with a bridged mode state that the
   stamp is stereo only.
8. **Manual calculator peak SPL.** SPL at full rated power is the peak
   ceiling; the calculator used to add 20 dB on top of it (a hundred times
   the rated power — 129.4 dB on the default faders instead of 109.4 dB).
   It now reports the clean average level under a 20 dB crest.

Still unverified / not modelled, named rather than hidden: several sub-4 Ω
minimum-load fields rest on dynamic or clipping figures rather than
continuous factory ratings (NAD 3020/2200PE/2600 IHF dynamic, XL-600 1 Ω
clipping rating) — the notes say so on each entry,
but the gate treats the field as a rating. Two fields in that class were
corrected on Dec 27, 2026: the Hafler DH-200's minimum load is now 4 Ω
(its 2 Ω figure was a fuse-limited lab excursion, not a rating) and the
Carver TFM-35's is now 4 Ω (its 2 Ω figure came from later TFM-35x
sheets, not the original whose watts the entry carries). The Denon POA-2200 carries a 6 Ω
minimum and a DIN 4 Ω wattage in its notes (no 4 Ω wattage in its fields); the Yamaha CR-2020's 105 W is a 1 kHz figure
against a 100 W full-band rating. Headroom is one speaker at 3 m, no room
gain, no second-speaker addition, and delivered watts at unrated loads use
the nearest published rating per Step 2 — all conservative or stated, none
measured. Amplifier stability into capacitive loads, EQ-loop presence and
common-ground topology remain warnings, not gates.
