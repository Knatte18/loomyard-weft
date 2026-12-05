---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/loop.go:747
    summary: The binary check re-execs the dobby while a build cache trim is in flight, cutting the trim short after its start was recorded and its landing mark cleared, so the cut trim counts as done until the next due time.
    fix: "In internal/dobbyengine/loop.go, change the guard at line 747 from `if d.teardown == nil {` to `if d.teardown == nil && d.cacheTrim == nil {`. Widen the comment above it (line 746) to name the trim in flight beside the teardown. In internal/dobbyengine/cachetrim.go, add a sentence to the trimBuildCache doc comment saying the binary check waits for a trim in flight. In internal/dobbyengine/doc.go, add the same fact to the build cache trim bullets under line 477. Unverified: whether an existing loop test pins that the binary check runs on every tick while no teardown is in flight. A nil cacheTrim leaves that behaviour unchanged."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbyprime.go:75
    summary: "When buildcache.Trim fails before it locates the cache (go env GOCACHE fails or ctx is cancelled), hubCacheTrim reports \"removed 0 entries, 0 MB, from ; ...\", claiming a trim ran on an empty path."
    fix: "In hubCacheTrim in internal/beamcli/dobbyprime.go, after the Skipped check, add `if report.Dir == \"\" { return \"\", err }`. Trim leaves Dir empty only on a locate error, so err is non-nil there. The removed-count line then frames only an error from a trim that read a cache."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/dobbyengine/loop.go:810
    summary: The tick doc and the dobbyengine doc say the trim runs on every tick whatever else is held, but every early error return in tick before line 886 skips it, the countLandings one included.
    fix: "Reword the claim in internal/dobbyengine/loop.go:810 and in the build cache trim bullet in internal/dobbyengine/doc.go:479. Say the trim runs after the landing count on every tick whatever hold stands, and that a tick an earlier step failed skips it. Leave the step's position in tick unchanged, since the landing mark it reads is set by countLandings."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:931
    summary: The overview's accounts of what the prime's dobby does, the dobbyengine tree line and the beam paragraph's dobby duties, leave out the new build cache trim.
    fix: "In docs/overview.md, add the trim to the clause about the prime's dobby in the internal/dobbyengine/ tree line (line 306). Do the same in the dobby paragraph at line 932 (\"The prime's dobby also concludes the intake agent ...\"). For example: the prime's dobby also trims the build cache of the hub's scoper daily, and after a landing once six hours have passed since the last trim."
  - id: F5
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/beamcli/dobbydeps.go:610
    summary: Only landings into the prime mark a trim due. A landing batch into a beam on the same machine never does, though its builds fill the same machine-wide cache; the daily trim alone covers it.
    fix: "Choose one. (a) Accept the gap: the board entry names the prime's dobby, the daily trim covers beam landings within a day, and a beam's own landing into the prime counts once it lands. Note this bound in the build cache trim bullets of internal/dobbyengine/doc.go. (b) Build it: mark a landing since the last trim from every beam on this machine. That needs a seam the prime's dobby can read, either beam dobbies writing the prime's state record or a machine-wide landings read, and neither exists yet."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The blast radius `dobby` names less than the change can break. The dobby now deletes cache entries unattended while gate runs build, and buildcache's own doc says a build that looked an entry up just before its removal can fail."
    fix: "In _lym/landing/summary.md, change the line `**Blast radius:** dobby` to `**Blast radius:** gate`. The worst break of a wrong trim schedule is failed or slowed gate builds across the machine."
---

### [MEDIUM] A re-exec cuts a trim in flight short

**Location:** `internal/dobbyengine/loop.go:747`
**Issue:** The loop runs `CheckBinary` right after each tick unless a teardown is in flight.
`trimBuildCache` writes `CacheTrim{LastStart: now}` before its goroutine starts, which also clears `LandedSince`.
A re-exec in the next instant ends the process and the walk with it.
The record then reads as a trim done at `now`, so the next one waits 24 hours, or six hours after a fresh landing.
A landing that installs a new lym binary is the moment most likely to trigger both a landing-due trim and a re-exec.
The loop already holds the check for a teardown for the same reason, at `loop.go:746`.

### [LOW] A locate failure is reported as a trim of an empty path

**Location:** `internal/beamcli/dobbyprime.go:75`
**Issue:** `buildcache.Trim` returns a report with an empty `Dir` when `go env GOCACHE` fails for a reason other than a missing command or a disabled cache.
`hubCacheTrim` then prefixes the error with `removed 0 entries, 0 MB, from `, which misstates what happened.

### [LOW] "On every tick whatever else is held" overstates the trim step

**Location:** `internal/dobbyengine/loop.go:810`
**Issue:** The trim call at `loop.go:886` follows the tick's early returns: the state update, the scheduling steps, `clearEveryAccountWait` and `countLandings`.
A failure in any of them, such as a repeating "this machine's name is unknown" from the landings seam, skips the trim on every tick it repeats.
The step's position is sound, since it reads the landing mark `countLandings` sets.
The two doc claims are what is wrong.

### [LOW] The overview omits the dobby's new duty

**Location:** `docs/overview.md:931`
**Issue:** Only the `internal/buildcache/` tree line names the dobby's trim.
The `internal/dobbyengine/` tree line and the beam paragraph's list of what the prime's dobby does still leave it out.

### [LOW] Beam landings do not mark a trim due

**Location:** `internal/beamcli/dobbydeps.go:610`
**Issue:** The prime's `Landings` seam reads `battencli.DobbyLandings` over the runs whose parent is the prime.
A landing batch into a beam therefore never sets `CacheTrim.LandedSince`, though it builds into the same machine-wide cache.
The board entry asks for a trim after a landing batch and names the prime's dobby, which leaves open which landings count.

### [LOW] The blast radius names less than the change can break

**Location:** `_lym/landing/summary.md#Merge danger`
**Issue:** The change makes the dobby delete Go build cache entries on its own schedule.
Per `internal/buildcache`'s package doc, a build that looked an entry up just before its removal can fail and must be run again.
If the schedule is wrong, that breaks gate runs on the machine, not only the dobby.

## Rejected

- Door `two-way`: the removed entries are a regenerable cache the go command rebuilds on its next use, and `lym cleanup --apply` already deleted the same entries. The new `cache_trim` key is additive in a record rewritten through `internal/state`, so an older binary keeps it. A revert restores the old behaviour.
- Farm cache (focus 4): no finding. `farmserve/golang.go` puts `GOCACHE` in the RAM root, `cacheItems` lists its files, and the shared bound's least-recently-used trim removes them. The change description's claim holds.
- Concurrent trims by several hubs' prime dobbies on one machine: `trimGoCache` treats an entry another process removed first as no error. A double trim can only double-count removed entries in a log line.
- Trim cut by the dobby's end or a restart: the recorded start makes the next trim wait for its due time, as the doc comment states. The re-exec case is F1, because the loop's own teardown guard shows the repository treats a cut-short step there as a defect.
- `TestTrimBuildCache`'s harness counts a trim by the replaced channel and replaces the channel in `awaitTrim`. Both observe the real step: a missing landing mark, a start recorded only on success, or a second trim while one runs would each fail an assertion.
