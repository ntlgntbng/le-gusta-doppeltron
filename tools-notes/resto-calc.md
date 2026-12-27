# Restoration Decision Calculator — repo notes

## The problem

A buyer finds a working (or dead) receiver, gets a restoration quote, and cannot tell whether buy-working-and-service, buy-already-restored, enjoy-unrestored, or walk away is the money-smart move. The same structure repeats for owners deciding whether to service before selling. The documented trap: the median restored premium is smaller than a typical shop bill — for receivers, a median premium of +$269 against shop recap totals of roughly $300–$600 for a mid-size unit.

Community evidence (all read during the Dec 27, 2026 research pass; see `research-valuation.md` in the project research folder):

- VintageAudioValues, *Is a Vintage Receiver Worth Recapping?* — shop recap ranges (mid-size receiver roughly $300–$600; large receiver roughly $600–$1,500; integrated/power amp $250–$600; preamp $200–$500), a premium table over models with ≥2 working and ≥2 restored sales (receivers: $541 working → $826 restored, median premium +$269), and the worked losing example used on the page: a $400 recap on a Pioneer SX-650 ($349 working / ~$650 restored) "puts you well past what even a restored example brings."
  https://vintageaudiovalues.com/guides/is-recapping-worth-it
- The Sound Lab, *Vintage Stereo Equipment: What to Buy and Restoration Costs* — the independent cost stack: bench check $150 standard / $300 vintage (BEL rate card, Jan 2025), labour $75–$125/hr, a full recap at 5–6 hours ($625–$750 at $125/hr, plus parts). The guide had to re-price a 2014 AudioKarma estimate ($450–$600 for the same job) at current rates — the standing evidence that forum numbers rot.
  https://www.the-soundlab.com/articles/vintage-stereo-equipment-buying-guide
- StereosForSale recap guide (search snippet only — THIN): parts for a full recap typically $30–$80. Labelled THIN everywhere it appears in the tool.
  https://www.stereosforsale.com/blog/replace-capacitors-vintage-receiver.html

Evidence caveat: direct AudioKarma Dollars and Sense thread text was not retrievable in the research pass. The two main sources are dated guides quoting those forums; claims resting only on that layer are labelled THIN in the research and on the page.

Existing solutions fail because: VintageAudioValues is live, covers only its ~253 tracked models, and still leaves the user to subtract their own quote, bench fee, parts, and freight both ways; forum threads are anecdote at stale rates; generic "is it worth fixing" articles are prose with no inputs. No offline calculator was found that takes purchase + bench + hours + parts + freight and returns a verdict.

## What the tool does

One self-contained page that runs the fix-vs-sell-vs-buy-restored subtraction:

- Takes the full cost stack: purchase price (or sunk cost), freight in, bench/diagnostic fee, hourly rate × hours by job scope, parts estimate, and mail-in freight both ways.
- Takes user-entered market anchors for the exact model (working / restored / parts values). **The tool never fetches or quotes a value for any model** — that is the honesty design, not a missing feature. Live sold prices are walled (eBay Sold ~90 days and sign-in-gated, Terapeak needs a seller account, WorthPoint is paywalled, HiFiShark "sold" prices are usually asking prices), so any compiled-in model price would be a stale snapshot presented as fact. Anchors are labelled "your numbers" everywhere they appear in outputs.
- An intent toggle (Keep & listen vs. Resell) selects which verdict leads; both verdicts are always computed and shown.
- A ±30% sensitivity control on the restoration quote ("what the tech finds once the cover is off") live-updates every verdict.
- A printable one-page summary to take to a tech or paste into a Dollars and Sense post.
- The page loads with the research's worked loser (SX-650) pre-filled and labelled as an example with its source, so a first-time visitor sees a real output.

## Inputs, outputs, and the logic

Inputs: purchase price; freight in; working / restored / parts anchors (user-entered, any may be blank); bench fee; hourly rate; labour hours (with scope presets); parts estimate; mail-in freight to tech; mail-in freight back; quote sensitivity −30%…+30%; intent toggle; optional category selector for the premium-median sanity check (never writes into the anchors).

Logic, exactly as implemented in the page's `compute()` function:

- Labour = hours × rate
- Restoration quote (base) = bench + labour + parts + mail-in freight to tech + mail-in freight back
- Restoration quote (adjusted) = base × (1 + sensitivity/100)
- Sunk = purchase + freight in
- **Total invested = sunk + adjusted quote**
- Premium (your numbers) = restored anchor − working anchor
- **Premium-coverage ratio = premium ÷ adjusted quote** (not computed when the adjusted quote is $0)
- Resale position = total invested − restored anchor; positive → "Underwater by $X"; negative → "Ahead by $X" (stated as before selling costs)
- **Break-even restored price needed = total invested**
- Keeper cost per year = total invested ÷ 5, ÷ 10, ÷ 20
- Buy-restored comparison = total invested vs. the restored anchor as entered (freight on a buy-restored purchase counts only if the user included it in the anchor)
- Parts check = parts anchor − sunk (purchase + freight in, before any bench spend)

Scope presets: "Bench check only" sets hours to 0 (and a $150 bench fee if the fee field is 0); "Full recap" sets hours to 5.5, the midpoint of the one documented hour range (5–6 hrs); "Partial recap / service" and "Full restoration" clear the hours field — the compiled sources publish no hour range for those scopes, and the tool does not invent one. "Clear to compiled defaults" loads bench $150, rate $100/hr (midpoint of the compiled $75–$125 band), 5.5 hrs, parts $55 (midpoint of the THIN $30–$80 band), anchors blank.

Worked example entry: the guide quotes the SX-650 recap as a single $400 figure. It is entered as labour 4 hrs × $75/hr = $300 + parts $100, bench $0, freight $0, so the components sum to exactly $400. The split is an entry convenience so the tool's fields can hold the figure; it is not a claim about how any shop billed that job. This is stated on the page, in the worked-example section and beside the scope field.

## Data sources and their limits

All data compiled Dec 2026 (stamp on the page: "Compiled Dec 2026"):

| Dataset | Figure | Source | Date | NOT verified / caveats |
|---|---|---|---|---|
| Bench fee, standard | $150 | BEL rate card via The Sound Lab buying guide | Rate card Jan 2025; compiled Dec 2026 | One shop's rate card, via one guide; not a national survey |
| Bench fee, vintage (incl. McIntosh) | $300 | BEL rate card via The Sound Lab buying guide | Rate card Jan 2025; compiled Dec 2026 | Same caveat |
| Labour band | $75–$125/hr | The Sound Lab buying guide | Compiled Dec 2026 | Range across shops cited by one guide |
| Full recap hours | 5–6 hrs ($625–$750 at $125/hr, plus parts) | The Sound Lab buying guide | Compiled Dec 2026 | Stated for the guide's worked class of unit; smaller/larger units vary |
| Shop recap totals by class | mid-size receiver ~$300–$600; large ~$600–$1,500; integrated/power amp ~$250–$600; preamp ~$200–$500 | VintageAudioValues recapping guide | Compiled Dec 2026 | Single publisher |
| Category premium medians | Receivers +$269 ($541 → $826); integrated +$358; power +$459; preamps +$680; turntables +$147 | VintageAudioValues recapping guide (models with ≥2 working + ≥2 restored sales) | Compiled Dec 2026 | **Single publisher; NOT cross-checked against a second dataset** — carried as a caveat on the page. Working/restored typicals for non-receiver categories were not stated in the source and are shown as "not stated in source" |
| SX-650 example anchors | $349 working / ~$650 restored / $400 recap | VintageAudioValues recapping guide | Compiled Dec 2026 | The restored figure is the guide's approximate ("~$650"); the page presents it as the guide's example, not as a current valuation |
| Recap parts band | $30–$80 | StereosForSale recap guide | Compiled Dec 2026 | **THIN — search snippet only; the guide was not read in full in the research pass** |

What was NOT verified: no dataset was checked against a second independent dataset at build time beyond the two guides agreeing on the shape of the cost stack (shop bill > median premium); labour rates drift roughly annually and the compiled figures will age; no model's value is verified by this tool at any point, by design.

## Offline use

Download `tool-resto-calc.html` from the repo (the "Take it offline" block on the page links the raw file) and open it from local disk. Everything works offline: all CSS and JS are inline, there are no webfonts, images, analytics, or network calls of any kind — the file makes zero external requests. External URLs on the page are ordinary links that load only when clicked. Nothing the user types is stored: there is no localStorage or cookie use; inputs live in the page until it is closed. The print button (or the browser's print command) prints only the one-page summary card.

## Known limitations

- Break-even and resale verdicts are **before selling costs** — venue fees, shipping to a buyer, and packing are not modelled (that is the separate True Net problem). A deal that barely clears break-even here does not clear it after fees; the page says so beside the verdict.
- The sensitivity control applies one uniform percentage to the whole restoration cost; a real overrun usually lands in one line (labour or parts), not evenly.
- Keeper cost-per-year divides total invested by years kept; it does not model future repairs, consumables, or electricity.
- Scope presets cover only what the compiled sources document. Partial-recap and full-restoration hour ranges are deliberately absent rather than invented.
- Premium medians are a category sanity check from a single publisher; they say nothing about any specific model.
- The output is a decision worksheet, not an appraisal, and must not be presented as one for insurance, estate, or donation purposes.

## Version

v1.0 — 2026-12-27
