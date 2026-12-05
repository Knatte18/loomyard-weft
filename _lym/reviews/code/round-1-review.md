---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/lymtemp/run.go:84
    summary: "The diff changes production lymtemp.Remove, so every lym process's exit now opens its whole run directory's read-only directories before removal, though the record's added entry says production code is unchanged"
    fix: "Revert the internal/lymtemp/run.go hunk (run.remove back to os.RemoveAll(u.dir) and its doc comment back to the one line) and the internal/lymtemp/doc.go line about Remove. Move the opening into test-support code: in internal/testkit/tmuxkit/tmuxkit.go Main, at both afterRun calls (lines 143 and 155), pass in place of lymtemp.Remove a function that first walks dir with filepath.WalkDir and runs os.Chmod(path, 0o755) on each directory, ignoring errors, the way moduleCacheDir in internal/gatecli/farmmodules_integration_linux_test.go:84-97 does, and then returns lymtemp.Remove(). Unverified: that afterRun's remover parameter is of type func() error; it is inferred from lymtemp.Remove being passed there, and afterRun's signature was not read. Then update _lym/landing/summary.md: drop the lymtemp bullet under What changes and the lymtemp sentence under Merge danger, and set the Blast radius line to the one word farmserve."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: "_lym/landing/summary.md#Timing"
    summary: The before and after farm figures carry no sign that the after run reached the shared caches, and the description does not name the command it ran
    fix: "For the run's parent, who rules because the record allows two measurement calls and no more. Choice one: accept the Timing section as it stands, figures without a sign of the path. Choice two: allow one more call of the record's command, lym gate test --tier 2 --host farm ./internal/gatecli, on this commit. Its evidence of the path would be the shared cc- directory under the test binary's run directory holding the gocache, gomodcache and NuGet folders after the run, and no farm server stderr holding the warning that a cache stays in the RAM root, unshared. The Timing section then names that command and that sign beside the figures."
---

### [MEDIUM] lymtemp's production removal changed beyond the record's scope

**Location:** `internal/lymtemp/run.go:84`, with `internal/lymtemp/doc.go:23`

**Issue:** The added entry "Shared caches for test farms only" ends with "Production code is unchanged."
`run.remove` now calls `removeTreeMakingWritable`, so `lymtemp.Remove` walks and chmods the whole run directory on every exit of `lym` and of every other caller.
The commit carries no `Pattern-Departure:` trailer, and the shared-cache change does not force this edit.
The read-only module directories come only from the gatecli test binary's shared cache, and test-support code can open them at that binary's exit.
A leftover is also removed by a later process's `Root.Sweep`, which already uses `removeTreeMakingWritable` (`internal/lymtemp/root.go:58`).
The change description reports the edit openly; it is still a production behaviour change the answer key rules out.

### [MEDIUM] The timing figures show no sign they took the shared-cache path

**Location:** `_lym/landing/summary.md#Timing`

**Issue:** The record's second added entry asks for two calls of `lym gate test --tier 2 --host farm ./internal/gatecli` and the own-farm tests' times read from each report.
The Timing section names no command, only "the package's integration tests on the farm machine (septim)".
Nothing shows that the after run's servers made their links, such as the shared directory's contents or the absence of the unshared-cache warning.
The after times of the own-farm tests are 1.5 to 3 times the before times, which leaves open whether the links were made at all.
The section rightly claims no improvement, but per the rubric a figure offered as evidence about changed code carries a sign that its command reached that code.
A fixer cannot add that sign, since the record allows no third call, so the parent decides.

## Rejected

- `internal/farmserve/serve.go:45` `CacheBoundMB` doc (code-affected-set, LOW): the doc speaks of the root's caches, and a linked cache is no longer held in the root. The new `SharedCaches` field doc states that the trim leaves the shared caches as they are, so no reader is misled.
- `internal/lymtemp/lymtemp.go:56` exported `Remove` doc (code-affected-set, LOW): F1 subsumes it. F1's fix reverts the behaviour the doc would describe.

## Focus verdicts

- lymtemp `remove`: this production change is not licensed. Raised as F1.
- `linkSharedCaches`, the sweep and the trim: the sweep keeps the links by name, and every trim and gauge walk starts at a link path and does not descend, since `filepath.WalkDir` lstats its root. `RemoveAll` and `CreateDirLink` act on each server's own tmpfs root, so servers starting at once do not race; `MkdirAll` on the shared target tolerates a concurrent create. Not a defect.
- `cmd/lymfarm`: `SharedCaches` is set only inside the `-test-root` branch (`main.go:261-267`), and `prepareRAMRoot` reads it only when `NonRoot` is set. A root server never reaches it. Not a defect.
- gatecli tests: `farmCaches` is made once per binary through `farmSharedDir`'s `sync.Once`, as `farmToolchains` is. `ownCaches` is set before the .NET test's first server start. No existing assertion is widened or removed. Not a defect.
- Change description: its claims match the diff, apart from the figures raised as F2. The door `two-way` holds, since the diff changes no record format or config meaning, deletes no data and pushes nothing. The blast radius is revisited in F1's fix.
