```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes with one concrete input.

**Per function or branch: the case I ran, and whether it is correct**

- `shuttleengine.LiveStrandsOf`
  - Status with `ly:task:arbiter`, `ly:task:arbiter-2`, a dead `-3`, `ly:other:arbiter`, `arbiterx` and an unparsable name: correct for task worktree sessions.
  - Wrapped `ErrNoSession` returns nil and no error: correct.
  - Any other status error is returned: correct.
  - A prime session, where the strand is named `&lt;shortname&gt;:arbiter` with an empty slug: never matches. Wrong; see F1.
- `battencli.ArbiterStrandLive`, `battenRun=true`: reads the prime's reed session, whose strands carry no slug segment, so it always returns false. Wrong (F1).
- `battencli.ArbiterStrandLive`, `battenRun=false`, task worktree absent: false, nil. Correct.
- `battencli.ArbiterAttempts`
  - Absent directory: nil. Correct.
  - Attempt directory with no `attempt.json` (crash between `MkdirAll` and `WriteFile`) or read mid-write: error. Feeds F2.
- `battencli.ChildDriverLocked`
  - Absent worktree: false. Correct.
  - Unreadable lock reads as held. Correct.
- `battencli.BattenRunHalt`
  - Status absent: zero `HaltReading` and nil error, read downstream as unstamped. LOW, not raised, since the listing and the status disagree only transiently.
  - Running status: none. Correct.
  - Unreadable record: error. Correct.
- `battencli.recordedHalt`, refactored from `childHalt`: same logic, parameterised by path. Correct.
- `battencli.stopLocation`: both branches correct.
- `dobbyengine.severeHalts`
  - A `blocked` run with a cancel under way gets neither `battenHalted` nor `driven`, so it keeps its memory. Correct.
  - A nil `BattenHalt` makes `battenHalted` false, so `readSevereStop` never calls the nil seam. Correct.
  - A child halt keeps batten `running` at Run-Shed (`haltedStep` returns nil), so it still reads as the child. Correct.
- `readSevereStop`
  - Halted batten run reads `BattenHalt`; an error fails and returns false. Correct.
  - Child path unchanged. Correct.
- `readStopStall`
  - Halt stamped orch with no orphaned attempt: nil, so the halt stall applies. Correct.
  - Unstamped halt, no lock, no live strand: unsettled stall keyed `unsettled-&lt;row&gt;-&lt;len&gt;`. Correct.
  - Orphaned attempt: arbiter stall. Correct.
  - Failure of the `Arbiters` read, or of the `ArbiterLive` read, returns `ok=false` even for a stamped halt. See F2.
- `orphanedAttempt`
  - Empty list: false. Correct.
  - A newer attempt at the same key with a GUID and a future deadline: not orphaned. Correct.
  - An attempt at an earlier history length is skipped. Correct.
- `settlingLive`
  - Batten run: uses `run.DriverLockHeld`. Correct.
  - Pair: uses `ChildDriverLock`. Correct.
  - Errors are propagated. Correct.
- `stallElapsed` and `chaseDue`
  - Arbiter stall: grace of one minute, net of sleeps. Correct.
  - Halt, driver and question stalls: wall time. Correct.
- `readRunStall` precedence (arbiter, then orch halt, then unsettled): the `same` closure reads `stall` at call time, and the driver override still works. Correct.
- `chaseStall`: post under full one `chaseAfter` of awake time after the chase. Correct.
- `chaseLine` and `stallPostLine`: the new kinds render. The arbiter branch skips the decision suffix. Correct.
- Unsettled-halt key reuse when a fast resume and re-halt fold into the same history length between probe ticks: the recorded stall is carried over with `ChasedAt` set, so no new chase. F3.

**Findings**

- **F1 — BLOCKING, design**
  - Location: `internal/battencli/dobbynotice.go` `ArbiterStrandLive` (battenRun branch), with `internal/shuttleengine/livestrands.go:34`.
  - Summary: a batten run's own arbiter is spawned in the prime's reed session. There reed names it `&lt;shortname&gt;:arbiter` with no slug segment, because the prime leaves `NameSlug` empty. `LiveStrandsOf(..., slug, ...)` filters on `name.Slug == slug`, so it never sees a live batten-run arbiter.
  - Effect: D4's live-strand guard is dead for batten runs. Take a driver that died with its arbiter still running: either `strand_guid` is empty, or the deadline has passed. The arbiter stall is then chased after the grace, and the orch is told to settle a stop the arbiter is still settling, which is the double settlement D4 exists to prevent. For unsettled batten halts the same blind spot applies.
  - Evidence:
    - `internal/hubgeom/hubgeom.go:46`: "The prime leaves NameSlug and ParentName empty".
    - `internal/reedengine/strand.go:246,266`: `agentname.Format(shortname, slug, ...)` with the geometry's `NameSlug`.
    - `internal/shedarbiter/prompt.go:162`: "reed forms into `&lt;shortname&gt;:&lt;slug&gt;:arbiter`".
  - The prime name also carries no run, so a lookup by run cannot tell one batten run's arbiter from another's there.
- **F2 — MEDIUM, design**
  - Location: `internal/dobbyengine/stopstall.go` `readStopStall`, around lines 97–111, reached from `readRunStall` and `severeRun`.
  - Summary: the arbiter-attempt read and the reed-status read now run for every halted stop, stamped `orch` or `operator` included. Either failure returns `ok=false`, and `severeRun` then returns the recorded memory before the `settle: operator` severe post and before the existing halt and question chases.
  - Effect: a tmux status error, a JSON decode of an `attempt.json` caught mid-write (`writeArbiterJSON` uses a non-atomic `os.WriteFile`), or a directory left by a crash between `MkdirAll` and `WriteFile` suppresses the existing operator post and orch chase. The crash case suppresses them permanently. This contradicts the record's "changes nothing else in those three".
  - Evidence:
    - severe.go `severeRun`: the `own, ok := d.readRunStall(...)`, `if !ok { return recorded }` branch precedes the operator post.
    - `internal/loomengine/arbiter.go:99-119`: `ListArbiterAttempts` errors on any unreadable `attempt.json`.
    - `internal/loomengine/arbiter.go:295-306`.
- **F3 — LOW, design**
  - Location: `internal/dobbyengine/stopstall.go:117`, where the unsettled key is built.
  - Summary: the key `unsettled-&lt;row&gt;-&lt;history length&gt;` ignores folded repeats (`LastRepeats`). Suppose a halt is resumed and re-halts at the same row with the repeat folded into the same history entry, and no probe tick sees it running in between. The recorded, already-chased stall is then carried over as the same stall, and the new halt gets no chase.
  - Evidence:
    - `RunView` and `ChildReading` carry `LastRepeats` (`passes.go` `RunView` doc).
    - `readRunStall`'s `same` compares only Kind and Key.

**Tool calls**

1. Grepped `ArbiterRole` uses and read `writeArbiterJSON`: the manifest lacked how the arbiter strand is named and whether the attempt write is atomic.
2. Read `shedarbiter/prompt.go` `Spec` and grepped batten `haltedStep`: needed the reed name form and whether batten halts at Run-Shed. The `haltedStep` grep returned nothing, so `innerrun.go` itself was not read.
3. Grepped `agentname.Format` in reedengine and the `ReedGeometry` slug: needed where the strand name's slug comes from.
4. Read `reedengine/strand.go:230-270` and `hubgeom` `NameSlug`: confirmed the prime's empty `NameSlug`.
5. Read `battenshed` `haltedStep`: confirmed a child halt keeps batten waiting at Run-Shed.

I created no throwaway repositories.
