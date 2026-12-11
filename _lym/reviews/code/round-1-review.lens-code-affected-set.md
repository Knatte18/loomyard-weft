```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced each changed symbol, behaviour and doc in the diff to everything that reads or describes it.

**Affected set, per change**

- **`SessionSignal.AuthFailed`** (`sessionsignal.go`)
  - Set by `claudeengine/signals.go:172`, pinned by `signals_test.go`. Covered.
  - Faked by `fakes_test.go` `AUTHERR`. Covered.
  - Read by `apierrorretry.go` and `refusedResume`. Covered.
  - Every other reader of `SessionSignal` builds its value without the field; `shuttlecli/cli_test.go:743` stays correct.
- **`refusedResume` excludes `AuthFailed`** (`apierrorretry.go:179`)
  - Wait path at `apierrorretry.go:100`. Covered.
  - `Runner.RefusedResume` at `session.go:331`, read by `orchcli/session.go:122` and `orchengine/restart.go:74`. Behaviour changes, see F2.
  - Load-turn path at `loadturn.go:322`. Behaviour changes, see F1.
  - Load-turn path at `loadturn.go:348`, which builds a bare signal without `AuthFailed`. Only reachable if a Claude `StopFailure` also yields an `EventStop`. I did not confirm that, so no finding.
- **`relaunchLogin` kind** (`accountrelaunch.go`)
  - The only switch over the kinds is in `relaunchSpec`. Covered.
  - `endFailedRelaunch` and `relaunchAfterLoadHold` do not switch on the kind. Covered.
- **`LoginRenewer` interface**
  - Implemented by `claudeengine.Claude` and by the test fake.
  - Codex does not implement it; the capability is optional. Covered.
- **`loginWatch` on `Run`**
  - Read and written only in `apierrorretry.go` and `loginrestart.go`.
  - `reseedAfterRelaunch` leaves it alone on purpose. Covered.
- **`accountAccessToken` → `readLoginToken` / `usableAt`** (`selfreading.go`)
  - Called by `refreshStaleReading` and `selfreading_contract_test.go:98`.
  - Error texts are unchanged: "read the credentials file: …", `errNoAccessToken`, and the expiry text.
  - A zero expiry is still usable. Covered.
- **`configuredBinary`**
  - Used by `OperatorLaunch` (same logic as before) and `RenewLogin`. Covered.
- **New `[tenter]` notice and the `lym claude login` way forward**
  - Built by `loginStep`, including the area variant.
  - No stencil or doc quotes the notice. Covered.
- **Docs**
  - The `shuttleengine/doc.go` and `claudeengine/doc.go` paragraphs were added.
  - `docs/reference/claude-accounts.md:368-369` ("The token is never renewed") is about the usage self-reading and stays true in that context.
  - No PATTERN entry names this change, and the directive declares no PATTERN changes. Covered.
- **PATTERN-child-processes**
  - `runAuthStatus` logs the spawn and the teardown at Info and waits on the child with `cmd.Run`.
  - It is short-lived and synchronous, so it needs no `runproc` record. Covered.
- **PATTERN-shuttle-provider-seam**
  - `shuttleengine` gains no Claude specifics; `authentication_failed` stays in `claudeengine`. Covered.
- **PATTERN-test-speed**
  - `loginrenew_test.go` is tier0 and uses a stand-in for the command, so it spawns nothing.
  - The new rows in `accountrelaunch_test.go` stay inside the existing table. Covered.
- **Commit messages**
  - `68722570f` is a test-only fix of the new row, and its subject describes it.
  - No `Pattern-Departure:` or `Loosened-Check:` trailer is present, and none is needed. Covered.

**Findings**

- **F1 — MEDIUM, design.** Location: `internal/shuttleengine/loadturn.go:322`.
  - `refusedResume` now never matches an `AuthFailed` turn end, so the load-turn path takes such a turn end to `watch.apiErrorRead` and retypes after a backoff.
  - That path has no login renewal. A tented start that resumes a session, or a fresh tented start, whose login has already lapsed never gets renewed or noticed. Before the change, a resumed one was at least started fresh.
  - Only the Wait path (`retryAPIError`) renews. The decision asks that a tented session whose token expired be renewed outside the tent, or else get one notice.
  - Evidence: `loadturn.go:314-326`, `apierrorretry.go:179`, `loginrestart.go:368-394`.
- **F2 — MEDIUM, scope.** Location: `internal/orchengine/restart.go:61-75`.
  - The orch watcher asks `Runner.RefusedResume`, which now returns false for an `AuthFailed` turn end (`session.go:331` → `apierrorretry.go:179`).
  - The orch session is watched for tenting restarts (`restart.go:97`, `tentingCheckEvery`), so it can run tented. Yet it gets neither a renewal nor the `lym claude login` notice when its login lapses.
  - The renewal is wired only into shuttle's `Run.Wait`, which the orch does not go through.
  - The board entry and the decision cover any tented Claude session. The diff and its change description leave the orch out without saying so.
  - Evidence: `orchengine/restart.go:55-75,97`, `session.go:294-333`.

Tool calls:
1. Grep for relaunch kinds, capability-interface users, `refusedResume` and `ModelRejected` users, `accountAccessToken` tests, and docs on credentials. I needed every caller and reader outside the manifest.
2. Read `loadturn.go` 300–360, `session.go` 300–335, the refused-resume lines in `shuttleengine/doc.go`, and the token lines in `docs/reference/claude-accounts.md`. These are the callers of `refusedResume` and the docs, which the manifest lacked.
3. Grep for `StopFailure` in claudeengine, the `RefusedResume` signature, and the activity `APIError` source. I needed to know whether `StopFailure` reaches the `loadturn.go:348` events path.
4. Grep for the `StopFailure` hook mapping and the `RefusedResume` callers. I needed the out-of-package readers of the changed behaviour.
5. Read `orchengine/restart.go` 40–100. It is the orch watcher's use of `RefusedResume`, one hop beyond the manifest.

I created no throwaway repositories.
