---
verdict: BLOCKING
findings:
  - id: F8
    carries: F3
    severity: MEDIUM
    class: consistency
    location: internal/shuttleengine/tenter.go#revivalLine
    summary: "The code keeps every revived line inside tenter as the arbiter's ruling arbiter-r1-7b10b5 says, but the change description at _lym/landing/summary.md still says the status and runs strands stay tented \"until their owners replace them\", which the ruling ordered rewritten; the round-1 fix also left other claims there false."
    fix: "The fix site is _lym/landing/summary.md, not tenter.go; tenter.go needs no change. (1) Under `## Design decisions`, replace the sentence `After a revival with the switch on, they run inside tenter until their owners replace them.` with `After a revival with the switch on, they run inside tenter until the lym build changes, since their owners keep a live strand of the current build.` (statuspane.StrandCurrent in internal/statuspane/build.go keeps a live strand whose sidecar names its guid and the current build, and both internal/loomcli/bootstrap.go and internal/orchcli/runs.go decide through it). Keep the existing sentence that an opened session's marker write and `lym reed remove` run inside tenter after a revival. (2) Under `## What changes`, change `shuttleengine.RevivalWrap(dirs, worktreeRoot, paneDir)` to `shuttleengine.RevivalWrap(dirs, worktreeRoot, paneDir, filter)` and say the filter runs on the line once its stored wrap is removed, before the new wrap. Replace the bullet on `reedengine.Engine.SetRevival(filter, wrap)` with one saying `SetRevival(rewrite)` replaces `SetRevivalFilter`, a rewrite error launches nothing and fails the resume or relaunch, and both revival paths go through `launchRevivedLocked`. Add a bullet saying that a launch whose script cannot be written, and whose typed line holds a control character, fails instead of typing it (internal/reedengine/spawn.go, launchStrandLocked). (3) Under `## Tests`, change the TestRevivalCmd bullet to say the replayed line is the resume command, else the command, passed through the rewrite, and a rewrite error replays nothing. Add that TestRevivalLine covers the filter reading the line inside the stored wrap and a lone exit getting no check start, that TestLaunchStrandLocked_WriteFailureSendsTheFullLine refuses a line holding a control character untyped, and that TestStrandOps_RealTmux and TestAddStrand_IfAbsent_RelaunchesAShellOnlyPane assert the relaunch runs the rewrite's line."
  - id: F9
    severity: BLOCKING
    class: decision
    location: internal/reedengine/spawn.go#launchStrandLocked
    summary: "The rebuilt wrap still reaches the pane through a file tented sessions can write: stageLaunchScript writes the composed line to <anchor>/.lym/reed/launch/<guid>.sh and the pane's shell, outside every tent, sources it only after its login shell boots, so a tented process of the worktree can replace the script in that window and run code outside tenter at a revival, the escape the goal asks to close."
    fix: "Offer the run's parent two choices. (a) Accept the gap for this task: leave the code as it is and state in _lym/landing/summary.md, under `## Design decisions`, that the revived line runs from a launch script under the anchor's .lym, which a tented process of the worktree can still rewrite before the pane sources it; the parent files a board note for a task that closes it. (b) Build it in this task: in internal/reedengine/spawn.go and internal/reedengine/panebin.go, stop running a revived or launched line from a file inside the anchor's .lym. Write the launch script under a directory tenter's policy does not grant to sessions, named through internal/lymdirs as PATTERN-lym-files requires. Or type a payload that carries the whole wrapped line, now that launchStrandLocked refuses control characters; that loses the short source statement the pane shows. Extend TestLaunchStrandLocked_LaunchScript to pin the new path. Unverified: whether the hub's _tenter policy grants writes to <anchor>/.lym/reed/launch (this hub's Bolt checkout holds no _tenter directory to read); the decision record states that lym verbs a tented agent calls write <wt>/.lym/reed.json, which lies in the same .lym tree. Also unverified: which directory, if any, tenter's policy leaves unwritable to sessions while reed can write it."
prior:
  - id: F1
    status: resolved
    answer: "launchStrandLocked now refuses a payload holding a control character before anything is typed, which covers the stored line and the name and GUID composed into the prelude and the script path; TestLaunchStrandLocked_WriteFailureSendsTheFullLine pins both. The rebuttal's placement is accepted."
  - id: F2
    status: resolved
    answer: "RevivalWrap takes the filter and revivalLine applies it to the line tenting.Unwrap answers, in every branch; TestRevivalLine's first row pins the remote-control case. The three callers pass orchengine.RevivalFilter(dirs) to RevivalWrap."
  - id: F3
    status: open
    answer: "Ruled in scope. The code does what the ruling keeps, but the change description still says these strands stay tented until their owners replace them; carried as F8 with class consistency."
  - id: F4
    status: resolved
  - id: F5
    status: resolved
    answer: "TestStrandOps_RealTmux (Resume) and TestAddStrand_IfAbsent_RelaunchesAShellOnlyPane (the --if-absent relaunch) now assert that the launch script holds the rewrite's line, so a replay path that skips launchRevivedLocked fails them. The wiring in reedcli, areacli and battencli remains untested, a gap the fix let stand."
  - id: F6
    status: resolved
  - id: F7
    status: resolved
---

### [MEDIUM] Change description still claims the revived lym strands stay tented until their owners replace them

**Location:** `internal/shuttleengine/tenter.go#revivalLine`; the fix site is `_lym/landing/summary.md`.

**Issue:** The ruling `arbiter-r1-7b10b5` keeps every revived line inside tenter.
It orders the fixer to rewrite the summary's "until their owners replace them" so it says these strands stay tented until the lym build changes.
The summary's `## Design decisions` still reads: "After a revival with the switch on, they run inside tenter until their owners replace them."
`statuspane.StrandCurrent` keeps a live strand whose sidecar names its guid and the current build.
A revived status or runs strand keeps its guid and build, so it stays tented until the build changes.
The sentence on an opened session's end steps running inside tenter is present.
The round-1 fix also made other summary claims false.
It still names `RevivalWrap(dirs, worktreeRoot, paneDir)` and `SetRevival(filter, wrap)` with "the filter still runs first and the wrap runs last".
It describes `TestRevivalCmd` as "filtered and then wrapped".
It never mentions the control-character refusal that now applies to every launch whose script write fails.

### [BLOCKING] The rebuilt wrap reaches the pane through a launch script tented sessions can rewrite

**Location:** `internal/reedengine/spawn.go#launchStrandLocked`, with `internal/reedengine/panebin.go#stageLaunchScript`.

**Issue:** `revivalLine` now rebuilds the wrap from config the session cannot write.
`launchStrandLocked` then hands the composed line to `stageLaunchScript`.
That function writes it to `launchScriptPath`, which is `<anchor>/.lym/reed/launch/<guid>.sh` (`launchScriptDir` joins `stateDir`, which is `<anchor>/.lym`).
It types only `. '<path>'` into the new pane.
The pane's login shell, started by the tmux server outside every tent, reads the file when it runs that statement, after its startup files.
The decision record states that tented agents write `<wt>/.lym/reed.json` through lym verbs, so the `.lym` tree is within a tented session's write reach.
A tented process of the worktree can watch `.lym/reed/launch` and replace the script between reed's rename and the pane's source.
Such a process is a sibling strand's session, or a background process a session left behind.
The replaced script then runs outside tenter at the revival.
The goal is that a tented agent cannot drop its tenter wrap at the strand's next revival, and this path still lets one.
The round's own changed hunks place the new control-character check directly after `stageLaunchScript`, and change its comment to make the script the main path.
Focus 1 names this function.
The script path predates the diff and serves fresh launches too, and the goal names `reed.json` alone.
So closing it may exceed the task, and the finding is raised as `decision` for the parent: accept and file a board note, or close it here.

## Rejected

New findings in this incremental round must be BLOCKING and on a changed hunk.
These were considered and left unraised on that ground, or judged no defect:

- `internal/shuttleengine/template.yaml`'s `tenting` comment and the `TentingKey` doc comment still describe the switch as confining LLM sessions and lym's code runs.
  Neither says it now also confines every strand reed revives: the status strand, the runs strand and `lym reed add` shells.
  The change widens what `shuttle.tenting` does; MEDIUM at most, and in an unchanged file.
- The change description's `**Door:** two-way` sits beside that widened meaning of `shuttle.tenting`.
  The rubric's door bullet would flag it, but not at BLOCKING.
- `run.json`'s `Tented` no longer matches a revived session whose stored wrap disagreed with the switch.
  `restartOnTentingChange` then restarts that session once more, needlessly, with the tenting restart message. LOW.
- No test fails if `reedcli`, `areacli` or `battencli` stops calling `SetRevival`. MEDIUM at most under the rubric's test-economy bullet.
- The control-character refusal in `launchStrandLocked` comes after the pane is created and the old own-window pane is killed, so a refused launch leaves an idle untracked pane. LOW.
- `RevivalWrap` loads the shuttle config and makes a tenter check start once per revived strand, not once per resume. LOW.
- `unicode.IsControl` does not match a byte of invalid UTF-8, such as a lone 0x9B.
  I found no way for such a byte to edit the typed line under a UTF-8 locale, so I raise nothing.
- Focus 2: for a tented orch strand whose stored line carries `--remote-control` with `orch.remote_control` off, `tenting.Unwrap` answers `claude --resume 's1' --remote-control 'orch-x'`.
  The filter strips the pair at one quoting level, and the line is wrapped again, in every branch of `revivalLine`.
  The three wirings pass the same `RevivalWrap(dirs, WorktreeRoot, AnchorPath, orchengine.RevivalFilter(dirs))`.
  `hubgeom.ReedGeometry` gives these hub locations a `PaneCwd` equal to `AnchorPath`, so the check start runs from the pane's own directory. No defect.
- Focus 4: an empty line or a lone `exit` returns before any tenter lookup or check start, so a refusing tenter does not stop it.
  A refused check start for any other line fails `Resume` at that strand.
  Strands after it are not launched, and those before it stay persisted; every later strand would meet the same refusal. No defect.
- Focus 1, apart from F9: only the prelude (PATH, `LYM_BIN`, the strand name and parent exports, each single-quoted) and a trailing `; exit` stay outside the wrap.
  The rest of the stored line, its wrap removed, runs inside `sh -c` under tenter.
  A stored line that opens with something other than the exact shape `Confinement.Line` writes is wrapped whole, inside tenter.

## Focus departures

- "Which strands run inside tenter after a revival that a fresh launch ran outside it ... and do those end steps still take effect inside tenter, including a write to the marker path under the anchor's .lym?"
  This hub's Bolt checkout holds no `_tenter` directory.
  I could not read which paths and variables the policy grants, so I did not settle whether the marker write and `lym reed remove --detach` succeed inside tenter.
  The marker write needs `<anchor>/.lym/shuttle-open` to be writable, and the remove needs `LYM_STRAND_NAME`, `PATH` and the reed socket inside the tent.
  The ruling accepts that these steps run inside tenter.
- "does any legitimate engine line carry a character that the revival step refuses or alters?"
  I read `claudeengine`'s launch and resume line builders, which pass prompts through files.
  I did not read every engine's builder for a tab or newline.
  Such a line would now fail only when its launch script cannot be written.
