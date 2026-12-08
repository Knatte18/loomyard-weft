---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-tests
    location: internal/areacli/area_test.go:871
    summary: The restored TestArea asserts EACCES on a regular-file write in the hub's creel directory, which the shipped ruleset grants, so the test fails on every kernel it runs on
    fix: "Make the assertion at internal/areacli/area_test.go:868-871 agree with the rule internal/areaengine/ruleset.go:70 ships. tenter maps the access name write to every handled right but connect and execute (tenter v0.1.0 internal/grants/grants.go:22), and TestRuleset pins writeDir on that directory (internal/areaengine/ruleset_test.go:67). So keep the bind probe at line 870, change line 871 to rig.wantProbe(t, probeOK, \"write\", filepath.Join(creelDir, \"probe-file\")), and change the comment at line 868 to say the hub's creel directory takes the daemon's socket and the files the area writes there. If F2 is settled by narrowing the rule instead, keep the EACCES assertion and its comment as they are. Unverified: that the changed assertion still fails once the rule it covers is broken, since this review did not run TestArea."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/areaengine/ruleset.go:70
    summary: The hub's creel directory, which lies in the host's lym temp root, now takes every write right (regular files, directories, symlinks, fifos) where the removed ruleset gave only make-socket and remove-file, and tenter v0.1.0 has no access name that narrows it
    fix: "Choose one of two. (a) Accept the widening: keep ruleset.go:70 as it is, apply F1's assertion change, and state in _lym/landing/summary.md under Design decisions that the area may make any file, directory or symbolic link in its creel directory, not only that it is a little wider. (b) Narrow it back to make-socket and remove-file. That needs a tenter access name for those rights. tenter v0.1.0 exports none (tenter internal/grants/grants.go:20-26), and PATTERN-closed-area forbids lym naming a Landlock right. The entry makes a tenter upgrade a task of its own, so (b) means a board note for that task, with F1's assertion kept."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/areacli/geometry.go:351
    summary: The grant list file is not among the host inputs a write grant must not reach, though the area file beside it is, so a path grant writing the grants file itself passes CheckWrites wherever the lym config directory is not under a dot-directory of the home
    fix: In hostInputs at internal/areacli/geometry.go:351, add p.grantsFile() to the inputs list beside p.areaFile(). p is the places parameter hostInputs already takes, and grantsFile is its method in internal/areacli/hub.go:33. A write grant on the file or on any directory holding it then refuses at start with the write-check way forward.
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/beamcli/cli.go:365
    summary: The lym beam start help and the beamcli package doc still say a start over an area hub refuses until lym calls tenter
    fix: "In internal/beamcli/cli.go:364-365, replace the sentence ending in \"until lym calls tenter, that start refuses.\" with \"From a host shell over a hub whose area is on, it starts the area and runs inside it.\" In internal/beamcli/doc.go:10, drop the line \"a start that refuses while the area's confinement waits on tenter;\" and end line 9 with a semicolon."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:103
    summary: The change description calls the door two-way, but the diff changes what a config setting means, since a hub's area.grants is retired and no start reads it any more
    fix: "In _lym/landing/summary.md:103, change the line to **Door:** one-way."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1098
    summary: Three passages say the host-shell form of lym config area over an area hub refuses every form but the switch, though the grant list's forms also run there
    fix: "In docs/overview.md:1098, internal/areacli/doc.go:88 and the ConfigAreaFromHost doc comment at internal/areacli/configarea.go:49, qualify \"refuses every other form\" as \"refuses every other form but a write of the grant list\"."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/areacli/cli_test.go#TestAreaCLI
    summary: No test pins that a grant list write the grant check refuses leaves an existing grant list file as it was
    fix: "In the subtest TheGrantListIsSetFromAHostShellOutsideTheHub of TestAreaCLI, after the good write, add h.refuses(t, []string{\"config\", areaengine.ConfigModule, \"--set\", areaengine.GrantsKey + \".extra.access=[own]\"}, \"grant extra\"). Then reload areaengine.LoadGrants on the same path and assert that grants[\"extra\"].Access still equals []string{\"read\"}."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/areacli/cli_test.go#TestAreaCLI
    summary: The subtest ShowPrintsTheGrantsAndTheirContract only checks that two keys come back, which the subtest TheGrantListIsSetFromAHostShellOutsideTheHub could hold beside its own lym area show call
    fix: Delete the subtest ShowPrintsTheGrantsAndTheirContract. In TheGrantListIsSetFromAHostShellOutsideTheHub, add an assertion that its shown output holds the "contract" key.
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/areacli/configarea.go:182
    summary: A grant list write from a subdirectory of a worktree of a hub with no area meets lymcwd.Resolve's anchor gate, and the appended way forward tells the caller to run from a worktree, which they already do
    fix: "In hubOfWorkingDir at internal/areacli/configarea.go:182, change the appended text to \"way forward: run it from the root of a worktree of the hub\". Unverified: whether the wrapped AnchorGateError's own message already names the anchored directory; it was not read."
  - id: F10
    severity: NIT
    class: consistency
    origin: handler
    location: internal/areaengine/grantsfile.go:32
    summary: grantsFileWayForward and GrantsNotice spell the module and key literally, while config.go builds the same command from ConfigModule and GrantsKey
    fix: "In internal/areaengine/grantsfile.go:32, make grantsFileWayForward a var built as \"way forward: correct the file from a host shell, or set the grant with `lym config \" + ConfigModule + \" --set \" + GrantsKey + \".<name>.<key>=<value>` there\". Both constants are in package areaengine, in config.go."
---

### [BLOCKING] TestArea asserts a denial the shipped ruleset does not make

**Location:** internal/areacli/area_test.go:871

**Issue:** `APaneWritesOnlyTheGrantedDirectories` asserts that the hub's creel directory "takes the daemon's socket and no other file": `rig.wantProbe(t, "EACCES", "write", filepath.Join(creelDir, "probe-file"))`.
`Ruleset` grants `[]string{grantWrite}` on `geom.HubCreelDir` at `internal/areaengine/ruleset.go:70`.
tenter v0.1.0 maps `write` to `HandledAccess &^ AccessResolveUnix &^ AccessExecute` (`internal/grants/grants.go:22` in the module cache), which includes write-file and make-regular-file.
`TestRuleset` pins exactly that as `writeDir = 1<<16 - 2` (`ruleset_test.go:67`).
On a kernel with Landlock ABI 9, the only kernel where TestArea runs, the probe answers `ok`, so the restored integration test fails.
The entry asks for these flows' integration tests back, and a test that cannot pass on its kernel does not cover them.
All three code lenses and the handler found this independently.

### [MEDIUM] The creel directory's rule is wider than its intent, and v0.1.0 cannot narrow it

**Location:** internal/areaengine/ruleset.go:70

**Issue:** The rule's own comment states its intent: the hub's creel daemon makes its socket in the directory and removes a stale one.
The removed lym ruleset granted `accessMakeSocket|accessRemoveFile` there (`git show 662f724f2^:internal/areaengine/ruleset.go`).
The new rule lets the area make regular files, directories, symbolic links and fifos in a directory that sits under the host's lym temp root and that hubs outside the area dial into.
The change description notes this only as "a little wider" with "write where it had only make-socket and remove-file".
tenter v0.1.0's access names are `read`, `write`, `exec`, `ioctl` and `connect`, and none narrows to make-socket.
PATTERN-closed-area's background requires lym to name access by tenter's names, never by a Landlock right.
The entry makes any tenter upgrade a task of its own.
So the only narrowing available needs a later tenter, and the choice is the parent's.

### [MEDIUM] The grant list file is not a host input of the write check

**Location:** internal/areacli/geometry.go:351

**Issue:** `hostInputs` lists `p.areaFile()` but not `p.grantsFile()`.
A write grant on the config directory is refused, because the area file lies in it.
A write grant on the grants file itself meets no input unless the config directory lies under a dot-directory of the home, as the default `~/.config` does.
With `XDG_CONFIG_HOME` elsewhere, as in the test rig, such a grant passes `CheckWrites`, and the area could then rewrite the list that its next start hands tenter.
That is exactly the widening the entry forbids: "lym inside the area can never widen what it may reach".
It needs the operator's own grant, but the area file next to it is already guarded against that same grant.

### [MEDIUM] beam start help still says the start refuses until lym calls tenter

**Location:** internal/beamcli/cli.go:365

**Issue:** `internal/beamcli/cli.go:364-365` ("until lym calls tenter, that start refuses") is the operator-facing help of `lym beam start`.
`internal/beamcli/doc.go:10` ("a start that refuses while the area's confinement waits on tenter") is its package doc.
This diff lifts that refusal, and both texts are now false.

### [MEDIUM] Merge danger calls the door two-way across a retired config key

**Location:** _lym/landing/summary.md:103

**Issue:** The diff makes `area.grants` a retired key of the area module.
A hub whose `area.yaml` holds grants loads them no more, and its areas start without them after merge.
That changes what a config setting means, which the rubric names as a case that is never a two-way door.
The blast radius `area` covers what the diff can break.

### [LOW] "refuses every other form" now contradicts the grant list's forms

**Location:** docs/overview.md:1098

**Issue:** `docs/overview.md:1098`, `internal/areacli/doc.go:88` and `internal/areacli/configarea.go:49` still say that, over an area hub from a host shell, `lym config area` takes only the switch and refuses every other form.
In each, the next lines add the grant list's `--set grants.…` and `--unset grants.…` forms, which `ConfigAreaFromHost` runs first, over any hub.

### [LOW] No test holds the file unchanged after a refused grant write

**Location:** internal/areacli/cli_test.go#TestAreaCLI

**Issue:** `writeGrants` runs `ParseGrants` before `WriteGrantsFile` (`configarea.go:213-219`), so a refused list never reaches the file.
Only the refusal of a grant write mixed with another key is tested, and it refuses before any read.
A break would write a list that `LoadGrants` refuses, and every later area start would refuse until the operator mends the file by hand.

### [LOW] ShowPrintsTheGrantsAndTheirContract is a narrow "something came back" test

**Location:** internal/areacli/cli_test.go#TestAreaCLI

**Issue:** The subtest asserts only that `"path_grants"` and `"contract"` appear in `lym area show`.
TheGrantListIsSetFromAHostShellOutsideTheHub already runs `lym area show` and asserts on its path grants, and TestArea asserts on the contract's content.

### [LOW] The grant write's way forward repeats what the caller already did

**Location:** internal/areacli/configarea.go:182

**Issue:** Over a hub with no area, `hubOfWorkingDir` calls `lymcwd.Resolve`, which refuses any working directory but the anchored worktree root (`internal/lymcwd/lymcwd.go:75-85`).
The appended way forward, "run it from a worktree of the hub", does not tell a caller in a subdirectory of a worktree what to change.

### [NIT] Way-forward texts spell the module and key that constants name

**Location:** internal/areaengine/grantsfile.go:32

**Issue:** `grantsFileWayForward` and `GrantsNotice` write `lym config area --set grants.` literally.
`grantsMovedWayForward` in `config.go` and `grantsWriteWayForward` in `configarea.go` build the same command from `ConfigModule` and `GrantsKey`.

## Rejected

- Stale research outcome for `docs/research/area-outside-needs-survey.md` and its index entry (lens:code-affected-set): the outcome records how the study was acted on at the time. This change does not act on, decline or replace the study, so PATTERN-research-preamble asks no update of it.
- The `contract` field of `lym area show` as unrequested scope (lens:code-scope): the entry makes the deleted TestArea the starting point of the restored tests. That test asserted that `lym area show` listed the area's rules. The removed `confinement` field leaves show with nothing that states what the area runs under, so a view of the rules is forced by the restoration.
- The way-forward of the kernel refusal in `lym area start` (handler): tenter's refusal names booting Linux 7.1 or later, which works from any caller. PATTERN-refusal-way-forward is met.

## Focus departures

- "internal/areacli/area_test.go and probe_linux_test.go against TestArea at 662f724f2^ … does the change description's statement that parts of it are confirmed only by a run on a capable kernel leave behaviour unverified?" — This review compared the restored test with the old one line by line, and judged the probe's expectations against tenter's source. It did not run TestArea. The test reaches the user session bus through systemd scopes, and this session must not reach that bus. So F1 rests on tenter's access mapping and on TestRuleset's pinned rights, not on a run. The other expectations the change description lists stay unverified by a run.
