---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposal filled the area root from lymtemp.AreaRootPath(os.TempDir(), ...), but inside an area os.TempDir() is the run directory, so that call names the wrong path. The area root is read from TMUX_TMPDIR, which the area sets to it, and SessionRuleset refuses when no rule on that root exists."
  - id: F4
    disposition: fixed-differently
    reason: "The proposal guarded creelcli.spawnDaemon alone. The dobby daemon start shares hubgeom.RefuseSpawnOutsideArea with it, so the guard sits there and covers both. It reads areaengine.SessionNarrowedEnv, which runSession sets on a narrowed session's child."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Fixer-report, round 1

F5, F6 and F7 are `decision`-class findings, which my parent holds. No ruling on them reached me, so this report leaves them out.

## What I changed

- **F1** (`1a4defbfd`, `7ebe05e8d`):
  - `NarrowsToPair` takes the hub-wide roles as a parameter, and the package variable is gone.
  - `areacli.hubWideRoles` lists the orch, driver, tackler, piecer, webster's Merriam role, the weaver's batch role and the two gate fixers.
  - It also lists webster's cold `recovery` role, which a self-check fork found.
  - A grep of the stencils for `card-verify`, `gate test --gate card` and `webster fix-verify` named the webster implementer and master, the weaver batch, and the gate fixer stencils.
    The implementer runs as a fork inside Merriam's session, so it carries no role of its own.
  - The `NarrowsToPair` comment, the `areaengine` doc.go paragraph, the `areacli` doc.go paragraph and the `docs/overview.md` sentence are updated.
  - `TestSessionDomain` has rows for `lym:feat:webster` and `lym:feat:weaver` that keep the hub.
- **F2** (`1a4defbfd`):
  - `SessionLaunchLine(sh, lymBinary, line)` builds the line with `sh.Invoke(lymBinary)`.
  - `inAreaSession` resolves the path with `selfexec.LymBinary()` and returns `(Launch, error)`.
  - The four call sites (`run.go`, `relaunch.go`, `accountrelaunch.go`, `open.go`) return that error through their existing error path.
  - The test row expects `'/opt/lym/bin/lym' area session --command '...'`.
- **F3** (`1a4defbfd`, `7ebe05e8d`):
  - `SessionRuleset` drops the area-root rule and grants write on the session's own temp directory in its place.
  - `SessionPlaces` gains `AreaRoot` and `TempDir`.
  - `sessionPlaces` takes `TempDir` from `os.TempDir()` and `AreaRoot` from `TMUX_TMPDIR`, and fails when that variable is unset.
  - `SessionRuleset` fails when `AreaRoot` is set and the area's rules hold no rule on it.
  - `TestSessionDomain` holds the area-root rule in its hub rules, and has a new subtest for the refusal.
  - The review's `Unverified` fact holds: the run directory is created directly under the area root (`internal/lymtemp/run.go`, `newRun`), and the area sets `TMPDIR` to it (`internal/areaengine/env.go:96`).
  - Whether anything a task session runs writes elsewhere under the area root is still unverified. The run directory is shared by every area process, so the grant keeps a narrowed session able to read and write other sessions' temp files, but not the tmux socket directory.
- **F4** (`1a4defbfd`, `7ebe05e8d`): `areaengine.SessionNarrowedEnv` is set to `1` on a narrowed session's child by `runSession`. `hubgeom.RefuseSpawnOutsideArea` refuses when it is set, naming the way forward. The creel daemon spawn and the dobby spawn both run that check.
  - The review's `Unverified` fact, how a refused spawn reaches a hook, is not read: the refusal returns through the same error path the existing refusals of that check take.
- **F8** (`1a4defbfd`): the `inAreaSession` comment now says the session verb fails the same way and starts no provider when the inside test fails.
- **F9** (`c354250fa`): `exitCodeOf` wraps a failed wait as `area: wait for the child process`.
- **F10** (`ffada576c`): the narrowing test and the inherited-descriptor test are subtests of one `TestRestriction`, which keeps the tier gate, `t.Parallel()` and the ABI skip once. Both subtests' assertions are unchanged.
- **F11** (`4262e6182`): the two outside-an-area rows are subtests of `TestAreaCLI`, and `internal/areacli/session_test.go` is deleted.

Red-checks:
- `TestSessionDomain/RulesetGrantsThePairInPlaceOfTheHub` failed with the area-root skip removed from `SessionRuleset`.
- `TestSessionDomain/RulesetWithNoAreaRootRuleIsRefused` failed with the refusal disabled (`if false && ...`).
- Both breaks were restored, and `git diff` showed only the intended changes before each commit.
- Not red-checked: the two new `narrows` rows for webster and weaver, the SessionLaunchLine row, and the F10 and F11 moves.
  The two rows pass their own role list to `NarrowsToPair`, and the moves keep their assertions unchanged.

Gates: tier 0 and tier 1 passed for `areaengine`, `areacli`, `creelcli`, `hubgeom` and `shuttleengine`. `lym loom lint-comments` reports no finding.

## Self-check

All four forks returned a report.

- fix-code-correctness: no findings. It noted two test gaps that the rubric does not count: the production `hubWideRoles` list is not pinned, and the creel refusal is untested.
- fix-consistency, LOW: `areacli/doc.go` and the verb's `Long` text did not carry the temp directory and the hub-wide roles. Fixed, `7ebe05e8d`.
- fix-consistency, LOW: `AreaRoot` is derived inline where `lymtemp` derives the same relation. Fixed differently: the area root now comes from `TMUX_TMPDIR`, so there is no inline derivation to keep in step.
- fix-proposal, MEDIUM: webster's cold `recovery` role was missing from the hub-wide list. Fixed, `7ebe05e8d`.
- fix-proposal, LOW: the `filepath.Dir(os.TempDir())` derivation failed open silently. Fixed, `7ebe05e8d`, by reading `TMUX_TMPDIR` and refusing when the area-root rule is absent.
- fix-proposal, LOW: the temp directory is shared by every area process. Deferred: a per-session temp directory needs a change to the launcher's environment, which is a design call for my parent.
- fix-proposal, LOW: no test covers the `sessionPlaces` derivation. No change: the rubric counts a missing test as a finding only when its break lands wrong code, loses data or corrupts a record.
- fix-affected-set, MEDIUM: the guard covered the creel spawn but not the dobby spawn. Fixed, `7ebe05e8d`, by moving it into `RefuseSpawnOutsideArea`.
- fix-affected-set, LOW: `loomcli/sharedbootstrap.go` and `orchcli/runs.go` start strands without the session verb. Deferred: the review did not name them, and whether the `sharedbootstrap.go` strand is an agent session is unverified.

## Disputed

None.

## Deferred

- Per-session temp directory (fix-proposal, LOW): a narrowed session still reads and writes the run directory every area process shares. What closes it: a decision from my parent on whether the launcher gives each session its own `TMPDIR`, which changes `areaengine`'s launcher and its environment.
- Strands started without the session verb (fix-affected-set, LOW): `internal/loomcli/sharedbootstrap.go:440` and `internal/orchcli/runs.go:109` call `reed.AddStrand` directly. What closes it: my parent's check of whether either starts an agent session that should narrow.

## Rulings

None reached me.
