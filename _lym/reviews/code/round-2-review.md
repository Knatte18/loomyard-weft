---
verdict: BLOCKING
findings:
  - id: F20
    carries: F3
    severity: BLOCKING
    class: design
    location: internal/areaengine/inside_test.go#cgroupOfPaneScope
    summary: "The fake /proc tree still answers hand-written cgroup content for every area scope (cgroupOfPaneScope, cgroupOfDeletedScope, cgroupOfOtherAreaScope, cgroupOfOtherAreaDeletedScope) and for cgroupOfV1Only, against PATTERN-test-stand-ins: what a stand-in of the operating system answers is recorded from the real thing, never written by hand. No added decision entry accepts the gap; naming the constants in testdata/SOURCES.md documents it but does not lift the rule."
    fix: "Two choices; take one. (1) Record the area-form cgroup lines from the real kernel and have the tests read them from internal/areaengine/testdata/, each listed in testdata/SOURCES.md with its command, date and `uname -r`. A scope of the area form is only a systemd unit name, so no booted area is needed to record one: a pane-scope line comes from a command such as `systemd-run --user --scope --unit=lym-area-lym-hub-0123abcd-pane-42 cat /proc/self/cgroup`, and the other key's from the same command with lym-hub-ffffffff; a ` (deleted)` line comes from a child moved into such a scope that exits while its parent, outside the scope, does not reap it, read from /proc/<child>/cgroup once systemd has removed the empty scope. Replace the four area-scope constants in inside_test.go with recording(t, <file>) reads. cgroupOfV1Only cannot be recorded on a cgroup-v2-only host: drop its rows from TestProcArea, TestProcInsideOtherArea and TestProcScopeHoldsProcess, or replace it with a recording from a host that has a v1 hierarchy. Unverified: that systemd-run --user works on the operator's machine (this session refuses systemd-run, so the recording is the operator's to make). (2) Accept the gap: the hand-written constants stay only once the decision record carries an added entry that admits them until an area boots; with no such entry the finding stays open."
  - id: F21
    carries: F7
    severity: MEDIUM
    class: design
    location: internal/hubregistry/area_test.go#TestAreaOff
    summary: "TestAreaOff never puts a process in a scope of the hub's area while the area file is gone, so areaOff could drop its ScopeHoldsProcess call (return true when the file is absent) and every test would still pass; the D8 rule that an entry stays while a scope of its area holds a process is unpinned at the production check."
    fix: "In internal/hubregistry/area_test.go, add a subtest to TestAreaOff before AreaFilePresentIsOn (the area file must still be absent), named NoAreaFileWithAProcessInAScopeOfTheKeyIsOn. Give it its own proc root: root := t.TempDir(); write the file filepath.Join(root, \"200\", \"cgroup\") (MkdirAll the directory first) holding the pane-scope cgroup line of the hub's key, which for hubPath /home/u/Code/hub is lym-hub-a54b0b42 (TestHubKey pins that value), e.g. \"0::/user.slice/user-1000.slice/user@1000.service/app.slice/lym-area-lym-hub-a54b0b42-pane-42.scope\\n\". Call hubregistry.AreaOff(areaengine.Proc{Root: root}, hubPath) and want false, nil. Take that line from the recording F20 asks for once it exists (re-recorded under the key lym-hub-a54b0b42, or the hubPath changed to match the recorded key); until F20 is settled the line is under the same ruling as the hand-written constants in internal/areaengine/inside_test.go."
  - id: F22
    severity: BLOCKING
    class: consistency
    location: internal/creelcli/hubdirectory_test.go#TestHubDirectoryRecordsRepository
    summary: "The F8 fix added the tier1 test TestHubDirectoryRecordsRepository, which spawns git through gitkit.Git, to hubdirectory_test.go beside the tier0 TestHubDirectory; PATTERN-test-speed requires the test functions of one file to name one tier and bars a gitkit spawn from a file of tier0 tests, which the tiers lint and cmd/lym/tiertags_test.go refuse at landing."
    fix: "Move the whole TestHubDirectoryRecordsRepository function, with its doc comment, from internal/creelcli/hubdirectory_test.go into internal/creelcli/cli_test.go, which is package creelcli, holds only tier1 tests (TestCreelCLI opens with tiergate.Require(t, 1)) and already imports internal/gitkit. The helpers it calls, newShortnameHub, newHubDirectory and recordsOutside, are package-level in package creelcli and stay visible from cli_test.go. Then remove the now-unused github.com/Knatte18/loomyard/internal/gitkit import from hubdirectory_test.go."
prior:
  - id: F1
    status: resolved
    answer: AreaFile now takes the directory from standalonestate.AbsoluteUserConfigDir alone; areaengine declares no config directory name and calls no os.UserConfigDir.
  - id: F2
    status: resolved
    answer: "The host contract test sits in inside_linux_test.go with no skip, the two Linux rows pass through linuxOnly and are dropped before t.Run, TestMkdirPrivate sits in root_unix_test.go under !windows, and the peer helper body runs from TestMain through runPeerHelperWhenAsked."
  - id: F3
    status: open
    answer: "The status and non-area cgroup files are now recordings with sources, but the area-scope and v1-only cgroup content is still hand-written. The disposition's premise, that an area-form scope cannot be recorded before an area exists, does not hold: the scope name is only a systemd unit name. No added entry accepts the gap. Carried as F20."
  - id: F4
    status: resolved
    answer: Area and InsideOtherArea return not-inside on a filter count below 1 before reading the cgroup file, with rows over a v1-only cgroup in both tests.
  - id: F5
    status: resolved
    answer: liveHubGeometries builds each geometry through hubgeom.SlackGeometryOf from the entry's shortname, which reads no Bolt record.
  - id: F6
    status: resolved
    answer: TestProcInsideOtherArea has the row InsideAnotherAreaWithDeletedScope wanting true; the provenance of its fixture is carried by F20.
  - id: F7
    status: open
    answer: The row with the area file absent and a process in a scope of the key is still missing; carried as F21.
  - id: F8
    status: resolved
    answer: TestHubDirectoryRecordsRepository pins the origin repository Record writes; its placement beside tier0 tests is the new finding F22.
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
---

### [BLOCKING] Area-scope cgroup fixtures are still written by hand (carries F3)

**Location:** `internal/areaengine/inside_test.go#cgroupOfPaneScope`

**Issue:** The fake proc tree stands in for the operating system.
PATTERN-test-stand-ins requires its answers to be recorded from the real thing, never written by hand.
The recorded status files, the session-scope cgroup and the non-area scope cgroup now comply, and `TestHostProcMatchesRecordedFormats` compares the two lines the reader takes against `/proc/self`.
The four area-scope constants and `cgroupOfV1Only` are still hand-written, and `testdata/SOURCES.md` says so.
The fixer's reason was that they cannot be recorded before an area exists.
That does not hold for the area-form names: a scope named `lym-area-<key>-pane-<pid>.scope` is a plain systemd unit name and can be made on the host without an area.
No added decision entry admits the gap.

### [MEDIUM] areaOff's scope-holds-a-process branch is unpinned (carries F7)

**Location:** `internal/hubregistry/area_test.go#TestAreaOff`

**Issue:** `TestAreaOff` has two rows: no area file with an empty proc root, which is off, and an area file present, which is on.
No row has the file absent while a process sits in a scope of the key.
So replacing `held, err := proc.ScopeHoldsProcess(hubKey); return !held, err` with `return true, nil` fails no test, even though D8 keeps a hub's entry until no scope of its area holds a process.

### [BLOCKING] One test file mixes tier0 and tier1 tests (new, from the F8 fix)

**Location:** `internal/creelcli/hubdirectory_test.go#TestHubDirectoryRecordsRepository`

**Issue:** Commit f42c79418 added `TestHubDirectoryRecordsRepository` with `tiergate.Require(t, 1)` and two `gitkit.Git` calls to `hubdirectory_test.go`, whose `TestHubDirectory` opens with `tiergate.Require(t, 0)`.
PATTERN-test-speed says the test functions of one file name one tier.
It also counts every `gitkit` export but `HermeticGitEnv` as a spawn barred from a file of tier0 tests.
`internal/tierlint` refuses the file with "keep one tier per file", and the landing guard does too.

## Focus verdicts

- Config directory and OS-bound tests: `AreaFile` takes the directory from `standalonestate.AbsoluteUserConfigDir` alone, with no second constant and no `os.UserConfigDir` call.
  OS-bound tests sit in `_linux` or `!windows` files or are dropped before `t.Run`.
  The peer helper is a `TestMain` body, not a test function.
  Not a defect.
- Recorded fixtures and the contract test: the recordings carry command, date and kernel version, and the contract test checks the `Seccomp_filters:` and `0::` lines on host and recording.
  The area-scope fixtures are still hand-written (F20).
  `peer_linux.go` reads no fixture.
- `Area`, `InsideOtherArea` and `ScopeHoldsProcess`: no filter answers not-inside before the cgroup read.
  `ENOENT`, `ESRCH` and a missing v2 line are skipped mid-scan.
  A ` (deleted)` scope of another hub's area counts as inside another area.
  Not a defect.
- Slack geometry: `liveHubGeometries` calls `SlackGeometryOf(entry.HubPath, entry.Shortname)`, which reads no Bolt record, so one area hub without one cannot fail the list.
  No test lists an area hub through `liveHubGeometries`.
  An incremental round raises no new finding below BLOCKING, so that gap is noted here only.
- Branch coverage: `Startable`'s branches, `Record`'s repository and inside rows, the hubs verb's area-hub listing and `MakeCreelSocketDir`'s modes and refusal are pinned.
  `areaOff`'s scope branch is not (F21).
- Merge danger: `one-way` holds, since the machine record moves to `hubs/` and gains fields that older binaries still read from the old path.
  `machine` covers every reader the diff reshapes: creel, `lym machine start`, the Slack relay and reed retile.
  Not a defect.
