```yaml
lens: way-forward
outcome: reported
```

Lens: way-forward — checking that each refusal, stop and recovery step the cards add names a next step that can succeed from the state it leaves.

Findings:

1. **BLOCKING — Card 8, the add row in `TestRunRecordVerbs_RefuseAnUnsuppliedSeam`.**
   - The card asserts that an Add refused for an unsupplied seam makes no mutation entry. As planned, it does make one.
   - Card 8 step 1 keeps `lockPairTeardown` ahead of the flow and puts the `FieldSeams` refusal inside it.
   - `lockPairTeardown` records `KindFileWritten` for the lock file it creates (`internal/fabricengine/teardownlock.go:165-167`). A first Add of a slug creates that file before the refusal is reached.
   - The refused Add therefore leaves a lock file and a mutation entry. The planned "no … mutation entry is made" assertion fails, and the refusal does not come "before anything".
   - Fix: run `refuseUnsuppliedSeams(SeamRunRecordPaths)` after `validateWorktreeSlug` and before `lockPairTeardown`. The other option is to have the row expect the lock file's entry.

2. **MEDIUM — Card 11, a prime-layout failure after the flow.**
   - The card moves "resolves the prime layout" out of the flow into `CloneHub` after `CloneVerdict`.
   - Today a `lymcwd.Resolve(primeCwd)` failure tears the hub down through `teardownHub` with the creation token (`internal/fabricengine/clone.go:721-724`).
   - Once the flow has ended, no rule lists `ActionHubTeardown`, and the token lives in the runner of `ActionHubCreate`. The failure would leave a half-built hub, and the error would not name it.
   - The operator's next step, re-running the clone, then fails with "hub already exists … way forward: replace it with `lym fabric clone … --reset`". Today the same failure leaves nothing behind.
   - Fix: read the prime layout as a field inside the flow (after `FieldCloneAnchor`), so its failure answers `ActionHubTeardown`.

3. **MEDIUM — Cards 5, 6, 8, 10 and 11: core refusals that name no way forward.**
   - `fabriccore.Refusal`'s contract is "Every refusal a rule returns names its way forward" (`internal/fabriccore/answer.go:6-7`).
   - Several planned refusals carry today's text, which names no next step:
     - Card 5's `JudgeJunction` and `JudgeJunctionRemoval`: "weft directory does not exist at %s; cannot validate junction target", "…it is not a junction — refusing to remove it" and "warp junction %s points to unexpected target … refusing to remove it" (`junction.go:149`, `:462`, `:472-476`, `:486-489`).
     - Card 6's "origin holds more than one pair of slug %q under other prefixes: %s" (`pairbranch.go:599`).
     - Card 8's "no remote configured" and "cannot spawn weft branch: warp worktree is on a detached HEAD or unborn branch" (`add.go:400`, `:456`).
     - Card 8's kind refusals `AddRefusalSourceDirty` and `AddRefusalRecordsWorktreeNotPair`. Their typed errors name no way forward (`add.go:139`, `addadoptonly.go:118`).
     - Card 11's "weft URL is required" (`clone.go:378`).
   - D5 forbids rewording them, so either the contract breaks or the text changes.
   - Fix: return these as verdict errors rather than `*Refusal`. Alternatively, record a Shared Decision that a moved refusal keeps today's text even with no way forward, and amend `answer.go`'s doc in the card that first does this.

4. **MEDIUM — Card 8, add's regeneration moves out from under `opts.Hold`.**
   - Today `defer regenerateAfterVerb` is registered after `defer releaseHold()`, so the regeneration runs while the caller's hold is still held (`add.go:315-320`, `:513`).
   - Card 8 makes `Hold` the lock of `runRule`'s under-lock phase, and `runRule` releases it when it returns (`executor.go:73-78`). The regeneration in `Add` then runs after the hold is gone, which moves a lock D4 keeps where it is.
   - This matters on the rollback path too: today a failed add regenerates under the hold, so a concurrent worktree write the hold serializes cannot interleave.
   - Fix: run the regeneration while the hold is held. One way is a final regeneration action in the flow. Another is to take `Hold` in `Add` around `runAdd`.

5. **LOW — Card 11, the seed mark's token.**
   - `AbandonSeededClone` presents `res.seed.hubTok` to `teardownHub` (`clone.go:1414-1419`).
   - Card 11 keeps the creation token in `ActionHubCreate`'s runner. It says only that `CloneVerdict` returns "the seed mark", which is fabriccore data and cannot hold an engine `createdToken`.
   - Unless `cloneSteps` hands the token into `cloneSeed`, the recovery for a failed seed push presents a zero token. `destroy.go` then refuses it, and the hub is left with no way forward.
   - Fix: state that `CloneHub` builds `cloneSeed.hubTok` from the runner's kept token.

6. **LOW — Card 10, `ExistingHubRefusal`'s unreadable-hub case.**
   - The read error is passed in as the string `workErr`. Today it is wrapped with `%w` (`clone.go:79`), so `errors.Is` and `errors.As` no longer see it through the returned refusal.
   - I found no caller outside fabriccore and fabricengine that inspects `fabriccore.Refusal` (grep below), so this is LOW.

Tool calls:
- Grepped the `lockPairTeardown` body for its records, `fabriccore.Refusal` users outside the two fabric packages, and hubforge for `.vscode`. My context did not have the teardown lock's recording or the Refusal consumers.
- Read `internal/fabricengine/teardownlock.go:140-175` to confirm that the lock-file creation is recorded before the refusal point.
