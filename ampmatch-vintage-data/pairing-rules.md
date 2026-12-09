# AmpMatch Vintage — Pairing Verdict Rules

How the vintage section turns two dropdown picks (speaker + quantity, amp/receiver)
into a verdict: **Good**, **Bad**, or **Just Plain Wrong** — plus the written
overview explaining why. All math reuses the existing AmpMatch model in
`ampmatch.html` (SPL at ear = sensitivity + 10·log₁₀(power) − 20·log₁₀(distance);
peaks cost 100× the average power, i.e. +20 dB crest factor).

Data inputs come from `amps.json` and `speakers.json` in this folder. Every spec
there carries a source; fields that could not be verified are `null` and the
entry is flagged `"verified": false`. **The rules below never invent a number:**
when a needed spec is null, the overview must say the data isn't published
rather than guessing, and the verdict leans on the specs that do exist.

---

## Step 0 — Effective load impedance

| Selection | Effective load seen by the amp |
|---|---|
| 1 pair | Speaker nominal impedance (use published minimum impedance instead, if one exists, for the amp-capability check — amps fail at the minimum, not the nominal) |
| 2 pairs, parallel (A+B on most receivers/amps) | Nominal ÷ 2 (e.g. two 8 Ω pairs = 4 Ω; two 4 Ω pairs = 2 Ω; two pairs of a speaker whose minimum is 3.2 Ω can dip near 1.6 Ω) |
| 2 pairs, series (e.g. Carver MXR-130 A+B, which is factory-wired in series — verified from the Carver service manual schematic, SP-508) | Nominal × 2. Safer for the amp, but the pairs share voltage, so dissimilar pairs won't level-match and each pair gets half the voltage (−6 dB). The overview must state which wiring the chosen amp actually uses if it's a known case (MXR-130 = series); otherwise default to parallel and mention series as the safer alternative. |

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
  receivers: "4 Ω OK for one pair only, not A+B") → **Bad** when the
  selection violates the restriction, with the restriction quoted in the
  overview.
- Tube amps with output taps (Fisher, Scott, Quad II, McIntosh MC275): match
  the tap to the load; a 4 Ω speaker on the 8 Ω tap is **Bad** (lost power,
  higher distortion), not Wrong, and the overview tells the user to move the
  leads to the correct tap.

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

These override or cap the verdict no matter how good Steps 1–3 look:

1. **Bose 901 (any series) — the Active Equalizer is MANDATORY.** The 901
   is not a complete speaker without its dedicated series-matched Active
   EQ in the chain (tape monitor loop or pre-out/main-in). Without it the
   sound is thin and wrong by design. The overview must always state this,
   and must check the amp side too: a receiver/amp **without** a tape loop
   or pre-out/main-in can't host the EQ properly → **Bad** (workaround:
   between source and amp input, at fixed level — mention it). The EQ's
   boost also eats headroom: Series I EQ applies **+18 dB at 35 Hz**
   (Bose-published; ~+14 dB treble measured by Hirsch, 1968) — roughly a
   63× power multiplier at the lowest notes, so ~1 W of midband average
   can demand ~100 W on a bass peak. Apply this as a headroom tax in
   Step 3 for all 901s: an amp that merely "passes" on paper can still
   clip on bass. Bose's own Series I window is 25 W minimum / 270 W max
   RMS; Hirsch's period advice was ≥ 60 W/ch if volume is ever turned up.
2. **Infinity Kappa 9** — published impedance dips near 1 Ω in Extended
   mode. Only genuinely high-current amps pass Step 1; most receivers are
   **Just Plain Wrong** here. The overview must name the dip.
3. **Quad ESL-57** — capacitive load, impedance swings roughly 1.8 Ω–30 Ω+
   across the band, and a hard input-voltage ceiling. Big high-voltage
   solid-state amps are **Bad/Wrong**; the Quad 303/405 (designed for it,
   current-limited) and modest tube amps are the documented Good answers.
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
   its 30 W sits barely above Bose's 25 W floor and far below Hirsch's
   ≥ 60 W/ch guidance once the EQ boost is accounted for. The bigger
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
  2× over-power trip (450 < 540).
- Headroom: Bose never published a Series I sensitivity, so Step 3 cannot
  be computed honestly — the overview must say so, then apply the EQ tax
  qualitatively: the mandatory Active EQ's +18 dB boost at 35 Hz means
  bass peaks demand ~63× the midband power, which is exactly what the
  450 W/ch is for. This is the owner's actual living-room rig and it works —
  with the documented caveat from his own testing that distortion at
  volume traced to EQ boost eating headroom plus hot gain staging, not
  the amp running out of rating.
- **Verdict: Good** — with the mandatory-EQ callout front and centre, and
  the note that one EQ can feed both pairs via a line-level split into
  two amp channels if he ever separates them.
