# Card 21 — scans-walk-the-module

**Create:**
- `plan:internal/testkit/scankit#SourceRoots` -> `func SourceRoots(more ...string) []string`
- `plan:internal/testkit#moduleTestkitImport` -> `const moduleTestkitImport = scankit.NetworkModulePath + "/testkit"`
- `plan:internal/testkit#testkitFindings` -> `func testkitFindings(rel string, imports []string) (importer, cli, spawning []string)`
- `plan:internal/testkit#TestTestkitFindings` -> `func TestTestkitFindings(t *testing.T)`

**Edit:**
- `internal/testkit#TestEnforcement_TestkitInvariant`
- `internal/testkit/doc.go`
- `internal/langtable_test#TestLanguageLiterals_StayInTheTableAndItsAdapters`
- `internal/configreg_test#TestKeyNames_StringLiteralsNameEveryConfigKeyWithItsModule`
- `internal/planglyph_test#TestGlyphAlphabets_StayInTheAlphabetRegistryAndPlanKinds`
- `internal/machinename#TestSoleSource_NoOtherProductionFileReadsTheHostname`
- `internal/haltnote#TestSoleParser_NoOtherProductionFileSpellsTheNoteTitle`
- `cmd/lym#TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor`
- `cmd/lym#spawnObservabilityScanRoots`
- `cmd/lym#spawnObservabilityAllowedSpawners`
- `cmd/lym#checkedCallScanRoots`
- `cmd/lym#TestBrowserServer_OnlyTheHubViewStartsOne`
- `cmd/lym#TestVerifiedTree_NoOtherVerifyRunCaller`
- `cmd/lym#TestVerifiedTree_NoRetiredMarker`
- `cmd/lym#TestShuttleStop_RemoveStrandOnlyInAllowedPackages`
- `cmd/lym#TestGlyphConversionChokepoint_NoLocalConversion`
- `cmd/lym#bannedTokens`
- `pattern/PATTERN-test-isolation.md`

**After:**
- `14-lymrelease-move`
- `15-peerengine-move`

**Intent:** Bring the module's tree under every scan that names its roots and whose rule a module file can break.

`scankit.SourceRoots` returns `internal`, `cmd` and `NetworkModuleDir`, then the roots it is given.
Each listed scan walks it in place of its own `internal` and `cmd`, the browser server and testkit scans with `tools` added.
The halt note scan, which walks `internal` alone, adds `NetworkModuleDir` to that.
`grep -rnE 'Roots:|ScanRoots|LengthRoots' --include=*_test.go internal cmd tools` finds every rooted scan.
Four kinds stay as they are, since no file of the module can break them:

- scans of one package's own directory;
- scans of a call or import of a lym package, which the compiler bars in the module:
  the autonomy level, `CopyRepo`, farm route and fabric import scans;
- the two registration scans, whose subjects are lym's config modules and commands;
- the plan-verify site check, which reads a named list of lym files.

The file-length ratchet takes the roots together with its PATTERN entry.

The spawn scan admits `lymnet/spawn/spawn.go` with the reason that it is the module's spawn owner and logs through the function lym hands in.
`bannedTokens` gains `spawn.Command`, `spawn.Run` and `gitstore.Run`, so a module test that starts a process is no `tier0` test.

The testkit scan's decision moves into `testkitFindings`, over one file's path and imports, and covers the module:

- A non-test file that imports a package under `lymnet/testkit` fails, in lym and in the module alike, unless it lies under `lymnet/testkit` itself.
  `internal/testkit/farmkit` is the one exemption, named by a constant whose comment says `lymnet-farm-layer` ends it.
- A production file under `lymnet/testkit` that imports `os/exec`, or the module's `spawn` or `gitstore`, fails.

`TestTestkitFindings` is `tier0` with a row per rule: a lym command, a module package and another lym kit importing `netkit`, `farmkit` importing it,
`netkit` importing `os/exec` and importing `spawn`, and a clean module kit.
The rows and the wider walks add under 1 second to one `tier0` run.
The `internal/testkit` doc and `pattern/PATTERN-test-isolation.md` name the module's counterparts: its test main, its tier check and its plain test-support package.

**ImpactSummary:** Thirteen existing guards read the module's files too; their verdict on lym's own files is unchanged.
