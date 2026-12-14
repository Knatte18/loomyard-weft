```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens; I ran each changed function and branch against one concrete case.

**List (function or branch: case run → verdict)**

farmlisten
- `hub.update`: empty `FarmBinary`, unreadable binary, releases farm, same build, old farm with or without a held release → correct.
- `heldRelease`: unlinked, missing, unverifiable, mismatched install → correct.
- `hub.report`: unlinked, refused serial, other pin, dev build, newer push, lym already run, failed send → correct for what `DownReason` shows. With a refused serial the hidden `BuildDown` wrongly says "not newer".
- `hub.repin`, `repinHeld`, `answerRepin`, `AskRepin`, `MarkRepin`: mark absent, key already pinned, tented peer, wrong protocol, no farm → **F4**.
- `sendRelease`, `sendBinary`, `sendChunks`: empty file, open failure, empty lym → correct.
- `setReleaseDown`, `setPinDown`, `markDown`, `markBuildDown`, `causeRefusal`, `newRelay`, `provision`'s waiting-lease refusal, `DownReason` → correct.

farmserve
- `takeReleaseHeld`, `releaseStore.take`: empty key, bad key, other key, pin write failure → correct.
- `takeRepin`, `repin`, `dropUnverified`, `dropUnpinned`: same key, other key, write failure → correct for the repinning connection; other connections are **F6**.
- `takeReleasePush`, `verifyPushed`, `pushRefusal`: no pin, other key, older serial, refused serial, running release, a second holder while one is pending → **F1**.
- `receivePlugin`, `add`, `checkPlugin`, `storeRunningRelease`, `takeReleaseUpdate`: bad chunk, bad tree, repin mid-tar, failed store, two overlapping releases → **F2**.
- `releaseStore.store`: each rename failing → correct. A kill between the renames is in **F5**.
- `updater.swap`: probe failure, each rename failing, store failure → **F3**, **F5**.
- `await`, `claimed`, `giveUp`, `pendingSerial`, `updater.add` → correct.
- `connected`, `keepsPrevious`, `restorePrevious`, `RefuseStoredRelease`, `promotePrevious`: with and without previous, write failure, cut promotion → correct. A cut leaves a `lym-release.aside-*` directory that no sweep removes (NIT).
- `running`, `hello`, `offerRelease`, `sendRelease`, `sendReleasePart`, `watch`, `requestUpdate`, `refuseRunsAside` → correct.

Others
- `farmRefuseReleaseCommand`: 2 and 3 arguments, bad flag → correct.
- `runFarmStart` with `repin`: tent, unlinked, start lock held, SSH failure, ask failure → correct.
- Start script: `probe`, `probe_release`, `refuse_release`, `run_previous`, held lock, cut promotion, refused pairing build → correct except **F5**.

**Findings**

**F1 — MEDIUM, design.** `internal/farmserve/push.go:519` (`pushRefusal`): a second holder of the release the farm is already taking is refused for good on that connection, and is never asked again.
- Case: two listeners report together, for example after a farm restart, both with pending serial 0, and both push serial N.
- A begins the update. B hits `N <= max(running, N)` and gets `refusePush`, with the false way forward "deploy a newer signed lym".
- B never reaches `begin()`, so it is not added to `u.blocked` and its connection is never closed.
- If A then drops mid-upload, or its swap fails for a retry cause (rename, store, disk), B stays down and nobody pushes N again until B's connection drops.
- The update path this replaces put a second caller in `blocked` (`update.go`, `begin`).

**F2 — MEDIUM, design.** `internal/farmserve/push.go:581-613` and `release.go:242` (`store`): the "newer than running and pending" rule is checked only at push time, so a later-finishing older release replaces a newer one.
- `receivePlugin` rechecks only the pin after the tar arrives, and `store` checks only the pin.
- Case 1: A pushes serial 10 with another lym, its plugin tar still arriving. B pushes serial 20 with the running lym, which passes and is stored through `storeRunningRelease`. A's tar then completes, `begin` accepts it, and the swap stores serial 10 over 20 and runs the older lym.
- Case 2: two same-lym releases, 30 and 20, overlap. Whichever finishes last is stored, so 20 can replace 30.
- D5 requires a serial above the running and pending ones.

**F3 — LOW, design.** `internal/farmserve/update.go:475-523` (`swap`): a failed rename or store destroys the earlier-release fallback the farm already had.
- Case: the farm runs R1, and `lymfarm.previous` with its record holds R0.
- `keepStoredAsPrevious` overwrites R0's record with R1, then `rename(own, previous)` overwrites R0's binary.
- On a store failure, `restoreOwn` moves previous back and `dropCopy` removes the record, so R0's binary and record are both gone.
- If only the first rename fails, R0's binary stays but its record is dropped.
- `farmserve/doc.go` says a release that cannot be stored leaves the binaries and stored release as they were.
- If R1 later fails its probe, there is no fallback.

**F4 — MEDIUM, design.** `internal/farmlisten/repin.go:369-394` (`repinHeld`) and `update.go:225-239` (`repin`): a repin that changes nothing leaves its mark, which later repins the farm back against another machine's key.
- Case: the farm already pins A's key and an operator runs `--repin` on A. `repinHeld` passes `pinned=""`, so the frame is sent and the mark stays. The farm changes nothing and keeps the connection.
- The operator then repins to B's key from machine B. Only B's connection is closed.
- At A's next reconnect, which may be days later, the mark exists and the Hello pin is B, so A sends `Repin(A)`.
- The farm flips back to A, drops B's release and clears the refused records, with no operator asking (D4: "nothing else replaces or clears it").

**F5 — LOW, design.** `internal/gatecli/pair.go` (release branch of `startScriptRun`) with `update.go:496-514`: a server killed between swap's two renames makes the next start record the healthy running release as refused.
- State left: no installed `lym`, `lymfarm.previous` is R1's lym, R1 is stored, and a copy of R1 is in the previous record.
- `probe_release "$server"` fails on the missing file (status 1), and `installed` is empty.
- The previous probe passes, so `refuse_release -previous` records R1's build and serial as refused, promotes the copy of R1 and runs it.
- The farm then runs a release its own update record refuses, so `pushRefusal` rejects any later release with that lym.
- A missing installed server is not a failed probe of the release.

**F6 — LOW, design.** `internal/farmserve/connection.go` (`takeRepin`): a key change closes only the repinning connection.
- A connection of the old key keeps its grant, although D4 says a listener whose key differs is refused runs.
- A connection already refused for holding the new key stays refused until it happens to drop.
- A server restart after a push of a new lym clears both. A repin with no newer release to push leaves them.

**Tool calls**
- `sed`/`grep` of `gatecli/farmssh.go` `runFarmStart` and `farm.go` `farmReleaseMachine`: the manifest had only the diff hunks, and I needed the early returns around `AskRepin` and which path `Machine.Lym` is.
