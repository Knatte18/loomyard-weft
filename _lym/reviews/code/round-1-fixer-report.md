---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The new subtest asserts INFO once and DEBUG zero times, not once: git lists the removed worktree as prunable on the second Strands call, so that call never reaches it. The removed rows asserted the same zero for a gone directory."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The spaced-title and empty-title lines carry bash as the current command and read not live, not claude and live: a split that lost the current command would still read a claude row live, so the proposed rows would pass with the defect in place."
---

# Fixer report, code round 1

## What changed

Commits: `d18f89cbf` (F1, F2, F3, F5, one group), `c9e5e72ff`, `bf83ee2dd`, `da05d4789` (self-check).

- **F1** — `internal/reedengine/serverpanes.go`: the listing format carries session id, server pid and creation time, and `SessionStrands` judges a copy of the state through `bindingsHeldIn`.
  Beyond the fix key, that copy also gets the conflicting-binding clear the status read applies on load, since the finding's claim ("same rules as `Status`") failed on that rule too.
  The four recordings were regenerated over real tmux with the recording command they name.
  New test `TestListServerPanes_HoldsOnlyTheBindingsTheStatusReadKeeps`.
- **F2** — `internal/creelcli/delivery_test.go`: `stubListing` and the `strands`/`listErr` stub fields are gone, and the production `listServer` runs over recordings.
  The unverified fact: a replay cannot answer a live listing out of recorded order, and each recording lists one session.
  The test therefore cuts `session-start-stop` to its first successful listing and the pane-age read after it, and the prime strand now reads dormant (`Loosened-Check` trailer).
  The listing failure is provoked by making the hub's config directory unreadable, since the pair has no config directory of its own.
  `internal/creelcli/delivery.go`: the `listServer` field comment no longer says a test stubs it.
- **F3** — new subtest `ADirectoryRemovedWhileListingIsATeardownAtInfo`; the real listing does fail once the directory is gone (`hubgeom.ReedGeometry` stats `.git`).
  The change description's bullet is replaced.
- **F4** — the unverified fact: without the `t.Setenv` line, `TestSessionNameDrift_UnreadableTranscriptReportsNoneAndLogs` fails in a session that sets `CLAUDE_CONFIG_DIR`.
  The line stays and the change description names it as a test-isolation fix, which is the fix key's fallback.
- **F5** — spaced-title, empty-title and unparseable lines added to the listing table.

`lym loom validate-description` passes.
`lym gate test --tier 1` passed on `reedengine`, `creelcli`, `tmuxrec`, `claudeengine`, `loomcli` and `battencli` after `d18f89cbf`'s content, and on `reedengine` and `creelcli` after the last commit.

## Red-checks

Each was run with the covered code broken, failed, and the code was restored.

- `TestListServerPanes_HoldsOnlyTheBindingsTheStatusReadKeeps`: without the `bindingsHeldIn` call, `AnotherSessionID`, `AnotherServer`, `AnotherCreationTime`, `TheShellPanesID` and `AnIDAnEarlierStrandClaims` read live.
  With the strands slice shared instead of cloned, they report a changed caller state.
  `TheListedIncarnation` is the control row.
- `TestListServerPanes_ReadsEachStrandsLivenessFromOneListing`: with the field split off by one and the tail trimmed, `title-with-spaces` and `empty-title` read live.
- `TestHubDelivery`, listing subtest: without listing reuse it counted 2 listings, and without the `PanePID` mapping the pids mismatched.
- `TestHubDelivery`, listing-failure subtest: with the listing error returned unwrapped, the error no longer named the worktree.
- `TestHubDelivery`, no-server subtest: with a listing taken for a worktree without state, it counted 1.
- `TestHubDelivery_SkipsAWorktreeThatNoLongerResolves`: the three `.git` rows failed without the `PanePID` mapping, and `ADirectoryRemovedWhileListingIsATeardownAtInfo` failed with the listing error returned unwrapped.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency 1, MEDIUM (`clearConflictingPaneBindings` doc named one run site): fixed, `c9e5e72ff`.
- fix-consistency 2, LOW (`PaneGeneration` doc named one reader): fixed, `bf83ee2dd`.
- fix-proposal 1, LOW (change-description sentence on window names): fixed in `_lym/landing/summary.md`.
- fix-proposal 2, LOW (delivery tests now skip off Linux, unrecorded): fixed, `Loosened-Check` trailers in `da05d4789`.
  The skip itself stays: no recording made on another OS exists.
- fix-proposal 3, LOW (`runningStrand` hand-builds a reed record): disputed.
- fix-affected-set 1, LOW (new hand-written tmux answers in `serverpanes_test.go`): deferred.
  Its `runningStrand` part is fix-proposal 3.

## Disputed

- **fix-proposal 3** — premise false.
  The record is written by reed's own writer, `reedengine.SaveState`, which `pattern/PATTERN-test-stand-ins.md:22` asks of a record of another module.
  The test edits no byte of it, and the values are the module's declared types.

## Deferred

- **fix-affected-set 1** — the new rows add lines to reedengine's `fakeTmux`, whose answers are typed by hand, against `PATTERN-test-stand-ins`' "No change adds a stand-in this rule forbids".
  `docs/research/no-fake-other-modules/shuttle-reed.md:152` keeps `fakeTmux` as the one tmux stand-in and leaves recording its answers to a sweep.
  Recording these rows needs new tmux scenarios, and an unparseable line cannot come from real tmux.
  Dropping them would remove the coverage F1 and F5 ask for.
  Whether this change records them or the sweep does is the parent's call.

## Rulings
