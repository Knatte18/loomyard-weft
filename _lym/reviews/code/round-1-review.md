---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: tools/deploy/main.go:138
    summary: A landing that moves the checkout after go build has stamped lym with commit A but before it has compiled every file gets signed as a release of A, although the binary may hold B's sources; the old re-read of HEAD at signing refused this case, and the stamp check alone cannot catch it.
    fix: "In `run` (tools/deploy/main.go, package main), between the release gate's pass and the `writeRelease(source, ...)` call, read HEAD again with `gitOut(root, \"rev-parse\", \"HEAD\")`. When it differs from `source.commit`, sign nothing: print a line naming both commits, saying that the checkout moved while lym was built and tested, that no release is written, and that the deploy of the newer commit signs one; then return nil. HEAD only moves forward under landings, so an unchanged HEAD after the gate means the build, the gate and the plugin tar all saw commit A. The release only ever names the commit HEAD held throughout, so `readReleaseSource` stays valid wherever it is called. Update the `run` comment at main.go:70-71, the doc.go sentences added at doc.go:18-20 and the `signRelease` stamp-mismatch refusal at release.go:118-122 to match: with HEAD checked, a stamp naming another commit no longer means that HEAD moved, so that refusal must not name a HEAD move as its cause. If the check lives in a pure helper, add it as rows of `TestSignRelease`, one where HEAD moved and one where it did not, rather than as a new top-level test. Unverified: that every commit moving the prime's HEAD during a deploy comes from a landing whose own Land row deploys afterwards; a move by any other route leaves the installed lym without a newer release until the next deploy."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: tools/deploy/main.go:128
    summary: "The release gate runs `lym gate test` in `root` on whatever tree the checkout holds when it starts. After a landing moves HEAD to B, the gate tests B's sources and the deploy then signs commit A. The summary's claim that the gate tests a superset of A holds for history, not for A's code: a test that fails at A and passes at B does not stop A's release."
    fix: "Closed by the same HEAD re-read that F1 adds after the gate: a release is signed only when HEAD still names `source.commit`, which makes the tree the gate tested commit A. Then edit the third bullet of `## Design decisions` in _lym/landing/summary.md, which says the gate tests \"a superset\". Replace it with the rule the code now follows: when HEAD moved during the build or the gate, the deploy writes no release and exits 0, and the next landing's deploy releases the newer commit."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: tools/deploy/release.go:118
    summary: "The board entry's Expected says either that a deploy releases the commit it built, or that the Land row passes when a later landing's deploy covers its commit. The diff builds only the first. When HEAD moves between `pushedGate` and the build's stamp, the deploy still exits non-zero with `deploy again`. `internal/battenshed/land.go` `deploy` reruns a failed deploy only when origin lacked the tip (land.go:340-356), so the Land row halts Stuck: the halt the entry reports."
    fix: "Make the HEAD-moved case end the deploy with exit 0 and no release, by the route F1's fix names. Move the check ahead of the stamp check, or have `run` compare HEAD with `source.commit` before `writeRelease` reads the stamp. Then a stamp naming the newer commit, which only a move before the build gives, also ends with no release and success instead of the `deploy again` refusal. Keep a refusal only for a stamp mismatch while HEAD is unchanged, worded without a HEAD-move cause. Update the `signRelease` stamp paragraph in _lym/landing/summary.md (`## What changes`, third bullet) to say so."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: tools/deploy/releasesource_test.go:270
    summary: "`TestReadReleaseSource_KeepsTheReleaseReadBeforeALaterCommit` claims that a later commit changes no read release. That holds by construction, because `readReleaseSource` returns bytes already in memory and `signRelease` is handed `source.commit` and asserted to sign it. Nothing in the test reaches the ordering in `run`, so it would still pass if `run` went back to reading the release after the build and the gate. What it does check is that the commit's tracked plugin files are read from a git checkout into the tar."
    fix: "In tools/deploy/releasesource_test.go, rename the test and rewrite its doc comment so they state what it pins: that `readReleaseSource` tars the tracked plugin files of the marketplace's release plugin and records the given commit and plugin ref. For example, name it `TestReadReleaseSource_TarsTheReleasePluginsTrackedFiles`. Then drop the later commit (lines 309-310) and the `signRelease` and `Verify` calls (lines 312-332): they assert values the test itself passed in. Assert `source.commit`, `source.plugin` and the tar's single entry directly. Update the test's bullet under `## Tests` in _lym/landing/summary.md to match. Unverified: that the slimmed test still fails when `readReleaseSource` reads the wrong plugin source path."
---

### [BLOCKING] A tree that moves during `go build` is signed as the commit read before it

**Location:** `tools/deploy/main.go:138`, with `tools/deploy/release.go:118`

**Issue:** `run` now reads the commit in `pushedGate` (main.go:51), and `signRelease` compares that commit only with the installed lym's `vcs.revision` (release.go:118).
`go build` reads its VCS stamp while it loads packages, then compiles the files on disk.
A Finalize that lands on the prime's `main` in between moves both HEAD and the working tree.
The build then still stamps A while compiling some of B's files, and the deploy signs a release that names A.
`writeRelease` reads only `stamp.Revision` and ignores `stamp.Modified` (release.go:219-224).
Before the diff, `writeRelease` re-read HEAD at signing time, so a move during the build refused the release.
The diff removes the only check that caught this case, so a signed release can carry an unknown tree to every linked machine under the release key's authority.
The window spans the whole build, the same scale as the release-gate window that the board entry's incident fell into.

### [MEDIUM] The release gate tests the moved tree while the deploy signs the earlier commit

**Location:** `tools/deploy/main.go:128`

**Issue:** `releaseGate.Dir = root` (main.go:129) runs the hub's release key on whatever the checkout holds when the gate starts.
After a landing moves the checkout to B, the gate passes on B's tests and `writeRelease(source, …)` signs A (main.go:138).
`_lym/landing/summary.md` names this as a design decision and argues that the tree "tests a superset" of A.
That is true of history only: B can fix a test or code that fails at A.
Before the diff, the re-read at signing tied the gate's tree to the signed commit.

### [MEDIUM] The Land row still halts when HEAD moves before the build stamps lym

**Location:** `tools/deploy/release.go:118`

**Issue:** The amended entry's Expected asks that either a deploy releases the commit it built, or the Land row passes when a later landing's deploy covers its commit.
The diff narrows the window but keeps a refusal inside it.
A HEAD move between `pushedGate` and the build's stamp still exits non-zero with `way forward: deploy again`.
`landProducer.deploy` reruns a failed deploy only while origin lacks the tip (internal/battenshed/land.go:340-356), and otherwise returns `deploy failed: exit code …`, which `Call` stops on (land.go:272-273).
So this case still ends in the halt the board entry reports.
The summary acknowledges the window (summary.md:16-17).
The Expected's second branch, which would let such a row pass, is not built.

### [LOW] The new test passes by construction and does not pin the fix

**Location:** `tools/deploy/releasesource_test.go:270`

**Issue:** The test reads the release, commits a change, and then asserts that the in-memory `source` still holds what was read.
Bytes already in memory cannot change, and `signRelease` is handed `source.commit` and asserted to sign it.
The fix lives in `run`'s ordering, and the test never reaches `run`, so it would pass with the bug back in place.
Its name and doc comment claim more than it checks.
What it does check is that a checkout's tracked plugin files are read into the tar.
That is coverage of its own, and the summary names it as the reason for the new top-level test.

## Rejected

- Two landings' deploys running over each other (focus item 3) is not a gap.
  `landProducer.Call` holds the hub's `LandLock` from land.go:204 through the deploy at land.go:265.
  `LandLock` is one path per hub (`internal/shedrun/paths.go:630`, wired at `internal/battencli/land.go:58,165`).
  So two Land rows' deploys run one at a time.
  A hand-run `tools/deploy` is not a landing's deploy.
- `readReleaseSource`'s precondition that HEAD is `commit` can break when HEAD moves during `syncPlugins` or `readHubFarms`.
  That alone causes no wrong release: the build then stamps the newer commit, and the stamp check refuses.
  The halt this leaves is part of F3.
- The `Root-Cause:` trailer of 105e0773 names the defect the diff removes, the read after the build and the gate, so it raises nothing.
  The accounts of 3ceb9adf and 5ea07dd3 match their diffs.
  The `LymStampedWithAnotherCommit` row changes the text it expects, not how strict it is, so no check was loosened.
- docs/gate-farm.md:329-334 and docs/overview.md say nothing about which commit is signed or when it is read, and they stay true.
- The merge danger `two-way`/`deploy` stands: the diff changes no release manifest or record format and no config meaning, deletes no data and pushes nothing new.
