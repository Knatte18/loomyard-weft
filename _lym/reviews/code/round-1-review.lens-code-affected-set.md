```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced what reads, calls, asserts or describes it, and judged whether the diff left that set right.

**Per change, the set found:**

- **`waitForAccountRoom` in `start` (`run.go:677`)**
  - Its callers are `Start` and `StartSession`.
  - The `StartSession` callers are `shuttlecli/agent.go:99` (operator agent), `orchcli/start.go:937,955,964`, `loomshed/samplersession.go:224` and `landingshed/prsession.go:82`.
  - Covered for runs. Not covered for the operator agent: see F1.
- **New unbounded wait in `accountroom.go`**
  - `cmd/lym/daemonwakeups_test.go` list: covered.
  - `pattern/PATTERN-daemon-wakeups.md` "What counts": covered.
  - The PATTERN.md one-liner needs no change.
- **`LaunchRoomKeeper` and `LaunchRoom` types**
  - Implemented by `claudeengine` (compile assertion at `launchroom.go:20`) and the test fake.
  - `shuttleengine/doc.go` "Account room": covered.
- **`AccountOverview.Waits` and `LaunchWait`**
  - Read through `hubgeom.ReadAccountOverview` (`beammodes.go:323`) by `beamcli/cli.go:424` and batten overview, both into `battencli.AccountLines`.
  - `AccountLines` rendering: covered.
  - `overviewaccounts_test.go` `TestAccountLines`: no wait row; the tests lens owns that.
  - The account-block description in `docs/reference/claude-accounts.md:278-281`: not updated (F2).
- **`sessionLedger.LaunchWaits` (`launch_waits` key)**
  - Written by `ReserveLaunchRoom` and pruned in `pruneRecords`, which `recordLaunch`, `recordPick` and `admitAndReserve` all call.
  - `sessionLedger` doc and `claudeengine/doc.go`: covered.
  - The ledger contents in `docs/reference/claude-accounts.md:303`: not updated (F2).
- **`admitAndReserve` extracted from `ReserveAccount`**
  - Behaviour is unchanged: hub and worktree match `c.worktree`, kind and model come from `session`, and the early returns are the same.
  - No doc names the old inline form. Covered.
- **Reservation taken by Prepare (`resolveLaunchAccount`)**
  - Unchanged code. The docs at `claude-accounts.md:175-185` describe the new path. Covered.
- **The stderr line and log keys**
  - Nothing asserts or parses them. Covered.
- **Commit messages:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed. No stencil is changed, and the directive declares no PATTERN changes.

**Findings:**

**F1 — MEDIUM, design. `internal/shuttleengine/run.go:677`, reached from `internal/shuttlecli/agent.go:99`.**
- An operator's agent session started with `lym shuttle agent` in a task worktree whose setting is `auto` now waits for account room.
  - It goes through `StartSession` → `start` → `waitForAccountRoom`.
  - `ReserveLaunchRoom` (`launchroom.go:62-80`) checks only the worktree kind and the `auto` setting, never the role or the caller.
- This contradicts the new doc line "the sessions of an orch or the operator do not wait" at `docs/reference/claude-accounts.md:185`.
- The verb refuses a pause instead of waiting it out because "a button click would show nothing while it did" (`agent.go:93-97`). The new wait has the same silent-hang problem and gets no such guard.
- Evidence: `agent.go:93-99`; `operatoragent/spec.go:76-82` (Unawaited, Interactive, `RoleAgent`); `launchroom.go:62-80`; `claude-accounts.md:185`.
- Fix: exempt the operator agent's spec from the wait (or have the verb refuse while no account admits it, as it does for a pause), or correct the doc line.

**F2 — LOW, consistency. `docs/reference/claude-accounts.md:278-281` and `:303`.**
- The account-block description lists every line kind the block shows but not the new `launch &lt;worktree&gt; &lt;kind&gt;: waits on account room …` lines. Line 182 adds them only in the pacing section.
- The ledger-contents sentence ("The ledger also keeps reservations and a record of each pick") omits the launch waits the ledger now keeps.
- Evidence: `claude-accounts.md:278-281`, `:303`; `sessionledger.go:43-44`; `overviewaccounts.go:49-55`.

**Tool calls:**
1. Grep across docs, pattern and internal for readers and descriptions of the changed behaviour, ledger and overview: the manifest held no doc-side readers.
2. Read `claude-accounts.md` 135–176 and 292–305, `hubgeom` `ReadAccountOverview`, the `beamcli/cli.go` overview render, and an overview-docs grep: the manifest lacked the overview consumers and the ledger doc.
3. Read `claude-accounts.md` 278–292, grepped `docs/overview.md` for the new files, located `TestAccountLines`, and grepped the ledger-contents sentence: to confirm the block description and test site.

I created no throwaway repositories.
