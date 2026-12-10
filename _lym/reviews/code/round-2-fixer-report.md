---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- **F1, F2** (commit `4f2a738f7`, `cmd/lym: fix F1, F2 — …`), fixed as proposed, one group since both edit `pattern/PATTERN-cli-cobra.md`:
  - `pattern/PATTERN-cli-cobra.md`, `### Mounted tenter command`: dropped ", with every verb and flag as tenter defines them";
    added the lines stating that lym's root persistent flags `-v`/`--verbose`, `--envelope`, `--json` and `-h`/`--help` reach the subtree,
    that `-v` and `--envelope` do nothing there, and that `--json` prints cobra's plain help and exits 0 instead of tenter's 125 refusal, as tenter's `cli` package doc lets a host accept (F1);
    added the lines stating that lym's package initialisers run in the subtree's processes, the hidden roles before the confinement included, among them the logger opening and creating `LYM_LOG_FILE` when it is set (F2).
  - `cmd/lym/tentermount.go`: the `tenterMountAnnotation` doc comment now reads "mounted with tenter's verbs and flags" (F1).
  - `_lym/landing/summary.md` (a run record, edited and not committed): dropped the "every verb and flag" clause from the `What changes` bullet and rewrote the `Design decisions` bullet to the four-flag statement (F1).
    `lym loom validate-description` reports ok.
- No test was added or changed, so no red-check applies.
- Gate: `lym gate test ./cmd/lym -- -run 'TestTenterMount|TestCLITree'`, 87 passed, 0 failed. `go build ./cmd/lym` and `lym loom lint-comments --base c096833e` pass.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: `docs/overview.md`'s `tenter` module bullet did not mention the root flags. Fixed as proposed (commit `1c5d804f2`): added a line that lym's root persistent flags reach the mount's visible commands, so `--json` there prints cobra's plain help and exits 0.
- fix-proposal, LOW: "reach the subtree" overstated the reach, since tenter's hidden roles set `DisableFlagParsing`. Fixed as proposed (commit `57f7ad963`): the pattern section and summary now say the flags reach the subtree's visible commands and the hidden roles take them unparsed.
- Follow-up of my own (commit `1a439b6ef`): split the new pattern lines that passed 120 characters; the summary bullet got the same split.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
