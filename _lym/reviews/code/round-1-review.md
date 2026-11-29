---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/machinecli/start_integration_test.go:169
    summary: The success row returns once each places entry is settled, but the placement child still runs and writes into the hubforge hub's temp tree after it settles, so t.TempDir cleanup and tmuxkit.Main's leftover check race it.
    fix: "In start_integration_test.go, after the loop that awaits each settled entry, wait until no process still works in the hub. Poll tmuxkit.Pids with tmuxkit.ProcCwd every 20ms, under the same one-minute deadline as awaitSettledEntry, until no pid's cwd equals hubPath or lies under it; the child's cwd is the hub (kwinplace.Spawn sets cmd.Dir = hubPath). Fail with t.Fatalf naming the pids still there once the deadline passes. Run the same wait on the missingLym row too, before it returns. A tier1 file that references a tmuxkit export needs an entry with a reason in cmd/lym/tierpurity_test.go's allowedTmuxkitOutsideTmuxTier allowlist, per PATTERN-test-speed's admission of a tier1 file that uses only the spawn-free /proc probes; add one for internal/machinecli/start_integration_test.go naming that it waits for the placement child to exit. Unverified: the exact shape of an allowedTmuxkitOutsideTmuxTier entry, since only its name was read."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/machinecli/start_integration_test.go:144
    summary: The removed tier0 test pinned each window's own pid on its hand-off (101 for the prime, 102 for pay); the new test checks only pid > 0, and its places-entry pid check is circular, so a swapped or shared pid passes, and no commit of the range carries a Loosened-Check trailer.
    fix: "In TestStart_HandsEachPlacedWindowToThePlacementChild, wrap the opener d.terminal returns: build opener := kdekit.Opener(t, kdekit.PlasmaWayland, konsole) once per subtest, and return a func that calls it and records the returned pid in a map keyed by title. Replace the pid > 0 loop with a check that each handed call's pid equals opened[call.title] and that pid is positive, reporting \"hand-off of %s carries pid %d; want %d, the pid its window opened with\"."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/testkit/kdekit/kdekit.go:147
    summary: kdekit.Opener starts a process through termwindow's Launcher.Open, so a kit now spawns, and a tier0 test could call it past the tier purity scan; its one caller is machinecli's tier1 test.
    fix: "Move Opener out of kdekit into internal/machinecli/start_integration_test.go as an unexported helper with the same body: session := kdekit.Session(t, kdekit.PlasmaWayland); launcher := termwindow.Konsole(konsole); return a func calling session.OpenWindow(launcher, dir, title, lymPath). Drop the termwindow import and Opener from kdekit.go, remove the two sentences about Opener and the Konsole program from kdekit's package doc, including the opening line's claim that it stands in for Konsole. Change the docs/overview.md line to say kdekit answers kwinplace's placement checks from a recorded KDE Plasma session, without the opener half. Update the file header of start_integration_test.go only if it names kdekit's opener."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/testkit/kdekit/recordings_test.go:30
    summary: The tier0 recording test asserts the source's command, date and machine but not the plasma and kwin versions, which PATTERN-test-stand-ins requires beside a recording.
    fix: "In TestRecordings_PassThePlacementChecks, extend the condition to rec.Source.Command == \"\" || rec.Source.Date == \"\" || rec.Source.Machine == \"\" || rec.Source.Plasma == \"\" || rec.Source.KWin == \"\", and change the message to \"want its command, date, machine and Plasma and KWin versions named\"."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/testkit/kdekit/recordings_test.go:33
    summary: No row pins kdekit.Session's documented absent-key contract; a LookPath that answered no error for a program the recording lacks would hand a test a placing session the real checks refuse.
    fix: "kdekit.Session builds its answers only from an embedded recording by name, so a test cannot hand it a cut one. In kdekit.go, split Session's body into an exported func SessionOf(name string, rec Recording) kwinplace.Session holding the Getenv and LookPath closures, and make Session call it after Embedded. In recordings_test.go, add two assertions per recording, which the stand-in rule permits as cuts: clone rec's Programs without qdbus6 and assert kdekit.SessionOf(name, cut).PreLaunch(true) returns an error containing qdbus6; clone rec's Env without KDE_SESSION_VERSION and assert the error contains KDE_SESSION_VERSION."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius kwinplace names less than the diff can break: the diff changes the production window opening of lym machine start (machinecli/cli.go) and lym reed window and retile (reedcli), and termwindow's Konsole launcher build."
    fix: "In _lym/landing/summary.md's ## Merge danger section, change the line to **Blast radius:** windows, the one word covering terminal window opening and placement across machinecli, reedcli, termwindow and kwinplace."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/kwinplace/prelaunch.go:1
    summary: The file header says the file decides from the opening process's environment, but the decision now comes from the Session value the caller hands in.
    fix: "Change line 1 of internal/kwinplace/prelaunch.go to: // prelaunch.go decides from a desktop session's facts whether a window is placed, and opens it."
---

### [MEDIUM] The test returns while the placement child still writes into the hub

**Location:** `internal/machinecli/start_integration_test.go:169`

**Issue:** `Flow.Place` settles the entry and then runs `afterPlace`, which is `desktophook.AfterPlacement` (`internal/kwinplace/flow.go:132-140`, `internal/reedcli/placewindowchild.go:92-94`).
`placeHandedWindow` then logs a Warn, which the child's durable sink writes into `HubLogsDir(hubPath)` (`placewindowchild.go:57,114`).
The sink arms lazily with `os.MkdirAll` and `OpenFile(O_CREATE)` (`internal/logger/sink.go:116,127`).
So the child can create files inside the hubforge temp tree after the test has seen both entries settled and returned.
The subtest's `t.TempDir` cleanup then races it and can fail with "directory not empty".
A child still alive at the package's end, its cwd being the hub (`internal/kwinplace/child.go:49`), also fails `tmuxkit.Main`'s leftover check.
Five tier1 runs passed here, so this is a flake risk under load, not a failure seen.

On the rest of the first focus entry:
the child reaches no desktop, journal or D-Bus, since PATH holds only `git` and `ReadTilingOutput` is its first program call.
Its state directory follows `XDG_STATE_HOME`, which `tmuxkit.Main` points at the run directory, so no per-user lock or state of the machine is touched.
No production duration is waited out.
The settled entry can also come from `recordUnplacedWindow` on an earlier failure, which records the same title and pid, so the test does not tell the screen-read failure from another one; it pins only that the child ran and settled the entry, which is the behaviour its name states.

### [MEDIUM] The hand-off's pid is no longer checked per window

**Location:** `internal/machinecli/start_integration_test.go:144`

**Issue:** The removed tier0 test asserted that the prime's hand-off carried pid 101 and pay's carried 102, the pids its opener returned for each window.
The new test asserts only `call.pid > 0`.
Its later `entry.PID == call.pid` check compares the child's record with what the child was handed, so it holds whatever pid start passes.
A start that swapped the two windows' pids, or handed both the same one, passes.
No commit of the range carries a `Loosened-Check:` trailer.

### [LOW] The kit spawns a process through Opener

**Location:** `internal/testkit/kdekit/kdekit.go:147`

**Issue:** `PATTERN-test-isolation` bans spawning imports from kits so that no kit starts a process beyond what its imports allow.
`kdekit.Opener` reaches `exec.Command` through `termwindow`'s `Launcher.Open`, which the import scan does not see.
A `tier0` test calling it would spawn past `cmd/lym/tierpurity_test.go`.
Its only caller is machinecli's tier1 test, so the helper belongs there, and the kit keeps the session stand-in alone.

### [LOW] The recording test does not check the versions in the source

**Location:** `internal/testkit/kdekit/recordings_test.go:30`

**Issue:** The rule asks every recording to name the version of the outside thing.
The recording does name Plasma and KWin 6.6.6, which match `plasmashell --version` and `kwin_wayland --version` on the recording machine.
But the check the test makes would pass a recording that named neither.

### [LOW] Session's answer for a key the recording lacks is unpinned

**Location:** `internal/testkit/kdekit/recordings_test.go:33`

**Issue:** `kdekit.Session` documents that a variable the recording lacks reads as unset and that a program it lacks is not on PATH.
No row exercises either.
Every recording holds every key, so a fallback that answered success would pass every test while handing callers a placing session.

### [LOW] The blast radius names one package of several

**Location:** `_lym/landing/summary.md`

**Issue:** The diff changes the production calls that open terminal windows in `lym machine start` and `lym reed window`, the session check of `lym reed retile`, and the Konsole launcher `termwindow.Resolve` returns.
A break in any of them breaks window opening, not kwinplace alone.
The `two-way` door holds: the diff changes no record format, config meaning or data, and pushes nothing.

### [NIT] The prelaunch.go header describes the old input

**Location:** `internal/kwinplace/prelaunch.go:1`

**Issue:** The checks now read whatever `Session` the caller passes, a recorded one included, not the opening process's environment.

## Rejected

- code-scope F1, which says `newStartDeps`' terminal still hand-writes OpenWindow's answer: the board entry is the hand-off test's finding F26, whose stand-ins were the `kwinplace.Spawn` stub and the placing-true opener that test wrote, and the diff removes both. The `(0, false, nil)` terminal of the other start tests is the inventory's separate `terminal` row, which `docs/research/no-fake-other-modules/fabric-batten.md` leaves to its own sweep.
- code-affected-set F1, which counts two stand-ins for the desktop session because of `prelaunch_test.go`'s hand-written env: that table lives in `kwinplace`, the one package that reaches the session, and predates this diff, which only renamed its calls. Its refusal rows need values no recording of a placing session holds, and `kwinplace`'s internal tests cannot import a kit that imports `kwinplace`.
- The dropped `AnUnplacedWindowIsNotHandedOff` row: `newStartDeps` sets no `handPlacement` and its terminal never places, so a hand-off of an unplaced window in any start test that opens a window panics on the nil field and fails. The change description states this correctly.
- `true` standing in for Konsole: lym reads only the process id of what the launcher starts (`internal/termwindow/termwindow.go:117-125`), so `true` stands in for nothing lym reads from Konsole's answers. The tier3 contract test compares the env values and the program lookups, which are what `PreLaunch` reads.
- A finding that `docs/research/no-fake-other-modules.md` or its inventory files needed an update: they record the tree at a fixed commit as a dated research report, and the `machinecli` rows never named `handPlacement`.
