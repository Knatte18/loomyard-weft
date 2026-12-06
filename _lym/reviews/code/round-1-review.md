---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    location: docs/research/raddle-stencil-tune.md:7
    summary: The study is acted on in the same change, since its six stencil changes land in this branch, yet its preamble and index entry say status open and that nothing has acted on it, against PATTERN-research-preamble.
    fix: "In docs/research/raddle-stencil-tune.md set the preamble to `status: acted-on` and replace `outcome` with text that names what acted on it and what stays open, for example: the six stencil changes were taken into `contracts/stencils/raddle/raddle-template-agent.md` (`raddle-stencil-tune`); the second review seat it specifies is not built. In docs/research/README.md:334 replace `Outcome: open; nothing has yet acted on the study.` with the same outcome text, opening with no status word, since the rule opens an acted-on entry's outcome with none. No commit hash is needed: the neighbouring entry cites a slug the same way."
  - id: F2
    severity: LOW
    class: consistency
    location: docs/research/raddle-stencil-tune.md:304
    summary: The trial table's size row mixes ratio directions; the original's 1.37 is landed over stated while the trial's 1.07 is stated over landed, and the 0.73 the change description compares against appears nowhere in the report.
    fix: "In docs/research/raddle-stencil-tune.md:304 state both ratios as stated over landed, so the original cell reads `5,580 stated; landed 7,627 inserted (0.73 times the landing)` and the trial cell keeps `8,192 stated (1.07 times the landing)`, matching row 291's `1.25 times the landing` wording. The change description's `1.07 ... against the original's 0.73` then matches the report."
  - id: F3
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:55
    summary: The change description says the report lives beside the earlier `raddle/raddle-split-quality.md`, but the report sits in `docs/research/` while that study sits in `docs/research/raddle/`, the directory the index's raddle section links into.
    fix: "Either move the report to `docs/research/raddle/raddle-stencil-tune.md` and update its index link at docs/research/README.md:333 to `(raddle/raddle-stencil-tune.md)` with link text `raddle-stencil-tune.md`, and the report's own link to the earlier study at docs/research/raddle-stencil-tune.md (its `raddle/raddle-split-quality.md` mention) to `raddle-split-quality.md`; or keep the file where it is and change summary.md:55 to say it lives in `docs/research/`, apart from the earlier study in `docs/research/raddle/`."
---

### [BLOCKING] The study's preamble and index say nothing has acted on it, while the same change acts on it

**Location:** `docs/research/raddle-stencil-tune.md:7`, `docs/research/README.md:334`

**Issue:** `PATTERN-research-preamble` requires a change that acts on a study to update its preamble and index entry in the same change.
This branch adds the study and, in commit `575ef8176`, takes all six of its stencil changes into `contracts/stencils/raddle/raddle-template-agent.md`.
The report's own Findings say "the stencil now changes for each", yet its preamble reads `status: open` with outcome "nothing has yet acted on the study", and the index entry repeats it.
Once this lands, a reader of the index takes an acted-on study for an untouched one, which the pattern exists to prevent.
The mechanical test cannot catch this, as the pattern's bounds state, so it is review's to raise.
The second seat the study specifies stays unbuilt; the outcome should say so rather than leave the status open.

### [LOW] The trial's size ratios run in opposite directions in one row

**Location:** `docs/research/raddle-stencil-tune.md:304`

**Issue:** The original's `(1.37)` is landed over stated (7,627 / 5,580), the trial's `(1.07)` is stated over landed (8,192 / 7,627), and row 291 uses "times the landing", stated over landed.
Read side by side, 1.37 against 1.07 looks like a small gain, when the change description's like-for-like figures are 0.73 against 1.07.
The description's 0.73 is in no table of the report, so the improvement claim is traceable only by recomputing it.
The figures themselves check out: 5,580 / 7,627 = 0.73 and 8,192 / 7,627 = 1.07.

### [LOW] The change description places the report beside the earlier study, but it is not in that directory

**Location:** `_lym/landing/summary.md:55`

**Issue:** The earlier study is `docs/research/raddle/raddle-split-quality.md`; the new report is `docs/research/raddle-stencil-tune.md`, one level up, though the index lists it under the raddle section whose other report lives in `raddle/`.
The index's link text `raddle-stencil-tune` also drops the `.md` its file-report neighbours carry.
The description's claim is not borne out by the diff.

## Rejected

- Report totals: the per-split table has 55 rows; its fault column sums to 116 over 43 splits with 12 `none`; per-class counts and split counts match the "Faults by class" table exactly; closed (49) plus open (67) is 116; the stopper table's 75 + 25 + 16 is 116, and the mechanical list (25) and second-seat list (16) sum to their rows.
- Each of the six stencil changes cites at least two splits in its report section, and every list matches the change description's list for it word for word.
- Stencil rules dropped or weakened: none. The darn cut keeps its package bound and seam rule; the new size definition agrees with the cost-line sum rule and the proposal spec's `size` key; no other contract file states the 1,500 figure.
- `lym board raddle <slug>` exists (`internal/boardcli/cli.go`, `Use: "raddle <slug>"`) and prints the approved proposal that filed a Sketch or any entry it filed, which holds that draft's packages. It is an operator-audience verb like `lym board list` and `lym board get`, which the stencil already names.
- "Splits, all written under that rule" for the exports change: the "Every part lands whole" rule entered with `9acc400f8` (2026-11-27), before all three cited splits.
- The darn-cut rationale is traceable: 1,500 times the median ratio 1.29 is 1,935. The 4,000 arras bound is stated as a judgment, not a measurement, with the parts it rests on.
- The trial: two past records, one call each, compared with the original split and outcome; its set-up differences (hand-rendered stencil, frozen board holding the original drafts) are named; the "counts against the change" for the move to planned parts is in the report as well as the description.
- Merge danger `two-way` with radius `raddle`: the diff changes one stencil and adds docs; no record format, config meaning, data deletion or outward push.
- Tooling names: the repository's subject is lym itself, so its verbs, the board and Raddle-Write are its own subject; the preamble's `by:` follows the index's existing convention.
