# Seat & Speaker Placement Decider — repo notes

## The problem

"Why does one bass note boom and the next disappear, and where do I actually put the speakers, sub, and chair?" Three separate phenomena hit the same 40–200 Hz band — axial room modes, speaker-boundary interference (SBIR), and the seat sitting in a modal null — and no free tool shows them together, so users fix one and walk into another.

Community evidence (all read during the Dec 27, 2026 research pass; see `~/workspace/site-build/tools-dec27/research-room-setup.md`):

- Audioholics thread "need help!! extreme bass!!" — a user with a 16×16 ft room and dual subs is pointed at amroc, then replies he has "no idea how to punch in my room dimensions with a hallway, an open room to the right and vaulted ceilings"; a responder notes calculators are "generally limited to unrealistic [rectangular rooms]." The same thread shows the square-room coincident-mode problem and a seat against the back wall. https://forums.audioholics.com/forums/threads/need-help-extreme-bass.117472/
- Fractal Audio forum — "Amroc is a good tool to understand room modes… it does not account for SBIR, which can have a significant impact. REW has a similar mode calculator, but it also allows you to place your speakers and the listening position" — the two halves live in two different tools. https://forum.fractalaudio.com/threads/massive-volume-build-up-at-130-hz-c3-note-not-a-room-mode.205812/
- Audiogon SBIR thread (active at research time) — posters trade the rule "1,130 divided by four times the distance" for the SBIR dip, alongside conflicting folk advice: "place speakers five feet from the wall and you've eliminated it" vs. the correction that at 5 ft the dip just moves to ~55 Hz. https://forum.audiogon.com/discussions/the-distance-from-your-speakers-to-the-front-wall-puts-a-hole-in-your-b
- Audio Science Review, REW sub-alignment thread — REW's Room Simulator exists but sits inside REW's steep learning curve, and "doesn't account for the subwoofers having different filters… group delay." https://www.audiosciencereview.com/forum/index.php?threads/help-with-2-sub-alignment-using-rew-and-avr-distances-for-delay.68356/
- Mode-calculator explainers state the seat rule users must apply by hand: "the first length mode has a pressure null exactly halfway along the room… Around 38% of the room length from the front or back wall is a common starting point." https://audiotestpro.com/room-mode-calculator
- amroc's own pro documentation sends non-rectangular rooms to paid, server-side finite-element modelling — the honest boundary this tool labels instead of blurring. https://amcoustics.com/tools/amroc-pro/doc
- Harman / Todd Welti multi-sub layouts exist only as papers and summaries (wall midpoints, front-wall quarter points) that users must convert to their own room's tape-measure numbers. Summary read: https://www.htpartpicker.com/guides/subwoofer-placement

Why existing solutions fail: amroc does mode frequencies for rectangular rooms — no SBIR, no seat decision, no placement output. REW Room Sim places speakers/listener but inside REW's learning curve and without per-sub filter/delay modelling. Standalone SBIR calculators know nothing about the room's modes. Welti layouts are prose fractions, not your room's coordinates.

## What the tool does

One self-contained page (`tool-placement.html`) that takes a room, a stereo pair, a seat, and a sub count, and returns decisions:

1. A to-scale top-down SVG room plan (front wall at top, labelled) showing the speaker pair, the seat, and the subs, with dimension callouts for the seat distance and speaker distance from the front wall, plus dashed guide lines at 38%, 50% (the mode-1 null line), and 62% of the length.
2. Axial mode frequencies on all three axes up to 200 Hz, with coincident modes (different axes within 5 Hz) flagged as boom risks.
3. A seat verdict: relative pressure at the seat for every length mode, charted, with the worst null or rear-wall pile-up named in plain language and the 38%/62% positions given as tape-measure distances with their own computed pressures for comparison.
4. SBIR first-null frequencies for the front-wall and side-wall speaker distances, sorted into the same frequency table as the modes (the overlay is the point), with warnings when a null coincides with a mode (within 5 Hz) or lands in the 60–120 Hz punch band, and the two sane placement zones computed for the user's room.
5. For 2 and 4 subs: Welti layouts drawn to scale in the user's room (2 subs: opposite wall midpoints, front-wall quarter points; 4 subs: four wall midpoints, four corners, front+rear quarter points), each with a per-sub coordinate table (distance from left wall and from front wall, in decimal and — in feet mode — feet/inches) and a per-mode-order excitation table per axis.
6. A ranked "try these 3 moves first" list generated from the actual overlaps found in the user's numbers — seat null/peak, SBIR-mode collisions, SBIR punch-band hits, coincident-mode groups, sub layout placement — scored and sorted, respecting the seat-mobility constraint. Not generic tips: every move carries the user's own frequencies and distances.
7. An approximation banner: selecting an open-plan/L-shaped or vaulted/non-parallel room shape displays a persistent "APPROXIMATION — FIRST GUESS ONLY" alert above the form, and a limits note is visible on the page at all times.

The page loads pre-filled with the worked example: the 16×16×8 ft dual-sub room from the Audioholics thread (speakers 2.5 ft off the front wall, 3 ft off the side walls, seat 14.5 ft from the front wall, seat movable ±4 ft).

## Inputs, outputs, and the logic

### Inputs

- Units: feet or metres (toggle converts every field; 1 ft = 0.3048 m exactly).
- Room shape: rectangular/closed, open-plan or L-shaped, vaulted or non-parallel (drives the approximation banner only — the math is always the rectangle).
- Room length L (front wall to rear wall), width W, height H. All in the selected unit.
- Speaker distance from the front wall (front wall to front baffle) and from the nearest side wall (side wall to speaker centre line). The pair is assumed symmetric: right speaker mirrors the left.
- Seat distance from the FRONT wall (front wall to the listener's ears) — defined this way in the label, the hint, the plan, and every output. Distance from the rear wall is reported as L − seat. The seat is assumed centred left-to-right.
- Sub count: 0, 1, 2, or 4.
- Seat mobility: fixed, or movable ± a stated distance. The ranked moves and the seat-position search respect this limit.

Validation: all dimensions must be positive; speaker front distance < L; speaker side distance < W/2 (past that the pair crosses the centre line); seat distance strictly inside the room. Invalid input shows an inline error and clears stale results.

### Constants

- Speed of sound: c = 1125 ft/s in feet mode, 343 m/s in metres mode. The constant in use is printed on the page under the unit selector and in the results. (343 m/s = 1125.3 ft/s; the 0.03% difference between the two rounded constants is far below the precision of any tape measure and is disclosed here and in the tool's data section.)

### Formulas (exactly as implemented)

- Axial mode frequency, per axis, order n = 1, 2, 3… while f ≤ 200 Hz:
  `f = n · c / (2 · d)` where d is the room dimension on that axis.
- Coincident modes: two modes on different axes with `|f₁ − f₂| ≤ 5 Hz` share a coincidence group and are flagged. Groups are built by pairwise comparison over the sorted mode list.
- Relative pressure at the seat for a mode of order n on an axis:
  `p ∝ cos(nπx / d)` where x is the seat's distance along that axis. Length axis: x = seat distance from the front wall. Width axis: x = W/2 (centred-seat assumption). Height axis: not computed (ear height is not an input) — the table shows "— (ear height not modelled)".
  Classification used in the UI: |p| < 0.30 = null region; 0.30–0.85 = workable; |p| > 0.85 = near peak.
- SBIR first null for a speaker at distance d from a wall:
  `f = c / (4 · d)`, computed for the front wall (speaker front distance) and the side wall (speaker side distance). A null is flagged "on a mode" if it is within 5 Hz of any axial mode, and flagged for the punch band if 60 Hz ≤ f ≤ 120 Hz.
- Sane SBIR placement zones, computed live: close-in distance = c/(4·200) (null at or above 200 Hz); far-out distances = c/(4·60) (null at 60 Hz) and c/(4·80) (null at 80 Hz, the typical crossover handoff). In the per-move text the suggested concrete distances are 0.85 × the close-in threshold (null ≈ 235 Hz) and 1.05 × the 60 Hz distance (null ≈ 57 Hz), and far-out feasibility is checked against the room (front: far distance < 0.6·L; side: far distance < W/2).
- Seat-position search: a penalty score over length modes 1–3,
  `penalty(x) = Σₙ [ 3·max(0, 0.30 − |pₙ(x)|) + 2·max(0, |pₙ(x)| − 0.85) ]`,
  evaluated at the current seat fraction, at 0.38 and 0.62 (if reachable), and at the mobility bounds. The lowest-penalty reachable position wins, and only becomes the recommended move if it beats the current penalty by more than 0.02. The move text prints before/after relative pressures for modes 1–3 so the reader can check the trade.
- Welti layout coordinates are pure fractions of W and L:
  - 2 subs, Layout A (opposite midpoints): (W/2, 0) and (W/2, L) — coordinates given as (from left wall, from front wall).
  - 2 subs, Layout B (front-wall quarters): (W/4, 0) and (3W/4, 0).
  - 4 subs, Layout A (four wall midpoints): (W/2, 0), (W/2, L), (0, L/2), (W, L/2).
  - 4 subs, Layout B (four corners): (0, 0), (W, 0), (0, L), (W, L).
  - 4 subs, Layout C (front + rear quarters): (W/4, 0), (3W/4, 0), (W/4, L), (3W/4, L).
- Layout excitation (the "which modes does it cancel" table) is computed, not quoted: for mode order n on an axis, with sub positions at fractions fᵢ along that axis,
  `E = | Σᵢ cos(nπ fᵢ) | / N` (equal level, in phase). E ≤ 0.25 is reported as "Suppressed / CANCELLED", 0.25 < E < 0.75 as "Partial", E ≥ 0.75 as "Fully driven". Orders 1–4 are shown per axis, up to the 200 Hz cap.
- Ranked moves: candidate findings are scored (seat null/peak with an improving reachable position: 100; SBIR null on a mode: 92 front / 90 side; SBIR null in punch band: 78 front / 74 side; coincident-mode group: 70 if three modes, 62 if two; Welti layout placement for 2/4 subs: 52; fixed-seat-in-null advisory: 58; single-sub midpoint suggestion: 46; no-sub note: 40), sorted descending, top 3 shown. If no finding fires, the tool says so plainly.

### Outputs

Rendered results (rebuilt on every calculation): plan SVG, seat/SBIR/mode verdict cards, seat-pressure bar chart for length modes, combined mode + SBIR table, Welti section (layouts, coordinates, excitation tables) or single-sub/no-sub guidance, and the ranked moves card. Print stylesheet hides the site chrome; the plan and results print with measurements.

## Data sources and their limits

There is no dataset. Nothing is compiled in, fetched, or looked up: every number is computed from the user's inputs with the textbook formulas above. The formulas and the placement frameworks come from the sources cited in "The problem":

- Axial mode formula and the cos(nπx/L) seat-pressure model: standard room-acoustics textbook math, as used by the mode calculators cited in the research (amroc; audiotestpro explainer).
- SBIR first-null formula f = c/(4d): the rule traded in the Audiogon thread ("1,130 divided by four times the distance in feet" — the same formula with c = 1130 ft/s; this tool uses 1125 ft/s and says so).
- Welti layout fractions: Harman multi-sub research (Todd Welti), via the placement summaries cited above. The per-layout cancellation claims in the tool are NOT quoted from the papers — they are recomputed from the cos-sum model for the user's room, so they stand or fall with the model, and the model is stated.
- The 38% seat guide: the common starting point from the mode-calculator literature (audiotestpro, cited above). The tool presents it as a guide and prints the actual computed pressures at 38% next to the user's, because the rule is a null-avoidance compromise, not a pressure maximum (at 38% of length, mode-1 relative pressure is |cos(0.38π)| = 0.37 — mid-range, clear of both the 50% null and the wall peak; modes 2 and 3 sit at 0.73 and 0.90 there).

What was NOT verified: no in-room measurement was compared against this tool's predictions during the build. The formulas are textbook, but real rooms depart from them (see Known limitations). The worked example's numbers were verified arithmetically at build time (see the self-test anchors in the build report): 16 ft → 35.2 Hz / 70.3 Hz axial modes; 5 ft SBIR → 56.25 Hz; seat at 50% → mode-1 pressure 0.00, mode-2 pressure 1.00.

## Offline use

Download `tool-placement.html` from the repo (the "Take it offline" block on the page links the raw file) and open it in any browser. Everything — CSS, JS, the SVG plan generation — is inline in the single file. The page makes zero external requests: no fonts, no CDN, no images, no analytics, no fetch. It works from `file://` with the network off, identically to the hosted page. The tool stores nothing: no localStorage, no cookies; inputs live only in the form fields for the session, and reloading restores the worked example defaults. Printing works offline from the browser's print command or the on-page button.

## Known limitations

- Rectangular rooms with rigid walls are assumed throughout. Open-plan, L-shaped, and vaulted rooms get the approximation banner, but the numbers are still the rectangle's numbers — a first guess, not a prediction. This is the same boundary amroc's pro documentation acknowledges by sending such rooms to finite-element modelling.
- Axial modes only. Tangential and oblique modes exist, carry less energy, and are not listed. The list stops at 200 Hz, above which modal behaviour gives way to ray behaviour.
- Seat assumed centred left-to-right; stereo pair assumed symmetric. An off-centre seat changes width-mode pressures (the width figures use x = W/2).
- Ear height is not an input, so height modes carry no seat-pressure figure.
- SBIR is the single-bounce first-null model for the front and nearest side walls only. Floor, ceiling, and rear-wall interference are real and are not modelled; higher-order SBIR nulls (3f, 5f…) are not listed.
- Welti excitation sums assume identical subs at equal level, in phase, with no per-sub delay or filtering differences — the same caveat raised about REW's simulator in the ASR thread.
- The punch band (60–120 Hz), the 5 Hz coincidence window, and the pressure classification thresholds (0.30 / 0.85) are stated conventions of this tool, printed wherever they are used — not physical constants.
- Predictions, not measurements. A microphone and REW remain the arbiter; this tool's job is the starting placement and the three classic unforced errors (seat in a null, seat against the rear wall, SBIR null parked on a mode).

## Version

v1.0 — 2026-12-27
