```yaml
lens: code-affected-set
outcome: reported
```

Task: lens code-affected-set, finding what the diff's changes force outside the lines it touches.

**Affected sets**

1. `PushFailureSecretFile` / `"secret_file"` class.
   - Covered: `FailedPushWayForward`, `IsOwedClass`, `RescuesPast`, `TargetRefused`, `PairRefusalStands`, `MergeFailedPush`. It is neither owed nor rescued past, so it ends the pusher.
   - No consumer found switches exhaustively on the class.
2. `ErrSecretFile` from `PushPairAnchored` and `PushRescue`.
   - Covered: the pusher's `Push` and `Parent.PushTip`, `pushPastStop`, `loomcli/doc.go:381-382`, `PATTERN-pair-remote.md`.
   - Not covered: `pattern/PATTERN-owner-machine.md` (F3).
3. `refuseSecretFiles` in `archiveOwnerTip`, and `Held` turning false in the hand-over.
   - Callers: `HandOverRule`, then `HandOver` and `HandOverOwnedElsewhere`; `RemoveOrphanPair`; `RemoveBenchPairs`; `beamcli` `archiveOwnerTips`.
   - Not covered (F1).
4. New rule "a code tip bound for origin is checked", over the other senders of code commits.
   - Covered: side push, ceilings, retry, reset, rescue, owner archive, owed tip, prime tip.
   - Not covered: discard archive tags, owed code tags, the hand-over's parent tag (F2).
5. Refusal texts naming `secret_paths`.
   - `template.yaml` is covered.
   - The new push refusal breaks the key-name rule (F4).
   - The `lym fabric push` help is not updated (F5).
6. `AddedFilesInCommits` replaced by `AddedPaths`: the boundary pin, tests and callers are covered. No leftover found.
7. Removal of `WeaverDeps.SecretPaths`, `Git.AddedPaths`, `Describe` and `LoadSecretPathMatcher`.
   - Covered: `battencli` rig, `shedrecipe` conformance and entries, `shedfake`, `loomcli` wiring, `implementer-spec.md`, `PATTERN-leaf-packages.md`. No leftover in the repository.
   - The persisted outcome value is not covered (F6).
8. File-length ratchet: 1035 and 1505 match the files.
9. Stencils: the diff changes none. The claude and codex edit directives still permit a plain push, which the change description lists as left open.
10. Declared PATTERN changes: none declared.
11. Commit messages: each `Loosened-Check:` trailer matches a removal in the diff. No `Pattern-Departure:` trailer.

**Findings**

**F1. MEDIUM, design.** `internal/fabricengine/ownerarchive.go:133`
- **Summary:** A refused owner archive blocks a hand-over completely, although the change description says the hand-over "leaves out" such a tip.
- **Evidence:**
  - `readOwedTip` skips the owed tip (`internal/fabricengine/handover.go:250`). `HandOverRule` then runs `ActionOwnerArchive` on the same pair, code side first, and a failed action ends the flow "so no mark is written" (`internal/fabriccore/handover.go`, `HandOverRule`).
  - The records tip is therefore never archived, no notice is posted, and `HandOver` returns "archive its tips". The next hand-over fails the same way.
  - `HandOverOwnedElsewhere` can stop earlier, because `pushOwedRunCommits` returns the pair's push refusal.
  - `RemoveOrphanPair` returns before the removal (`internal/pairteardown/leftover.go:82`), and `RemoveBenchPairs` makes the same archive call (`leftover.go:140`).
  - With `CommitUncommitted`, an untracked secret file is committed off the tip and triggers the refusal. The way forward then says to rewrite commits, which does not remove an uncommitted file.

**F2. MEDIUM, design.** `internal/fabricengine/runners.go:612`
- **Summary:** Archive tags of the code side still go to origin unchecked, so a secret commit whose branch push was refused can be published when the run is cancelled.
- **Evidence:**
  - `DiscardOriginRule` tags `facts.LocalTip` in `StoreCode` and pushes the tag (`internal/fabriccore/taskbranchdiscard.go:106-107`). `runTagPush` calls `pushArchiveTag` with no check. The discard is reached from `internal/battencli/cancel.go:872` and `:900`, and from `internal/battencli/cleanup.go:193`.
  - `OwedTagPushes` does the same for code tags left by an earlier teardown (`internal/fabriccore/teardownchild.go:145`).
  - `runOwnerTag` pushes the parent's tip unchecked (`internal/fabricengine/handover.go:148-153`, action at `internal/fabriccore/handover.go:236`).

**F3. LOW, consistency.** `pattern/PATTERN-owner-machine.md:28`
- **Summary:** This background still says a run whose tips go to rescue branches is never paused, which the new pause on a refused rescue makes false.
- **Evidence:** "neither is paused" at line 28, against `pauseOnSecretFile` in `pushPastStop` (`internal/loomcli/prepush.go:354`). `PATTERN-pair-remote.md` was updated and this file was not.

**F4. BLOCKING, consistency.** `internal/fabriccore/secretpush.go:31`
- **Summary:** The new refusal names the config key as `fabric.yaml's secret_paths`, not in full as `fabric.secret_paths` through `configengine.KeyName`, which `PATTERN-config-key-names` requires.
- **Evidence:**
  - The message ends "or fabric.yaml's %s adds", and `internal/fabricengine/secretfiles.go:65`, `:80` and `:99` pass the bare `SecretPathsKey` (`internal/fabricengine/config.go:19`).
  - The package already renders other keys with `configengine.KeyName("fabric", …)`, for example `config.go:98`.
  - The existing commit refusal has the same wording, but the push refusal is new text. The severity follows the rule that every listed-constraint violation is BLOCKING.

**F5. LOW, consistency.** `internal/fabriccli/weft_verbs.go:231`
- **Summary:** The `lym fabric push` help does not say that a code push is refused over a secret file in any unpushed commit, although the refusal's way forward sends the reader to this verb.
- **Evidence:** the `Long` text covers only rejected sides, the prime and the teardown lock. The `commit` help at lines 204-206 does describe its own secret-file refusal.

**F6. NIT, consistency.** `internal/weaverengine/run.go:465`
- **Summary:** A Weaver state file written before the change can hold outcome `secret_file`, which `runBatch` no longer recognises, so the next attempt gets no digest of the prior failure or its uncommitted paths.
- **Evidence:** the case now lists only `outcomeFailed, outcomeLost, outcomeFault`. `AttemptState.Outcome` is persisted JSON (`internal/weaverengine/state.go:68`). It affects only a run stopped on that outcome across the upgrade.

**Tool calls (3)**
1. Search of docs, specs, stencils and `pattern/` for secret-file, refused-push and pause wording, plus line counts: the context held only the changed sections.
2. `battencli/wire.go`, `runpusher/doc.go`, `loomcli/doc.go` and `pairteardown/doc.go`, plus a search for Weaver outcome names: these describe or handle the changed errors and had not been read.
3. `FailedPush` record fields, the owner-archive callers in `beamcli` and `pairteardown/leftover.go`, and `PATTERN-owner-machine.md`: one hop beyond the manifest.

I created no throwaway repository.
