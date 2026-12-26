# Stop the notices that ask for nothing after a wake from hibernation

After a machine woke from hibernation, the orchs got mail that called for no step.
The push summary counted the sleep as waiting time, so it warned before any pusher had run and sent the all-clear soon after.
A question that an answerer handed on arrived together with a second mail about the same agent's ended turn.

**Push summary** (`summarisePushes` in `internal/dobbyengine/pushsummary.go`):
a wake of the machine now restarts the `push_notice_after_min` threshold, so the pushers get the whole of it to catch up.
The restart has two limits:

- A standing refused push gets no restart, since no retry clears it.
  It still waits out the ordinary threshold, as before this change.
- Once the owed period has had two thresholds of awake time, further sleeps no longer hold the summary back.

**Handed-on questions** (`internal/relayengine`):
while an answerer works on an agent's question, or the question is still being handed on,
the agent's held-turn notice goes to the batched report only.
The orch gets the question alone.
The notice kept on the answerer's record is gone, and one already kept there when the new code takes over is not mailed.

**Landing outage notice** (`internal/landingshed/finalize_outage.go`):
the notice that the landing gate judged no code now goes out after the outage's first pause, not before it.
It is held back while the machine woke within `push_notice_after_min`, and not sent if the outage ends first.
The sleeps come from the record of the prime's dobby, read after the pause, through the new `Deps.WokeRecently` seam.
When that record or the threshold cannot be read, there is no grace.

A sleep that ends after the current time, as after a wall clock that was set back, does not count as a recent wake
(`pauserecord.WokeWithin`).

## To check

- A wake holding back the report of a refused push:
  see the `refusedStands` condition in `internal/dobbyengine/pushsummary.go`.
- No test covers the two-threshold limit on repeated sleeps, a held-turn notice arriving while a failed hand-on is retried,
  or a sleep that ends in the future.
- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym`, whose ratchet entry this change lowers, was not run.
  Run it with `go test ./cmd/lym -run '^TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet$'`.

## Merge danger

**Door:** two-way
**Blast radius:** notices
