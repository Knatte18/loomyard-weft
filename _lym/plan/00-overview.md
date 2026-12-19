---
format: 5
approved: true
language: go
---

# Plan: test-cut-reed

Cut the tests of `internal/reedengine` and `internal/reedcli` to a few broad flows plus tier0 tables of pure decisions, by the fabric engine's method.
First each family's tmux calls are pinned at tier0 (card 1), then the D2 and D3 rules move into pure functions with tables,
then each package's tier2 helpers gather into one rig and its tier1 and tier2 tests fold into the D5 and D6 family flows,
and last one card per package deletes the narrow tests the redundancy report and D7 name,
reedengine's also folding its other tier0 tests of no admitted kind (D5).
reedengine's cards come first and reedcli's after; the two halves are independent but for card 19, which relies on card 7's sole-strand subtest.
No production behaviour or tmux call sequence changes.

## Card Index

1 — reedengine-verb-family-call-tests — pin each verb family's tmux calls in one tier0 test before any extraction
2 — reedengine-shell-window-fix-table — decide the shell-window episode in a pure function, and table the shell-window fix
3 — reedengine-strands-window-table — choose the strands' window in staged pure functions with a table
4 — reedengine-recorded-session-stages — classify a recorded session in three staged pure functions with a table
5 — reedengine-pure-rule-rows — table the window-group prune and the shell and status-format pin argvs
6 — reedengine-tier2-rig — gather every shared tier2 helper into `realtmux_helper_test.go`
7 — reedengine-strand-lifecycle-flow — fold the strand tier2 tests into family 1 and its serial companion
8 — reedengine-windows-layout-flow — fold the window and layout tier2 tests into family 2
9 — reedengine-attached-client-flow — fold the attached-client tier2 tests into family 3
10 — reedengine-server-flow — fold the server tier2 tests into family 4 and its serial companion
11 — reedengine-redundancy-cut — delete or fold reedengine's narrow tier0 tests, by the redundancy report and D5
12 — reedcli-window-decisions — decide window placement, hub, title and retile slug in pure functions with a table
13 — reedcli-tented-and-validator-tables — table the tented refusals and every verb's flag validators
14 — reedcli-rig — gather reedcli's helpers into `smoke_test.go` with a hub start and a hub-and-server start
15 — reedcli-window-flow — fold the tier1 window tests into one tier1 flow and its serial companion
16 — reedcli-recovery-flow — fold state, orphan and crash recovery into one tier2 flow
17 — reedcli-cli-lifecycle-flow — fold the CLI's tier2 lifecycle tests into one flow in `cli_integration_test.go`
18 — reedcli-watchdog-flow — fold the watchdog tier2 tests into one flow
19 — reedcli-redundancy-cut — delete reedcli's narrow tests the redundancy report and D7 name

## Shared Decisions

- **Sequence pins before extractions.**
  Card 1 builds D5's tier0 per-verb-family tests from today's scripted answers before cards 2 to 4 extract anything,
  so each D2 extraction is proved by a test that passes unchanged across it (D2).
  Card 5 changes no production code and needs no pin.
- **The family map.**
  D5 leaves a few tests' family open; the cards place them so:
  `TestBoot_TmuxConf` and `TestGuardBootSessionLocked` (`reed.tmux_conf`) in family 4, and the mouse boot in family 3;
  `TestDeadSelvagePaneIsHealedByUpWithoutCorruptingLayout` and `TestStrandOpsIgnoreASecondCurrentWindow` leave the contract file for family 2;
  `TestShowToggleOutcome`, reedengine's one tier1 test, joins family 4's serial companion so no tier1 test is left outside a flow;
  the session reap and the session listing (`TestListSessions_RealTmux`) of `overlay_integration_test.go` go to family 2,
  and the revival trigger to family 1.
  Family 4 is merged with no other family, and no family is split back into per-file tests (D5).
- **Platforms.**
  The family files carry no build constraint.
  The pty harness cannot compile off Linux (`unix.IoctlSetWinsize` and `syscall.SysProcAttr{Setctty: true}`, `attachgeometry_integration_test.go:5-9,70-80`),
  so card 6 puts it in a Linux-only rig file beside a non-Linux one whose same-named helpers skip the calling test.
  A subtest taken from a file built only on Linux, or never on Windows, skips on the platforms that constraint left out, read from `runtime.GOOS`.
- **The redundancy report's command.**
  Per the record's latest added-after-Discussion entry, which replaces the `integration,tmux` spelling,
  cards 11 and 19 run `go run ./cmd/testtiming -redundancy -tags tier0,tier1,tier2 -pkg ./internal/<package> -out .scratch/test-redundancy-test-cut-reed.md`:
  both reed packages hold tier2 tests, so tier2 joins the tags.
  The report file is not committed.
  The evidence each card names is the run's stderr line `redundancy: <pkg> (<n> tests)` and the report's candidate list,
  quoted in the card's commit message for the run before and the run after its deletions.
  A report-driven deletion comes only from the first run's `Removable` set, the one set the tool judges deletable together (`cmd/testtiming/redundancy.go`, `verdict.removable`).
  A deletion D7 names rests on the kept subtest or row the card names, not on the report.
  When the session refuses the run, the card asks its parent to run it and takes the stderr line and candidate list from the answer.
- **One rig per package.**
  reedengine's rig is `realtmux_helper_test.go` (card 6), with its pty harness in `realtmux_pty_linux_test.go` and the skipping counterparts in `realtmux_pty_other_test.go`;
  the acceptance criterion's one rig file per package gives way there, since Go picks a file per platform and the harness has no portable form.
  The tier0 support files `faketmux_test.go` and `enginefixture_helper_test.go` stay, as D4 keeps `newTestEngine` and `fakeTmux` for the tier0 tests.
  reedcli's rig is `smoke_test.go` (card 14); `smoke_procalive_linux_test.go` and `smoke_procalive_windows_test.go` stay apart while `processGone` uses them, since each compiles on one platform only, and card 19 deletes them once nothing does.
  The files a rig empties are deleted by a later card that deletes their last users, since a card may not list a file beside the members it moves out of it.
- **The hub release helper.**
  `deferHubRelease` keeps its signature and loses its two `os.Chdir` calls (card 14).
  Its callers already pass the worktree, as `deferHubRelease(t, h.PrimeWorktree())` (`smoke_resume_test.go:207`), so it takes the worktree path the record asks for,
  and the working-directory rule, which the cwd guard and the acceptance criteria check, holds once the calls are gone.
- **Critical past faults (D7) and where each stays asserted.**
  A remove from a copied `reed.json` killing a sibling's panes, a refused orphan resume leaving a second session, and down abandoning a live recorded session: card 16's orphan subtest.
  Up after `reed.json` is removed under a live session: card 16's scrubbed-state subtest.
  A worktree name tmux would rewrite, and a down killing a sibling worktree's session, panes or server: card 17's subtests.
  An unreadable worktree root read as gone: `TestWorktreeRootGoneAndHubIsLiveDir`, which card 19 keeps.
  Exact-name targets matching by prefix: the contract tests card 11 keeps.
  A reap kill target matched by prefix: card 18's reap subtest.
  Down leaving hangup-immune pane children alive: card 10's force-kill subtest.
- **Guards and docs.**
  No card renames or deletes a reed test file a guard or doc names:
  `cli_integration_test.go` (the cwd-mutation guard and `internal/webstercli/cli_tmux_test.go`'s comment), `barpush_test.go` (the tier-sleep exemption),
  the contract tests `internal/reedengine/doc.go` and `generation.go` cite, and the two enforcement files.
  Cards 11 and 19 grep for each name they delete.
- **D8's figures.**
  The before figures are D8's table.
  Card 19, the last card, takes the after figures once its deletions are made, by one uncached run of each tier per package, `lym gate test --no-carry --tier <n> ./internal/<pkg> -- -count=1`,
  read from `lym gate report` and matched to that run's `tier_runs` entry, with `wc -l` over each package's `_test.go` files at the merge base and the head.
  Its commit message states the before and after figures for the three packages, and the change description takes them from it.
- **The plan tier0 budget.**
  Cards 1, 2, 3, 4, 5, 12 and 13 create or widen tier0 tests and estimate about 0.8 seconds together, within the 60-second budget;
  card 19 adds no tier0 test, and card 11 deletes tier0 tests or moves them into card 1's tests.
