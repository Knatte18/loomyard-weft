---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/areaengine/session.go#hubWideRoles
    summary: Task-worktree roles that start strands still narrow, and a narrowed session cannot reach the hub's tmux socket, so the card gate's cold fixer and webster's verify fixer can no longer start inside an area.
    fix: "Make the hub-wide role list cover every role whose session starts a strand. Change NarrowsToPair to take the hub-wide roles as a parameter, `NarrowsToPair(strandName string, hubWideRoles []string)`, and delete the package variable hubWideRoles. In internal/areacli/session.go#narrowSession, pass a list built from agentname.RoleOrch, agentname.RoleDriver, agentname.RoleTackler, agentname.RolePiecer, websterengine.MerriamStrandRole, weaverengine.BatchStrandRole, gatefixer.RoleVerifyFixer and gatefixer.RoleGateFixer. A check of `go list -deps` shows that none of those three packages imports areacli, so the imports make no cycle. Unverified: whether any other role runs `lym gate card-verify`, `lym gate test --gate card` or `lym webster fix-verify`. Before finalizing the list, grep contracts/stencils for those verbs and add the role of every stencil that names one. Update NarrowsToPair's doc comment, the areaengine doc.go paragraph and the docs/overview.md sentence that lists the roles keeping the area's domain. In internal/areaengine/session_test.go#TestSessionDomain, add one row each for `lym:feat:webster` and `lym:feat:weaver` that keeps the hub."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/areaengine/session.go#SessionLaunchLine
    summary: The new pane line names the lym binary as a bare `lym` taken from PATH. PATTERN-child-processes requires a pane command that names this binary to resolve it through selfexec.LymBinary.
    fix: "Give SessionLaunchLine a parameter for the binary path, `SessionLaunchLine(sh shell.Shell, lymBinary, line string)`, and build the line with `sh.Invoke(lymBinary)` in place of `sh.Invoke(\"lym\")`. In internal/shuttleengine/areasession.go#inAreaSession, resolve the path with selfexec.LymBinary() and pass it. inAreaSession must then return `(Launch, error)`, and each of its four call sites returns that error through its existing error path. These are run.go#launch, relaunch.go#relaunchForReprompt, accountrelaunch.go#relaunchUnderAccount and open.go#Open. In session_test.go, change the ProviderLineRunsThroughTheVerb row to pass a literal path such as `/opt/lym/bin/lym`, and expect `'/opt/lym/bin/lym' area session --command '...'`."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/areaengine/session.go#SessionRuleset
    summary: SessionRuleset keeps the area's AreaRoot rule, which grants every right but connect. The hub's tmux socket directory lies under AreaRoot, so a narrowed session can remove or replace that socket and read every other session's files under the area temp root. This contradicts the doc comment and the PATTERN text, which say the session is never granted the hub's tmux socket.
    fix: "In SessionRuleset, drop the rule whose path is the area root, as the hub-root rule is dropped. Add an AreaRoot field to SessionPlaces to identify it, and fill it in internal/areacli/session.go#sessionPlaces from lymtemp.AreaRootPath(os.TempDir(), os.Getuid(), location.HubPath), the call internal/areacli/geometry.go:218 already makes. In its place, grant writable only on the session's own temp directory, the TMPDIR value the area sets from EnvRoots.RunDirectory in internal/areaengine/env.go:96. Read it in sessionPlaces from os.TempDir() and add it as a new SessionPlaces field. Unverified: that RunDirectory lies under AreaRoot, and that nothing a task session runs writes elsewhere under AreaRoot; check both in areaengine's launcher before landing. Add the area-root rule to hubRules in TestSessionDomain, and confirm the exact-ruleset subtest leaves it out."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/creelcli/spawn.go#spawnDaemon
    summary: A narrowed session that finds no creel daemon spawns one on demand through its own creel client, its hooks included. That daemon inherits the narrowed domain and serves the whole hub's mail without the tmux socket, so delivery to every other pane fails until the daemon restarts.
    fix: "In internal/areaengine/session.go, add a named constant for an environment key, for example NarrowedSessionEnv = \"LYM_AREA_NARROWED\". In internal/areacli/session.go#runSession, set it in cmd.Env, built from os.Environ() plus that key, when narrowSession has narrowed. In internal/creelcli/spawn.go#spawnDaemon, refuse before starting anything when the key is set. The refusal names the way forward: the daemon starts from a session that keeps the area's domain, such as the orch's. Unverified: how the creel client's on-demand spawn caller (creelcli goclient) reports a refused spawn to a hook. Check that it surfaces the refusal rather than retrying in a loop."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/reedengine/lock.go#revivalCmd
    summary: The narrowing is decided once, when shuttle stores a strand's lines, and never when reed replays them. A task strand stored before its hub's area was turned on, or before this change landed, resumes inside the area with the hub's whole domain.
    fix: "Two choices. Accept the gap: state in docs/overview.md's area paragraph and in the change description that a strand launched before the area was on resumes unnarrowed until it is launched afresh. Or build revival-time wrapping: have reed store a strand's provider line apart from the session-end tail that endSessionLine appends, and have the area's revival filter wrap only the provider part when it is not already wrapped. The tail must stay outside the narrowing, since its `lym reed remove` needs the tmux socket. That filter is the one areacli/inside.go:256, reedcli/cli.go:127 and battencli/wire.go:1376 install through SetRevivalFilter. Wrapping the whole stored line is not a sound fix, because of that tail."
  - id: F6
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/areaengine/session.go#NarrowsToPair
    summary: The Decision says each session gets only the folders its role needs. Every session of the prime keeps the hub's whole domain, whatever its role, and the diff gives no per-role reason for that as it does for the orch, driver, tackler and piecer.
    fix: "Two choices. Narrow the prime's sessions that start no strand, such as intake and triage, to the prime worktree, the Bolt checkout and their git directories, with the same ruleset path task sessions take. Or keep every prime session hub-wide, and name the reason per role in NarrowsToPair's doc comment and in docs/overview.md, as the diff already does for the four exempt roles."
  - id: F7
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/areaengine/session.go#SessionRuleset
    summary: The Design asks for the Bolt checkout parts a session reads. The diff grants the whole Bolt checkout with every right but connect, so a narrowed session can rewrite the hub's config, stencils, specs and board that hub-wide sessions load.
    fix: "Two choices. Grant the Bolt checkout read and execute only, and grant write on just the subpaths a task session's own verbs write. The change description names logs, run-process records, gate slots, the area's engine config directories and the Go caches; the fixer finds each path through fabriclayout and lymdirs and lists it in SessionPlaces. Or keep the whole-checkout write grant, and name in docs/overview.md and SessionPlaces.Bolt's doc that a narrowed session can still rewrite what hub-wide sessions read from it."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/shuttleengine/areasession.go#inAreaSession
    summary: The doc comment says a line wrapped by doubt still starts its provider outside an area. But runSession makes the same HostProc().Self() call and fails before running the line, so when /proc cannot be read no session starts.
    fix: "Replace the sentence `Outside an area the verb runs a line as it is, so a line it wraps by doubt still starts its provider.` with `When the inside test fails, the session verb fails the same way and starts no provider, so no session starts wider than its role allows.`"
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/areacli/session.go#runSession
    summary: "runSession reuses exitCodeOf, whose error for a failed wait reads `area: wait for the attach client`, so a failed wait on a session's provider is reported as the attach client's."
    fix: "In internal/areacli/attach.go#exitCodeOf, change the default branch's message to `area: wait for the child process: %w`, which fits both callers."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/areaengine/restrict_linux_test.go#TestNarrowKeepsOnlyTheSessionsFolders
    summary: TestNarrowKeepsOnlyTheSessionsFolders is a new top-level test. The existing TestRestrictLeavesNoInheritedDescriptorWritable, at the same tier with the same Landlock skip and the same childBodies mechanism, could hold it as a subtest.
    fix: Merge the two into one top-level restriction test that keeps the shared tier gate, parallel call and ABI skip once, with one t.Run subtest per child body (the inherited-descriptor write, and the narrowing read). Keep both subtests' assertions unchanged.
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/areacli/session_test.go#TestRunSessionOutsideAnAreaRunsTheLineAsItIs
    summary: TestRunSessionOutsideAnAreaRunsTheLineAsItIs is a new top-level tier-1 test, in a package whose broad tier-1 test TestAreaCLI could hold its two rows as subtests.
    fix: Move the two rows into internal/areacli/cli_test.go#TestAreaCLI as a subtest that runs areacli.RunSession for each row, and delete session_test.go.
---

### [BLOCKING] Roles that start strands narrow and lose the tmux socket

**Location:** `internal/areaengine/session.go#hubWideRoles`

**Issue:** The exemption list holds the orch, driver, tackler and piecer, because each starts panes through the hub's tmux server.
A narrowed session is never granted that socket.
The overview says so too: "so it starts no pane".
Other task-worktree roles also start strands.
Webster's Merriam session (`websterengine.MerriamStrandRole`, `webster`) runs `lym webster fix-verify`, and `websterengine.FixVerifySpawnOrAttach` (`internal/webstercli/fixverify.go:166`) starts a verify-fixer strand.
The webster implementer and the weaver batch stencils send their sessions to `lym gate card-verify`.
A red card gate builds `newCardFixer` (`internal/gatecli/cardfixer.go:160-210`), which adds the cold fixer through reed on the hub's tmux server.
Inside an area, every such session now narrows, and the fixer cannot start.

### [BLOCKING] The session pane line names lym by bare name

**Location:** `internal/areaengine/session.go#SessionLaunchLine`

**Issue:** `pattern/PATTERN-child-processes.md:16-17` requires a command that names this lym binary for a pane to resolve it through `selfexec.LymBinary` or `selfexec.ResolveLymBinary`.
`SessionLaunchLine` writes `sh.Invoke("lym")` and relies on PATH.
Older sites use the bare name too (`endSessionLine`, `panebin.go:128`), but that does not excuse a new site under a listed constraint.

### [MEDIUM] A narrowed session keeps write on the area temp root, which holds the tmux socket

**Location:** `internal/areaengine/session.go#SessionRuleset`

**Issue:** The area ruleset grants the area root `HandledAccess &^ AccessResolveUnix` (`ruleset.go:123-125`), and `SessionRuleset` keeps every rule but the hub root's.
The tmux socket directory is `AreaRoot/tmux-<uid>` (`attach_linux.go:91`, `supervisor.go:220`).
A narrowed session can therefore unlink or replace the hub's tmux socket, cutting every session of the hub off from its server.
It can also read whatever other sessions leave under the area root.

### [MEDIUM] A creel daemon spawned from a narrowed session serves the hub with the narrowed domain

**Location:** `internal/creelcli/spawn.go#spawnDaemon`

**Issue:** `spawnDaemon` starts the daemon as a child of the calling process, so it inherits the caller's Landlock domain.
After this change the caller can be a narrowed task session or one of its hooks, so the hub's only mail daemon then runs without the tmux socket and without the other worktrees.
The change description names the consequence and leaves it unhandled, and the board entry does not license that.

### [MEDIUM] A strand stored without the wrap resumes unnarrowed inside the area

**Location:** `internal/reedengine/lock.go#revivalCmd`

**Issue:** `inAreaSession` decides the wrap when shuttle stores a strand's `Cmd` and `ResumeCmd`.
Reed replays the stored line on resume (`revivalCmd`), and the filters installed through `SetRevivalFilter` do not wrap.
So a task strand launched before its hub's area was on, or by a binary from before this change, resumes in the area's whole domain.
The fix is not a plain revival wrap: `endSessionLine` appends `lym reed remove` to a stored line, and that tail must run outside the narrowing.
So the choice is the author's.

### [MEDIUM] Prime sessions keep the hub's whole domain whatever their role

**Location:** `internal/areaengine/session.go#NarrowsToPair`

**Issue:** `NarrowsToPair` returns false for every name without a slug.
The Decision asks that each session get only the folders its role needs, and the Design names each folder per role.
The diff gives a per-role reason for its four exempt roles and none for the prime's other roles.

### [MEDIUM] The whole Bolt checkout is granted with write

**Location:** `internal/areaengine/session.go#SessionRuleset`

**Issue:** The Design names "the Bolt checkout parts it reads".
`SessionRuleset` grants the whole checkout `writable`, so a narrowed session can rewrite stencils, specs, config and the board that hub-wide sessions load.
That gives a narrowed session a channel back into wider sessions.
The change description gives the reason, the verbs a session runs write there, but the grant is wider than those verbs need.

### [LOW] The inAreaSession comment claims a doubt-wrapped line still starts

**Location:** `internal/shuttleengine/areasession.go#inAreaSession`

**Issue:** When `Self` fails, the line is wrapped, and the session verb's `runSession` then fails on the same `Self` call before running anything (`internal/areacli/session.go:112-115`).
So the comment's claim is false.

### [LOW] A failed wait on the provider is reported as the attach client's

**Location:** `internal/areacli/session.go#runSession`

**Issue:** `exitCodeOf` (`internal/areacli/attach.go:209-222`) wraps a non-exit wait error as "area: wait for the attach client".
`runSession` now shares it.

### [LOW] The new narrowing test could be a subtest of the restriction test

**Location:** `internal/areaengine/restrict_linux_test.go#TestNarrowKeepsOnlyTheSessionsFolders`

**Issue:** It shares tier, skip and the child-body mechanism with `TestRestrictLeavesNoInheritedDescriptorWritable`, so the repository's few-broad-tests rule asks for one test.

### [LOW] The outside-area session test could be rows of TestAreaCLI

**Location:** `internal/areacli/session_test.go#TestRunSessionOutsideAnAreaRunsTheLineAsItIs`

**Issue:** `TestAreaCLI` is the package's broad tier-1 test, and these two rows fit it.

## Rejected

- code-tests, MEDIUM "no test pins that every shuttle launch path wraps inside an area": the rubric counts a behaviour critical only when its break lands wrong code, loses data or corrupts a record or run state, and an unwrapped launch does none of these; any other missing test is no finding.
- code-tests, MEDIUM "the inside-area path of `lym area session` has no test": the same rubric limit applies. A break widens a session's domain but lands no wrong code, loses no data and corrupts no record.
- code-tests, LOW "`LymOutsideHubAndNoFarmDirectoryGetNoRule` could be a row of the exact-ruleset subtest": it is already a subtest of the one broad `TestSessionDomain`, so no top-level test is added; turning it into a table row is a style choice.
- code-scope's two scope findings are kept as F6 and F7, but as class `decision`: each has two sound fixes, and the choice between them is the author's.
