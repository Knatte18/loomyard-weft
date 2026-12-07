```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked everything outside the touched lines that the diff's changed behaviour reaches.

**Per change, the set found and whether it is covered**

- **The pusher's check stops no push except on another machine's ownership; it rescues and does not pause** (`prepush.go` `guard`, `pushPastStop`, `stopReason`):
  - Covered: `prepush.go` header, `loomcli/doc.go` (lines 279, 303–311), the `pusher.go` Long help, `runpusher/doc.go`, `run.go` (Deps, Run, attemptPush docs), `pattern/PATTERN-pair-remote.md`, and the `PATTERN.md` pair-remote line.
  - Not covered: `pattern/PATTERN-owner-machine.md:18` and its closing bullet still say the pusher pauses or stops (F1).
- **A hub pause holds no pusher but the board's** (`readPause`, `SetGateExemptAll` in `pusher.go`, `pauseState`, `reasonPaused`):
  - Covered: the `start.go` docs, `run.go` `NewDeps` doc, `seams_test`, `start_test`, `run_test` constant, `runpusher/doc.go`, and the pattern background.
  - Not covered: `pattern/PATTERN-owner-machine.md:18` (F1) and `internal/tenderengine/doc.go:43` (F3).
  - No stencil or spec quotes these texts.
- **`TargetRefused` ignores rescuable refusals on a pair that is not a beam** (`PairRefusalStands`):
  - Callers: `runpusher` Conditions and starter, `beamcli/dobbypushsummary.go:68`, `loomcli/landingdeps.go:1260`.
  - The dobby push summary now hides a not-fast-forward, rewound or gone refusal of a task pair. That matches the intent, because the pusher rescues those.
  - `landingdeps` only asks about a parent target, which is a beam or the prime, so it is unchanged.
  - Covered.
- **New push to origin, `PushRescue`**:
  - The repository rule for remote steps: the `PATTERN.md` pair-remote line says "remote steps hold the slug's teardown lock", and the background's "Slug remote order" rule says the same.
  - Not covered (F2).
- **New ledger key `rescues`** (`pushledger.Entry.Rescues`):
  - Readers and writers: `rescueRunTips` only.
  - `settleLevelEntry` and `PruneLedger` drop or keep the whole entry, and no code clears `Rescues` on an entry kept for other reasons. That is a correctness question for the code-correctness lens.
  - The tolerant-records rule holds: the key is `omitempty` and goes through `pushledger.Update`.
- **PATTERN entry `PATTERN-pair-remote`**: the `PATTERN.md` line and the background bullets land the new text, and it matches the declared text in the constraints list. Covered.
- **Commit messages**:
  - The `Root-Cause:` trailer on `b9f812b2d` names the defect the diff removes: the check paused the run and stopped the pusher on a diverged or origin-ended branch.
  - No `Pattern-Departure:` or `Loosened-Check:` trailers.
  - The changed test names and constants in `seams_test`, `start_test` and `run_test` track the changed behaviour; none was loosened.
  - Covered.

**Findings**

**F1**
- Severity: BLOCKING
- Class: consistency
- Location: `pattern/PATTERN-owner-machine.md:18` (and the closing bullet "An entry a branch stops, or origin ended while the parent lacks its work, is paused naming what moved.")
- Summary: the rule document still says a hub pause stops a pair's pusher and that a stopped or origin-ended entry pauses the run. The diff makes the pusher's check rescue without pausing and makes hub pauses pass, so this repository rule document now contradicts the code, and the diff does not update it.
- Evidence: `pattern/PATTERN-owner-machine.md:16-27` against `internal/runpusher/start.go:297-298` and `internal/loomcli/prepush.go:294-295,339-365`.

**F2**
- Severity: BLOCKING
- Class: design
- Location: `internal/fabricengine/rescue.go:47` (`PushRescue`), called from `internal/loomcli/prepush.go:134,137` inside the guard.
- Summary: the rescue push is a remote step of the slug's pair, but it runs outside the slug's teardown lock. That breaks PATTERN-pair-remote ("remote steps hold the slug's teardown lock"; Slug remote order: "Touching a slug's pair or origin branches: under its teardown lock, shared for a pair push outside a removal").
- Why it happens: the guard runs before `deps.Push`, and only `pairteardown.PushRun` takes the lock, through `RunPush.TeardownWait`. A concurrent teardown can therefore archive and remove the pair while a rescue push of its tip is in flight.
- Evidence: `internal/loomcli/pusher.go:203-209` (the lock wait is set only on the pair push), `internal/runpusher/run.go:629-653` (the guard runs before the push), and `internal/fabricengine/ownerarchive.go:54` (teardown takes `TeardownLockPath`).

**F3**
- Severity: LOW
- Class: consistency
- Location: `internal/tenderengine/doc.go:43`
- Summary: the doc still says "A hub pause, a Bolt hold or a stop of its pre-push check may have held that pusher back." A hub pause no longer holds a pair's pusher, so the hub pause should be dropped from that list.
- Evidence: `internal/tenderengine/doc.go:43` against `internal/runpusher/start.go:297-298`.

**Tool calls**
1. A grep of docs and code for wording about the pusher and pause or divergence, to find members of the affected set the manifest lacked.
2. Read `pattern/PATTERN-owner-machine.md:10-30` and `internal/tenderengine/doc.go:35-50`, plus a search of stencils and specs, to confirm what the grep hits say.
3. A grep of non-test code and stencils for readers of the pusher's stop notices; none were in the manifest.
4. Read `gitrepo` `PushCommit` and its callers, to check the lock rule for the new push.
5. A grep of `pairteardown.PushRun` and the teardown-lock sites, to confirm where the slug's teardown lock is taken.

I created no throwaway repositories.
