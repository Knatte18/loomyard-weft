# Card 10 — farm-root-rules

**Create:**
- `lymnet/farmserve/rootrules.go`
- `plan:lymnet/farmserve#pressureFacts` -> `type pressureFacts struct`
- `plan:lymnet/farmserve#floorPressure` -> `func floorPressure(f pressureFacts) (rootPressure, bool)`
- `plan:lymnet/farmserve#cachePressure` -> `func cachePressure(f pressureFacts) rootPressure`
- `plan:lymnet/farmserve#weighFacts` -> `type weighFacts struct`
- `plan:lymnet/farmserve#weighRoot` -> `func weighRoot(f weighFacts) (admission, bool, bool)`
- `plan:lymnet/farmserve#busyFacts` -> `type busyFacts struct`
- `plan:lymnet/farmserve#busyAfterTrim` -> `func busyAfterTrim(f busyFacts) admission`

**Edit:**
- `lymnet/farmserve#ramRoot.pressure`
- `lymnet/farmserve#scheduler.weigh`
- `lymnet/farmserve#TestScheduler`

**Uses:**
- `lymnet/farmserve/doc.go`
- `lymnet/farmserve#noRootRefusal`
- `lymnet/farmserve#measurement`
- `lymnet/farmserve#admission`
- `lymnet/farmserve#rootPressure`

**After:**
- `7-farm-rig`

**Intent:**
Move the RAM root's grant, trim-first or busy choice over free space (D2) into pure functions in the new production file `lymnet/farmserve/rootrules.go`.

- `pressureFacts` holds the root's free megabytes, the caches' held megabytes and their bound.
  `floorPressure` returns the hold and live-trim mark of free space under `minFreeMB`, and whether it applies; `cachePressure` returns the low-mark live-trim mark and the hold of caches over their bound.
  `ramRoot.pressure` keeps its reads in today's order: it reads free space, returns `floorPressure`'s answer when it applies before reading any cache, and otherwise reads the caches, keeps its warn-and-no-trim return when they cannot be measured, and returns `cachePressure`'s answer.
- `weighFacts` holds whether the scheduler drains, whether it trims and its hold, whether a trim just ran, the measurement, and whether the server is own-user.
  `weighRoot` returns `weigh`'s answer in today's order (drain refusal, the trim hold, the unreadable-root refusal, a grant with no pressure, the `trim:` hold on a first pass) and two reports: whether the after-trim mark was consumed, true once the pass is past the drain and trimming checks, and whether the after-trim free-space check is due.
  `busyFacts` holds the free megabytes read after the trim and the own-user flag; `busyAfterTrim` returns the `busy:` refusal, its way forward chosen by the flag, under `minFreeMB`, and a grant otherwise.
- `scheduler.weigh` clears `s.trimmed` exactly when `weighRoot` reports the mark consumed, so a pass with no pressure still clears it and a draining or trimming scheduler keeps it, as today.
  It reads `s.root.freeMB()` only when the check is due, its read error still answered by `noRootRefusal`.
- `chooseTrim` and `liveTrimmable` are already pure, with `TestChooseTrim` their table (D2's already-pure clause).

`TestScheduler` already tests the weighing over its `fakeRoot`, so the functions' tables join it (D2): `pressureFacts` rows for `floorPressure` and `cachePressure` (free space under the floor, caches over their bound, past their low mark, under it), whose rule `ramRoot.pressure` reads from the filesystem, and `busyFacts` rows for the farm-user and the own-user busy way forward, with literal holds, marks and refusal prefixes.
`TestScheduler` also takes a `weighFacts` subtable beside the `pressureFacts` and `busyFacts` ones, with literal answers and both reports on each row:
a draining scheduler (the drain refusal; neither report), a trimming one (its hold; neither), an unreadable measurement (the `noRootRefusal` prefix; consumed), no pressure (a grant; consumed), pressure on a first pass (the `trim:` hold; consumed) and pressure after a trim (consumed and check due).
The existing subtests keep reaching the branches through `scheduler.weigh`.
`FreeSpaceShortAfterATrimAnswersBusy` and `AnUnreadableRootRefuses` stay as they are: they also assert the trim count and an empty holder, the trim-before-busy order the functions do not hold.
The new rows add under 0.1 seconds to one `tier0` run.

Bound: no moved function waits, sleeps, locks, spawns or reads the filesystem; the caller holds `mu` as before.

**ImpactSummary:** Two production methods of `lymnet/farmserve` call new pure functions, signatures and answers unchanged; one existing test widens, no other package changes.
