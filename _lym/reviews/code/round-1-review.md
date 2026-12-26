---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/machinecli/start_test.go:488
    summary: "The new row ADevBuildSaysItLeavesTheLaunchersAndTheHubStarts hand-writes desktoplauncher's answer in the desktop seam, a stand-in for another module's error that PATTERN-test-stand-ins forbids, so the row never reaches the real guard."
    fix: "In internal/machinecli/start_test.go, make the row drive the real desktoplauncher.Locate under a stamped dev channel. (1) Add a field `devBuild bool` to the table of TestStart_WindowAndHubFailuresLeaveTheRestStarted, with a comment that such a row stamps the dev channel and takes the machine's real desktop lookup. (2) In the row, replace the `mutate` func with `devBuild: true` and keep `check` as it is. (3) In the row loop, call t.Parallel() only when !tt.devBuild. After newStartDeps, when tt.devBuild, save buildinfo.Channel, restore it in t.Cleanup, set it to buildinfo.ChannelDev, and set d.desktop = desktoplauncher.Locate. (4) Remove t.Parallel() from the test function itself, so that the row runs while every parallel test and row is paused, and say so in a comment above the function, as internal/dobbyengine/launcher_test.go does. (5) Import github.com/Knatte18/loomyard/internal/buildinfo. All names used are exported, and testmain.Main already points XDG_DESKTOP_DIR into the run directory, so a missing guard writes no launcher on the operator's desktop. Unverified, since this review changes no file: that the row fails once the guard in Locate is removed; by reading, Locate would then return a desktop and the warning would be missing."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/loop.go:373
    summary: "The docstrings of Run (loop.go:373) and CatchUp (catchup.go:79) still say without exception that a start adds and a catch-up removes the hub's launcher, which is false under a dev build."
    fix: "In internal/dobbyengine/loop.go:373 write: `// Every start but a dev build's, a re-exec's included, adds the hub's desktop launcher when this machine owns the beam.` In internal/dobbyengine/catchup.go:79 write the sentence as two lines: `// Last, unless this is a dev build, it removes the hub's desktop launcher` and `// when the pulled board reads that this machine owns nothing in the hub;`, leaving the line after it as it stands. Keep the loop.go change on one line: that file is at 997 of its 1000 allowed lines."
---

The guard does what the board entry asks.
Every production path to a `Desktop` goes through `desktoplauncher.Locate`: `internal/dobbyengine/launcher.go:108`, `internal/machinecli/cli.go:155`, and `internal/claudecli/machine.go:126` and `:142`.
No production code builds a `Desktop` value itself, and the retitling of other hubs' launchers happens inside `Desktop.Add`, so the one check covers it.

Test runs on this tree, both through `lym gate test`:

- tier0 over `desktoplauncher`, `dobbyengine`, `claudecli` and `machinecli`: 1592 passed, 0 failed, 5 skipped.
- tier1, `TestOperatorVerbs_RegisterLoginAndRunOnAnAccount` alone: passed.

I did not run the tests with the guard removed, since this review changes no target file.
What follows about a missing guard comes from reading the code.

Verdicts on the focus entries:

- **Writers of launcher files:** gating `Locate` covers them all, the catch-up included. Not a defect.
- **Messages:** each is true for both `ErrDevBuild` and `ErrNoDesktop`.
  The way forward holds too: `keepAccountLaunchers` under the installed lym adds an account launcher that is missing and removes one whose number is unregistered.
- **`DevBuildBesideAnotherHub`:** without the guard, the start would rewrite both launchers from `/opt/installed/lym` to `/opt/lym`, and the catch-up would remove this hub's.
  The text comparison catches the rewrite, and it and `want: true` both catch the removal.
  The row runs serially, while the parallel tests and rows are paused, and restores the channel in a cleanup, so the global is safe.
- **`operator_test.go` and `start_test.go`:** the first drives the real guard and checks that the account launcher stands. The second does not reach the guard: see F1.
- **Help texts, `doc.go` files and docs:** true under a dev build and consistent with each other. Two docstrings outside the diff are not: see F2.

### [BLOCKING] The dev build row of `lym machine start` fakes the launcher module's answer

**Location:** `internal/machinecli/start_test.go:488`

**Issue:** The row sets `d.desktop` to a function that returns `desktoplauncher.ErrDevBuild`.
In production another module, `desktoplauncher.Locate`, fills that seam (`internal/machinecli/cli.go:155`).
`pattern/PATTERN-test-stand-ins.md` says: "An error of another module is provoked in the real module, through the state it reads."
It also says: "No change adds a stand-in this rule forbids."
The state `Locate` reads is `buildinfo.Channel`, which the two other changed tests stamp, so the real module can be driven here as well.
As written, the row passes even if `Locate` stops refusing a dev build.
The severity follows from the review's rule that every violation of a listed constraint is BLOCKING.
The production code is not at fault.

### [LOW] Two docstrings leave out the dev build exception

**Location:** `internal/dobbyengine/loop.go:373`

**Issue:** `Run`'s docstring says "Every start, a re-exec's included, adds the hub's desktop launcher when this machine owns the beam."
`CatchUp`'s, at `internal/dobbyengine/catchup.go:79`, says "Last, it removes the hub's desktop launcher when the pulled board reads that this machine owns nothing in the hub".
Neither holds under a dev build.
The diff corrected the same statement in `launcher.go` and in the package's `doc.go`, but not here.

## Rejected

- `lens:code-scope` S1, LOW: an installed lym on a machine with no desktop prints reworded warnings, against "The installed build's behaviour is unchanged."
  The entry also asks these verbs to say that a dev build leaves the launchers alone, and the old shared words, "no desktop launcher is kept", would contradict that.
  Separate words per error would put a dev build branch in each caller, against "The decision stands in one place, not once per caller."
  Exit codes, JSON keys and launcher actions are the same, and nothing in the repository reads the old text.
