```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to a goal point of the decision record (lens code-scope).

**Decisions (from `## Goal`; the record has no `Added after Discussion` entries)**

- G1: discard every change the batch gate makes to a tracked file, before the worktree goes back on its branch.
- G2: `gateChainCommit` no longer halts on those changes, whether the gate ran on the farm or on the hub's own machine.

**Changes and the decision each traces to**

| # | change | traces to |
| --- | --- | --- |
| 1 | `gateChainCommit` wraps `gate.verify`, and `discardGateChanges` runs after each run (`internal/landingshed/finalize_batch.go`) | G1, G2 |
| 2 | `DetachDeps.Discard` seam (`internal/landingshed/deps.go`) and its wiring (`internal/loomcli/landingdeps.go`) | G1 |
| 3 | `Fabric.DiscardDetachedChanges` (`internal/fabricengine/detach.go`) | G1; it sits in fabricengine because PATTERN-fabric-boundary requires it |
| 4 | `errNoParentPair`, `landingParentTarget` and `parentLedgerKey` move to `landingparentpush.go`, and the ratchet drops from 1042 to 1022 (`cmd/lym/filelength_test.go`) | forced by change 2: a file on the ratchet may only shrink, and the wiring adds lines to it |
| 5 | Tests: `broadflows_test.go`, `finalize_batch_test.go`, `finalize_queue_batch_test.go`, `finalize_queue_rules_test.go`, `wiring_seams_test.go` | forced by changes 1 to 3 |
| 6 | Docs: `docs/overview.md`, `internal/landingshed/doc.go`, `pattern/PATTERN-landing.md` | forced by change 1 |
| 7 | Fault 1's outcome in `docs/research/csharp-farm-trial.md` and `docs/research/README.md` | forced by PATTERN-research-preamble |

**Changes that build each decision**

- G1: changes 1, 2 and 3.
- G2: change 1. The discard runs in the task worktree after the verify returns, so it covers farm copy-back and a local restore alike.

**Points checked that are not findings**

- The discard runs after every verify call, not once before the restore. `Verify` returns `StatusDirty` on a dirty tree (`internal/verifytree/verify.go:469`), so a rerun after a rewrite would otherwise be judged dirty. This is within G1.
- The refusal on a branch in `DiscardDetachedChanges` is a safety bound on the asked-for discard, not an added feature.
- Untracked files are left alone. The goal names tracked files only.
- A gate outside the batch, or a leader killed mid-gate, is not covered. The goal names only the batch gate and its return to the branch.

**Findings:** none.

**Tool calls:** none. No throwaway repository was created.
