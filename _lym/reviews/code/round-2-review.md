---
verdict: BLOCKING
findings:
  - id: F1
    carries: F2
    severity: BLOCKING
    class: design
    location: pattern/PATTERN-lym-files.md:76
    summary: "The arbiter's ruling arbiter-r1-c11ede accepts the departure from PATTERN-lym-files only with a new commit whose message ends with a Pattern-Departure trailer, and no commit in 2d556205..HEAD carries one (git log --format=%B over the range holds no `Pattern-Departure` line), so the launch scripts' placement under the per-user lym state directory still departs from the Durable and ephemeral state and Machine-wide state rules with no trailer covering it."
    fix: "Make a new commit (never an amend; an empty commit through `git commit --allow-empty` is enough when no file needs changing) whose message ends with exactly this trailer line, as the ruling words it: `Pattern-Departure: PATTERN-lym-files — launch scripts are a worktree's never-tracked state placed under the per-user lym state directory, not under .lym, because the pane shell sources them outside every tent and a confined session can write its worktree's .lym`. Change neither PATTERN.md's entry line nor the rule lines of pattern/PATTERN-lym-files.md, and keep the reed launch directory bullet at line 76 as it stands."
prior:
  - id: F1
    status: resolved
    answer: stageLaunchScript and Engine.removeLaunchScripts both refuse a GUID that isPlainFileName rejects (empty, `.`, `..`, or holding `/` or `\`), and TestStageLaunchScript_WriteFailureDegrades and TestLaunchScriptCleanup's TraversingGUID row pin that a `../escape` GUID writes and deletes nothing outside the launch directory.
  - id: F2
    status: open
  - id: F3
    status: resolved
    answer: Runner.guardedPaths appends `<user state dir>/reed-launch`, and TestRunner_StartsSessionsInTenter expects it. tenting's Check counts a missing path writable when its nearest existing directory is writable, so a grant on a parent refuses the start before the directory exists.
  - id: F4
    status: resolved
    answer: Engine.Down and the gone branch of Teardown.endReedSession both call reedengine.RemoveLaunchScriptDir, which resolves the directory through the same launchScriptDirFor as a launch, and TestEndSession_LoopHandOverAndGoneWorktree asserts the strand's script is gone after Run.
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
---

### [BLOCKING] The ruled Pattern-Departure trailer was never committed

**Location:** `pattern/PATTERN-lym-files.md:76`

**Issue:** Ruling `arbiter-r1-c11ede` settles prior F2 by accepting the departure from `PATTERN-lym-files`, on one condition: the fixer makes a new commit whose message ends with a named `Pattern-Departure:` trailer.
The parent ruled F2 in scope, so it stays fixer work until the code does what the ruling asks.
None of the range's commits, from `5c7b0e51` to `1d34d799`, carries the trailer, and the round-1 fixer gave F2 no disposition.
The background bullet at line 76 lands as the ruling allows.
Without the trailer, the placement still breaks the entry's `Durable and ephemeral state` rule, which puts never-tracked state under `.lym`, and its `Machine-wide state` rule, which takes only a fact of the machine.

## Focus entries settled

- **Strand GUIDs as path elements.**
  Both writers and the per-strand remover check `isPlainFileName` before `launchScriptPath` joins the GUID, so no GUID from an edited `reed.json` names a file outside `<user state dir>/reed-launch/<hash>`.
  The anchor's hash directory is `Hash8` output, eight hex digits, so it cannot traverse either.
  `TestStageLaunchScript_WriteFailureDegrades` and the `TraversingGUIDDeletesNothingOutsideTheLaunchDirectory` row pin the write and the delete.
  The control-character refusal names only the strand removal for such a GUID.
- **Placement under the per-user lym state directory.**
  The rules do not admit it, no declared PATTERN change covers it, and the ruling accepts it on the condition of a trailer that is missing: finding F1.
  The bullet's record and lock statements, added for prior F6, square the scripts with the section's JSON-record and lock-beside-it bullets.
- **Session write grants.**
  A grant on `reed-launch`, on any parent of it, or on a parent while `reed-launch` does not exist yet is refused at start, per `Confinement.Check`'s missing-path rule.
  A grant on one anchor's `reed-launch/<hash>` subdirectory goes undetected, because the probe checks a directory at its own path only.
  That bound is documented in `tenting.Check` and applies to every guarded directory, not only this one.
  An incremental round takes no new non-BLOCKING finding, so this is recorded here only.
  The `shuttleengine` imports of `standalonestate` and `lymdirs`, and the `reedengine` and `pairteardown` imports of `standalonestate`, are allowed: `PATTERN-leaf-packages` limits only what a leaf such as `standalonestate` imports, and that package still imports the standard library alone.
- **Lifetime of `reed-launch/<hash>`.**
  `Engine.Down` removes it, and so does the gone branch of `Teardown.endReedSession` through `lymcwd.NamedWorktree` on the normalized hub path.
  The present branch goes through `Engine.Down`.
  A worktree removed by hand, or a subpath anchor whose records sibling is gone too, keeps its directory, and the change description says so.
  Every removal hashes the anchor's own path, so it reaches another anchor's directory only on an eight-hex-digit hash collision.
