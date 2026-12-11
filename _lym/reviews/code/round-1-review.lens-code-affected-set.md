```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, find what reads or asserts it and check whether the diff left any of it wrong.

**Affected set per change**

1. **`Tenting` interface gains `PlacedPanes`** (`internal/creelengine/tenting.go:32`).
   - The real implementer is `hubTenting`. The compile assertion is at `internal/creelcli/tenting.go:28` and the wiring at `internal/creelcli/daemon.go:115`. Covered.
   - The test fake `tentingFake` gains the method at `internal/creelengine/tenting_test.go:34`. Covered.
   - No other implementer turned up in `internal` or `cmd`. Covered.
2. **`resolve` now refuses a tented peer whose placement disagrees** (`internal/creelengine/server.go:331-339`).
   - The daemon tests that run with a tented sender are `TestDaemon_TentedSenderMail` and `TestDaemon_CrossHubTentedMail`. In both, the fake now places the test process's pane. Covered.
   - The Store-level rows (`tenting_test.go:149-157`, `:281`) never pass through `resolve`. Not affected.
   - `server_test.go` passes a nil `r.tenting` unless a test sets one, and with nil the check is skipped. Not affected.
   - `peer_netns_linux_test.go` tests `peerProcess` alone. Not affected.
   - Every non-deliver/confirm, non-broker verb goes through `resolve` (`server.go` serve, lines 286-305). That includes `read`, `inbox`, `log`, `hook-read` and `hook-wait`. These are therefore also refused to a tented peer that fails placement. The test change at `tenting_test.go:285` shows this. Not covered: see finding 1.
3. **The ancestry walk moves into `firstAncestor`**, shared by `paneOfPeer`, which is reached through `PaneOf`, `resolveSender` and `senderTented`. The behaviour is unchanged and the existing `TestResolveSender` rows still exercise it. Covered.
4. **New refusal messages.** No stencil, doc or fixture quotes them. Only the new test rows assert them. Covered.
5. **Package docs.**
   - The added lines in `internal/creelengine/doc.go` and `internal/creelcli/doc.go` match the code.
   - The `internal/creelengine` line in `docs/overview.md:432` already lists "sender identity". It needs no change.
   - Covered.
6. **PATTERN entries.**
   - `PATTERN-agent-addressing` describes tented-to-untented mail and still reads true.
   - `PATTERN-lym-files:97` describes the identity directory, which the diff does not change.
   - The directive declares no PATTERN changes, so "Declared PATTERN changes landed" raises nothing.
7. **Commit message** (`1a1586120`): it matches the diff (the rename, unnamed-pane and unrecorded-pane refusals, and the unreadable-records refusal). It carries no trailers and none are needed: there is no departure, no loosened check, and this is no bug-fix `Root-Cause` case.

**Findings**

1. **MEDIUM, design.** Location: `internal/creelengine/server.go:331-339`.
   - **Summary:** The placement refusal sits in `resolve`, so it refuses every resolved verb, not only posts. A tented strand whose pane no identity record binds now loses `read`, `inbox`, `log`, `hook-read` and `hook-wait` as well. Such a strand is one added before records were kept. With every read refused, it can no longer receive any mail, and nothing in the daemon docs or the change description says so.
   - **Evidence:**
     - `server.go:286-305`: only `VerbDeliver`/`VerbConfirm` and broker verbs skip `resolve`.
     - `internal/creelengine/tenting_test.go:285`: the test comment reads "A sender refused at placement is refused every verb", and the test moved to `store.Log` for that reason.
     - `internal/creelengine/doc.go:85-89` and `_lym/landing/summary.md` (its "Design decisions" section) speak only of refusing the sender or the request.
   - **Fix:** Either confine the check to the verbs that send or sign (post, reply, inject, forward, interrupt), or state in `doc.go` and the change description that every verb is refused, and why.

Throwaway repositories: none created.

Tool calls:
1. Searched for `Tenting` implementers and users and for PATTERN/docs text on identity records. My context lacked the full implementer and fixture set.
2. Searched for the creelcli `Tenting` wiring, tests mentioning tenting, and docs on creel sender placement. My context lacked the daemon wiring site and other tented tests.
3. Searched `server_test.go`, the netns test, the cmd/tenting tests and `docs/overview.md` for tented daemon use. I needed to confirm no other test reaches the new check.
