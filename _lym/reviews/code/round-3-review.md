---
verdict: BLOCKING
prior:
  - id: F20
    status: open
    answer: "The five hand-written constants are unchanged in internal/areaengine/inside_test.go, and the decision record still holds no added entry. The F21 fix added a sixth hand-written cgroup line, paneScope in internal/hubregistry/area_test.go#TestAreaOff. The operator has since recorded the four area-scope lines, so choice 1 is now open to the fixer; F23 carries it."
  - id: F21
    status: resolved
    answer: "TestAreaOff now has NoAreaFileWithAProcessInAScopeOfTheKeyIsOn, run before the area file is written, wanting false, nil from a proc root with a pane scope of lym-hub-a54b0b42. Dropping the ScopeHoldsProcess call makes areaOff answer true there, so the row fails. Its cgroup line is hand-written; F23 carries that, and F24 covers where the fake proc tree is written."
  - id: F22
    status: resolved
    answer: "TestHubDirectoryRecordsRepository is now in internal/creelcli/cli_test.go, whose only other test, TestCreelCLI, is tier1. hubdirectory_test.go holds only the tier0 TestHubDirectory and calls no gitkit export."
findings:
  - id: F23
    carries: F20
    severity: BLOCKING
    class: design
    location: internal/areaengine/inside_test.go#cgroupOfPaneScope
    summary: "The fake /proc trees still answer hand-written cgroup content: cgroupOfPaneScope, cgroupOfDeletedScope, cgroupOfOtherAreaScope, cgroupOfOtherAreaDeletedScope and cgroupOfV1Only in internal/areaengine/inside_test.go, and since the F21 fix also paneScope in internal/hubregistry/area_test.go#TestAreaOff. PATTERN-test-stand-ins requires an operating-system stand-in to answer only recordings, and no added decision entry admits these lines. The operator has now recorded the four area-scope lines on this machine."
    fix: "Two choices; take choice 1 for internal/areaengine, and choice 1 or 2 for the hubregistry line. (1) Record. Copy these four files byte for byte into internal/areaengine/testdata/, adding a .txt extension: /home/knatte/Code/loomyard-LYMHUB/loomyard/.scratch/area-cgroup/cgroup-pane-scope -> cgroup-area-pane-scope.txt, cgroup-other-area-scope -> cgroup-other-area-scope.txt, cgroup-deleted-scope -> cgroup-area-deleted-scope.txt, cgroup-other-area-deleted-scope -> cgroup-other-area-deleted-scope.txt. In testdata/SOURCES.md, give each its own table row naming the command from that directory's record.sh: `systemd-run --user --quiet --scope --unit=lym-area-lym-hub-0123abcd-pane-42 cat /proc/self/cgroup` for the pane scope and the same command with lym-hub-ffffffff for the other area. For the two deleted lines, the command is `cat /proc/<pid>/cgroup` of a `systemd-run --user --quiet --scope --unit=lym-area-lym-hub-<key>-pane-43 true` child that its parent does not reap until after the read. Record 2026-12-01, `uname -r` 7.0.0-31-generic and systemd 259 (259.5-0ubuntu3.4) as the date and versions. Then replace the closing paragraph that lists hand-written constants with a sentence saying no cgroup without a v2 line is recorded, since this host has no v1 hierarchy. In inside_test.go, delete the const block and its comment, and read each line with recording(t, <file>) beside the existing recording reads in TestProcArea, TestProcInsideOtherArea and TestProcScopeHoldsProcess. Remove the rows that use cgroupOfV1Only: NoFilterAndNoUnifiedCgroupLine in TestProcArea and in TestProcInsideOtherArea, and CgroupWithoutUnifiedLineSkipped and CgroupWithoutUnifiedLineBesideAHolder in TestProcScopeHoldsProcess. Rewrite the file header's second line to say that every status and cgroup file is a recording of the host kernel. In inside_linux_test.go#TestHostProcMatchesRecordedFormats, add one row per new recording against /proc/self/cgroup with unifiedLine. Unverified: after the rows are removed, no test reaches the errNoUnifiedCgroup skip in ScopeHoldsProcess, and I did not check whether any other test still fails when that skip is removed. For internal/hubregistry/area_test.go#TestAreaOff, the hub /home/u/Code/hub has key lym-hub-a54b0b42, and no recording carries that key. The same record.sh command with --unit=lym-area-lym-hub-a54b0b42-pane-42 would record it, but systemd-run is refused in agent sessions, so the operator must make that recording; the parent reports it will land at /home/knatte/Code/loomyard-LYMHUB/loomyard/.scratch/area-cgroup/cgroup-hubregistry-pane-scope (unverified: absent when this review was written). Once it exists, copy it byte for byte as cgroup-hubregistry-pane-scope.txt, list it in SOURCES.md like the others, and replace paneScope with it through the shared kit F24 names. (2) Accept the gap for the hubregistry line alone: paneScope may stay hand-written only once the decision record carries an added entry admitting it; with no such entry this finding stays open."
  - id: F24
    severity: BLOCKING
    class: design
    location: internal/hubregistry/area_test.go#TestAreaOff
    summary: "The F21 fix has hubregistry write its own fake /proc tree: NoAreaFileWithAProcessInAScopeOfTheKeyIsOn creates <root>/200/cgroup with os.MkdirAll and os.WriteFile. PATTERN-test-stand-ins allows one stand-in per boundary for something outside the repository, shared through a kit under internal/testkit/<kit>/ or kept in the one package that reaches the thing, and no other package writes its own. internal/areaengine already keeps that stand-in (writeProcEntry in inside_test.go), and internal/testkit/doc.go puts a stand-in that two or more packages use in a kit."
    fix: "Create internal/testkit/prockit as the one /proc stand-in. Give it a package doc. Give it an exported WriteEntry(t *testing.T, root, name, status, cgroup string), moved from areaengine's writeProcEntry, that calls t.Helper and leaves out a file whose content is empty. Give it an exported Recording(t *testing.T, name string) string that returns an embedded recording (`//go:embed testdata/*.txt`). Move internal/areaengine/testdata/ (the .txt recordings and SOURCES.md, with F23's new files) to internal/testkit/prockit/testdata/. Import only the standard library and testing: kitDeniedImports in internal/testkit/enforcement_test.go bars gitkit, os/exec and the tmux and llm kits. In internal/areaengine/inside_test.go, delete writeProcEntry and recording and call prockit.WriteEntry and prockit.Recording. In inside_linux_test.go, read each recording through prockit.Recording instead of filepath.Join(\"testdata\", ...). In internal/hubregistry/area_test.go#TestAreaOff, build the proc root with prockit.WriteEntry(t, root, \"200\", \"\", <cgroup>), where <cgroup> is the recording F23 asks for under key lym-hub-a54b0b42. Until the operator records it, the line falls under F23's choice 2. Unverified: that no import cycle bars hubregistry or areaengine tests from importing a new stdlib-only kit (none should, since the kit imports no repository package), and that the tier0 gate's file scans accept a go:embed directive in a kit."
---

### [BLOCKING] The fake /proc trees still answer hand-written cgroup lines

**Location:** `internal/areaengine/inside_test.go#cgroupOfPaneScope`, and `internal/hubregistry/area_test.go#TestAreaOff`'s `paneScope`

**Issue:** F20 is unchanged: the four area-scope constants and `cgroupOfV1Only` are hand-written, and `testdata/SOURCES.md` names them without any decision entry admitting them.
The F21 fix added one more hand-written line to `TestAreaOff`.
The deleted-scope form matters most here: the decision record's Constraints call the ` (deleted)` suffix "as recalled, not read or measured".
The operator's recording now confirms it (`... lym-area-lym-hub-0123abcd-pane-43.scope (deleted)`), so the tests can pin the measured form instead of a guess.
A recording now exists for every area-scope line except the `lym-hub-a54b0b42` line `TestAreaOff` needs.

### [BLOCKING] hubregistry writes a second /proc stand-in

**Location:** `internal/hubregistry/area_test.go#TestAreaOff`

**Issue:** The F21 row pins the right behaviour, since dropping `ScopeHoldsProcess` from `areaOff` fails it, but it does so by writing its own `/proc` tree.
PATTERN-test-stand-ins gives each outside boundary one stand-in, either shared through a kit or kept in the package that reaches the thing.
`areaengine` reaches `/proc` and already keeps that stand-in in `inside_test.go`, so `hubregistry` writing another one breaks the rule.
Now that two packages need the stand-in, it belongs in a kit.

## Focus answers

- Question 1 (hand-written answers in the fake /proc tree): yes, five in `internal/areaengine/inside_test.go` and one in `internal/hubregistry/area_test.go`; the decision record has no added entry, so none is admitted (F23).
- Question 2 (a `TestAreaOff` row that fails without the `ScopeHoldsProcess` call): the row exists and pins the call (F21 resolved), but its cgroup line is a hand-written constant of the kind question 1 rules out (F23), and its fake tree is written outside the one stand-in (F24).
- Question 3 (creelcli tiers): no defect. `cli_test.go` holds only tier1 tests (`TestHubDirectoryRecordsRepository` and `TestCreelCLI`), and `hubdirectory_test.go` holds only the tier0 `TestHubDirectory`, which calls no gitkit export. Of the gitkit exports in the package's test files, only `testmain_test.go`'s `gitkit.HermeticGitEnv` appears outside tier1 files.

The tier0 gate over `./internal/hubregistry ./internal/areaengine` passed: 100 passed, 0 failed, 2 skipped.
