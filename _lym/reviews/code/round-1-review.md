---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: tools/retro/retro.sh:30
    summary: "retro.sh reads an archive tag's usage, shed and review records at the tree's root, so it finds none for a tag anchored in a subdirectory and reports nothing missing"
    fix: "In tools/retro/retro.sh, replace the three constants at lines 29-32 with paths relative to the records directory (usage, shed, reviews). In the else branch that starts at line 102, first set the tag's records directory from its tree: `lym_dir=$(git -C \"$records\" ls-tree -r -d --name-only \"$tag\" | awk -F/ '$NF == \"_lym\" && (!depth || NF < depth) { depth = NF; dir = $0 } END { print (dir == \"\" ? \"_lym\" : dir) }')`. Then use `$lym_dir/usage` at line 103, `$lym_dir/shed/$slug/status.json` at line 107 and `$lym_dir/reviews` at line 116. Do not read .lym-anchor in the script: PATTERN-cwd-resolution leaves reading the marker from git to fabricengine. Say in the header comment that a tag's records are read under the shallowest _lym directory of its tree. Cover it inside the existing TestRetroScript_WritesTheFiguresOfEachRun in tools/retro/retro_integration_test.go, with no new test function or subtest: let buildRecords take the anchor its _lym paths are written under, build a second records repository anchored at backend, run the script over it into a second output directory with RECORDS set to it, and compare its usage, rows, facts and keys files with the same want tables. The awk command was run on one real tag of a hub anchored in dotnet and one of a root-anchored hub, and printed dotnet/_lym and _lym. Unverified: that the extended test fails when the script reads at the root again."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/anchoredrecords.go:47
    summary: "A revision that records no anchor is read under the hub's current anchor even when its tree holds _lym at the root, so a root-anchored hub that moves into a subdirectory loses its older unmarked runs, which were read before this change"
    fix: "In repoPath of internal/fabricengine/anchoredrecords.go, when the marker is absent or blank and r.hubAnchor is not \".\", settle the anchor from the tree in process: call r.repo.SubdirsAtRevision(rev, filepath.ToSlash(r.hubAnchor)), and when the result lacks lymdirs.LymDirName, call r.repo.SubdirsAtRevision(rev, \"\") and use \".\" when that result holds it; otherwise keep r.hubAnchor. Return an error of either call. Both reads go through go-git, so they start no git process, and a hub anchored at its root does neither. Import internal/lymdirs, which other files of the package already import. Update the texts that state the fallback: the AnchoredRecords type comment, the anchor paragraph of internal/reportengine/doc.go, and the header comment of tools/tokencount/main.go for the default case; with -weft that tool passes \".\" and keeps reading an unmarked tree at its root. No new test is needed."
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/reportengine/landed_test.go:221
    summary: "Comments still call the record paths tree-relative where the diff redefined the same paths as anchor-relative"
    fix: "Replace \"tree-relative\" with \"anchor-relative\" in the comments at internal/reportengine/landed_test.go:221, internal/reportengine/fake_test.go:418, 497 and 628, internal/reportengine/fixers_test.go:19, internal/reportengine/cost_test.go:29, tools/tokencount/count_test.go:487 and internal/battencli/readoptstop.go:40."
---

The three reports read the runs of a hub anchored in a subdirectory, and each is tested over one.
The anchor is joined once on every path I followed.
One reader of archive tags, the retro script, still has the original mistake.
No finding is BLOCKING.

### [MEDIUM] The retro script still reads archive tags at the tree's root

**Location:** `tools/retro/retro.sh:30`

**Issue:** The board entry says "Check every other reader of an archive tag's tree for the same mistake, and fix those that have it."
The script sets `USAGE_DIR=_lym/usage`, `SHED_DIR=_lym/shed` and `REVIEWS_DIR=_lym/reviews`,
and passes them unprefixed to `git ls-tree` and `git show` at the tag (lines 103, 107 and 116).
For a tag that holds `dotnet/_lym/...`, all three reads come back empty.
`missing.jsonl` gets no "archive tag" line, since the tag exists, so the empty tables look like a run with no records.
`RECORDS` lets the script read any records repository.
The change description says the remaining readers already joined the anchor, which this script contradicts.

### [LOW] A revision with no recorded anchor ignores where its own tree holds the records

**Location:** `internal/fabricengine/anchoredrecords.go:47`

**Issue:** `repoPath` falls back to the hub's anchor when the marker is absent or blank.
`treeAnchor`, which `SlugRecordsTags` uses for the same archive tags, looks at the tree first.
Take a hub anchored at its root that later moves to `backend`:
an archive tag from before the marker existed holds `_lym` at its root, but the reader asks for `backend/_lym/...`,
so the run is listed as "the tag holds no seed".
Before this change that tag was read.
Unmarked tags are real: 463 of the 2685 archive tags in this hub's records repository have no `.lym-anchor`.
This hub is anchored at its root, so it loses nothing unless its anchor moves.

### [NIT] Comments still say tree-relative

**Location:** `internal/reportengine/landed_test.go:221`

**Issue:** The diff changed the `TreeReader`, `TreeRunRels` and `ArchiveTrees` comments to anchor-relative.
The comments on the fakes and test helpers for those same paths, and on `childStatusRel`, still say tree-relative.

## Focus answers

- `Log`: with an empty prefix the commits carry no `Paths`, and `readCheckpoints` and `walkTagHistory` read only messages, times and SHAs.
  With a prefix, `batten.go` and `timingwaits.go` get paths joined once and stripped once.
- Anchor per revision: correct where markers are recorded.
  F2 is the one difference from `treeAnchor`, and the batten case across a move is under Rejected.
- Other readers: `gatecli`, `landed --extract` and `tokencount` join the anchor once.
  `SlugRecordsTags`, `RecordsBranchFile` and `OriginRunStatus` resolve it themselves.
  `retro.sh` does not, which is F1.
  `KeptRecords`, `Finding.File` and the extract's destinations stay anchor-relative and are never joined to an anchor on disk.
- Tests: convergence, timing, cost and landed each assert the one landed run over a hub anchored in `backend`.
  A root-anchored hub is still read end to end by the retro test, through `Compute`.
- `tokencount` with `-weft`: a tag with no marker is read at its root, as the header comment says.
- Study: the status and outcome match the diff, and the second fault is named as still open.

## Rejected

- A run that ended before the prime's anchor moved loses its batten snapshots (lens code-correctness, F2):
  the entry asks for hubs anchored in a subdirectory, not for a history that crosses a move, and `Log`'s comment states the limit.
- The default `tokencount` run takes the prime as the hub when the working directory is a subdirectory anchor (lens code-correctness, F3):
  true, but `resolveHub` predates the diff and this is no tree read.
  The tool also looks for sessions at `<hub>/<slug>`, while the C# hub's transcripts lie under `<hub>/<slug>/dotnet`,
  so counting such a hub needs a change of its own.
- `readSlugFixers` passes the calling worktree's anchor where the constructor asks for the prime's (handler):
  it matters only for an unmarked revision while the two anchors differ.
- `TestRunReadsArchivedShedStatus` asserts no successful read of a root-anchored tag (handler):
  that case neither broke before nor is critical, so the test-economy rule admits no finding.
