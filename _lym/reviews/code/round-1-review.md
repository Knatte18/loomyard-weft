---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/areaengine/area.go#AreaFile
    summary: areaengine declares its own lym config directory name and derives it from os.UserConfigDir, repeating the per-user lym config directory standalonestate already names, and diverging from it on Windows and for a relative XDG_CONFIG_HOME
    fix: "In internal/areaengine/area.go delete the configDirName constant. Make AreaFilePath take the lym config directory itself (rename its parameter lymConfigDir) and return filepath.Join(lymConfigDir, areaFilePrefix+hubKey+areaFileExtension). Make AreaFile call standalonestate.AbsoluteUserConfigDir(), which returns (dir, ok, err); return its err wrapped, and when ok is false return an error naming HOME and XDG_CONFIG_HOME as the way forward. standalonestate imports only the standard library, so areaengine may import it without a cycle. Update TestAreaFilePath to pass \"/home/u/.config/lym\" and keep its expected value, and keep the doc.go sentence on the user's lym config directory."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/areaengine/inside_test.go#TestHostProcMatchesRecordedFormats
    summary: New tests skip by design and a child-process body is a test function, against PATTERN-test-speed's No test skips by design rule
    fix: "Move TestHostProcMatchesRecordedFormats into a new internal/areaengine/inside_linux_test.go and drop its runtime.GOOS skip. In internal/creelengine/server_test.go, keep the two new TestDaemon_Protocol rows APeerInsideTheAreaOfAnotherHubIsRefused… and APeerWhoseProcessCannotBeReadIsRefused from being generated off Linux: skip them in the loop before t.Run when runtime.GOOS is not linux, or move them into a _linux test file, and drop their t.Skip. Move TestMkdirPrivate in internal/lymtemp/root_test.go into a file with a !windows build constraint or a _unix-only name and drop its early return. In internal/creelengine/peer_linux_test.go, turn TestHelperConnect into a plain helper function that the package's TestMain in internal/creelengine/testmain_test.go runs, then exits, when CREEL_HELPER_SOCKET is set, before it calls tmuxkit.Main; connectFromExitedHelper then starts os.Args[0] with that variable alone. Unverified: whether testmain_test.go is compiled on non-Linux, so the helper call there needs a build-tagged file or a GOOS check."
  - id: F3
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/areaengine/inside_test.go#statusWithOneFilter
    summary: The fake /proc fixtures stand in for the operating system but are written by hand with no recorded source, against PATTERN-test-stand-ins
    fix: "Replace the hand-written status and cgroup constants with files recorded from the real kernel under internal/areaengine/testdata/, each with a source line beside it naming the command that produced it, the date and the kernel version: a status of a process with no seccomp filter and of one with filters, such as cat /proc/<pid>/status of a process under a seccomp filter; a cgroup of a session scope; a cgroup of a process in a scope whose unit is named lym-area-<key>-pane-<pid>.scope; and a cgroup of an unreaped process whose scope was removed, ending in (deleted). Have the tests pick those files. Extend TestHostProcMatchesRecordedFormats to compare the fields the reader takes, Seccomp_filters and the 0:: line, against the recordings. Unverified: whether the operator's machine can record a scope named in the area form and a removed scope under an unreaped process before the area exists; if it cannot, raise that gap to the parent instead of keeping hand-written fixtures."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/areaengine/inside.go#Area
    summary: Area and InsideOtherArea read the cgroup file before checking Seccomp_filters, so on a host with no cgroup v2 line every Self call fails and with it every creel client, daemon and hubregistry.Open caller
    fix: "In Proc.Area and Proc.InsideOtherArea, return the not-inside answer (\"\", false, nil and false, nil) right after seccompFilters when filters < 1, before calling p.scope. Add a TestProcArea row and a TestProcInsideOtherArea row with a status with no filter and a cgroup file holding only a v1 line, wanting not inside and no error."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/slackcli/wiring.go#liveHubGeometries
    summary: liveHubGeometries now receives area hubs from Live and builds their Slack geometry through SlackGeometry, which reads the area hub's Bolt shortname file; one area hub whose Bolt record is absent or different fails the whole list
    fix: "In internal/hubgeom/slackgeom.go split SlackGeometry: add SlackGeometryOf(hubPath, shortname string) holding today's body after the CreelGeometry call, with creel.Shortname replaced by shortname, and make SlackGeometry read the shortname through CreelGeometry as now and call SlackGeometryOf. In liveHubGeometries call hubgeom.SlackGeometryOf(entry.HubPath, entry.Shortname) for every entry, since Live already checked a plain hub's Bolt record and an area hub's entry alone names it. The other SlackGeometry callers keep calling SlackGeometry."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/areaengine/inside_test.go#TestProcInsideOtherArea
    summary: No row puts a removed scope of another hub's area, the exited unreaped sender, inside another area, so deleting the trailing (deleted) trim in InsideOtherArea fails no test
    fix: "Add a TestProcInsideOtherArea row with a one-filter status and a cgroup whose scope is lym-area-lym-hub-ffffffff-pane-42.scope (deleted), wanting true. Take the cgroup from the recordings F3 asks for."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/hubregistry/area_test.go#TestRecordAreaAndAreaHubs
    summary: The production drop predicate areaOff, area file gone and no scope holding a process, and the Inside value Open sets have no test; every test stubs AreaOff
    fix: "Expose areaOff through internal/hubregistry/export_test.go (AreaOff = areaOff). Add a test that is not parallel, since it sets XDG_CONFIG_HOME with t.Setenv and says so in a comment, over areaengine.Proc{Root: <temp dir>} with process entries from the recordings F3 asks for: area file present gives false; file absent with a process in a scope of the key gives false; file absent with none gives true. After F1 the area file sits under XDG_CONFIG_HOME/lym. Unverified: that no other test of the package reads XDG_CONFIG_HOME in parallel."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/creelcli/hubdirectory_test.go#TestHubDirectory
    summary: hubDirectory.Record writing the hub's repository name is not pinned; the one row asserts an empty repository, so a Record that always writes none passes
    fix: "Add a TestHubDirectory row over a hub whose prime has a GitHub origin remote and assert that the machine-record entry Find returns carries that owner/repo. Unverified: the creelcli test package has no helper that gives a hub an origin remote, as hubregistry's newHubWithOrigin does; the row needs one, or the hub's origin set through the existing hub fixture."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/creelcli/hubdirectory_test.go#TestHubDirectory
    summary: Inside an area no row resolves a hub without an area from its machine-record entry, so a recorded that refused every machine entry inside an area would pass
    fix: "Add a row that records a machine entry with a SocketPath and a Repository through recordsOutside, then builds the directory over recordsInside and asserts that Geometry returns that socket path and shortname and RepositoryName that repository."
  - id: F10
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The blast radius names creel, but the diff moves and reshapes the machine record of hubs that lym machine start, the Slack relay and reed retile also read
    fix: "Change the **Blast radius:** line in _lym/landing/summary.md to the one word machine."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/areaengine/inside.go#ScopeHoldsProcess
    summary: A process reaped between the /proc listing and its cgroup read gives ESRCH, which the scan does not skip, so the scan fails though its doc says such a process is skipped
    fix: "In ScopeHoldsProcess also continue when errors.Is(err, syscall.ESRCH); scope wraps the read error with %w, so errors.Is reaches it. Import syscall."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/creelengine/peer_linux.go#readPeer
    summary: When SO_PEERCRED fails after SO_PEERPIDFD succeeded, readPeer returns without closing the pidfd, leaking a descriptor
    fix: "In readPeer, in the credErr != nil branch, close pidfd with unix.Close when pidfdErr is nil before returning the error."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelengine/hubs.go#HubDirectory
    summary: The HubDirectory doc still says RepositoryName is read from the hub's origin remote, and says nothing of Geometry coming from a record, which the implementation now does for area hubs and inside an area
    fix: "Reword the RepositoryName method doc to say the name is read from the hub's origin remote, or from its record for an area hub and for every hub inside an area; add to the Geometry method doc that an area hub's geometry, and every hub's inside an area, comes from its record."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/areaengine/area_test.go#TestHubKey
    summary: TestHubKey is tautological; it expects reedengine.ServerName of the path, the very call HubKey makes
    fix: "Replace the table with one literal row: areaengine.HubKey(\"/home/u/Code/hub\") wants \"lym-hub-a54b0b42\", the first eight hex digits of the SHA-256 of that path, computed with printf '%s' /home/u/Code/hub | sha256sum. Drop the reedengine import."
  - id: F15
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/creelcli/hubdirectory_test.go#TestHubDirectory
    summary: Startable's branch for records that could not be opened (true) and its Find-error branch (false) have no rows
    fix: "Add two rows to the Startable table: a directory built with a non-nil registryErr wants true; a directory over records whose machine record is corrupt (write {not json at HubDir/RecordFileName) wants false."
  - id: F16
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/hubgeom/hubgeom_test.go#TestCreelGeometry
    summary: No test asserts that MakeCreelSocketDir creates both the creel root and the hub directory 0700, or that it refuses a creel root that is not private
    fix: "Add a test of MakeCreelSocketDir over a temp root that asserts both directories above the socket path exist with mode 0700, and that a creel root chmodded to 0755 is refused with an error naming it."
  - id: F17
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/hubregistry/hubregistry_test.go#TestLookup
    summary: No row covers a corrupt older binary's record outside an area, which machineEntries refuses naming the legacy path
    fix: "Add a TestLookup row that writes {not json at filepath.Join(dir, hubregistry.RecordFileName) and asserts Live returns an error naming that path that does not match ErrUnresolved."
  - id: F18
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/creelcli/cli_test.go#TestCreelCLI
    summary: No hubs-verb row lists an area hub with the repository its area-registry entry holds
    fix: "Add a hubs-verb row that records an area-registry entry with a repository through hubregistry.Records.RecordArea in the seam's registry directory and asserts the listing shows that hub with that repository."
  - id: F19
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/machinecli/hubs.go#liveHubs
    summary: Comments and messages still call the reader the machine record in dir, though it now reads the machine record and the area registry in the hub directory
    fix: "Reword the doc comments of recordDir, liveHubs and lookupHub in internal/machinecli/hubs.go, and the liveHubGeometries doc and its first error message in internal/slackcli/wiring.go, to say the records of hubs instead of the machine record."
---

### [BLOCKING] areaengine re-derives the lym config directory

**Location:** `internal/areaengine/area.go#AreaFile`

**Issue:** `configDirName = "lym"` and `os.UserConfigDir()` repeat a directory `standalonestate.UserConfigDir` and `AbsoluteUserConfigDir` already name.
`PATTERN-code-conventions` asks for one named constant, declared once.
The two derivations also disagree: `os.UserConfigDir` answers `%AppData%` on Windows where standalonestate answers `%LOCALAPPDATA%`, and it honours a relative `XDG_CONFIG_HOME`.
A later writer of the area file that uses standalonestate would write where this reader does not look.

### [BLOCKING] Tests skip by design, and a child-process body is a test function

**Location:** `internal/areaengine/inside_test.go#TestHostProcMatchesRecordedFormats`

**Issue:** `PATTERN-test-speed` says a test that means something on one OS alone sits in a file only that OS compiles, and a row bound to one OS is not generated on another.
It also says a child-process body is no test function: `TestMain` runs it.
The diff breaks this in four places:
- `TestHostProcMatchesRecordedFormats` calls `t.Skip` off Linux.
- Two new `TestDaemon_Protocol` rows call `t.Skip` inside the row.
- `TestMkdirPrivate` returns early on Windows.
- `TestHelperConnect` is the helper body of `TestDaemon_PeerGone`.

### [BLOCKING] Hand-written /proc fixtures with no recorded source

**Location:** `internal/areaengine/inside_test.go#statusWithOneFilter`

**Issue:** The proc file system is the operating system, a thing outside the repository.
`PATTERN-test-stand-ins` asks that a stand-in's answers are recorded from the real thing, never written by hand, and that each recording names its command, date and version.
The constants say only that they are "in the formats the kernel writes".
The contract test checks two line prefixes of `/proc/self` and nothing of the scope or ` (deleted)` forms the fixtures carry.

### [MEDIUM] The inside test reads the cgroup before the filter count

**Location:** `internal/areaengine/inside.go#Area`

**Issue:** `Area` calls `p.scope` before it tests `filters < 1`.
On a host whose `/proc/self/cgroup` holds no `0::` line, `Self` fails for a process with no seccomp filter at all.
That breaks `hubGeometry`, so every creel client and daemon fails, and it breaks `hubregistry.Open`, so machine start, the Slack relay and reed retile fail too.

### [MEDIUM] The Slack relay resolves area hubs through their Bolt record

**Location:** `internal/slackcli/wiring.go#liveHubGeometries`

**Issue:** `Live` now lists area hubs, and `SlackGeometry` builds each one's geometry through `CreelGeometry`, which reads the hub's Bolt shortname file.
D8 has an area hub named by its registry entry alone.
One area hub whose Bolt record is missing, or reads another shortname, fails the relay's whole list.

### [MEDIUM] The deleted-scope trim of InsideOtherArea is untested

**Location:** `internal/areaengine/inside_test.go#TestProcInsideOtherArea`

**Issue:** The one deleted-scope row is the daemon's own area, which reads false with or without the trim.
The case the trim exists for, an exited unreaped sender in another hub's removed scope, has no row.

### [MEDIUM] areaOff and Open have no test

**Location:** `internal/hubregistry/area_test.go#TestRecordAreaAndAreaHubs`

**Issue:** Every registry test stubs `AreaOff`.
The real predicate, which ends a hub's registry entry, can be inverted or ignore the area file and every test still passes.

### [MEDIUM] Record's repository write is not pinned

**Location:** `internal/creelcli/hubdirectory_test.go#TestHubDirectory`

**Issue:** Only the empty-repository case is asserted.
Inside an area, trust rests on the repository in the machine-record entry, so a `Record` that dropped it would leave every hub untrusted there, and no test would fail.

### [MEDIUM] Inside-area success from a machine-record entry is untested

**Location:** `internal/creelcli/hubdirectory_test.go#TestHubDirectory`

**Issue:** The inside rows cover only the refusals.
D8's path for a hub without an area, inside an area, has no row: its geometry and repository come from the machine-record entry.

### [MEDIUM] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** The machine record moves into the hub directory with new fields.
Its readers include `lym machine start`, the Slack relay's hub list and reed retile, besides creel.

### [LOW] The scope scan fails on a process reaped mid-scan

**Location:** `internal/areaengine/inside.go#ScopeHoldsProcess`

**Issue:** A cgroup read of a task reaped after its directory was listed returns `ESRCH`, not `ENOENT`.
The scan then fails, and `AreaHubs` with it, against the doc's promise that such a process is skipped.

### [LOW] readPeer leaks the pidfd on a credentials error

**Location:** `internal/creelengine/peer_linux.go#readPeer`

**Issue:** Both getsockopts run in one callback, and the `credErr` return comes before any close of the pidfd.

### [LOW] The HubDirectory interface doc is stale

**Location:** `internal/creelengine/hubs.go#HubDirectory`

**Issue:** `RepositoryName` is documented as read from the origin remote, and `Geometry` says nothing of record-sourced geometry, though the implementation now does both from records.

### [LOW] TestHubKey is tautological

**Location:** `internal/areaengine/area_test.go#TestHubKey`

**Issue:** It expects `reedengine.ServerName(path)`, the call `HubKey` makes, so it passes by construction.

### [LOW] Startable's error branches have no rows

**Location:** `internal/creelcli/hubdirectory_test.go#TestHubDirectory`

**Issue:** The answer while the records could not be opened (true), and the answer on a `Find` error (false), are both unpinned.

### [LOW] MakeCreelSocketDir's modes and refusal are untested

**Location:** `internal/hubgeom/hubgeom_test.go#TestCreelGeometry`

**Issue:** Callers use it only as setup.
Nothing asserts both directories come out 0700, or that a non-private creel root is refused.

### [LOW] A corrupt older-binary record has no row

**Location:** `internal/hubregistry/hubregistry_test.go#TestLookup`

**Issue:** `machineEntries` refuses a corrupt legacy file, naming its path, which blocks every reader outside an area until it is removed; no test pins that refusal.

### [LOW] The hubs verb's area-hub listing is untested

**Location:** `internal/creelcli/cli_test.go#TestCreelCLI`

**Issue:** The verb now lists area hubs with their registry repository, and no row shows one.

### [NIT] Stale "machine record" wording in callers

**Location:** `internal/machinecli/hubs.go#liveHubs`

**Issue:** Neighbouring messages were already rewritten to "the records of hubs".
The doc comments of `recordDir`, `liveHubs` and `lookupHub`, and slackcli's `liveHubGeometries`, still name the machine record alone.

## Rejected

- code-correctness finding 4 (`RecordArea` returns a check error after writing): deliberate and pinned by `RecordAreaKeepsAnEntryWhoseCheckFailsAndReturnsTheError`. The upsert is idempotent, so a caller that retries on the error leaves the registry consistent.
- code-scope: no findings. Its notes on `slackcli` are kept as F5, and the reedcli Bolt-directory read is harmless, since retile only reads window zones.
