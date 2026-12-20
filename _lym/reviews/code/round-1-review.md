---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/tendercli/cli_test.go:866
    summary: On the shared hub, rows HubScopeIgnoresTaskSlugEntry and HubScopeHeldByHubEntry can pass on the process-wide gate the row before left installed, so a silently failed InstallNetworkGate no longer fails them as it did when each row had its own hub
    fix: "In the childTests loop of TestInstallNetworkGate_TellsThePairsSlugAndInstallsNothingOutsideAHub (cli_test.go:866-883), make each row's GateCovered check depend on its own install. Before the row's InstallNetworkGate call, add `t.Cleanup(pauserecord.InstallGate(<decoy>))`, where <decoy> is a pauserecord.Gate whose GateCovered reads the opposite of tt.wantCovered. Build it over a record path of its own under t.TempDir() (not the hub's), holding a live hubEntry when tt.wantCovered is false and no live entry when it is true, written with pauserecord.Update. Then a row whose install fails silently reads the decoy's answer and fails. Unverified: that a bare pauserecord.Gate{Geometry: pauserecord.Geometry{RecordPath: p}} with no strand or exemption reads covered under a hub entry; hold.go:299-306 shows covered() goes through g.waiter(nil).covering, whose exemption rules were not read. If it does not, give the decoy the strand of a row that reads covered, such as \"not a strand\". Also unverified: that the test still fails once InstallNetworkGate is broken to return early."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: internal/tendercli/cli_test.go:3
    summary: The file header says each step resets the pause record state it asserts on, but the pause, repeat-pause, status, refusal and resume steps at cli_test.go:258-346 build on the hub entry the step before left standing
    fix: "Change header lines 3-4 to name which steps reset, e.g. `// Each test is an ordered flow over one hubforge hub with one pair and no agents running;` followed by `// a step that needs a fresh pause record sets the live entries it reads, and the steps of one pause build on the record the step before left;`. Keep the rest of the header as it is."
---

### [MEDIUM] Two process-kind rows pass on the previous row's installed gate

**Location:** `internal/tendercli/cli_test.go:866`

**Issue:** `InstallNetworkGate` returns without installing when it cannot resolve the cwd or the board's lym is missing (`gate.go:64-80`), so the gate installed earlier stays in place.
Now that every row shares the hub `h`, the gate one row leaves reads the next row's live entries.
- Row `HubScopeIgnoresTaskSlugEntry` (`:856`) wants `false` under `[pairEntry]`. Row 1 leaves a gate with slug `child` on `h`, and `pairEntry` does not cover `child`, so that gate also reads `false`.
- Row `HubScopeHeldByHubEntry` (`:857`) wants `true` under `[pairEntry, hubEntry]`. Row 2 leaves a gate with slug `""` on `h`, and `hubEntry` covers it, so that gate also reads `true`.

At the base, each leftover gate read its own row's hub record, which gave the opposite answer, so a failed install failed the row.
The fork reported row 2; I traced row 3 the same way and found it masked as well.
The other rows are no weaker than at the base.
This is the focus question on whether each row still depends only on the state it sets: for these two rows it does not, because the process-wide gate is state that no row resets.
The goal allows sharing a fixture only where a step resets the state it asserts on, so this is MEDIUM rather than LOW.

### [LOW] File header overstates the per-step reset

**Location:** `internal/tendercli/cli_test.go:3`

**Issue:** The header says every step resets the pause record state it asserts on.
Only the folded steps reset it: `setLiveEntries` runs at `:229`, `:246`, `:256`, `:434` and `:453`.
The original pause steps do not. At `:273-346`, the repeat pause, status, `--status` refusal and resume all assert on the hub entry that the first pause at `:258` wrote.

## Focus settlements

- Mapping removed assertions to kept steps: every assertion of the five removed tests is in the flow with the same comparison.
  These are the runner geometry (`:223`), already-paused and `--hold` (`:230-243`), `PausePair` (`:247-255`), the catch-up (`:435-452`) and failed pushes (`:517-550`).
  Each starts from the state it needs:
  - the already-paused and `PausePair` steps seed or clear `Live` first;
  - `Resumed` is still empty when `:340` checks for exactly one resumed entry, because `setLiveEntries` only replaces `Live`;
  - the catch-up runs with no live entries and no hold.
- State carried through the pause flow: the four extra batten records the catch-up writes stay on the prime as untracked files.
  `commitRunIntent` stats and commits only the named slug's path (`runintents.go`), and the Bolt-hold resume reads only `pairSlug`'s records.
  So no later assertion can pass because of them.
  This settles the summary's "To check by hand" item: not a defect.
  The failed-push step now runs after real pushes. A failure recorded earlier would make its empty-array check or its `len(rows) != 1` check fail, so the step is no looser than it was on a fresh hub.
- Network gate rows: the board rows are clean.
  Each row's `t.Cleanup(probeDone)` and the parent's `pairProbeDone()` leave no marker for the next row, and the slugs `child` and `""` tell the rows apart.
  The process-kind rows set their live entries and environment through `setLiveEntries` and `t.Setenv`, but not the installed gate: see F1.
- A failed step ends its flow: the folded steps report a mismatch with `t.Errorf` and go on.
  The next step then resets `Live` before it reads, so a failed step leaves no wrong state that a later step asserts on.
  F1 is the one exception.
- Change description against Measure: the before figure of 454 is the tier2 baseline in `lym gate report` package_costs.
  The after figure of 412 processes and git calls is the tier2 latest for this slug, from the "tiers 2 targets" call on `septim`, which discovered 50 tests and passed 50.
  The top-level count falls from 15 to 10, by the `^func Test` lists at the base and at HEAD.
  The claims that only one hub copy remains in the gate flow and that the pairless template is no longer built match `cli_test.go:817-820`.
  The claim that copying a hub costs few git calls fits the figures: 17 hub copies were removed for 42 processes.
- Comments and names: the new comments follow scribe, apart from F2.
  `TestPauseResumeAndRevive_WriteLiftRefuseAndTellOverTheHub` still describes its flow, with status and the catch-up falling under its "tell" and "write".

## Rejected

- None of the forks' findings were rejected. The affected-set and scope lenses raised none.
