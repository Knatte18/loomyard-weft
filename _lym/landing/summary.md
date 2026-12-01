# Drift: follow renamed tests, wait out queued captures, hold stuck writer

Three Drift halts stopped a run for a person when nothing needed one.
This change removes each at its cause.

## A writer's exhausted drift entry stays blocked for the parent's amendment

When the Darn-Write writer's `drift` gate entry ran out of attempts, the row went Stuck with the `gate-attempts` cause.
The shed driver re-steps that cause in a fresh writer session within the settlement bound,
so the run went back to `running` at once.
`lym drift amend` is admitted only at a blocked writer row, so it kept refusing,
and the fresh writer re-ran the same failing check.
A drift failure that a merged parent commit causes, or that the writer leaves as intended, is one only the parent's amendment can clear.

- `shedengine` gains the Stuck cause `gate-parent`: the gate ran out of attempts on an entry only the run's parent settles.
- `MultiLLMProducer.ParentSettlesGates` names such entries.
  A Stuck whose failing entry is one of them names `gate-parent`, from the chair and from a writer seat; any other exhausted gate keeps `gate-attempts`.
- The darn writer row tells its producer the `drift` entry, now the named constant `gateDrift` in `shedrecipe`.
- The driver's rule table hands a blocked `gate-parent` stop back before the bounded `gate-attempts` rows and the arbiter rows.
  The run stays blocked at the writer row, where the parent amends and resumes.
  The hand-back records the stop as `run-question`, the class for a call the orch makes.

## The capture start waits out a queued child, and ends a child that misses its start

`StartCapture` waited 30 s for the detached capture child to record its start, then halted the run.
The child takes a gate slot before the capture lock, and records its start only under the lock.
On a busy hub a healthy child sat in the slot queue past the window.
The start then failed without ending the child, which later ran its own capture after the resumed run had moved on.
Only the precondition check under the lock refused it.

- The start window now runs only while no live gate wait record names the child, and starts over once the child leaves the queue.
  While the child is queued, the start reads no capture record.
  It checks the queue from one second, doubling to thirty while the child stays queued.
  This loop is listed in PATTERN-daemon-wakeups and in the wakeups scan's file list.
- A child that misses the window is ended through `runproc.EndRole` for the capture role, and one fresh child is started.
  A second miss, or a child that cannot be ended, is the start error, worded as before and naming the child's log.
- `SpawnRequest.WaitDir` tells the start where the child's wait record shows.
  Both callers, `lym drift capture` and the Drift-Baseline row, pass the worktree's gate wait directory.

## The drift judge follows a renamed or split test

The judge counted a removed assertion as carried only when a test *in another file* held it.
A test renamed or narrowed within its own file therefore read as a loosening with no measured cause, and Drift-Recheck halted for a `Loosened-Check:` trailer.
That happened even when the judge's own reason said the check still applied.
The judge's instructions now count a test the diff renames or splits the old test into, in the same file, as carrying the check,
and say a rename or split needs no trailer while the successors still hold every check.
`carried_by` still lists only a carrier in another file, because the file's own diff already keys its ruling.
The Loosened-Check rule that every committing session reads, which the Code-Burler fixer already includes, and the code-review rubric use the same wording.

## Design decisions

- The amend fix keeps the writer row's Stuck instead of letting the `drift` entry pass on its cap to Drift-Verify.
  A `pass_on_cap` entry may not return a terminal result.
  The drift entry needs that terminal result to hand unchangeable cells to the parent at once.
- The driver reads the cause, never the row name or the reason text, which keeps its rule that no branch reads a row or recipe name.
- A queued capture child is waited for without a bound, since a slot wait is healthy and ending the child would only queue it again.
  The window still bounds the time outside the queue.

## Tests

- `driverules_test`: a `gate-parent` stop hands back within the settlement bound and at a row the arbiter judges first.
- `multillm_test`: a chair gate failing on the parent's entry names `gate-parent`.
  A chair gate failing on another entry after the parent's entry passed keeps `gate-attempts`.
  A writer seat's gate failing on the parent's entry names `gate-parent`.
- `entries_darnwrite_test`: the darn writer row's exhausted `drift` entry yields `gate-parent`.
- `spawn_test`: a child queued for a slot past the window is waited for, with no end.
  A child that misses the window once is ended and a fresh child starts.
  A child that misses it on both starts is ended each time and fails.
  A child that cannot be ended fails with no fresh start.

## Merge danger

**Door:** two-way
**Blast radius:** drift
