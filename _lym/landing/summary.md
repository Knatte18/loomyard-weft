# Record the second lyt trial: steps 4 to 7 of the tenter area trial

The first `lyt` trial stopped at its red step 3 and recorded steps 4 to 7 as not run.
This change adds `docs/research/area-trial-lyt-steps-4-7.md`, the report of those steps run on the sandbox hub with `shuttle.tenting` on,
under the first trial's rules: one step at a time, stop at the first red step, at most six `lyt` tasks.
No code changes.

## Results

- Step 4, closed means closed: green.
  The tented agent's attempts to list `~/.ssh` or another hub's folder, and to write outside its worktree, were refused; a write inside the worktree was allowed.
- Step 5, daily use: red.
  Pause and resume held.
  After a hub restart, the orch is refused a start with tenting on, because its git dir is the code store's common dir, so a hub with tenting on loses its orch at a restart.
- Step 6, creel: green for a post relayed by the autonomy module.
  A direct post to `lyt`'s orch was not run.
- Step 7, cost: not run, by the stop rule.

The report also lists the findings that ask for a decision:
the unrestartable orch, a run cut by the restart that was not taken up again,
`senderTented` in `internal/creelengine/tenting.go` counting every strand of a tenting hub as tented, the unconfined orch included,
a cross-hub refusal that names a way forward that does not work,
the tenter start check's 30 s limit and its misleading error,
the account ledger and account file locks taken in both orders,
a config write blocked on the records push lock,
and a tented gate call on `./services/api` that ran no test.

`docs/research/README.md` gains an index entry for the report and a changed outcome line for the first trial.
`docs/research/area-trial-lyt.md` links the second trial from its outcome.

## Design decisions

- The report is a separate file; the first trial's report keeps its own results.
  The first trial's outcome line now reads "steps 4 to 7 were tried in a second trial".
- The report's `status` and `outcome` are `open`, since nothing has acted on the findings.
- The report states that the trial's precondition, a tented agent's local gate tier running, was not shown to hold.
  The one tented gate call was not refused as a nested start, but it failed in setup on `services/api/services/api: directory not found` and ran no test.
- A landing that ran with tenting off is recorded as no result of the trial.

Closes no issue.

## To check by hand

- The report's Setup section says the precondition was not shown to hold.
  Check that this matches the tier's `dir: services/api` and the failed gate call recorded under step 4.
- Step 6 is marked green for a relayed post only.
  Check that the table and the Step 6 section say the direct post to `lyt`'s orch was not run.
- The report's `commit` is `ec61c79ff`, and its `Setup` and step times are UTC as recorded; none of this was run again.

## Merge danger

**Door:** two-way
**Blast radius:** docs
