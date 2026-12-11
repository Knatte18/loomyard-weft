## Goal

```markdown
Five gate bugs in `internal/gatecli` and `internal/gateslot`, with one kill check in `internal/proc`.
Each section states what was seen and the fix.

## An inherited gate slot is accepted whoever now holds it

`Pool.Inherited` (`internal/gateslot/pool.go:470-481`) accepts the slot named in `LYM_GATE_SLOT` when the path names a slot lock in the pool directory and some process holds that lock.
It never checks that the holder is the process that handed the slot down.
The holder record's pid and environment marker are there, but `Inherited` does not read them.
`gate test` (`internal/gatecli/run.go:210`), red-first's build (`redfirstcheckout.go:395`), the detached front (`detachfront.go:331`) and drift steps (`internal/driftengine/steprun.go:319`) then take no slot.

Slot paths are reused by every later holder.
A process that outlives the tier run that set the variable still carries `LYM_GATE_SLOT=.../slot-1.lock`.
That can be a daemon or a session a tier's test or a card line started.
A gate call it starts later finds slot 1 held by an unrelated run, takes no slot and runs outside the pool,
so the hub runs more gate work at once than the pool allows.
For a path whose lock file is missing, the probe also creates that lock file in the pool directory.

Fix: accept an inherited slot only when its holder record's pid is an ancestor of the caller.

## A superseded card-verify run SIGKILLs whatever process group later reuses its line group id

A card-verify run writes its line's process tree to `line.json` (`internal/gatecli/cardverify.go:227`), and nothing removes the file once the line ends.
A later front that supersedes that run calls `endStrayLine` (`internal/gatecli/detachfront.go:644-680`).
It acts whenever the superseded run's runner is gone, which is also true of a run that finished normally.
It then calls `proc.KillTree` on the recorded group.
`killTreePlatform` (`internal/proc/tied_linux.go:64-99`) sends SIGKILL to the group once any live process reports that group id with a start time at or after the recorded one.

Once every member of the old group is gone, its id is free.
A process started later whose pid reuses that number and that makes itself a group leader (setsid, a new tmux session, a daemon) passes both checks.
The supersede then SIGKILLs an unrelated process group.
It needs pid reuse, so it is rare, but the kill cannot be undone.

Fix: remove `line.json` when the line ends, and have the kill match the leader's exact recorded start time.

## Red-first runs in one second overwrite each other's gate run record and log

`gateslot.WriteRunRecord` names a run's record and log `<UTC stamp in seconds>-tier<N>-<pid>` (`internal/gateslot/runlog.go:246`) and replaces a file of the same name.
`execution.writeRecord` (`internal/gatecli/run.go:861-875`) moves its stamp at least one second past `lastStamp`.
The field's comment (`run.go:549`) says two records of one process never share a stamped name.
`lastStamp` lives on the `execution`, though, and every `runTest` call makes a new one (`run.go:187`).

Red-first runs `runTest` once per package in one process (`internal/gatecli/redfirst.go:368-377`), and its .NET and checkout paths do the same per project or tier.
Two such runs of one tier that end within the same second write the same stem.
The second record and log replace the first, so `lym gate report` loses a run,
and the log path printed for the first run shows the second run's output.

Fix: keep the last stamp per process rather than per execution, or add a sequence number to the stem.

## The gatecli doc bounds a slot hold by one tier timeout, but retries and budget re-runs share the hold

The `gatecli` package doc says a gate tier holds its slots for at most its `gate.tiers.<tier>.timeout_min`,
and the build step holds its slots for at most `gate.build.timeout_min` (`internal/gatecli/doc.go:523-524`).

`runGreenAware` (`internal/gatecli/run.go:676-692`) runs everything inside one `runWithSlots` hold.
That is the build when the tier opts in, the tier attempt, `retryTier`'s second attempt after the re-run delay, and `checkBudget`'s budget re-run.
Each attempt starts a timeout of its own (`internal/gatecli/tierrun.go:217`), so the bound applies per attempt, not per hold.
The build holds no slots of its own; it runs inside the tier's.

One tier can hold its slots for the build timeout plus up to three tier timeouts plus the re-run delay.
Anyone who sizes the pool, or judges a stuck holder, from the doc's bound reads a long hold as a fault.

Fix: state the bound per attempt and name the retry and budget re-run in the doc, or cap the whole hold.

## runCard says an edited plan is refused, but only a missing card is

`runCard`'s doc comment (`internal/gatecli/cardverify.go:184-188`) says a plan edited since the front's read is refused, with the refusal in stderr.

`runCard` calls `findCard` (`cardverify.go:86-120`), which refuses only a missing plan, a plan that does not parse, or a plan that no longer holds the card id.
A plan edited in any other way, including a changed `**Verify:**` line on the same card, is accepted, and the runner runs the new line.
A reader relying on the comment expects a detached card-verify run to fail on an edited plan,
while it runs whatever line the plan holds when the runner reads it.
The join side is described correctly in the package doc.

Fix: correct the comment, or record the line the front read in the request and refuse a different one.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - descendant-inherit-gate-test-missing (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
