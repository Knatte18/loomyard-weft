# Leave a session's waits on its own gate calls out of its time limit

A session whose work is long `lym gate test` runs spent most of its time polling them in the foreground,
and that wait counted against the session's run deadline like agent work.
A session behaving as instructed could so time out and halt its row, whose way forward starts the row over.
The run deadline now leaves out the time a session spends waiting on its own capped gate calls,
as it already leaves out machine sleeps, pauses and usage-limit waits.

Closes #417

## What changes

- **Recording waits (`internal/gatecli`).**
  Each capped `lym gate test` call that starts or joins a detached run writes a record,
  in a `waits/` subdirectory of that run's directory:
  its strand, its start, its deadline (the call's own deadline plus the grace) and, once it returns, its end.
  `CallWaitsIn(anchorPath)` reads back one strand's waits overlapping a window, sorted by start.
  A wait with no recorded end runs until the earlier of the window's end and the call's deadline,
  so a call killed before it wrote its end is still bounded.
- **Excluding them (`internal/shuttleengine`).**
  `Runner.SetGateWaits` hands a runner that reader.
  `Run.observePause` adds the run's strand's gate-wait spans to the union of excluded time it moves the deadline by,
  so overlapping sleeps, pauses and gate waits count once.
  A runner never told reads no gate waits, as before.
- **Wiring.**
  `CallWaitsIn` for the worktree's anchor is wired into the loom runner (`internal/loomcli`),
  webster's hub runner (`internal/webstercli`) and the card fixer's runner (`internal/gatecli/cardfixer.go`).
  Wiring tests pin each with `Runner.HasGateWaits`.
- **Gate fixer timeout (`internal/gatefixer`).**
  `Await`'s timeout already left out the fixer run's usage-limit waits.
  A new optional `WaitReader` capability of the `Starter` also leaves out the fixer's waits on its own gate calls,
  so a fixer running long gate calls is not declared dead as timed out.
  `*shuttleengine.Runner` implements it through `WaitedWithin`.

## Design decisions

- **Each caller counts for its own strand.**
  A call that joins another strand's run records its own wait, and another strand's call never extends the starter's span.
  A session is relieved only for the time it was itself blocked on a gate call.
- **Exclude, don't extend.**
  The wait is subtracted from the deadline through the same excluded-time union as pauses,
  rather than raising the limit while a call is in progress,
  so a session whose gate call ends resumes its deadline where it left off.
- **Failed writes are logged, not fatal.**
  A failed first write leaves the wait counted against the limit, as before this change;
  a failed end write leaves it excluded up to the call's deadline.

## Check by hand

- A `lym gate test --wait` call runs its tiers in its own process and records no wait,
  so its time still counts against the session limit.
  Confirm that bound is acceptable, since agent strands are capped without `--wait`.
- This change adds no cleanup of the wait records under a run directory's `waits/` subdirectory.
  Confirm that whatever removes detached run directories removes them too,
  and that nothing that globs a run directory trips over the new subdirectory.
- No live run with a gate call longer than the session limit was made.
  A session whose gate calls together exceed its timeout should now finish rather than halt as timed out.

## Merge danger

**Door:** two-way
**Blast radius:** sessions

A mistake reaches the run deadline of every loom, webster and card-fixer session and the gate fixer's timeout verdict,
and each capped gate call now writes into its detached run directory.
