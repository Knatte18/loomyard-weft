---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: internal/landingshed/finalize_narrowing.go#narrowedGate
    summary: "Arbiter ruling arbiter-r1-b36894 chose (b), tiers 1 and 2 always whole at Finalize, but narrowedGate still keeps the fz.mergedUpToDate case that runs every finalize tier over the diff through gateslot.DiffCall when another verify passed the tree, and none of the deletions or rewordings the ruling names landed (verifygate.go, verifytree/verify.go and doc.go, verifygate_integration_test.go, verify_integration_test.go, landingshed/doc.go, PATTERN-gate-slot.md, gateslot/template.yaml, gatecli/doc.go, _lym/landing/summary.md)."
    fix: "Apply ruling arbiter-r1-b36894 choice (b). (1) internal/landingshed/finalize_narrowing.go#narrowedGate: drop the `case fz.mergedUpToDate:` branch and its log line; keep one condition, `if fz.mergeInBase != \"\" && gate.keyRunsWhole(finalizeName) && fz.changeTrustsNarrowing() { gate.tier0Base = fz.mergeInBase; logger.Info(...) }`. Reword its doc comment to say only the tier0 narrowing: tier0 runs over the diff from the task's merge base with the parent read before the merge-in, the other tiers whole, whenever a merge base was read, the key has scope all and the change trusts narrowing; otherwise the key's call as it is. Keep fz.mergedUpToDate itself, which finalize_preverify.go:194 still reads. (2) internal/landingshed/verifygate.go: delete the overDiff field and its `case g.overDiff:` in gateCall (leaving the tier0Base case as a plain if), the treePasses field and its closure in newVerifyGate, and verifyGate.passedByAnotherCall; reword gateCall's doc line to name only tier0Base. The slices and strings imports stay used elsewhere in the file. (3) internal/verifytree/verify.go: delete PassesOnTree; internal/verifytree/doc.go: delete its line 10. (4) internal/gateslot/tiers.go: delete DiffCall and its doc comment, since verifygate.go:328 is its only production caller (grep of internal and cmd); keep DiffFlag, which gatecli's --diff flag uses. (5) internal/landingshed/verifygate_integration_test.go#TestFinalize_NarrowsTheGateToTheDiff: drop the narrowed constant, the other constant, the passes and noRepo fields, the record-seeding loop and the treePasses wiring; turn the upToDate rows into rows wanting tier0Narrowed when mergeBase is set, scope is all and the change is goOnly, and own otherwise; replace the \"a failed narrowed gate\" row's want with tier0Narrowed + \",\" + own; drop rows that only exercised the record (the only-the-key's-own-passes, named-tests, card-call and unreadable-record rows); reword the test's and file's doc lines to drop the verified-tree record. Unverified: that each rewritten row still fails once narrowedGate is broken. (6) internal/verifytree/verify_integration_test.go#TestVerify_PerCommandRecord: drop the two PassesOnTree assertions, the HeadTree read added for them, the slices import if nothing else uses it, and the doc line's PassesOnTree clause. (7) Reword the --diff landing path out of: internal/landingshed/doc.go lines 121-122 (keep only the --tier0-base narrowing, and Neither->it in lines 124-125 and 129); pattern/PATTERN-gate-slot.md's Finalize bullet (drop the --diff sentence, Neither flag->The flag); internal/gateslot/template.yaml's gate.gates comment (drop 'a finalize call Finalize narrows with --diff takes the diff from the merge base, and') and its risk comment (keeps Finalize from narrowing its call with --tier0-base); internal/gatecli/doc.go line 'A landing gate takes it when its merge-in brought no parent commits and another verify passed the same tree' (delete it) and the cover line 'A landing gate that a `--diff` or `--tier0-base` call narrows' (name --tier0-base alone). (8) _lym/landing/summary.md: in the internal/landingshed bullet drop 'It runs over the diff only when the merge-in brought no parent commits onto a tree another verify passed.' and say tier0 narrows from the task's merge base before the merge-in whenever the change trusts it, tiers 1 and 2 always whole; in the gatecli/gatecore/gateslot/verifytree bullet drop verifytree.PassesOnTree and replace '`gateslot.AdoptGateKey` is removed again.' with nothing, since AdoptGateKey stays after the F2 fix; in Check by hand say tier 2 runs whole at every landing."
prior:
  - id: F1
    status: open
    answer: "Ruled in scope by arbiter-r1-b36894 choice (b); HEAD still holds the mergedUpToDate --diff branch, passedByAnotherCall, treePasses, PassesOnTree and DiffCall, so it is carried as design."
  - id: F2
    status: resolved
    answer: "Commit 050323adb declares AdoptGateKey in internal/gateslot/tiers.go:181 with the asked doc comment, and goReadGates and internal/adoptcli/check.go:51 reference it; a grep of non-test Go under internal and cmd finds no other \"adopt\" gate-key literal."
  - id: F3
    status: outdated
    answer: "Ruling arbiter-r1-b36894 states that under choice (b) F3's claims hold and F3 needs no change; its rewording applied only under choice (a)."
---

### [BLOCKING] Finalize still narrows tiers 1 and 2 over the diff on an up-to-date merge-in, against the arbiter's choice (b)

**Location:** `internal/landingshed/finalize_narrowing.go#narrowedGate`

**Issue:** The round-1 ruling `arbiter-r1-b36894` settled F1 by choice (b): at Finalize's landing gate, tiers 1 and 2 always run over the whole tree, and tier0 keeps its narrowing.
The range's two commits are `aff5e5bf3` (the revert) and `050323adb` (the F2 fix), and neither carries the ruling.
`narrowedGate` still opens with `case fz.mergedUpToDate:`, which sets `gate.overDiff` when `passedByAnotherCall` finds another verify's pass of the tree.
`gateCall` then wraps the call in `gateslot.DiffCall`, so every finalize tier, tiers 1 and 2 included, runs over the diff.
The goal's "Finalize's tiers 1 and 2 run over the whole tree again" fails on every landing whose merge-in finds the parent's tip already held.
That is the common case for a run that merged its parent shortly before landing.
Every production symbol the ruling deletes still exists: `overDiff`, `treePasses`, `passedByAnotherCall`, `verifytree.PassesOnTree` and `gateslot.DiffCall`.
So do the docs that describe the `--diff` landing path, and the summary's account of it.

## Focus

- Adopt gate key: verdict, holds.
  `AdoptGateKey = "adopt"` is declared once in `internal/gateslot/tiers.go:181`.
  `goReadGates` (tiers.go:216) and `checkGateKey` in `internal/adoptcli/check.go:51` reference it.
  The other `"adopt"` literals in non-test Go are other concepts: the stopclass action, the runproc role, the lymdirs directory, the fabric junction, the board hold kind and the adopt CLI words.
  None of them names the gate key.
- Tier-whole wording against `narrowedGate`: verdict, the summary, `internal/landingshed/doc.go`, `pattern/PATTERN-gate-slot.md` and `internal/gatecli/doc.go` describe the code as it stands, the up-to-date `--diff` path included.
  The code itself is what contradicts the goal and the ruling.
  The research index entry and the study's outcome say Finalize runs every tier over the whole tree at each landing.
  `pattern/PATTERN-test-speed.md` says a farm-path break still stops at landing.
  Under the current code, an up-to-date merge-in after another verify passed breaks both claims.
  Under the ruling's choice (b), the arbiter rules that they hold, so they need no edit once F1 lands; this is why F3 is marked outdated.
  The F1 fix rewrites the summary's landing bullet, which today describes the `--diff` path.

## Rejected

- The summary's sentence that `gateslot.AdoptGateKey` is removed again has been false since the F2 fix.
  It is not raised as a new finding: the incremental round admits only BLOCKING findings in the changed files.
  It is folded into F1's summary rewrite instead.
