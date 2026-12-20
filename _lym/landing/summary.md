# Keep a landing batch in place when its gate fails with no failed run

A batch landing gate that failed without any test failing, as when the farm refuses the hub's build during a deploy, used to break up the landing queue.
`judgeBatchGate` read every failed chain gate that was neither unjudged nor budget-only as blaming a run.
The leader bisected the chain, and the bisection's first prefix failed the same way.
The leader then got the `failed` outcome, the batch dropped, and every run went on to merge, gate and land alone.

## What changes

- **A gate that no run failed blames no run.**
  `failedWithNoFailingRun` reads the failed call's log.
  A log with the call's error envelope, no failure report and no tier or build summary line with a failing exit code stopped before or between its runs, so it judged no code.
  A log cut off before the envelope, as a killed gate process leaves, still blames the code.
  So does a call that could not derive its scope or scan its guard tests, which `lym gate test` now marks `scope_refused` in its envelope.
- **The leader reruns a chain gate that judged no code.**
  It does not bisect.
  It gates the same chain commit again, up to `chainGateReruns` more times, waiting `chainGateRerunWait` before each.
  It writes the batch's gate mark again for each rerun, so a run that joins meanwhile is still left to the batch.
  A rerun that passes lands the chain as before.
  If the reruns fail the same way, the leader halts with the new `HaltNoFailingRun` kind, and no run of the batch gets an outcome.
  A bisection prefix whose gate fails that way halts at once, landing none.
- **A run gating alone halts at once**, with no fixer and no attempt spent.
  A lock-free pre-verify is the exception: it is dropped with no halt, and the run waits for the parent lock.
- **A run halted with `HaltNoFailingRun` keeps its queue entry.**
  Its entry is marked held, so the queue upkeep keeps it after the run's process ends.
  In a batch that is the leader's entry alone.
  `Join` now keeps the time a standing entry first joined.
- **A `--gate finalize` call no longer falls back to this machine.**
  With no `--host` and a `beam.gate_host` other than `local`, it places its tier runs as `farm` does.
  A farm attempt that ran nothing goes to another peer, and the call fails with none left.
  One that ended with no verdict or failed for a farm cause is rerun once on a connected peer, which may be the same one, and that rerun's end stands.
  A run a bar keeps here, a hub with the farm off or no peer, a run that cannot be sent to any farm and a passing farm run's skipped tests still run here.
- **`HaltNoFailingRun` is transient**, so a driver that re-runs transient halts resumes it.
  The halt's way forward is to mend what stopped the gate call, then `lym loom resume`.
- **A pre-verified run no longer lands ahead of waiting runs.**
  A run whose pre-verify still stood under the parent lock used to land alone on that pass, and every queued run then had to merge and gate again.
  It now leads a batch while the queue holds another live run with no outcome, and lands alone only when none waits.
- **Remaining solo landings.**
  These are accepted exceptions, where a run still lands alone while others may wait:
  a landing that takes or drops a pull request,
  a run whose fixer change this pass's pre-verify did not judge at the task head,
  and a pre-verified run whose read of the landing queue for waiting runs failed.
  Runs also still land alone as before after a batch is given up on a test package budget or count failure,
  and when their queue entry holds a failed or conflict outcome.

## Design decisions

- "No failed run" is read from the gate call's own output, not from the refusal's wording.
  A refused call answers with an error envelope and no failure report, and a failed tier, vet, guard, build or lint run prints one.
  An unreadable log still blames a run.
- The farm pin is decided by the gate key inside `lym gate test`, not by a `--host` flag Finalize passes.
  A hub with no farm then still runs its Finalize gate on this machine, and `beam.gate_host: local` still holds.

## To check

- **A farm outage longer than the reruns still breaks up the batch.**
  The intended behaviour is that the leader keeps the parent lock and reruns the gate, with a growing wait, until a call judges code or the run is cancelled, and likewise for a run gating alone under the lock.
  That is not built: `chainGateReruns` still caps the reruns in `internal/landingshed/finalize_batch.go`, and a run gating alone halts without any rerun.
  Once the leader halts, its process ends, and later lock holders skip its held entry because its owner is not live.
  Another run can then land ahead of it, and the resumed run has to merge and gate again.
  Where the package doc, the halt reason and other comments say a run keeps its place, only its join time is kept.
- The `gate_host` comment in `internal/dobbyengine/template.yaml` does not say that a `--gate finalize` call with no `--host` now places as `farm` under `auto` and `farm-first`.

## Merge danger

**Door:** two-way
**Blast radius:** landing
