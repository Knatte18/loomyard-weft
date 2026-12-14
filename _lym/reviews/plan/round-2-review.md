---
verdict: BLOCKING
findings:
  - id: F15
    severity: BLOCKING
    class: design
    location: _lym/plan/08-release-install.md:43
    summary: "No card compares the fetched lym, lymfarm or plugin tar with the digests in the signed manifest, so the farm can have arbitrary bytes executed by the probe and installed, against D1 and D6."
    fix: "In card 8's Install bullet, after the install verdict and before any step, require: the lym and lymfarm parts hash (FileSHA256) to the manifest's values, the lym check being made on the copy beside Machine.LymBinary before it is probed, and the plugin tar, extracted into a lymtemp directory, has the manifest's tree hash (TreeHash over DiskTree), whether or not the plugin is installed, since step 4 stores that tar. A mismatch returns a plain error, not a ProbeError, records nothing, runs no probe and writes no installed file. In card 4, state that ExtractPluginTar, which now reads unverified bytes, refuses an entry that is not a regular file, directory or symlink and writes only through an os.Root on dir, so no entry name and no earlier symlink entry reaches outside it. Add TestInstall rows: each of the three parts differing from the manifest leaves the probe uncalled and every installed file's inode unchanged; a tar with an entry leaving the directory writes nothing outside it."
  - id: F16
    severity: BLOCKING
    class: design
    location: _lym/plan/08-release-install.md:52
    summary: "The probe runs the not-yet-accepted lym from the listener's hub cwd, where the root pre-run seeds and commits that binary's stencils and specs to the hub's board, even when the probe then fails, against D6."
    fix: "In card 6, state that newProbeCmd sets clihelp.SkipStencilSeedAnnotation to clihelp.AnnotationEnabled in its Annotations, so the root pre-run's seed pass (cmd/lym/stencilseed.go) returns before it resolves a hub, and replace the sentence claiming the route only reads its embedded source and writes a temporary directory with one that rests on that annotation. In card 8's RunProbe bullet, say that the probe carries the annotation, so probing a binary changes no board file."
  - id: F17
    severity: BLOCKING
    class: consistency
    location: _lym/plan/09-listener-release.md:94
    summary: "Card 9 has a farmlisten tier0 test fill the probe seam with a fake, a stand-in for lymrelease.RunProbe and lym quarry probe that PATTERN-test-stand-ins and PATTERN-test-speed forbid: another module is never faked to lower a tier."
    fix: "In card 9, move the rows that reach the probe (the verified install, the failed probe and the reconnect after it) into a new tier1 test, TestAProbedReleaseIsInstalled, in its own test file, with Machine.Probe calling lymrelease.RunProbe. The install row sends the binary lymbin.Build(t) returns as the lym part and takes the manifest's commit from that binary's own quarry probe envelope (lymbin.Run from t.TempDir()). The failed-probe rows send bytes that are no executable, so the real RunProbe fails to start them. The rows that never reach the probe stay tier0 with Probe nil. Add the new test to the Create list and internal/lymrelease#RunProbe to Uses (both checked with validate-plan --overlay, no new blocking finding), and correct card 9's tier0 estimate here and in the overview's budget line. F16 is needed first, or the probe run from the package directory seeds the hub. Unverified: that the moved rows fail once the code they cover is broken."
  - id: F18
    severity: BLOCKING
    class: design
    location: _lym/plan/11-static-lym-build.md:29
    summary: "Card 11 relies on its commit body reaching the change description, but the Describe session reads the decision record, board entry, diff, run records and regression check, and no commit message, so the ruled command and image are lost."
    fix: "In card 11, delete the sentence about the commit message body and put the image and command into the diff instead: the doc comment of TestBuildCommand_ProductionLymLinksStatically says the test checks the build flags only, that the static lym's parse on an older userland is checked by hand, and gives the image buildpack-deps:bullseye-scm and the docker command now in the card. The Describe session reads that diff beside the decision record entry that asks for the command and image. Unverified: that the session copies them, since it is an agent's text."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
    answer: "Settled by the added entry 'D2's container check runs off the run'. Card 11 prescribes no step Neve cannot run; the broken route to the change description is the separate finding F18."
  - id: F4
    status: resolved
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
---

# Plan round 2 review

All prior findings are resolved.
Four new BLOCKING findings remain.

### [BLOCKING] Fetched parts are installed without being checked against the manifest

**Location:** `_lym/plan/08-release-install.md:43`
**Issue:** `Decide` verifies the manifest's signature and nothing else.
`Install` step 1 copies the fetched `lym` and runs it, and its one check is the commit that binary prints about itself.
Steps 2 to 4 mirror the tar, rename `lymfarm` and store the release with no digest comparison.
Card 9 checks chunk part names and offsets only, and its claim that only a signed release can change the machine does not hold.
`TestInstall` and `TestAnOfferedReleaseIsInstalled` plan no row with a tampered part.
D1 rests the whole route on the signature over the hashes, so that the farm carries the release without being trusted.

### [BLOCKING] Probing a new lym writes its stencils to the hub's board

**Location:** `_lym/plan/08-release-install.md:52`
**Issue:** `RunProbe` sets no working directory, and the listener's is the hub's anchor worktree (`internal/gatecli/pair.go:570`).
`cmd/lym/main.go:282` calls `seedStencils` for every verb, and `cmd/lym/stencilseed.go:51` returns early only for an annotated command.
Card 6 gives the probe verb no annotation.
The production-stamped new binary therefore commits its stencils and specs to the board and starts the pusher before its own verdict is known.
A receiver whose probe fails keeps its old `lym` with the refused build's stencils, against D6's list of what an install leaves as it is.

### [BLOCKING] The listener test fakes another module's probe

**Location:** `_lym/plan/09-listener-release.md:94`
**Issue:** `Machine.Probe` is filled in production by `lymrelease.RunProbe`, so a fake in a `farmlisten` test simulates `lymrelease` and the `quarry probe` verb.
`PATTERN-test-stand-ins` requires driving the real module, and `PATTERN-test-speed` says the test then takes the tier the real module needs.
As planned, no test runs `RunProbe` against the envelope `lym quarry probe` prints.

### [BLOCKING] The command and image cannot reach the change description from a commit body

**Location:** `_lym/plan/11-static-lym-build.md:29`
**Issue:** `contracts/stencils/landing/landing-template-describe.md` lists the sources the Describe session reads and says to read only those.
Commit messages are not among them.
The run record is Webster's summary, which its Master builds from batch reports and digests.
The added decision entry asks for the change description to name the command and image, and the card's one route to that is this claim.

## Focus verdicts

- **Card 9 refusal:** the cause stops a new lease.
  `hub.newRelay` is the one way a lease reaches the farm, `DownReason` covers status, the throttle bar and the SSH-forward error,
  and the planned rows assert the refused lease.
- **Cause lifetime:** the seeding rule holds across reconnect, restart and offer.
  A pin replaced by `trust` clears the cause at the next offer or connection.
- **Concurrent installs:** the serial floor, refused record and already-held check hold under the lock through the second `Decide`.
  Step skips and a part-way release write are defined.
- **Release transfer:** not a defect.
  A static `lym` built from this tree is 94,610,832 bytes and `lymfarm` 12,311,083.
  A 32 KiB chunk fits a frame after base64, and the 10-minute bound needs under 200 KB/s.
- **Card 11:** every step left in the card can be carried out here; F18 is its remaining defect.
- **Rules and statements:** `internal/lymrelease` gets a `tmuxkit.Main` `TestMain`, and the named docs are on lists that allow the edit.

## Rejected

These were not raised as findings, since each is outside this incremental round's changed hunks or below `BLOCKING`.
The first one deserves the parent's attention.

- **Claude Code's marker files and the tree hash:** `DiskTree` (card 2) hashes everything in the plugin's cache version directory.
  Claude Code writes `.in_use/<pid>` files into such directories on this machine, seen under `scribe` 1.1.0 and `mill` 2.0.0.
  `ly` 1.0.0 holds none now, so whether it gets them is unverified.
  If it does, the machine holds no verified release while a session has the plugin loaded, and each offer mirrors the plugin again.
  Skipping those entries departs from D1's wording, so that choice is the parent's.
- **Lease during an install:** `newRelay` admits a lease while a fetch or install is under way.
  A call whose tree ends before the drain starts runs on the farm, though D7 says that call runs locally.
- **Offer on a new connection during an install:** it is dropped.
  If the running probe then fails, the new connection was seeded before the refusal was recorded and carries no down cause.
