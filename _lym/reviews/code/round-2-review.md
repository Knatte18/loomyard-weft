---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: internal/testkit/ptykit/ptykit_linux.go#Open is the one opener; operator_test.go and startInPTY both call it, and internal/claudecli/terminal_linux_test.go is deleted.
  - id: F2
    status: resolved
    answer: internal/claudecli/terminal_other_test.go is deleted; the terminal step sits behind runtime.GOOS == "linux" and calls no t.Skip, and ptykit_other.go keeps the call compiling elsewhere.
---

No new BLOCKING finding on the changed hunks.

## Focus 1: the shared opener and its cleanups

`ptykit.Open` holds the open, unlock, number and terminal-end steps once.
`internal/claudecli/operator_test.go` and `internal/reedengine/attachgeometry_integration_test.go#startInPTY` both call it,
and `grep` for `/dev/ptmx` and `TIOCGPTN` finds no other copy in Go test code.
startInPTY keeps only its `TIOCSWINSZ` sizing and the process start.

Cleanup order suits startInPTY's teardown.
`t.Cleanup` runs last-registered first, so startInPTY's kill-and-wait cleanup, registered after `Open` returns, runs before the kit closes the terminal end and then the master.
That is the old order: process ended first, master closed after.
startInPTY's early `slave.Close()` makes the kit's later close of the terminal end a second close, which returns an error the kit discards.
On each error path, a failed `TIOCSWINSZ` or a failed start, `t.Fatalf` leaves both ends to the kit's cleanups, and a failed start registers no kill cleanup, so none runs on a nil process.
A failure inside `Open` after the master opens closes the master through the cleanup registered right after the open.

## Focus 2: platform split

`doc.go` carries the package doc with no build tag, so every platform's build has it.
`GOOS=darwin go vet ./internal/testkit/ptykit` and `GOOS=windows go vet` over `ptykit`, `claudecli`, `clihelp` and `output` pass.
`GOOS=darwin go vet ./internal/claudecli` fails in `internal/proc` (`stopScopePlatform` undefined), which the merge base already holds and this diff does not touch.
The terminal step runs only under `runtime.GOOS == "linux"` and calls no skip.
The test's existing darwin `t.Skip` predates the diff.

## Evidence run

- `lym gate test --tier 1 ./internal/claudecli -- -run TestOperatorVerbs_RegisterLoginAndRunOnAnAccount -v`: passed on a Linux farm, terminal step included.
- `lym gate test --tier 2 ./internal/reedengine -- -run TestAttach`: 17 passed, so startInPTY works over the kit.
- `lym gate test ./internal/testkit`: the kit import-rule enforcement passes, since `ptykit` imports only `os`, `strconv`, `testing` and `golang.org/x/sys/unix`.
- `lym gate test` over `claudecli`, `ptykit`, `clihelp` and `output` at tier0: passed.

## Rejected

- The change description's Tests section still says the terminal step skips off Linux, and its Changes list names neither `ptykit` nor the startInPTY rewrite.
  The step is not run off Linux, which "skips" loosely covers, and the omission is no false claim.
  At worst it is LOW, which an incremental round does not raise.
- `/dev/ptmx` and `/dev/pts/` stay literals in `ptykit_linux.go`. They are kernel paths that do not go stale, and the harness held them as literals before.
- Naming `area-claude-login-print` in the research outcome follows the index's own convention of citing the acting task's slug.
