```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes with concrete inputs.

**Functions and branches run**
- `preVerify`, lock free, the run's own, or no store wired: `otherLockHolder` returns false, so nothing is gated and `preVerified` stays zero. Correct.
- `preVerify` with another live holder, unmoved head and a merge record holding `MergedTip=p1`: it gates, and on a pass keeps `{head, p1}`. Correct.
- `preVerify` when `TaskHead` fails before the gate: it logs and skips. When it fails after the gate, the call fails. Correct.
- `preVerify` where the gate fails and the fixer ends `fixed` with no new commit: a `fixed` end means the fixer's own gate check passed over the same head (`fixerrun.go:227`). Keeping that head as passed is sound. Correct.
- `preVerify` where the gate fails, the fixer commits and `after != before`: it returns `again`, the loop continues with `front=true`, and the next `preVerify` resets `preVerified`. Fixer attempts cap the loop. Correct.
- `preVerify` where the gate fails and another leader's batch gave the run's entry an outcome while the gate ran: wrong, see finding 1.
- `preVerifyTip` with the parent holding the work, a landed entry at head, a record with no merged tip, or a failed read: each skips. Correct, and conservative.
- `otherLockHolder` with an `Err` entry, a dead entry, another branch, or the run's own record: each is skipped. Correct.
- `preVerifiedStands` with zero `preVerified`, a moved head, a moved parent pair head, or a read error: each returns false. Correct.
- `checkGate` shortcut, merge up to date and head equal to the kept head: the gated tree is the task head's own tree, and the parent is an ancestor of it, so the pass covers the landed tree. Correct.
- `checkGate` after a merge that brought commits: `mergedUpToDate` is false, so the gate runs. Correct.
- `landUnderLock` when `preVerifiedStands` is true: the run leads no batch, `mergeAndGate` merges up to date, `checkGate` skips the gate, and the run lands. Correct.
- `landUnderLock` on the `mergeInRequired` retry after the parent moved: the second merge is not up to date, so it gates. Correct.
- The first pass of a pre-verified run waits in `gatherBatch` for a batch it will not lead: see finding 2.
- `renderStartScript` with `slots=0`: `serve_flags=()`, and the `${a[@]+...}` guard is safe under `set -u`. With `slots=4` it writes `serve_flags=(-slots 4)` ahead of `"$@"`. Correct.
- The start script with an older installed binary and `slots&gt;0`: its probe exits `exitUsage` (2), `probe` returns 1, and the script fetches the new binary by digest. Correct.
- `serveOptions` with `-slots 0`, `-slots -3` or no flag: `DefaultSlots` stands. With `-slots 4`: `opts.Slots=4`. The probe mode parses the flag through `serveOptions`. Correct.
- `restartAs` to a build that lacks `-slots`, for example after a rollback, on a server started with `-slots`: see finding 3.
- `decodeConfig` with `farm.slots: -1`: refused, naming `gate.farm.slots`. With `4`: decoded. With `0`: the farm keeps its own count. Correct.
- `finalize_dirtyparent.go`: compared with the removed hunk, byte for byte the same. Correct.

**Findings**

1. MEDIUM, design. `internal/landingshed/finalize_preverify.go:746` (`preVerify` → `gateAndFix` → `runFixer`).
   - The pre-verify gates while the run's queue entry has no outcome, so the lock holder's `takeBatch` can take the run and land it during that gate (`finalize_batch.go:107-108`).
   - When the pre-verify then fails, `keepOutOfBatches` returns nil once an outcome is set (`finalize_queue.go:229`). The fixer then runs on a run whose work already landed.
   - On the next pass, `actOnOutcome` finds a landed commit that the parent holds and answers `queueHeld` (`finalize_queue.go:121-125`). `landHeld` then lands nothing more, so the fixer's commits are dropped without a word, after an attempt was spent.
   - Before this change, the fixer only ran under the lock after `actOnOutcome`.
   - Fix: read the entry's outcome after the pre-verify gate, and skip the fixer when another run has given it one.

2. LOW, design. `internal/landingshed/finalize.go:379-391` (`Call`).
   - A first pass that pre-verified still runs `gatherBatch` and can wait up to `landing.batch_wait_min` for runs to batch with.
   - Under the lock, `preVerifiedStands` keeps that run from leading any batch (`finalize.go:645`), so the wait only delays its landing.

3. LOW, design. `internal/farmserve/restart_linux.go:18` and `internal/farmwire/pairing.go:136-138`.
   - The restart after an update hands its args, `-slots` included, to the binary of another build.
   - A build without the flag exits 2 on a command line it does not know (`cmd/lymfarm/main.go:148`). After a rollback, a server started with `gate.farm.slots &gt; 0` then dies at its update restart.
   - Unlike `SwappedFlag`'s doc, `SlotsFlag`'s doc does not say the flag never changes across builds.

I created no throwaway repositories.

Tool calls:
1. `finalize_batch.go` `takeBatch`, `landingqueue` `Join`, and `finalize_queue.go` `actOnOutcome`: needed to confirm a run with no outcome can join another leader's batch during its pre-verify, and how a landed outcome is handled. My context held neither body.
2. `pair.go` `startScriptRun` and the `lymfarm` exit codes: needed to see how the start script treats an older binary's usage exit when `-slots` is passed. My context held only the `args` lines.
