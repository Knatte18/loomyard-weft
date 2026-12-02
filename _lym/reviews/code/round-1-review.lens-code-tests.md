```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, I named the test that would fail if it broke.

**Behaviour → pinning test**

1. The listener sends a farm of another build an UpdateRequest and chunks rebuilt in offset order, and records the farm as down → `TestAFarmIsSentTheFarmServerBinaryBesideLymWhenItsBuildDiffers/AFarmOfAnotherBuildIsSentTheBinaryAndIsDownUntilItConnectsAgain`.
2. The listener sends a farm of its own build the Provision → the same test, subtest `AFarmOfThisBuildIsSentTheProvision`.
3. An unreadable `FarmBinary` keeps the farm down with the cause → subtest `ABinaryThatCannotBeReadKeepsTheFarmDownWithTheCause`.
4. An empty `FarmBinary` sends nothing → every existing farmlisten provision test, since all of them leave it empty.
5. If `sendBinary` fails, the connection is closed → none (LOW, below).
6. `DownReason` puts the down cause before the protocol mismatch → `TestDownReason/AnUpdateOfAFarmOfAnotherProtocol`.
7. `newRelay` puts the down cause before the protocol mismatch on the lease path → none (finding).
8. A caller of another build gets its leases refused → `TestACallerOfAnotherBuildIsGrantedNoRun/ARefusedUpdateRefusesTheCallersLeasesAndSaysWhy`.
9. A refused update is told to the caller as a down ProvisionState → the same subtest.
10. An update request naming the farm's own build is ignored → subtest `ACallerOfTheFarmsBuildLeasesOnceItsProvisionIsMet`.
11. An update request with an invalid SHA-256 is ignored → none (LOW, below).
12. `updateRefusal` (never swapped, refused build, within the bound, past the bound) → `TestUpdateRefusal`. The bound also holds across a re-exec → `TestUpdate/ACallerOfAnotherBuild…`, where the first hub reads "takes at most one per 10m0s".
13. A refusal inside the bound closes the connection when the bound ends (`closeAt`) → none (finding).
14. An update asked for while another is pending is refused, and that connection is closed once the pending one ends → none (finding).
15. A draining scheduler refuses an update → none (LOW, below).
16. `receive` gives the update up on a chunk out of order, past the size bound, undecodable, or not matching the SHA-256 → none (finding).
17. A lost connection gives up a partly sent update (`leave`) → none (part of the receive finding).
18. The update hold holds every new grant, names the update in the queue report, and lifts → `TestScheduler/AnUpdateHoldsEveryNewGrantUntilItEnds`. A held lease is not granted while pending → `TestUpdate/ACallerOfAnotherBuild…`.
19. The swap waits for the active run to end → `TestUpdate/ACallerOfAnotherBuild…`, through the active run and the marker.
20. The swap waits for provisions in progress, and a provision is refused while the swap holds → none (finding).
21. Probe passes → previous binary kept, new one put in place, re-exec with `-swapped` and the same pairings, the run served → `TestUpdate/ACallerOfAnotherBuild…` (`checkInstalled`, `running`, `checkRuns`).
22. A dirty-tree-only build difference updates the same way → `TestUpdate/ACallerOfAnotherBuild…`, whose second binary is the build with "dirty" appended.
23. A failed probe (exit 5) leaves the old server serving and the farm down with the cause → `TestUpdate/AnUpdateWhoseProbeFails…`.
24. A probe that prints another handshake version is refused, and a probe exit-4 machine failure gets its own message → none (LOW, below).
25. The previous binary is removed after the first connection → `checkInstalled` in `TestUpdate/ACallerOfAnotherBuild…`.
26. The previous binary stays until that first connection → only indirectly, through `TestUpdate/AnUpdatedServerWhoseStartProbesFail…`, since the rollback would fail if the previous binary were gone.
27. A swapped start whose start probes fail restores the previous binary and records the refusal, and the restored server serves the next run → `TestUpdate/AnUpdatedServerWhoseStartProbesFailPutsThePreviousBack…`.
28. `restorePrevious` with no previous binary returns an error → none (LOW, below).
29. A non-swapped start, or a handed pairing, clears the refused build (`forgetRefusedUpdate`) → none (finding).
30. A start removes the `.update-*` leftovers → none (LOW, below).
31. `gatecli` wires `FarmBinary` from `selfexec.FarmBinary` → none (LOW, below).

**Findings**

- **MEDIUM / design** — `internal/farmserve/update.go:221-249` (`receive` / `add`). No test drives a chunk out of order, a binary past `maxUpdateBytes`, or a binary whose SHA-256 differs from the one asked for. These are the integrity checks at the trust boundary that keep a corrupt or substituted binary from reaching the probe and swap. Every update test streams a matching binary in order. Evidence: `update_integration_linux_test.go:590-684` and `update_test.go:706-805` only send valid streams.
- **MEDIUM / design** — `internal/farmserve/update.go:193-198` and `:322-325` (`begin` pending branch, `giveUp` closing `blocked`). A second caller asking for an update while one is pending should be refused and have its connection closed once that update ends. No test covers this. `TestUpdate` has the second hub ask while nothing is pending, and the first hub's own build matches, so this branch never runs.
- **MEDIUM / design** — `internal/farmserve/update.go:89-96`, `serve.go:228-231`, `handoff.go:184-185` (`forgetRefusedUpdate`). Nothing tests that a start from the shortcut, or a handed pairing, clears a refused build so its caller may try again. The change description names this as the way forward for a refused build. `AnUpdatedServerWhoseStartProbesFail…` gets around the refusal by switching the caller back to the farm's build, not by a restart.
- **MEDIUM / design** — `internal/farmserve/provision.go:238-279`, `:288-291` (`enterProvision`, `holdProvisions`, `releaseProvisions`). There is no test that the swap waits for a provision in progress, or that a provision is refused while the swap holds. A broken wait would cut a package install short.
- **LOW / design** — `internal/farmserve/connection.go:179-189` (`closeAt`). Nothing checks that a caller refused inside the bound has its connection closed when the bound ends, so it asks again. `Options.After` and `Now` are injectable, so a tier0 row is feasible. The integration test only checks the down text.
- **LOW / design** — `internal/farmlisten/relay.go:103-106`. The lease path now reports the down cause before the protocol mismatch. `relay_test.go:20-27` covers only a protocol-1 farm with no `Down`, so reversing the order again fails no test. The `TestDownReason` row pins only `state.go`.
- **LOW / design** — `internal/farmserve/update.go:413-419`. Neither the refusal for another handshake version nor the exit-4 machine-failure refusal of an update's probe is covered. Only the exit-5 path is tested (`update_integration_linux_test.go:656`).
- **LOW / design** — further uncovered branches:
  - `update.go:183-185`: the draining refusal in `begin`.
  - `update.go:430-432`: `restorePrevious` with no previous binary.
  - `update.go:98-110`: the `removeUpdateLeftovers` sweep at start.
  - `connection.go:148-151`: an update request with an invalid SHA-256.
  - `farmlisten/update.go:180-184`: closing the connection after a failed send.
  - `gatecli/farm.go:149-152`: the `FarmBinary` wiring. The grep for `FarmBinary` in gatecli tests hit only `pair_integration_linux_test.go`, which I did not open, so this one is unconfirmed.

The new tests I checked take their expected values from literals or independent hashes, and none is tautological. I found no test that duplicates another.

Tool calls:
1. grep of `relay_test.go` and of the test files that mention the new helpers: my context did not show whether any test covers the `newRelay` reorder or the new update helpers.

I created no throwaway repositories.
