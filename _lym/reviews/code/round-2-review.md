---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "hubWideRoles in internal/areacli/session.go now lists orch, driver, tackler, piecer, webster (Merriam), recovery, weaver, verify-fixer and gate-fixer. The stencils that name `lym gate card-verify` or `lym webster fix-verify` are webster-body-implementer (a fork inside Merriam's session), webster-body-verify-fix, webster-template-master and weaver-template-batch, and each runs under a listed role. The recovery strand's reed role is string(RoleRecovery), per recoverbatch.go:364."
  - id: F2
    status: resolved
    answer: SessionLaunchLine takes the binary path, inAreaSession resolves it through selfexec.LymBinary, and all four callers return the new error through their existing error paths.
  - id: F3
    status: open
    answer: The area-root grant is gone, so the tmux socket is safe, but the replacement grant is the area's one shared TMPDIR, so a narrowed session still reads and writes every other session's temp files.
  - id: F4
    status: resolved
    answer: RefuseSpawnOutsideArea refuses when SessionNarrowedEnv is set, which covers both the creel and the dobby spawn. creelengine.Client.connect returns a spawn error at once without retrying.
  - id: F5
    status: open
    answer: Neither choice was taken. docs/overview.md and the change description do not say that a strand stored without the wrap resumes with the whole domain, and no revival-time wrapping exists.
  - id: F6
    status: open
    answer: "NarrowsToPair's doc comment still gives no reason why the prime keeps the hub's domain. docs/overview.md gives one blanket reason for every prime session (each starts strands through the hub's tmux server) that holds for the orch but is not shown for triage."
  - id: F7
    status: open
    answer: The Bolt checkout is still granted whole with write. Neither docs/overview.md nor SessionPlaces.Bolt's doc says that a narrowed session can rewrite what hub-wide sessions read from it.
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
findings:
  - id: F12
    severity: BLOCKING
    class: consistency
    location: internal/areacli/session.go:39
    summary: "session.go declares areaRootEnv = \"TMUX_TMPDIR\", but package areacli already names that variable in geometry.go as tmuxTempDirEnv. PATTERN-code-conventions requires a name that can go stale to be one named constant."
    fix: "In internal/areacli/session.go, delete the areaRootEnv constant and its doc comment. Replace its three uses in sessionPlaces (the os.Getenv call and the two mentions in the refusal's format arguments) with tmuxTempDirEnv, the unexported constant geometry.go declares in the same package areacli. Inside an area it names the area root, since areaengine.Env sets TMUX_TMPDIR to EnvRoots.AreaRoot. Keep the refusal's wording, so it still says that the area root is unknown."
  - id: F13
    carries: F3
    severity: MEDIUM
    class: design
    location: internal/areaengine/session.go#SessionRuleset
    summary: "SessionRuleset grants write on places.TempDir as the session's own temp directory, but sessionPlaces (internal/areacli/session.go) fills it from os.TempDir(). That is the TMPDIR areaengine.Env sets for every area process: the supervisor's single run directory from lymtemp's NewRun in areacli/inside.go. So every narrowed session shares it and can read and write other sessions' temp files."
    fix: "Two choices. (a) Give each narrowed session a temp directory of its own. In internal/areacli/session.go#narrowSession, before Narrow, create a directory for this session under the area's run directory (os.TempDir()). Set SessionPlaces.TempDir to it, and in runSession set the child's TMPDIR and GOTMPDIR to it alongside SessionNarrowedEnv. Unverified: which lymtemp call creates a nested per-process directory under an existing run directory (PATTERN-lym-files puts temp under lymtemp), and whether anything a task session runs writes into the shared run directory by a path other than TMPDIR. (b) Accept sharing the directory. Change the docs that call it the session's own to say that it is the area's temp directory, shared by every session of the area: SessionPlaces.TempDir's and SessionRuleset's doc comments in internal/areaengine/session.go, the areaengine doc.go paragraph, the areacli doc.go paragraph and the session verb's Long text, and the docs/overview.md area paragraph."
  - id: F14
    carries: F5
    severity: MEDIUM
    class: design
    location: docs/overview.md:1094
    summary: "The narrowing is decided only when shuttle stores a strand's lines (internal/shuttleengine/areasession.go). reed's revivalCmd (internal/reedengine/lock.go) replays a stored line as it is. So a task strand stored before the area was on, or before this change, resumes inside the area with the hub's whole domain, and nothing in the docs says so."
    fix: "Two choices. (a) Accept the gap. In docs/overview.md's area paragraph, after the sentence that a session of a task worktree narrows, add that a strand launched before its hub's area was on, or by a binary without the session verb, resumes with the area's whole domain until it is launched afresh. State the same in _lym/landing/summary.md. (b) Build revival-time wrapping. Have reed store a strand's provider line apart from the session-end tail that endSessionLine appends. Have the area's revival filter, the one areacli/inside.go, reedcli/cli.go and battencli/wire.go install through SetRevivalFilter, wrap only an unwrapped provider part with areaengine.SessionLaunchLine. The tail's `lym reed remove` must stay outside the narrowing."
  - id: F15
    carries: F6
    severity: MEDIUM
    class: design
    location: internal/areaengine/session.go#NarrowsToPair
    summary: "The Decision says each session gets only the folders its role needs. Every prime session still keeps the hub's whole domain. NarrowsToPair's doc gives no reason, and docs/overview.md says every prime session starts strands through the hub's tmux server, which this diff does not show for agentname.RoleTriage."
    fix: "Two choices. (a) Narrow the prime sessions that start no strand, such as triage, to the prime worktree, its records sibling, the Bolt checkout and their git directories. In NarrowsToPair, apply the hub-wide role list to slug-less names too instead of returning false for every prime name. Check each prime role's stencil for a verb that starts a strand before leaving it off the list. (b) Keep every prime session hub-wide. Then name the reason for each prime role in NarrowsToPair's doc comment and in the docs/overview.md sentence that lists the roles keeping the area's domain, and drop the blanket claim that each one starts strands where that does not hold. Unverified: whether triage's session runs any verb that starts a strand. Its stencil was not read."
  - id: F16
    carries: F7
    severity: MEDIUM
    class: design
    location: internal/areaengine/session.go#SessionRuleset
    summary: The Design asks for the Bolt checkout parts a session reads. SessionRuleset grants the whole Bolt checkout every right but connect, so a narrowed session can rewrite the hub's config, specs, stencils and board that hub-wide sessions load. No doc states this.
    fix: "Two choices. (a) Grant the Bolt checkout read and execute only (accessReadExec). Grant write only on the subpaths a task session's own verbs write: logs, run-process records, gate slots, the area's engine config directories and Go caches. Add each to SessionPlaces, found through fabriclayout and lymdirs, and fill each in internal/areacli/session.go#sessionPlaces. (b) Keep the whole-checkout write grant, and state in SessionPlaces.Bolt's doc comment and in docs/overview.md's area paragraph that a narrowed session can still rewrite the hub's config, specs, stencils and board, which hub-wide sessions read."
---

### [BLOCKING] The area root's variable is named twice in package areacli

**Location:** internal/areacli/session.go:39

**Issue:** The new `areaRootEnv = "TMUX_TMPDIR"` repeats `tmuxTempDirEnv = "TMUX_TMPDIR"`, which `internal/areacli/geometry.go:45` already declares in the same package.
PATTERN-code-conventions requires a name that can go stale to be one named constant, so this is a constraint violation and blocks on that ground alone.
It was added by the F3 fix, on a changed hunk.

### [MEDIUM] A narrowed session's temp directory is the area's shared one

**Location:** internal/areaengine/session.go#SessionRuleset

**Issue:** `areaengine.Env` sets `TMPDIR` and `GOTMPDIR` for every area process to `EnvRoots.RunDirectory`.
`internal/areacli/inside.go` creates that directory once per supervisor with `areaRoot.NewRun()`.
`sessionPlaces` reads it through `os.TempDir()`, and `SessionRuleset` grants it with every right but connect.
The F3 fix took the hub's tmux socket out of a narrowed session's reach, which settles the socket half of F3.
The other half of F3, reading every other session's files under the area temp root, still holds for the shared run directory.
The doc comments (`SessionPlaces.TempDir`, `SessionRuleset`, the areaengine and areacli `doc.go` paragraphs, the verb's Long text) and `docs/overview.md` all call it the session's "own" temp directory, which is not true.

### [MEDIUM] A strand stored without the wrap resumes with the whole domain, undocumented

**Location:** docs/overview.md:1094

**Issue:** Carried from F5, which the parent ruled in scope.
The wrap happens only in `inAreaSession` when shuttle stores the lines, and `revivalCmd` replays a stored line as it is.
The fixer took neither choice: the added overview text and the areacli `doc.go` cover only the opposite case, a wrapped line resuming once the area is off.

### [MEDIUM] Every prime session keeps the hub's domain without a reason for each role

**Location:** internal/areaengine/session.go#NarrowsToPair

**Issue:** Carried from F6, which the parent ruled in scope.
`NarrowsToPair` returns false for every name without a slug, and its doc comment gives no reason.
The overview's added sentence gives one reason for every prime session, that each starts strands through the hub's tmux server.
That reason fits the orch, but the diff does not show it for `agentname.RoleTriage`, whose strand bundles notes into draft tasks.

### [MEDIUM] The Bolt checkout is writable whole, and no doc says so

**Location:** internal/areaengine/session.go#SessionRuleset

**Issue:** Carried from F7, which the parent ruled in scope.
`SessionRuleset` still adds `places.Bolt` with `writable`.
Neither the overview's "only its pair, the Bolt checkout and their git directories" nor `SessionPlaces.Bolt`'s doc says that a narrowed session can rewrite what the hub-wide sessions load from the checkout.

## Rejected

- `inAreaSession` callers: all four (`run.go#launch`, `relaunch.go#relaunchForReprompt`, `accountrelaunch.go#relaunchUnderAccount`, `open.go#Open`) return the new error through the error path each already had, and `run.go` removes the run directory first. No finding.
- Session-end tail: `withSessionEnd` and `endSessionLine` run after `inAreaSession`, so the tail's `lym reed remove` runs in the pane shell outside the verb's narrowing. No finding.
- Area-root rule matching: `TMUX_TMPDIR` and the ruleset's area-root rule both come from `geom.AreaRoot` (`areacli/inside.go`, `areaengine/ruleset.go:125`), so `SessionRuleset`'s exact path match finds it. No finding.
- `exitCodeOf`'s message `area: wait for the child process` reads correctly for both the attach client and the session verb. No finding.
- The strand name is exported before the wrapped line runs, since reed's launch composition (`reedengine/panebin.go`) exports `LYM_STRAND_NAME` ahead of the provider line. No finding.
- `TestSessionDomain` passes `NarrowsToPair` a literal list instead of areacli's `hubWideRoles`. So no test pins the production role list, and the `webster` and `weaver` rows cover nothing the `driver` row does not. In this incremental round a new finding must be BLOCKING, and a test-economy finding is MEDIUM at most, so this is noted and not raised.
- `_lym/landing/summary.md` is out of date after round 1's fixes. Its Tests section names `TestNarrowKeepsOnlyTheSessionsFolders` and `TestRunSessionOutsideAnAreaRunsTheLineAsItIs`, which are now subtests of `TestRestriction` and `TestAreaCLI`. It describes `SessionRuleset` as dropping only the hub-root rule, lists only the orch, driver, tackler and piecer as hub-wide, and says a narrowed session would start a creel daemon that inherits its domain, a case the new guard now refuses. The summary is not in this round's changes list and the mismatch is not BLOCKING, so it is noted here for the fixer and not raised.

## Focus departures

- "The directive never licenses reading a prior round's files before your review is saved." Before writing this review, a grep of the repository for `card-verify` and `fix-verify` matched lines in `_lym/reviews/code/round-1-review.md` and `round-1-escalation.md`, and its output showed them. I read no further in those files, and every verdict above rests on the code and the prior-findings list that instruction 2 supplies.
- Focus entry 1 ("do the docs and TestSessionDomain rows match the list?"): the docs match the list. The test rows use a literal list of their own, so they do not test areacli's list. That is recorded under Rejected rather than as a finding, because of the incremental round's BLOCKING-only rule for new findings.
