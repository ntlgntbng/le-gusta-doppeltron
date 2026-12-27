# BenchLog — repo notes

BenchLog is tool #1 of The Bench Tools section of ntlgntbng.com, group **At the Bench**.
Page file: `tool-benchlog.html` (one self-contained HTML file — the site page and the offline download are the same file).

## The problem

A multi-session restoration spans weeks or months. Per board and per designator — measured? replaced? verified after replacement? deliberately left original? still gated (do-not-power)? — the record lives in photos, forum posts, and memory. Generic notes collapse all of that into one blob of text, so a later session (or a helper, or a buyer) treats "looked at" as "cleared."

Community evidence:

- Analog Revivalist, "Creating a maintenance and repair history log for vintage audio equipment" — https://analogrevivalist.com/2026/11/23/creating-a-maintenance-and-repair-history-log-for-vintage-audio-equipment — read in full during research (2026-12-27). It prescribes exactly this log — one per component, identity / condition / claimed-vs-verified / service events — in *"a plain document, a spreadsheet or a notebook page."* Its worksheet stops at event level: no board/designator level, no gated state, no measurement fields — while admitting memory *"edits itself within weeks."*
- TheQuickRepairs (commercial shop software) — https://www.thequickrepairs.com/industries/audio-equipment-repair — search snippet read 2026-12-27. Online, account-based ticket/CRM/invoicing for businesses; its own pitch notes vintage work needs *"what was replaced and what was deliberately left original"* recorded. Right observation, wrong shape for a solo bench, and not offline.
- OldRadioBuilder, "How to Document an Electronics Project Build" (surfaced in search, snippet read) — same pattern: a dated session log in prose, with an instruction to label uncertainty plainly. Discipline, no tool.

Why existing solutions fail: spreadsheets/notebooks have no enforced states and no distinction between *measured-clean*, *photographed-clean* (a part can photograph perfectly and be electrically dead), and *not yet checked*. Shop software is online, account-based, and ticket-shaped.

## What the tool does

BenchLog is a designator-level restoration tracker:

- **Units** are per-unit records keyed by make + model + **serial number**, so two near-identical units never merge into one record.
- Each unit holds **boards** (name + board code), and each board holds **per-designator rows**.
- Each row is a **state machine, not a checkbox** (see the exact rules below).
- A **bench view** groups rows by board with per-state counts for the board and the unit.
- A red **Open Gates** panel lists every GATE row on the selected unit.
- A printable **Unit Passport** summarises the unit for resale or handoff to a shop, with the seller/prior-owner **claim** and the bench-**verified** condition kept in separate fields.
- **Blank board templates** (Power Supply / Amplifier / Tuner / Preamp / Blank) provide starting structures — generic sections with placeholder rows, no model-specific values.
- A small fictional **example unit** (labelled EXAMPLE, serial EXAMPLE-001) is pre-loaded on first run so a visitor can explore every state and delete it.

## Inputs, outputs, and the logic

### Inputs

- Unit identity: make, model, serial, acquired (date/source), claimed condition (as stated by seller/prior owner), verified condition (as established on the bench). Claimed and verified are separate fields everywhere, including the passport.
- Board: name, board code.
- Row: designator, component description, state, measurement (value + unit, free text), replacement part, photo reference (filename string only — no images are stored), note, date.

### The seven states

`Not examined` · `Observed only` · `Measured` · `Replaced` · `Verified after work` · `Deliberately left original` · `GATE — blocks power-up`

### State-machine rules (exactly as implemented)

1. **Measured requires evidence.** A row can enter `Measured` only if its Measurement field is non-empty. Attempting the transition without a value is refused with an explanation, and the state does not change.
2. **Replaced requires evidence.** A row can enter `Replaced` only if its Replacement part field is non-empty.
3. **Verified requires a measurement.** A row can enter `Verified after work` only if its Measurement field is non-empty. Because an `Observed only` row carries no measurement by definition, **an Observed-only row cannot be promoted directly to Verified after work** — a measurement entry must exist first. This is the tool's core rule.
4. **Evidence cannot be silently withdrawn.** Clearing the Measurement field of a row in state `Measured` or `Verified after work`, or the Replacement field of a row in state `Replaced`, is refused; the operator must change the state first.
5. **Import re-applies the rules.** Imported JSON rows that claim a state without its required evidence are demoted to `Not examined`, and the demotion is written onto the row's note so it is visible in the record.
6. **Gates are counts, never clearances.** The Open Gates panel and the passport report gate rows as a count of records ("N open gates recorded"). The tool never prints "safe" or "cleared" as a statement about a unit. Even at zero, the wording is "0 open gates recorded," accompanied by the standing line: **a cold pass or an observed pass is not power-up clearance.**

### Outputs

- Bench view (grouped by board, per-state counts per board and per unit).
- Open Gates panel (red; lists board, designator, component, and note for every GATE row).
- Unit Passport: on-page printable view (Print button prints the passport) and a **Markdown passport export** downloaded as a `.md` file.
- **JSON export/import, one file per unit** (`benchlog-<make>-<model>-<serial>.json`), for backup and moving a unit between machines/browsers.

## Data sources and their limits

- **No compiled-in dataset of gear, parts, or values.** The only compiled-in content is the state list and the blank board templates, compiled 2026-12-27 from the research notes for this section (`research-restoration-docs.md`, Candidate 1).
- Sources: Analog Revivalist maintenance-log guide (read in full, 2026-12-27) for the log structure and the claimed-vs-verified separation; TheQuickRepairs industry page (search snippet only, 2026-12-27) as evidence of the shop-software gap.
- **What was NOT verified:** no model-specific data exists in this tool to verify — deliberately. The templates are generic starting structures; any designator, value, or part in a record was typed by the operator. BenchLog records measurements; it does not judge them.

## Offline use

- Download `tool-benchlog.html` (the Download block on the page links the GitHub raw file) and open it from disk. Everything works with the network off: the file makes zero external requests (no fonts, no CDN, no images, no analytics, no fetch).
- Records persist in the browser's **localStorage** on the device where the file is opened. Storage is per-browser and per-origin: logging done on the website will not appear when the same file is opened from disk, and vice versa. Export units as JSON to move or back them up.
- Clearing the browser's site data deletes the stored logs. There is no account and no recovery — JSON exports are the backup.

## Known limitations

- Free-text measurement field: the tool requires a measurement *entry* for Measured/Verified states but cannot check that the entry is a real reading, a sane value, or in the right unit. That judgement stays with the operator.
- localStorage only — no sync, no multi-device merge, no conflict resolution. Importing a unit always adds it as a new unit record (with fresh internal IDs); it never overwrites an existing unit.
- Photo references are filename strings by design; BenchLog does not store, display, or verify photos.
- The gate count reflects what has been recorded. A unit nobody has logged gates on shows "0 open gates recorded" — a statement about the records, not about the unit. BenchLog issues no clearance of any kind, and a cold pass or an observed pass is not power-up clearance.
- Print styling targets the passport; printing the full bench view is possible but the passport is the intended paper document.

## Version

v1.0 — 2026-12-27
