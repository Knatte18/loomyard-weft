# reed: replace narrow tests with broad flows and decision tables

The narrow tests of `internal/reedengine` and `internal/reedcli` are folded into a few broad flows,
table tests of pure decisions and one test rig per package.
The aim is to cut test code, which has outgrown production code.
The line reduction is small: 418 lines in `reedengine` and 579 in `reedcli`.

## What changes

- **Flows.** The tmux tests are now flows with named subtests.
  `reedengine` covers strand lifecycle, windows and layout, the attached client and the server,
  and keeps the contract tests that pin tmux wire behaviour.
  `reedcli` covers CLI lifecycle, recovery and watchdog with tmux, and the window verbs over a hub without tmux.
- **Tables.** Decisions that were proven only through a hub or tmux are now pure functions, called from production.
  They cover the shell-window repair, the strands' window choice, recorded-session classification,
  window placement mode, hub and title fallbacks and the retile slug.
  The refusals inside a tent gain a table; the `remove` flag check moves into its own pure function.
- **Call sequences.** Verb-family tests in `internal/reedengine/verbfamilies_test.go` pin the tmux calls.
  No behaviour or tmux call sequence is meant to change.
- **Docs.** `tools/sandbox/SANDBOX-REED-SUITE.md` and the stand-in inventory under `docs/research` name the new tests.

## Decisions to know

- The rules stay in their own packages; there is no reed core package.
- The dead-holder name reclaim is not extracted and stays covered by a tmux flow subtest.
- `reedengine`'s rig is three files, because the pty harness needs build constraints.

## Coverage given up

- Adding a strand after removing the last one is no longer run on psmux (Windows).
- `lym reed switch`'s empty stderr is no longer asserted.
- A marked strand's `retiring: true` in `status` is no longer asserted; only a present `false` is.
- Several refusal tests now assert refused or allowed, not the message or the flag it names.
- The `remove` flags' descriptions are no longer asserted.
- The host's auxiliary vector is no longer read for its clock-tick entry.
- Some shell-window cases are decided by table rows and no longer assert their tmux calls.

## Test cost

Test lines are `wc -l` over each package's `_test.go` files, at the merge base and at the head.
The other figures before the change were measured on 2026-12-19 (+01:00):
the hub tests of `reedengine` and `render` at 10:23:11 on neve, those of `reedcli` at 14:25:32 on septim,
and all tmux tests at 15:29:14 on septim.
The figures after it come from septim for `reedengine` and from neve for `render` and `reedcli`.

| Package | test lines | git calls, hub tests without tmux | git calls, tmux tests | tmux servers | processes, tmux tests |
|---|---|---|---|---|---|
| `reedengine` | 23690 → 23272 | 0 → 0 | 0 → 0 | 43 → 43 | 144 → 144 |
| `reedengine/render` | 105 → 105 | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 |
| `reedcli` | 8214 → 7635 | 655 → 544 | 782 → 870 | 25 → 28 | 1035 → 1131 |

The call, server and process counts were measured at commit `2767704a8`, not at the head;
the later commits change only tests and a research document.
`reedcli`'s tmux-test costs went up.
One contributor is the crash-recovery scenario, which needs no LLM and moved into them from the tests no automated run executes.

## To check by hand

- Re-measure the call, server and process counts at the head if exact figures matter.
- Nothing shows the Windows-only subtests being run; run them on Windows.
- Check that the tests in `internal/reedengine` that need no tmux are only the verb-family tests,
  the tables of pure functions and the source-scanning tests.

## Merge danger

**Door:** two-way
**Blast radius:** reed
