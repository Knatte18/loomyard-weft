---
verdict: APPROVED
findings:
  - id: F1
    carries: F4
    severity: MEDIUM
    class: design
    location: internal/fabriccore/cleanup.go#CleanupEntries
    summary: "The arbiter's F4 ruling is not built. An origin-only weft branch whose slug has a local set-aside tag on a commit carrying the review mark is still listed, and --apply archives and deletes the reviewed author's branch on origin. readUnderLock in internal/fabricengine/cleanup.go returns from its OriginTip block before recordsBranchIsReview is reached. pattern/PATTERN-pair-remote.md's review-pair section is unchanged and still says no verb archives or deletes a branch on origin for such a pair."
    fix: "Build the ruling, quoted: \"Keep the author's branch. A weft branch only origin holds, whose slug has a local set-aside tag on a commit whose origin record carries the review mark, is listed as skipped with a reason saying a review pair stood here over that name and the branch is its author's, and is never archived or deleted on origin. A set-aside tag whose commit lacks the mark, as a replay makes, keeps nothing, and a tag or record that cannot be read keeps the branch. Cover the kept branch and the unmarked tag with a test, and state the rule in the review-pair section of pattern/PATTERN-pair-remote.md and the cleanup texts. Accept two gaps and name them in that section: a pair made by hand on another machine with no board entry, and a review pair whose slug differs from the slug its branch name gives.\" (1) In internal/fabriccore/cleanup.go add a field to CleanupBranchFacts, such as ReviewAuthor bool, documented as: only origin holds the branch, and a local set-aside tag of its slug sits on a commit whose origin record carries the review mark. In CleanupEntries add a case after `case branch.RunHere:` that, for ReviewAuthor, sets entry.Skipped and entry.SkippedReason to text such as \"kept: a review pair stood here over this name, so the branch on origin is its author's\". cleanupRun.candidates already passes over a Skipped entry. (2) In internal/fabricengine/cleanuporiginonly.go readOriginOnly, for each origin-only branch list the local tags with reader.repo(root).ForEachRef(\"refs/tags/\" + setAsideTagPrefix + slug + \"/\"), the same call snapshotuncommitted.go makes. For each tag read fabriclayout.OriginRecordRel() at the tag's commit with blobAt(repo, sha, fabriclayout.OriginRecordRel()), unmarshal it into fabriclayout.Origin, and set ReviewAuthor when any has Review true. A tag with no record or with Review false keeps nothing. A failed ForEachRef, blobAt or unmarshal returns an error, so readOriginOnly keeps every origin-only branch and names the cause in origin_only_skipped_reason. Do the same read in readUnderLock's OriginTip block in internal/fabricengine/cleanup.go and set orphan.Live when it finds the mark, or orphan.ArchiveError when the read fails. (3) Extend CleanupRemoteSweepsAWeftBranchOnlyOriginHolds in internal/fabriccli/cleanupremove_integration_test.go with two branches pushed to origin alone: one whose slug has a local set-aside tag on a records commit whose origin record carries \"review\": true, which must be a skipped entry with the reason and still on origin after --apply; and one whose slug has a set-aside tag on a commit with no review mark, which must be swept like left-on-origin. Unverified: the fixture's records commit layout for writing an origin record at a tagged commit; read how internal/fabricengine's review-pair tests seed one. (4) In pattern/PATTERN-pair-remote.md's \"A review pair is never pushed\" section, add a bullet: a `lym fabric cleanup --remote` sweep lists an origin-only branch whose slug has a local set-aside tag on a commit with the review mark as skipped and never archives or deletes it, and name the two accepted gaps from the ruling. Add one sentence with the same rule to the cleanup help Long in internal/fabriccli/fabric.go (cmd/lym/clitree_test.go caps that Long at 2000 bytes), to internal/fabriccli/doc.go, and to the Cleanup bullet in pattern/PATTERN-fabric-boundary.md."
  - id: F2
    carries: F1
    severity: LOW
    class: design
    location: internal/fabricengine/cleanuporiginonly.go#runNeed
    summary: "Under a branch prefix with no \"/\", an origin-only branch made by another machine for a run that stands or that another machine owns is still listed and deleted when the name, its prefix stripped or not, also happens to be an entry's slug. runNeed runs the suffix rule only when origin's ledger lacks the slug, and the integration test pins `done-adopted-weft` as swept although `adopted` stands."
    fix: "In runNeed, drop the `if !held` guard around the suffix loop, and skip only the entry equal to slug inside it (`if run == slug || !strings.HasSuffix(warpBranch, run) { continue }`), so a held name still yields to another entry's standing or elsewhere-owned run its name ends in. In CleanupRemoteSweepsAWeftBranchOnlyOriginHolds (internal/fabriccli/cleanupremove_integration_test.go), move fabriclayout.RecordsBranchName(\"done-adopted\") from `swept` to `unlisted` and reword the comment above `swept`. Update the texts that say the rule covers a name of no entry: the runNeed and Cleanup comments, internal/fabriccli/doc.go, and the Cleanup bullet in pattern/PATTERN-fabric-boundary.md. In that bullet also repair the broken sentence pair \"It also leaves out the branch of a slug that origin's run ledger holds and the local one lacks, / So is a branch of a slug ...\": end the first line with a period and open the next with \"It also leaves out a branch whose name, its records suffix removed, ends in the slug of a run that stands or that another machine owns\". Unverified: that the test still fails with the guard put back; the moved done-adopted row is what pins it."
prior:
  - id: F1
    status: open
    answer: "The slug cut fixes the reported case, a name no ledger entry holds. The fixer narrowed the suffix rule to entryless slugs; a name that collides with an entry's slug, under a prefix with no \"/\", still loses to that entry and the standing run's branch is deleted, which the test now pins for done-adopted. Carried at LOW as F2, since the collision is rare and the child pushes the archive tag first."
  - id: F2
    status: resolved
    answer: readCleanupRuns returns an error when origin's board tip holds no ledger file, and the integration test's first --apply asserts the reason and that every branch stays.
  - id: F3
    status: resolved
    answer: RunHere gives a skipped entry with a reason, candidates() passes over Skipped, and the help, doc, pattern bullet and verbresults comments name it.
  - id: F4
    status: open
    answer: Carried as F1. The ruling is not built.
  - id: F5
    status: resolved
    answer: describeOrphan sets only RemotePending on a hand-over, and the core row expects no ArchiveTag.
  - id: F6
    status: resolved
  - id: F7
    status: resolved
    answer: The no-board-file --apply step fails if the empty-ledger guard is removed, since the branches would then be listed and deleted.
  - id: F8
    status: resolved
    answer: readUnderLock re-reads origin's tips and runs through runNeedsNow and marks the orphan Live or records the read failure.
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
---

### [MEDIUM] The arbiter's review-pair ruling is not built

**Location:** `internal/fabriccore/cleanup.go#CleanupEntries`. The fix also touches `internal/fabricengine/cleanuporiginonly.go`, `internal/fabricengine/cleanup.go`, `internal/fabriccli/cleanupremove_integration_test.go`, the cleanup texts and `pattern/PATTERN-pair-remote.md`.

**Issue:** The ruling on round 1's F4 keeps the author's branch whenever the slug has a local set-aside tag on a commit carrying the review mark.
No commit in the range acts on it.
`readUnderLock` in `internal/fabricengine/cleanup.go` returns from its `branch.OriginTip != ""` block before `recordsBranchIsReview` is called, and `readOriginOnly` reads no set-aside tag.
So after a review pair's records branch is swept locally under its set-aside tag, the next `cleanup --apply --remote` lists the author's `<branch>-weft` on origin and the detached child archives and deletes it, unless the board shows a run for that slug.
This contradicts the review-pair section of `pattern/PATTERN-pair-remote.md`, which the diff leaves unchanged: no verb archives or deletes a branch on origin for such a pair.
The ruling's test, its pattern text and its two named gaps are missing too.

### [LOW] A name that matches an entry's slug still yields a standing run's branch under a prefix with no slash

**Location:** `internal/fabricengine/cleanuporiginonly.go#runNeed`

**Issue:** `runNeed` checks other entries' slugs as suffixes only when `runs.origin` lacks the branch's own slug.
Take a machine whose prefix is `done-`, with a run `adopted` that stands or is owned elsewhere.
Its branch `done-adopted-weft`, read here with the empty prefix, gets the slug `done-adopted`.
When the board also holds an ended entry `done-adopted`, the branch is listed and swept.
`CleanupRemoteSweepsAWeftBranchOnlyOriginHolds` pins this as intended.
The Cleanup bullet in `pattern/PATTERN-fabric-boundary.md` says the sweep leaves out the branch of a run another machine owns, and that holds only without such a collision.
The same bullet carries a broken sentence pair: a line ending in a comma, then a line opening "So is a branch …", which reads as no sentence.
Low severity, since the collision needs both a slash-free prefix and a matching entry, and the child pushes the archive tag before it deletes.

## Rejected

- Focus 1, prefix ending in `/` and empty prefix: `OriginOnlyBranches` cuts the slug after its last `/`, so another machine's `team/x-weft` reads as `x`. That name is held or owned, or else falls to the suffix rule. No defect beyond F2.
- Focus 2: each failed read returns an error from `readOriginOnly`, which keeps every origin-only branch and fills `origin_only_skipped_reason`: no owner reader, a ledger missing at origin's board tip, an unreadable board branch, a failed fetch, an undecodable ledger, an unreadable local ledger and a failed owner lookup. The integration step with no board file fails if the empty-ledger guard is removed. A missing test for each other single failure is no finding under the rubric.
- Focus 3: the re-read under the teardown lock (`runNeedsNow`) re-lists origin's tips and both ledgers. A claim made after it but before the detached child deletes is the window round 1's F8 accepted, and the child leases on the listed tip and pushes the archive tag first.
- Focus 5: branches marked `RunStands` get no entry and no reason: another machine's run, a slug the local board lacks, and a suffix match. Leaving out another machine's run is what the goal asks. The local-board-lacks case repeats the issue's silent omission. It is a new finding below BLOCKING in an incremental round, so it is not raised. Skipped entries stay out of `candidates()`.
- Focus 6: `archive_tag` is empty while `remote_pending` is set, the summary says a moved branch's reason reaches only the log, and the help, flag, doc and pattern texts match the hand-over. No mismatch found.
