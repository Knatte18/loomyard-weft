```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set. For each change a card makes, I listed what reads or asserts it, and which cards cover that set.

**Affected sets**

- **Card 1** (deletes 5 `cmd/lym` files and 7 tests, moves their helpers into `main_test.go`).
  - Readers: the helpers' only callers are the deleted files, plus `walkCommands` in `clitree_test.go`, which stays. The comment at `main_test.go:7` names `exitcode_test.go`.
  - A search of `pattern/`, `PATTERN.md`, `contracts/`, `doc.go` files and `cmd/lym` found no other reference.
  - Covered by card 1 (step 5 updates the comment).
- **Cards 4, 6, 18, 25, 30–33** (delete tests or files).
  - Readers: only each test's own doc comment.
  - No guard list, `pattern/` file or doc outside the six packages names any of them.
  - Covered.
- **Card 8** (switches `serve_test.go`, `provision_test.go` and `ramroot_integration_linux_test.go` to package `farmserve`).
  - Readers: `export_test.go` and `export_linux_test.go` lose those callers.
  - No guard is keyed on these file paths. The only hit, `cmd/lym/networkmodule_test.go:158` (`a_test.go`), is a synthetic fixture path.
  - Covered by card 16 step 5.
- **Card 14** (deletes `listenersocket_integration_linux_test.go` and moves its subtests into `TestRunSession`, package `farmserve`).
  - Readers: the moved rows call `waitState` (listenersocket lines 64, 212–435), `askLease`, `startFarm`, `lose`, `grantedLease`, `runLease`/`ranLease`, `runResultsLease`/`resultsOutput`, `holds`, `requireRefusal`, `waitForRelease`, `emptyTree` and the generic `outcomeOf`.
  - `listenerdial_linux_test.go` (package `farmserve_test`) calls `waitState`.
  - Covered only in part (see F1).
- **Card 22 then card 25** (orchcli helper move, then 4 test deletions).
  - Readers: `refusalCase` (`refusal_integration_test.go:107`).
  - Files left with nothing in them: `reconcilenotifier_integration_test.go` (only declaration at :20) and `notifyhalt_integration_test.go` (`writeBeamAutonomy` :31 moves to the rig, its test at :46 is deleted).
  - `startHubOrchDaemon` and `postedMails` are also used by those two files; card 22 moves both.
  - Covered only in part (see F2).
- **Cards 3, 9–12, 23, 28, 29** (production rule moves).
  - Readers: no test parses the source of any changed production file; `notifierwiring_test.go` reads only `cmd/lym/main.go` and the `*cli/wiring.go` files.
  - Ratchet: only `internal/beamcli/dobbydeps.go` among the changed files is listed, and card 28 covers it.
  - Daemon-wakeups list: `lymnet/farmserve/connection.go` keeps its name (card 9).
  - Covered.
- **Cards 2, 8, 17, 22, 27** (rig files).
  - Readers: the rig helpers' callers stay in the same package and under the same build constraint, except where F1 says otherwise.
  - Covered.

**Findings**

- **F1 — MEDIUM, consistency, card 14 (`_lym/plan/14-farm-run-session-flow.md`).** The moved rows need the file's helpers, but card 14 deletes them.
  - The subtests of `TestSocketWithAFarm` go into `TestRunSession` in package `farmserve`. They still call `waitState`, `askLease`, `startFarm`, `lose`, `grantedLease`, `runLease`, `ranLease`, `runResultsLease`, `resultsOutput`, `holds`, `requireRefusal`, `waitForRelease` and `emptyTree`. Card 14's Delete list removes every one of these.
  - `waitState` goes only to `listenerdial_linux_test.go`, which is package `farmserve_test`, so code in package `farmserve` cannot call it.
  - The generic `outcomeOf[T]` cannot fold into the rig's `outcomeOf(t, <-chan leaseEnded)`.
  - No card puts these helpers in `rig_linux_test.go`.
  - Evidence: `lymnet/farmserve/listenersocket_integration_linux_test.go:30-167` and the call sites at 64–435; `runsession_integration_linux_test.go:622`.
- **F2 — MEDIUM, consistency, card 25 (`_lym/plan/25-orchcli-beam-flows.md`).** Card 25 leaves two files empty and one helper with no home.
  - Deleting `TestOrchIntegration_Refusals` leaves `refusal_integration_test.go` holding only `refusalCase`. The refusal rows that move into `TestOrchInBeam` need that helper, and no card moves it to the rig.
  - Deleting `TestReconcileNotifierFor` empties `reconcilenotifier_integration_test.go`.
  - Deleting `TestNotifyHalt_CarriesTheRunsAutonomy` empties `notifyhalt_integration_test.go`, because card 22 already moved `writeBeamAutonomy` out of it.
  - Card 25 deletes none of the three files and does not cover moving `refusalCase`.
  - Evidence: `internal/orchcli/refusal_integration_test.go:28,107`; `reconcilenotifier_integration_test.go:20`; `notifyhalt_integration_test.go:31,46`.

**Tool calls**

1. A search of the repo for the names of removed or moved test files and tests, to find readers outside the manifest.
2. A search of `cmd/lym`, `pattern/` and the testkits for guard lists keyed on the six packages' file paths, which the manifest did not cover.
3. A search for tests that read the source of the production files the rule cards change, and the contents of `notifierwiring_test.go`.
4. The declarations of the orchcli test files cards 22 and 25 touch, and the users of the helpers card 22 moves, which the manifest did not hold.
5. The build tags of the rig source files, and the header of the tier-purity guard.

I created no throwaway repository.
