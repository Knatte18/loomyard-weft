## Goal

```markdown
Six gate faults, all in `lym gate test` and its farm placement.

Commit 2952f3fa8 ("Treat farm faults as infrastructure faults") landed part of several of them.
Read it first and build only what is left.
It also stopped a farm-placed call from falling back to the hub's machine, so no fix here brings that fallback back;
a retry on another host means another connected peer, or the hub's machine only where that commit's rules allow it.

## Farm placement refusal names tier0, not its guard or vet step (issue #549)

The attempts spent on a no-peer refusal are fixed by 2952f3fa8.
Left: a placement refusal names the tier alone, so a guard or vet step of a covered `tier0` reads as `tier0` itself needing a peer.
The same output says `tier0 is covered by tier1 and not run separately` and `tier1 is carried, so it ran no test`,
yet the call fails on placing `tier0`.
If the part that needs a host is the vet or guard run of `tier0`, the message says so;
if nothing of `tier0` is left to run, the call needs no peer.

## Sampled sleep seconds fail a package on an unchanged tree (issue #548)

The gate failed `internal/pairteardown` for 4 sampled sleep seconds against 3 allowed, with all tests passing;
the same tree later measured 2 and 0 as well as 4.
The way past it, `lym gate baseline raise`, records a rise that may not exist and loosens the budget.
Make the sleep-seconds finding tolerate the sampling spread,
for example with a wider allowance near small baselines, or by failing only when repeated measurements all exceed it.

## Card gate passes a production file over the file-length cap (issue #542)

A card gate passed a new production file of 1080 lines, since `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`
is left out of the `card` key.
Run that test in the card gate when the card adds or edits a production file,
or at least name it in the card gate's output as a test the call did not run.

## Farm build mismatch or listener drain fails the gate (issue #540)

Card gates placed on the farm failed with no test failure, because the peer's lym build differed from the hub's,
and once because the farm listener drained mid-run for a binary replacement.
Each agent had to find `--host local` itself.
Wanted: on a build mismatch or a listener drain, go to another eligible host within the same call and say so in the report,
and let a draining listener finish the runs it accepted.

## Gate report does not list the files a cold fixer changed (issue #539)

The cold fixer started on a farm refusal is fixed by 2952f3fa8.
Left: the report names only fixer edits that conflict with card work,
so other edits show only in the fixer reply, which can say nothing changed.
Report the files a cold fixer changed from the tree itself, not from its reply.

## Go compiler panic on a farm peer reads as a failure of the change (issue #538)

A verify gate on a farm peer failed only on a compiler panic in `go vet`, at a file the change did not touch;
the same gate passed with `--host local`, and a gate fixer was started on the failure.
Class a compiler panic on a farm peer as a host failure: retry that tier on another host before any fixer runs,
and name the peer and its toolchain in the report.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - handover-fails-call-after-fast-listener-restart (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
