```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each hunk of the diff to the record's `## Goal` points and its one `Added after Discussion` entry.

**Changes → decision**

- **C1, the one config directory.** Covers `lymdirs.TenterConfigDirName`, `Config.BoltDir`, `tenting.ForAgent`, `TENTER_CONFIG_DIR` in `Confinement.Line`/`Argv`, `launchWithTenter`, `operatorLaunchInTenter`, and the `Open` and `relaunchForReprompt` calls. Traces to G1, "lym sets `TENTER_CONFIG_DIR` at every agent start", and with it G3 and G4.
- **C2, machine paths as placeholder values.** Covers `--set` in `Line`/`runArgs`, `DeclaredPlaceholders` and the `Placeholder*` constants. Traces to G5, "a value passed at a start only fills a placeholder `_tenter/` declares".
- **C3, a check start before each launch.** Covers `Confinement.Check`, `checkOf`, `ErrRefused`, `ApproveLine` and the refusal error in `launchWithTenter`. Traces to G7, "lym reports that refusal as a stop that waits for the operator", and to the `required: true` point. Built only in part (see F4).
- **C4, missing layers.** Covers `noticeNotEnforced`, `LayerNames`, `Launch.Warning`, `reedengine` `Strand.Warning`/`AddSpec.Warning`, `@lym_warn`, `strandWarningFormat` and the bar test edits. Traces to G11, "lym warns once per start, on its status bar and by mail to the orch". Built only in part (see F3).
- **C5, restart on a switch change.** Covers `tentingrestart.go`, `Config.tentingNow`, `RunState.Tented`, `relaunchTenting`, the `prepareLaunch` refactor, the `Wait` hook, `orchengine` `restartOnTentingChange`, `Session.TentingChanged` and `orchcli` `runnerSession.TentingChanged`. Traces to G13, the restart section, and to the `Added after Discussion` entry (parent, 2026-12-10).
- **C6, file moves and ratchet entries.** Moves `checkResume`, `heldTurnEnd`, `strandAddSpec` and `creelFailed`, and lowers three `filelength_test.go` entries. Forced by C4 and C5 under PATTERN-file-length, and named in the commit messages of ce227413 and c629f97.
- **C7, the `PATTERN-sole-parsers` entry.** Forced by C2; the background says "A format another task adds joins this list".
- **C8, docs.** Covers `docs/overview.md`, the `doc.go` files of claudecli, shuttleengine, orchengine, reedengine and tenting, and the `template.yaml` `tenting` comment. Forced by C1–C5.
- **C9, tests.** Covers `tenter_test.go`, `tenting_test.go` with `export_test.go`, `tentingrestart_test.go`, `restart_test.go`, `accountrelaunch_test.go`, `fixture_test.go`, `watcher_test.go`, `attach_test.go`, `spawn_test.go`, and commit 63a90555. Forced by C1–C5.

No change traces to no decision.

**Decision → changes**

- G1 (config directory at every agent start, orch included): C1.
- G2 (the gate stays as c8d19684a built it): no change, as asked; `internal/gatecli/tenting.go` is untouched.
- G3 and G4 (outside every worktree; an anchor below the root gets the same config): C1.
- G5, first half (machine paths passed at each start, filling only declared placeholders): C2.
- G5, second half ("What is the same for the hub moves from the local grants file into `_tenter/`"): none (F2).
- G6 (lym's config module stays its own): nothing needed; no change breaks it.
- G7 (lym and agents never write `_tenter/`; no verb writes it): met, since nothing writes it.
- G7 (refusal reported as a stop that waits for the operator): C3, in part (F4).
- G8 (approval shows the diff and commits, stores content, store per machine and outside grants): tenter's side, per its `cli/doc.go` on `tenter approve`. No lym change needed.
- G9 (a Bolt pull that changes `_tenter/` is detected and lym stops cleanly): none at the pull. It falls only to the next launch's check (F1).
- G10 (Bolt's `.git/hooks` and `.git/config` read-only in every confinement): none (F0).
- G11 (warn once per start, on the bar and by mail to the orch): C4, in part (F3).
- G12 (approval binds the enforcement report; seccomp never drops; `required: true`): tenter's side. The refusal is surfaced through C3.
- G13 and the `Added after Discussion` entry (restart on a switch change, orch included, once the turn ends): C5.

**Findings**

- **F0. BLOCKING, scope.** Location: `internal/tenting/tenting.go` (`ForAgent` placeholders).
  - G10 is not built, and the route the summary names cannot reach the files.
  - The summary says Bolt's `.git/hooks` and `.git/config` become read-only through a `read_only` entry "through the `bolt` placeholder".
  - But Bolt's `.git` is a file: `/home/knatte/Code/loomyard-LYMHUB/_bolt/.git` reads `gitdir: /home/knatte/Code/loomyard-LYMHUB/loomyard-weft/.git/worktrees/_bolt`. Its hooks and config live in the weft repository's common dir, under no `${bolt}` path.
  - `git_common_dir` is set from `dotgit.Read(worktreeRoot)`, the agent's own worktree, not Bolt (`tenting.go` diff lines 138–143).
  - So no placeholder names Bolt's git common dir, and a shared `_tenter/` cannot protect it portably.
  - Evidence: `_lym/landing/summary.md:49-51`, decision record lines 66–69, and the `.git` file read above.
- **F1. MEDIUM, scope.** Location: `internal/shuttleengine/tenter.go` `launchWithTenter`.
  - G9 asks that a Bolt pull bringing a `_tenter/` change "is detected, and lym stops cleanly with the approval as the way forward".
  - Nothing at the pull detects it: no `_tenter` reference exists outside `tenting` and `lymdirs`, per the grep.
  - Running sessions keep running. The change surfaces only as the next launch's refusal, or, through C5, as a restart that kills the session and ends the run as died.
  - Evidence: `summary.md:42` ("a session already running keeps the config it started with"), `summary.md:61`, and decision record line 62.
- **F2. MEDIUM, scope.** Location: `internal/areaengine/grantsfile.go` / `doc.go:46-48` (untouched).
  - G5's "What is the same for the hub moves from the local grants file into `_tenter/`" has no change.
  - The area still builds its rules from the machine-local `area-&lt;hub key&gt;.grants.yaml`, through `LoadGrants` and `WriteGrantsFile`. That machine-locality is the problem the entry's "What was seen" names.
  - Evidence: the grep hits at `internal/areaengine/doc.go:46-48` and `grantsfile.go:25,47,111`, and decision record lines 6–7 and 43–44.
- **F3. MEDIUM, scope.** Location: `internal/shuttleengine/tenter.go` `noticeNotEnforced`.
  - G11 asks for a warning "by mail to the orch" at every start.
  - The notice goes only through a runner's notifier. That is set for the loom, batten, burler and webster runners alone, and batten's goes to `notifyRunParent`.
  - The orch's own runner (`orchcli/cli.go:285`), `shuttlecli`, gate card fixers, tender, creel, weaver, pair teardown and `lym claude run`/`login` send no mail; they only log.
  - Evidence: the `SetNotifier` grep (4 sites), `battencli/drive.go:571`, and `claudecli/machine.go:318-357`, which has no check and no notice.
- **F4. MEDIUM, scope.** Location: `internal/claudecli/machine.go` `operatorLaunchInTenter` and `internal/shuttleengine/accountrelaunch.go` `endFailedRelaunch`.
  - G7 and G12 ask lym to report a refused start "as a stop that waits for the operator". Only the shuttle start path builds it, as a launch error naming `tenter approve`.
  - The restart path ends the run as a strand that died; the summary's Limits admits this (`summary.md:61`).
  - The operator path runs no check. On a `ForAgent` failure it starts unconfined with a warning, `machine.go:341-345`.
  - Evidence: as cited.

Tool calls: one Bash call. It grepped for readers of `_tenter`, grants files and `TenterConfigDirName`, and read Bolt's `.git` entry. The context held neither the area's grants-file readers nor Bolt's `.git` shape, and F0 and F2 needed them. I created no throwaway repositories.
