```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the decisions that ask for it (lens code-scope).

**Decisions** (the board entry's `## Expected`; the record has no `Added after Discussion` entry)
- E1: a pull in the prime that meets another run's landing in progress waits or reads the branch as level, and never halts the run.
- E2: a branch that is only ahead of origin is not reported as diverged.

**Per change**

| Change | Traces to |
|---|---|
| `fabriccore/pull.go`: `FieldWarpAhead` and `WarpAhead*` replace the owed fields; an ahead branch that origin has not rewound ends the code side | E1, E2. Leaving the prime-only limit is licensed, since E2 says "a branch". |
| `fabricengine/pull.go` `readWarpAhead`: reads ancestry against the upstream | E1, E2 |
| `readWarpAhead`: reads the upstream again after the reflog | E1. Another landing's push between the pull's reads would otherwise look like a rewind. |
| `readWarpRewrite` no longer reads the reflog itself | forced by the change above |
| `primeAheadByOwedTips` and the `pushledger` import removed | forced: dead code |
| `landing.go`: `aheadByOnly` folded into `AheadByOnly` | forced: its second caller is gone |
| `Fabric.Pull` doc comment, `pull` help text, `docs/overview.md` | forced: they describe the changed behaviour |
| `TestPullFlow` rows, `TestLandDeps_PullWithAnOwedLandingPush` row | forced: tests of the changed rule |

No change traces to nothing.

**Per decision**
- E1: built only for a landing already committed and not yet recorded. The part of a landing before its commit is not built; see S1.
- E2: built by the core rule and `readWarpAhead`.

**Finding**

S1
- Severity: MEDIUM
- Class: scope
- Location: `internal/fabricengine/pull.go:221`. The same state is read at `pull.go:293` and ends the flow at `internal/fabriccore/pull.go:242`.
- Summary: a prime pull that meets another run's landing during its parent-side merge still halts the run, which E1 rules out.
- Evidence, by reading; I did not reproduce it:
  - A landing merges in the parent pair through `parentHandle.Merge` (`internal/landingshed/finalize.go`, Step 6). It writes the merge record before the merge starts (`internal/fabriccore/mergeflow.go:261`) and deletes it only after the conclude commit (`mergeflow.go:341`).
  - `Pull` reads that record first and returns `ErrMergeInProgress`, before the new ahead rule is reached.
  - `PullPrime` marks only git-transport errors transient, so `landProducer.pull` turns this one into the Stuck reason "pull failed: …" (`internal/battenshed/land.go`, `pull`).
  - The Land row's pull holds the prime lock. The parts of Finalize I read take the parent lock, and `PrimeRunLock` has no user in `landingshed` or `loomcli`, so I found nothing that keeps the two apart.
  - `CleanPrime` runs before the pull and checks only for dirty paths, so a merge that starts after it is still met.
- Limits: the window is short, from the record's write to its delete. The halt observed in the board entry was the later, committed-but-unpushed window, which the diff does fix. A batch landing writes its commits with no worktree, so this concerns a landing that goes through `Merge`.
- Fix direction: have the Land row's prime pull wait, within a bound, for a standing merge record to clear, as `CleanPrime` waits for dirt. A record that outlasts the bound should still halt.

**Tool calls**
1. Grep for the merge-record readers and `ErrMergeInProgress`: my context showed `Pull` refusing on the record, but not who writes it.
2. Grep for the merge-record actions and `Fabric.Merge`: to find the writer in the landing's merge.
3. `mergeflow.go:240-345` and the users of `PrimeRunLock`: to see how long the record stands and whether a lock excludes the pull.

I created no throwaway repository.
