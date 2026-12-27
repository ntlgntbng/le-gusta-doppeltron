# SubRight — repo notes

## The problem

A restorer reads a 1970s Japanese part number (2SC458, 2SA726, 2SC1451…) off a board and needs, in order: is it on a replace-on-sight list? What is the community-validated modern substitute? Does the answer change by circuit position? What are the pinout, gain-rank, and current-rating traps? Today that means a 100+ page forum thread, a brand spreadsheet, and two datasheets, reconciled by hand.

Community evidence (all read during the 2026-12-27 research pass, `research-parts-xref.md`):

- AudioKarma's datasheet-selection guide (https://audiokarma.org/forums/index.php?threads/how-to-select-transistor-replacements-using-datasheets-a-guide.757254/) opens *"A lot of people ask how to find a replacement for a transistor"* and concedes *"no matter how complete a cross reference sheet is, it will be very hard to include every part."* It also carries the counterfeit warning the tool reuses: parts on eBay, *"especially from china are counterfeit."*
- The Marantz sub-guide thread (https://audiokarma.org/forums/threads/marantz-transistor-diode-trimmer-sub-guide.926805/) documents why context matters: the canonical 2SC458 sub KSC1845FTA is reported "motorboating" in a Marantz 2270 phono board, where KSC1815 works — and KSC1845's Ic is 50 mA against the original's 100 mA.
- The Speaker Port (https://thespeakerport.com/tech-blog/finding-the-right-replacement-transistor), a commercial repair shop, states it maintains its *own internal* validated list because public sources are insufficient — shops hoarding private lists is direct evidence the public lookup is broken.
- Two sub-cases no lookup returns at all: the 2SA798 dual transistor, which has *"no modern drop-in substitute"* and must be built from a matched KSA992 pair with a BCECB leg puzzle (Wikimedia Commons file page; TubeMaze's Sansui AU-7900 write-up; TimeRider), and the STV-3H/4H bias diodes, replaced by an N×1N4148 series-string *construction recipe* argued over for a decade on EEVblog.
- Existing tools fail in documented ways: alltransistors.com is parametric closeness only (no known-bad flag, no position context, lists other obsolete parts as equivalents); NTE is one-to-many relabels with a documented bad reputation (All About Circuits thread: an NTE answer for a 2SB648 still left *"biasing and thermal runaway issues"*; a ChatGPT-suggested sub in the same thread produced a smoking resistor).

## What the tool does

Single-file lookup (`tool-subright.html`). The user types a part number as marked on the device, optionally picks a circuit position, and gets one card per part containing:

- a verdict banner (REPLACE ON SIGHT / replace only if faulty / no validated sub in the compiled sources / no drop-in — construction recipe),
- ranked community-validated subs with full orderable part numbers including gain suffix (e.g. KSC1845**FTA**),
- a side-by-side Vceo / Ic / Pc table of sub vs original — with *"not in compiled sources — check the manufacturer datasheet"* wherever the compiled research carries no figure,
- a red Ic-downgrade warning wherever a sub's Ic is lower than the original's,
- a position-specific override where the data has one (exactly one at launch: 2SC458 in a Marantz 2270 phono board → KSC1815),
- a pinout comparison (inline SVG, flat-face view) where the compiled sources state a pinout, and an explicit verify-on-the-datasheet instruction where they do not,
- construction recipes where no drop-in exists (2SA798 matched-pair build; STV-3H and STV-4H diode strings),
- a counterfeit/NOS sourcing warning on the records flagged for it,
- the source(s) for every record, printed on the card.

A print stylesheet reduces a lookup to a one-page bench card.

## Inputs, outputs, and the logic

**Inputs:** (1) part number as marked, free text; (2) circuit-position selector: general, phono, tone / line, differential pair, VAS, driver, output, regulator / PSU, relay driver.

**Prefix restoration** (implemented exactly): the input is upper-cased and spaces normalised; a trailing single letter separated by a space is read as the gain rank (`C458 D` → part 2SC458, rank D). Hyphens are removed for matching, then:

- `STV<n>H` → `STV-<n>H` (diode-string records);
- a full `2S[ABCDKJ]…` number passes through unchanged;
- a stripped marking `[ABCDKJ]<digits>` → `2S` + marking (`C458` → `2SC458`, `A726` → `2SA726`, `B648` → `2SB648`, `K…` → `2SK…`, `J…` → `2SJ…`);
- bare digits (`458`) → `2SC` + digits, with the assumption stated on screen, per the research's offline-design note that `2SC458`, `C458`, and `458` all resolve.

**Hard rules, coded in:**

1. **Vceo rule:** `vceoBlocked(orig, sub)` returns true when both Vceo values are known and the sub's is below the original's. A blocked sub is never rendered as a recommendation; it renders as a block notice naming both voltages. (In the launch data no original carries a compiled Vceo, so the rule is armed but does not fire on shipped records — see Limitations.)
2. **Ic rule:** when both Ic values are known and the sub's is lower, a red downgrade warning renders with both numbers, even though the sub is community-validated (the 2SC458 → KSC1845FTA 100 mA → 50 mA case).
3. **No-number rule:** a rating absent from the compiled sources renders as text, never as an invented figure.
4. **No-sub rule:** a part with no validated sub in the compiled sources shows the verdict and the reason, never a parametric guess.

**Position overrides:** each record may carry `overrides[]` entries keyed by position value. Selecting the matching position promotes the override to the top of the card with its own spec table. Launch data contains one: `{part: 2SC458, pos: phono, label: "Marantz 2270 — phono amp board", sub: KSC1815}`.

**Pinouts:** stored as leg-order strings (`ECB`, `BCECB`) and rendered as inline SVG, flat-face view, legs down. Only three pinouts are asserted from the compiled sources: 2SA798 = BCECB, KSA992 = ECB, and the system-level facts (JIS TO-92 = ECB, JEDEC 2N = EBC, Pro Electron BC = CBE) quoted in the install text. All other pinout panels state that the pinout is not in the compiled sources.

## Data sources and their limits

Dataset compiled **2026-12-27** from `research-parts-xref.md` (the build's research file) and only the sources it cites. **Launch coverage: 23 original-part records.** The research report's ambition was ~60 launch parts (of ~400 eventual); the area file's compiled evidence supports 23 records with a verdict, a sub, a recipe, or a documented caution. The other ~37 were not documented in the area file at the record level and were **not** invented to fill the count.

Per-record provenance (as printed on each card):

| Records | Source(s) in the area file |
|---|---|
| 2SC458 | AudioKarma selection guide; Marantz sub-guide thread; The Speaker Port; DC Vintage Restoration |
| 2SC458LG, 2SC871 | DC Vintage Restoration repair-on-sight table |
| 2SA725, 2SA726, 2SA750 | DC Vintage Restoration; IWISTAO (KSA992 suffix/rank detail) |
| 2SC1451 | DC Vintage Restoration; AudioKarma selection guide |
| 2SA798 | Wikimedia Commons file page; TubeMaze AU-7900 write-up; TimeRider |
| 2SA979, 2SC1312, 2SC1313, 2SC1345, 2SA809 | Named in the research (starter list / problem statement / pairing note) with **no sub documented** — records exist to answer honestly |
| 2SC1344, 2SC1000 | Marantz sub-guide thread (single restorer's recorded practice) |
| 2SA706, 2SC1124, 2SC632 | UNC's Workshop bench blog (AudioKarma failure-prone list; TTA004B/TTC004B move; KSA1220 obsolescence) |
| 2SC2240, 2SA970 | IWISTAO (Toshiba discontinuation; Mouser "obsolete, no manufacturer replacement"; gain-rank table) |
| 2SB648 | All About Circuits substitution thread (cautionary record: NTE2520 and 2SA1220A answers both failed in gear) |
| STV-3H, STV-4H | EEVblog STV-3H threads; Electronics-Lab STV-03H thread; Pioneer SPEC-2 restoration blog (1N4007 anti-pattern) |

Counts at launch: **23 records · 1 position override · 3 records carrying construction recipes (2 recipe types: matched-pair build, diode-string build) · 11 records carrying the counterfeit/NOS sourcing flag.**

The counterfeit flag is applied to the replace-on-sight originals, the 2SA798, and the discontinued 2SC2240/2SA970 pair, on the basis of the AudioKarma guide's general warning about obsolete originals sold on eBay. It is a general sourcing warning, **not** a per-part measured fake prevalence — the research is explicit that counterfeit authentication of a specific part is not solvable offline, and the tool does not attempt it.

Ratings actually present in the compiled sources (everything else is null in the data and labelled as such in the UI): KSC1845/KSA992 = 120 V / 50 mA / 500 mW (AudioKarma guide's bench-stock line); 2SC458 Ic = 100 mA and KSC1815 Ic = 150 mA (Marantz thread); gain ranks — 2SC458 B/C/D (Renesas datasheet via the Marantz thread), KSC1815 Y = 120–240, KSC1845 F = 300–600, KSA992 FTA (F) = 300–600 / FATA (FA) = 300–470 (IWISTAO), Toshiba O/Y/GR/BL (IWISTAO).

**What was NOT verified:** no record was re-verified against a live manufacturer datasheet or a distributor active-status check during this build — the research file's build plan called for that pass, and it has not happened yet. Treat every sub as "community-validated per the cited source, compiled 2026-12-27," and check production status before ordering (the KSA1220 record shows how fast a standard sub dies).

## Offline use

Download `tool-subright.html` (the "Take it offline" block on the page links the raw GitHub file) and open it from disk. Everything — dataset, prefix logic, pinout SVGs, print bench card — is inside the one file. There are no external requests of any kind: no fonts, no CDN, no images, no analytics, no fetch. The tool stores nothing: no localStorage, no cookies; a lookup leaves no trace on the machine.

## Known limitations

- **Coverage is 23 records, not 60.** Parts outside the set get an honest "not in the launch dataset" answer with the manual method, never a guess.
- **Most originals have no compiled Vceo/Pc**, so the side-by-side tables are partly "check the datasheet" cells, and the Vceo hard rule — while coded and tested — cannot fire until a future data pass fills in original Vceo values from manufacturer datasheets.
- **One position override only.** The selector is fully implemented; the data behind it is one documented case.
- **Pinouts are asserted for only two parts** (2SA798, KSA992-family subs). Everything else instructs datasheet verification, per the sources.
- **Single-source records exist:** the 2SC1344/2SC1000 subs rest on one restorer's Marantz-thread report; the cards say so.
- **Dataset decay:** substitutes go obsolete (KSA1220 did). The compiled-date stamp is on the page and on every bench card; a stale copy of this file is a stale tool.
- The tool flags documented traps; it cannot certify stability of a sub in a specific unit's circuit.

## Version

v1.0 — 2026-12-27
