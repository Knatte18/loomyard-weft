---
round: 1
focus:
  - "Finalize's step order under the staged cores (internal/landingshed/finalize*.go against internal/landingcore/finalizesteps.go, queue.go, owner.go): does each caller make the same reads, seam calls, writes, lock takes and sleeps, in the same order and under the same nil-seam and error conditions, as the merge base did, with no read added, moved earlier or made eager to fill a facts struct?"
  - "The gate, fixer, PR review, pre-merge, guard and ahead-align moves (cards 4, 6, 7): does each branch of the old inline code map to the same outcome, halt kind, transient marking, wrapped error chain, log fields and message words, character for character?"
  - "The destroy-gate ownership and host git moves into internal/fabriccore (cards 10 to 12): can any path or branch now be accepted, deleted, reset, pushed or tagged where the merge base refused, including when a read fails or a fact is left at its zero value?"
  - "The anchor change and remove rules (card 13; internal/fabriccli/anchor.go, remove.go): does a case that trips two refusals still give the same one, do read errors still refuse and stay wrapped, and is --remote dropped or kept as before?"
  - "internal/gitrepo/pushdestination.go and pushrules.go against `git show 7fb00112a:<path>`: are the choices unchanged, and will the move merge with that commit without losing the in-process tracking-ref and upstream writes or their git fallbacks?"
  - "Do production callers really use every rule added to internal/landingcore, internal/fabriccore, internal/pairteardown/rules.go and internal/gitrepo/pushrules.go, or does a rule stay decided inline as well, so that its rows test a copy the verb never runs?"
  - "Do the new table rows and flow steps assert what their names and the deleted tests claimed: check each entry of the figures file's `## Deleted tests` against the row or step it names, per deleted test, for a lost outcome, refusal, wrong-ref or wrong-owner check."
  - "Loosened checks: compare every weakened or removed assertion in the diff's test files with the commits' `Loosened-Check:` trailers, including ones with no trailer, and judge the concurrent fetch/push step's drop from 4 writer pairs to 3."
  - "docs/benchmarks/test-cut-landing-fabric.md: do the figures, test lists and baseline-rise lines match the final tree (later fix and format commits included) and the gate's records, are the two measurements (different hosts and dates) comparable, and does any claim of a cut or improvement outrun the figures, which mostly rose? The second cut of the packages is ruled out of this run by the record's 2026-12-22 entry."
  - "Card scope against the diff: the D4 stand-ins removed or kept, the D5 one-rig rule, the D7 builder caps, the D11 inventory rows, the doc.go updates and the docs edits no card names (docs/research/README.md, no-fake-other-modules.md, pattern/PATTERN-single-repo-hub.md)."
---

Seed rationale. The diff is mostly a move of decisions out of I/O code into pure functions, and the record requires no behaviour change, so the first round should weigh equivalence of the moved code against the merge base above the test-side bookkeeping. The destructive paths (destroy gate, remove, teardown, push tracking) carry the highest cost if a fact is wrong.

The record has no `## Rulings` section; its added entries after Discussion act as rulings, in particular the last one, which holds D4 and D7 for this run and defers the second cut to its own task.
