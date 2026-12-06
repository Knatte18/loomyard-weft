# Tune the raddle stencil from a study of every split's faults

Adds `docs/research/raddle-stencil-tune.md`, listed in `docs/research/README.md`,
and changes `contracts/stencils/raddle/raddle-template-agent.md` where at least two past splits show the same fault.

## What the report finds

- The raddle store holds 55 splits (2026-11-05 to 2026-12-05) that filed 188 parts; 157 parts are matched to a landing on `main`.
- 116 faults in 43 splits, in twelve classes; 12 splits show none.
  By what would stop them: 75 the stencil, 25 a mechanical check after Raddle-Write, 16 a second review seat.
  49 are already closed by the stencil as it stands.
- Stated sizes run low: landed inserted lines are 1.29 times the stated size at the median,
  tests are 49% of the Go lines landings insert, and no sentence said whether a size counts them.
  Cost predictions run low with them: 2,549 USD spent against 2,038 USD predicted over 32 splits.
- Planned parts had no size bound; eight splits show one too large for one run.
- For the faults only a second seat would stop, the report states what the seat must check and the splits that show each.
  The seat itself is not built here.

## Stencil changes, each with the splits that show the fault

- **A package's size counts tests, test data and lines a move or rewrite writes anew;
  the darn cut moves from about 1,500 to about 2,000 changed lines on that basis.**
  `reed-slack-relay`, `fabric-test-speed`, `motif-raddle-recipe`, `redundant-test-finder`, `testmap-upkeep-design`,
  `parent-reviews-decision-record`, `codex-same-as-claude`, `claude-account-pick-simple`, `dobby-run-watch`,
  `sandbox-closed-area-build`, `fabric-git-free-core`, `kde-window-placement`, `self-healing-runs`,
  `recipe-build-from-sketch`, `landing-queue`, `pipelined-chain-planning`, `remote-gate-farm`, `fabric-engine-redesign`.
- **An `arras` part past about 4,000 changed lines is cut at a seam, or its cost line says why not and prices the cut.**
  `adopt-redesign`, `testmap-uses-design`, `hardener`, `config-keys-nested-by-area`, `sandbox-closed-area-build`,
  `landing-queue`, `remote-gate-farm`, `language-as-config`.
- **Step 2 finds where each name a decision touches is defined, called and read,
  and lists the packages a shared name or a seam rule forces.**
  `config-keys-nested-by-area`, `full-autonomy-dobby-check`, `fabric-engine-redesign`, `intake-under-full-autonomy`,
  `adopt-build-resplit`.
- **The dependency check covers the draft tasks another raddle run filed,
  and a cost line names a Sketch whose raddle run has filed nothing yet.**
  `reed-slack-relay`, `creel-cross-hub-mail`, `machine-name-config`, `keep-landed-records`.
- **Docs go in the code part that makes them stale; a docs-only part only for docs no code part touches.**
  `python-support`, `board-entry-claude-account`, `motif-raddle-recipe`, `remote-gate-farm`.
- **Each part's `contract.exports` names the production caller of every symbol, field or flag it adds.**
  `intake-under-full-autonomy`, `test-package-time-budget`, `remote-gate-farm`.

## Trial

The tuned stencil ran once on each of two past records, `language-as-config` and `intake-under-full-autonomy`,
as a Claude Opus agent at high effort that filed nothing.
On `language-as-config` it cut the one planned part at the farm seam the orch later cut, and still left out the edge
to the running `pytest-counter` that the orch added after filing.
On `intake-under-full-autonomy` it removed both cut-line faults of the original
(parallel parts guessing shared event names, code landing before its caller)
and stated a size 1.07 times the landing against the original's 0.73.
It also moved from five darns to two planned parts, which counts against the change.

## Design decisions

- The report lives at `docs/research/raddle-stencil-tune.md`, beside the earlier `raddle/raddle-split-quality.md`,
  and reuses that study's account of the first 37 splits' pre-filing revisions instead of redoing it.
- A part's outcome comes from its landing commit, its archived records, a sampled history of `board.json`
  and the hub's event record; who changed an entry before 2026-12-03 is not recorded.
- The darn cut rises with the size basis so that it stays near the same landed size: 1,500 stated lines landed as about 1,935.
  The 4,000-line bound on planned parts is a judgment from the parts cut and the parts that ran clean, not a measured threshold.
- Faults seen in one split only (a conditional decision, a wait outside the board, a clause no criterion observes)
  change no stencil text; the report lists them.
- Where the entries are filed is left out of the stencil change: the proposal has no key for it.
- The trial agents read the code at the `main` commit of the original run, not today's tree,
  which already holds each split's own landed result.
  Step 1's lym verbs were replaced by the board, peers and other splits as they stood at the original run's start.
  Both agents saw the original's drafts on that frozen board by slug.

## Merge danger

**Door:** two-way
**Blast radius:** raddle
