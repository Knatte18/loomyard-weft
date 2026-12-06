# Tune the raddle stencil from the faults of 55 past splits

Raddle-Write's stencil, `contracts/stencils/raddle/raddle-template-agent.md`, led the writer wrong in ways the splits already filed show.
This change reads every split the raddle store holds, classifies their faults, and edits the stencil in six places.
Each edit answers a fault that two or more splits show and the current stencil still allowed.
The full classification is in the new report `docs/research/raddle/raddle-stencil-tune.md`, indexed in `docs/research/README.md`.

The report covers 55 splits that filed 188 parts, and finds 116 faults in 43 of them.
Landed inserted lines are 1.29 times the stated size at the median (157 matched parts),
and tests are 49% of the Go lines landings insert while no sentence said whether a size counts them.
The report also sorts every fault by what would stop it:
75 the stencil, 25 a mechanical check after Raddle-Write, 16 a second review seat.
It lists what each mechanical check would test and what a second seat must check, each with the splits that show it.
Neither the checks nor the seat are built here.

Closes: no issue.

## Stencil changes

- **Size counts tests, test data and rewritten lines.**
  The cost-line bullet now says a package's size counts every line the part adds or writes anew there.
  The darn cut moves from about 1,500 to about 2,000 changed lines, tests included, so the cut stays where it was in landed lines.
  Shown by `reed-slack-relay`, `fabric-test-speed`, `motif-raddle-recipe`, `redundant-test-finder`, `testmap-upkeep-design`,
  `parent-reviews-decision-record`, `codex-same-as-claude`, `claude-account-pick-simple`, `dobby-run-watch`,
  `sandbox-closed-area-build`, `fabric-git-free-core`, `kde-window-placement`, `self-healing-runs`,
  `recipe-build-from-sketch`, `landing-queue`, `pipelined-chain-planning`, `remote-gate-farm`, `fabric-engine-redesign`.
- **A planned part has a size bound.**
  An `arras` part past about 4,000 changed lines is cut at a seam into chained parts;
  a part with no seam says why in its `cost_line` and prices the cut in `next_best`.
  Shown by `adopt-redesign`, `testmap-uses-design`, `hardener`, `config-keys-nested-by-area`, `sandbox-closed-area-build`,
  `landing-queue`, `remote-gate-farm`, `language-as-config`.
- **The writer searches for every site a decision touches.**
  Step 2 now asks, for each symbol, key, file or event name a decision adds, renames, moves or reads,
  where it is defined, called and read, and lists every package the part must edit, including a shared name's package and seam-rule packages.
  Shown by `config-keys-nested-by-area`, `full-autonomy-dobby-check`, `fabric-engine-redesign`,
  `intake-under-full-autonomy`, `adopt-build-resplit`.
- **Drafts of another split count in the dependency check.**
  A part's packages are also compared with the draft tasks that other splits filed, which `lym board raddle <slug>` prints.
  A decision record whose split has filed no draft tasks yet can take no edge,
  so the cost line names that record and the packages the two share.
  Shown by `reed-slack-relay`, `creel-cross-hub-mail`, `machine-name-config`, `keep-landed-records`.
- **Docs go with the code that makes them stale.**
  Docs a part's change makes stale go in that part, docs on the whole split in its last code part,
  and a docs-only part is filed only for docs no code part touches.
  Shown by `python-support`, `board-entry-claude-account`, `motif-raddle-recipe`, `remote-gate-farm`.
- **Each export names its production caller.**
  A part's `contract.exports` names the production caller of each symbol, field or flag the part adds, in the part or an earlier one.
  Shown by `intake-under-full-autonomy`, `test-package-time-budget`, `remote-gate-farm`.

## Design decisions

- The 2,000 and 4,000 line figures are the report's judgment from the parts it read, not measured thresholds.
  The report says so.
  It names two parts past the line that ran badly, `farm-tier-run` and `landing-queue-batch`,
  and two under it that ran clean, `autonomy-table` and `motif-jacquard-config`.
- A fault only one split shows is left alone, as are faults the stencil already closes after earlier edits.
  The report lists both, with the one open fault the change leaves: an edge to a running peer omitted because the record's own decision says neither waits.
- The report's trial ran the tuned stencil once on each of two past decision records, `language-as-config` and `intake-under-full-autonomy`.
  Both original-split faults the new rules aim at were stopped in the second, and the first was cut at the seam it was later cut at.
  Stated size against landed size, before and after: `language-as-config` 3,412 against 3,527 landed (0.97), then 4,397 (1.25);
  `intake-under-full-autonomy` 5,580 against 7,627 landed (0.73), then 8,192 (1.07).

## To check by hand

- The trial rendered the stencil by hand, with no parent, no subagents and frozen copies of the board and peers,
  so it is not a run of the live recipe.
  Check the trial section of the report before trusting its before and after figures.
- On `intake-under-full-autonomy` the tuned stencil moved from five darns to two planned parts and a darn.
  Darns are preferred over planned parts, so this counts against the change;
  watch the next Raddle-Write on a record of the same shape for it.
- On `language-as-config` the trial, like the original, left out the edge to the running `pytest-counter` task,
  which was added after filing.
  No stencil change stops it.
- No test or build covers these edits: only the stencil text and the docs under `docs/research/` change.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
