# Name a step loop's signal sender; halt lym's own ends as deliberate-stop

On 2026-12-16 the step loops of two unrelated runs got SIGTERM one millisecond apart.
Both runs halted `failed` with the `interrupted-stop` anomaly.
Neither the halt nor the loop log named who sent the signal.
The other step loops then running on the machine got the same SIGTERM in the same 831–838 ms window, keepers and loops alike.
The drivers were not signalled.
No lym process logged a signal of its process-ending code at that second.
The systemd journal shows neither a scope stop nor an out-of-memory kill.
The sender can no longer be proven:
the signal reached exactly the processes whose command line carries `--until-stop`,
which points at a kill matched on command lines from outside lym's ends.

The defect that left this unexplained is that a signalled loop could not tell lym's own end of its processes from an outside kill.
Every such stop read as an unexplained failure.
This change makes the next stop name its sender.

## What changes

- **`runproc` writes an end notice before it signals.**
  For each record an end sequence (`End`, `EndSparing`, `EndRole`, `EndRecord`, `EndSubject`) is about to signal,
  it first writes `<pid>-<start time>.end` beside the record.
  The notice holds the caller's pid, its command line and the time.
  `ReadOwnEndNotice` lets the signalled process read its own notice.
  `List` prunes a notice together with its record, and `Remove` removes it.
  The notice's suffix is not `.json`, so no listing reads it as a record.
- **The loop's signal mark names the sender.**
  `LoopSpec.EndedBy` is a new hook, armed by loom and batten from the run's own notice.
  The loop log mark now reads either `received signal terminated from lym's end of the run's processes by process <pid> (<command line>) at <time>`,
  or `received signal terminated from a sender outside lym's ends of the run's processes, as the host, the operator or a stray kill,`.
  The dead-loop stop already copies the mark into the halt's `loop exit:` clause, so the halt names the sender too.
- **A loop lym ended on purpose halts as `deliberate-stop`.**
  When the loop log marks a lym end as the sender, the dead-loop stop takes the cause `loop-ended-by-lym` (`shedverbs.DeliberateStopCause`) instead of `loop-exited`.
  Its loop object then carries `deliberate_stop: true`.
  The run is still written `failed`, so no driver restarts a loop that a cancel, a teardown or a hand-over meant to end.
  Loom's halt note classifies such a stop as the new `loomengine.AnomalyDeliberateStop` kind (`deliberate-stop`) rather than `interrupted-stop`.
  A signal from outside lym's ends stays `interrupted-stop`, and its halt says the sender was outside lym.

## Design decisions

- **The run state stays `failed` for a deliberate stop.**
  Leaving the status unwritten would let a driver re-step a loop that lym meant to end.
  Only the anomaly kind and the envelope flag tell a deliberate stop apart.
- **The sender comes from a notice lym writes, not from the kernel.**
  Go's signal delivery does not expose the sending pid.
  So lym records its own ends before it signals, and the absence of a notice says the sender was outside lym.
- **`EndProcess` and `QuitRecord` write no notice.**
  `EndProcess` ends unregistered pids, which have no record to sit beside.
  `QuitRecord` sends SIGQUIT, which a loop does not catch and so never marks.
- **`deliberate_stop` appears only when set**, as `restep` does, so the closed key set of every other loop object is unchanged.

## Tests

- `runproc`'s `TestEnd` rows check that each ended record gets a notice naming the caller before the signal, a spared record gets none, and Windows writes none.
  `TestRegisterAndList` checks that the notice is read back as the process's own, is never listed as a record, and is pruned and removed with its record.
- `TestLoop_TerminatingSignalIsMarkedInTheLoopLog` covers the mark with no hook, with a hook that names no sender, and with a lym end naming the ending process.
- `TestUntilStop_DeadLoopStopsLoopExited` adds a deliberate stop.
  It checks the `loop-ended-by-lym` error, `deliberate_stop`, the run left `failed`, and the hook's cause naming the ending process.
  Every other loop-exited stop is checked to carry no `deliberate_stop`.
- `TestClassifyHalt` and `TestLoomAfterInterrupt_WritesTheHaltNoteAndNoReflection` add the `deliberate-stop` rows.

## Merge danger

**Door:** two-way
**Blast radius:** shedverbs
