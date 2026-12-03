# Case brief: run `production-file-size-cap`, stop at Run-Shed (producer)

## 1. The question the next judge must answer

Why did the inner shed run's loom driver fail to take its driver lock when Run-Shed spawned it, and is a plain re-launch (or `lym loom start`, which the error names as the way forward) enough to clear it, or does the driver need a fix first?

## 2. The facts

- Stop envelope: `_lym/shed/production-file-size-cap/drive-reports/drive-envelope-20261203-121510-5c0d.json`. Kind `producer`, `first_producer` Worktree-Create, `current_producer` Run-Shed, `transient` empty, `hand_back` false, `history_length` 5.
- Error text (same in envelope, status, and trace): `battenshed: Run-Shed: spawn inner shed run (resuming this run retries the spawn): exit status 1: {"error":"loom: driver did not take its driver lock; see /home/knatte/Code/loomyard-LYMHUB/production-file-size-cap/.lym/loom/driver.log for why the driver exited; way forward: lym loom start","ok":false}`.
- Stop step trace `.lym/shed/production-file-size-cap/steps/0f84e386e9b92ece.trace.log` lines 3–9: `battenshed: spawning inner shed run` at 12:14:37.745 with `status_found=false`; `inner shed run wait complete` at 12:15:09.109 (about 31 s); `shed: step refused` at 12:15:09.133 with `kind=producer`.
- Inner run trace `.lym/logs/trace-20261203T111407Z-454a34bc1aa4732d-2585911.log` line 14: `shed: loop stop ... stop=error steps=5 trace_id=0f84e386e9b92ece`, carrying the same error text.
- Step trace of the batten run `.lym/logs/trace-20261203T111359Z-454a34bc1aa4732d-2582921.log` lines 22–29: the shed driver spawned the tackler at 12:15:10.729 with deadline 12:25:10.729. The batten run's `worktree_root` is `/home/knatte/Code/loomyard-LYMHUB/loomyard`.
- `_lym/shed/production-file-size-cap/status.json`: history shows Worktree-Create done (11:14:24), Seed-Child done, Open-Window done, Seed-IDE done, Open-IDE skipped (`batten.open_ide = false`). Current producer Run-Shed, state failed.
- Driver state read from the loomyard worktree: `lym loom status` answers `loom: no seed found for run "self"`, and lists `production-file-size-cap` among the seeded runs. So the run is seeded, but the status call from this worktree does not resolve to the run's own driver.
- The stop step's stderr `.lym/shed/production-file-size-cap/steps/0f84e386e9b92ece.stderr.log` holds only the refused line; it adds nothing beyond the trace.
- Pointer to the cause: the error names `/home/knatte/Code/loomyard-LYMHUB/production-file-size-cap/.lym/loom/driver.log`. That file is outside `/home/knatte/Code/loomyard-LYMHUB/loomyard`, which is the read scope this tackler has, so it was not read. It is the file that records why the driver exited.

## 3. What I ruled out, and how

- Worktree-Create not done: ruled out. `status.json` history shows it done at 11:14:24, and the Run-Shed step is the one refused.
- Transient error: ruled out. The envelope's `transient` is empty and the error is a producer error, not a re-stepped transient.
- Missing seed for the run: ruled out as the stated cause. `lym loom status` lists `production-file-size-cap` as seeded; its "no seed for self" answer comes from the loomyard worktree, not the task worktree.
- Stale inner-run trace (the inner run's own trace shows it running only to the loop stop): not a separate cause. The inner run ended at the same error.
- Pusher or board sync problems: the batten run's trace shows `gitrepo: push landed` (12:14:05) and the pusher spawns succeeded. These do not explain the driver-lock failure.
- A re-launch of the stop: not tried by me. The envelope says a resumed stop retries the spawn, but the driver's own exit reason is not visible to me, so a re-launch would likely repeat the same failure.

## 4. Hypothesis (unverified)

The inner loom driver for `production-file-size-cap` exited at start, leaving no lock for the spawn to take. The likely reason is recorded in the task worktree's `driver.log`. One possible cause is that the spawn ran against the hub's `loomyard` worktree (its `worktree_root`) while the driver's state lives in the task worktree `production-file-size-cap`, which would explain the "no seed for self" answer from `loomyard`. This is a hypothesis only; reading `/home/knatte/Code/loomyard-LYMHUB/production-file-size-cap/.lym/loom/driver.log` (outside this tackler's read scope) would settle it.
