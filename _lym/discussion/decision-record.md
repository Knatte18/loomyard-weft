## Goal

```markdown
Four gate farm bugs in `internal/farmserve`, `internal/farmlisten`, `internal/farmwire` and the farm caller in `internal/gatecli`.
Each section states what was seen and the fix.

## A failed farm checkout deletes the tree store a granted sibling run was told it holds

A farm grant tells the caller which trees the hub's tree store holds (`internal/farmserve/connection.go:353`), so the caller sends no pack for one of them.
When a checkout fails, `discardBroken` (`internal/farmserve/treestore.go:116-127`) removes the whole store if `active` is at most 1.
`active` counts only checkouts in progress, not runs already granted and told the store holds a tree.

Runs R1 and R2 are both granted and both told the store holds tree T.
R1's pack or checkout fails while R2 is still sending its tree, so R1 is the only checkout counted and the store is deleted.
R2 then arrives with no pack and base tree T, its checkout fails, and the run ends without a result.
R2's failure removes the store again.
One bad run so throws away a sibling's farm attempt.
The store's list of held trees is also written in place with `os.WriteFile` (`treestore.go:161`), so a crash or a full RAM root can leave a torn list.

Fix: count granted runs that were told of held trees in `active`, or have a checkout that misses its base tree ask for the pack.

## A FIFO at the run results path hangs a farm run and never frees its slots

`resultsFileChunks` (`internal/farmserve/runsession.go:44-55`) opens the run's `tmp/junit.xml` with `os.OpenInRoot`, read-only and blocking,
and checks the file's mode only after the open returns.
`run` calls it once the runner has ended (`runsession.go:144-149`).

The run's own commands own `tmp/`, so a test can leave a FIFO at that name.
With the runner ended no writer exists, and the open blocks forever.
`run` never returns, so its deferred `release` never frees the run's slots and its directory is never emptied.
A lost caller connection does not end it either, since the open takes no context.
`dialer.loop`'s wait for running sessions then hangs the server's shutdown.
`writeCrashReportBody` (`internal/farmserve/runner.go:290-295`) already guards the same case with an `Lstat` before the open.
The package doc also says a linked results file sends nothing, while `OpenInRoot` follows a link that stays inside the run directory.

Fix: `Lstat` the file and refuse anything but a regular file before opening it, or open it with O_NONBLOCK|O_NOFOLLOW.

## A results file over about 6 MiB can overflow the relay buffer and cancel a finished farm run

A farm may send a results file of up to `farmwire.MaxResultsFileBytes`, 32 MiB (`internal/farmwire/messages.go:17`).
It sends the file as a burst of 32 KiB chunks once the run ends (`internal/farmserve/connection.go:418-422`), with no flow control.
The listener buffers each run's incoming frames for its gate client and cancels the run once more than `farmwire.RunBufferBytes`, 8 MiB, is buffered
(`internal/farmwire/mux.go:8`, `internal/farmlisten/relay.go:215-239`).
Each chunk's JSON body carries its data base64-encoded, so the buffer holds about 6 MiB of results.

A results file of several MiB, such as a large .NET suite's, arrives faster than the gate client writes it out.
The relay logs that the client does not take its output and cancels the run.
The finished run's verdict is lost, and the tier runs again locally.
The doc's 32 MiB cap cannot pass through the buffer whenever the client lags.

Fix: exempt results chunks from the cap, raise the buffer above the results limit, or send the chunks under flow control.

## A stalled dependency fetch hangs the gate call while its farm lease blocks the farm

After a farm grants a lease, `gate test` builds the dependency archives the farm lacks (`internal/gatecli/farmattempt.go:525-538`).
The `farmlisten.DependencySource` it builds (`farmattempt.go:186`) sets no HTTP client,
so `fetchFile` (`internal/farmlisten/dependencies.go:620-641`) uses `http.DefaultClient`, which has no timeout.
The context is the call's own, which only a terminating signal cancels (`internal/gatecli/run.go:71`).
The tier's timeout starts only once the tree is sent.

A package registry that accepts the connection and then stalls mid-body leaves `writeWhole`'s copy waiting forever.
The gate call hangs until someone interrupts it.
The farm lease stays granted all that time, so the farm's slots stay blocked for every other caller.
The `go mod download` and `nuget locals` children run under the same unbounded context.

Fix: bound the dependency step with a deadline of its own, and give the fetch a client with a timeout.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - dependency-run-no-waitdelay (class design, severity MEDIUM, open in rounds 1)
  - extra-language-deps-deadline-no-fallback (class design, severity MEDIUM, open in rounds 1)
  - fetch-client-timeout-missing (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
