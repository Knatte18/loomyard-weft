---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Recorded from the real kernel what it can give: status files with and without filters, a session scope's cgroup and a scope of no area, each with its source in testdata/SOURCES.md, and the contract test now compares the Seccomp_filters and 0:: lines with the recordings. A scope named lym-area-<key>-<kind>-<pid>.scope, a removed scope marked (deleted) and a cgroup with no v2 line cannot be recorded before an area exists, so those cgroup constants stay hand-written in inside_test.go, marked as such; the gap was posted to the parent."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The row is added, but its cgroup is a hand-written constant of the removed scope of another hub's area, since the recording the fix names (F3) cannot be made before an area exists."
  - id: F7
    disposition: fixed-differently
    reason: "Added TestAreaOff with two of the three rows: no area file and no process in a scope is off, an area file present is on. The row with the file absent and a process in a scope of the key needs a recorded area-scope cgroup that does not exist, so it is not written; the gap was posted to the parent."
  - id: F8
    disposition: fixed-differently
    reason: "The fix proposed a TestHubDirectory row, but that test is tier0 and the row needs a real git repository for the origin remote, so the check is a new tier1 test, TestHubDirectoryRecordsRepository."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
---

# Fixer-report, code round 1

## What changed

Commits, one per finding or group of findings that share a file:

- `areaengine: fix F1, F2, F3, F4, F6, F11, F14`
  - F1: `configDirName` is gone. `AreaFilePath` takes the lym config directory itself, and `AreaFile` takes it from `standalonestate.AbsoluteUserConfigDir`, with its error wrapped and a way forward when it does not resolve.
  - F2: `TestHostProcMatchesRecordedFormats` sits in `inside_linux_test.go` with no skip. The two `TestDaemon_Protocol` rows are wrapped in `linuxOnly` with no skip. `TestMkdirPrivate` sits in `root_unix_test.go` under `!windows` with no early return.
    The helper process body is `runPeerHelperWhenAsked`, which the package's `TestMain` runs before `tmuxkit.Main`, with a `!linux` no-op file beside it. `HelperSocketEnv` is the one declaration of the variable's name.
  - F3: recordings under `internal/areaengine/testdata`, with `SOURCES.md` naming command, date and kernel. The tests pick those files; the filter-count-less status is cut from the filtered recording.
  - F4: `Area` and `InsideOtherArea` return not-inside before reading the cgroup when there is no filter. Rows for a no-filter process with a v1-only cgroup were added to both tests.
  - F6: row `InsideAnotherAreaWithDeletedScope`.
  - F11: `ScopeHoldsProcess` skips a process whose cgroup read gives `ESRCH`.
  - F14: `TestHubKey` has one literal row, `lym-hub-a54b0b42`, checked against `printf '%s' /home/u/Code/hub | sha256sum`.
- `hubregistry: fix F7`: `TestAreaOff` over `areaOff`, exposed as `AreaOff` in `export_test.go`; it is not parallel because it sets `XDG_CONFIG_HOME`.
- `hubregistry: fix F17`: row `CorruptOlderBinaryRecordRefusedNamingItsPath`.
- `slackcli: fix F5, F19`: `hubgeom.SlackGeometryOf(hubPath, shortname)` holds the body `SlackGeometry` had after its `CreelGeometry` call; `liveHubGeometries` calls it with each entry's shortname. The doc comments and the first message name the records of hubs.
- `creelcli: fix F8, F9, F15`: `TestHubDirectoryRecordsRepository` (tier1), the inside-area machine-record row, and two `Startable` rows; `writeCorruptRecord` replaces the inline corrupt write.
- `creelcli: fix F18`: row `an area hub is listed with the repository its area-registry entry holds`, over the real `hubregistry.Open` and an area file under `XDG_CONFIG_HOME`.
- `hubgeom: fix F16`: `TestMakeCreelSocketDir` in `creelgeom_unix_test.go`.
- `creelengine: fix F12`: `readPeer` closes the pidfd when the peer credentials fail.
- `creelengine: fix F13`: the `Geometry` and `RepositoryName` method docs of `HubDirectory`.
- `machinecli: fix F19`: the twin comments the self-check found (`machinecli/cli.go`, `hubsToSweep`, `slackcli/cli.go`, `creelcli/hubsverb.go`).
- F10: `**Blast radius:** machine` in `_lym/landing/summary.md`, which `lym loom validate-description` accepts; the file is outside the commits. The summary's test bullet now says which `/proc` fixtures are recorded and that the helper runs from `TestMain`.

Gate: tier0 and tier1 over `areaengine`, `creelengine`, `creelcli`, `hubregistry`, `hubgeom`, `lymtemp`, `slackcli` and `machinecli` passed after the last code change, with every new test reported as run. The last comment-only commit was gated at tier0 over its three packages.

Red-checks, each by breaking the code in the working tree, running the package through `lym gate test`, and restoring it:

- `TestAreaFilePath` failed with `lym` added back into `AreaFilePath`; `TestHubKey` failed with the hub path changed before `ServerName`.
- `TestProcArea/NoFilterAndNoUnifiedCgroupLine` and `TestProcInsideOtherArea/NoFilterAndNoUnifiedCgroupLine` failed with the filter check removed ahead of the cgroup read.
- `TestProcInsideOtherArea/InsideAnotherAreaWithDeletedScope` failed with the ` (deleted)` trim removed.
- `TestAreaOff/AreaFilePresentIsOn` failed with the area-file check removed from `areaOff`.
- `TestLookup/CorruptOlderBinaryRecordRefusedNamingItsPath` failed with the legacy read error swallowed.
- `TestMakeCreelSocketDir` failed in both rows with the creel root left out of the directories it makes.
- `TestHubDirectoryRecordsRepository` failed with `Record` writing no repository.
- The inside-area machine-record row failed with `recorded` taking only area entries.
- The two new `Startable` rows failed, one with the records-unopened branch inverted and one with the error test dropped.
- The area-hub row of `TestCreelCLI` failed with `RepositoryName` answering an empty name.
- `TestDaemon_PeerGone` failed (`Recvmsg = 0 bytes`) with the helper connecting to nothing, which checks the helper that moved to `TestMain`.
- Not red-checked: `TestHostProcMatchesRecordedFormats`, which compares recordings with the host's files and runs no production code beyond `Self`. F11, F12 and F5 added no test, since their findings are not coverage gaps.

A gate then refused the round for comments that wrapped mid-sentence or ran to 120 characters.
A last commit, `areaengine: break the new comments at sentence boundaries`, rewrites ten such comments in `areaengine`, `creelengine`, `hubgeom` and `slackcli` as one sentence per line.
It changes no code.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-consistency, LOW, `machinecli/cli.go` twin comments: fixed.
- fix-consistency, LOW, `slackcli/cli.go` `endLiveRelays` comments: fixed.
- fix-consistency, LOW, `creelcli/hubsverb.go` header: fixed.
- fix-consistency, LOW, `summary.md` test bullet: fixed.
- fix-affected-set, LOW, the same `machinecli/cli.go` and `hubsToSweep` twins, plus `machinecli/doc.go`, `reedcli/retile.go` and `reedcli/doc.go`: fixed differently. The sites of `machinecli/cli.go`, `hubsToSweep` and `slackcli/cli.go` are fixed; `machinecli/doc.go` and the `reedcli` files are left, since this round changed none of the readers they describe and the fork itself called them optional.

## Disputed

A later gate failed `slackengine` `TestRunRelay/PressOfAButtonIsSeenOnDiskWhenTheWatchCannotBeOpened` at tier1, with `TempDir RemoveAll cleanup: ... slack/locks: directory not empty`.
It is no finding of the review, so it has no disposition above; the ground is premise false.
The branch changes nothing in `internal/slackengine`, and the test reads none of the changed code: it runs `RunRelay` over fakes in its own temp directory.
The same test passed on rerun, and `TestRunRelay` passed 1350 of 1350 runs in a `-count=30` run at tier1.
I changed no code for it: the failure is a cleanup race in a package this round does not touch, which I could not reproduce.

## Deferred

None. The parts of F3, F6 and F7 that need a recorded area scope are in the dispositions above, and the parent has the gap.

## Rulings

None reached this round.
