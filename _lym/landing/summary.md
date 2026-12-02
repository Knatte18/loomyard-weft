# Keep landed runs' records in archive tags; add lym report landed

A later study of landed tasks can read a run's decision record, review rounds, Describe text and drift records from its `archive/<slug>/<sha12>` tag.
The parent-review asks, the landing fixer reports and the landing fix review reports lived only under `.lym` and were lost with the worktree.
This change keeps them, writes one index row per landed run, adds `lym report landed` to list and extract them, and states that archive tags are kept forever.

## What changes

- **Kept directory.**
  `lymdirs.KeptDirName` names `_lym/kept`, outside the reviews root, so the report verbs' review-segment walk never reads it.
  It joins the loom status commit's pathspec and `loomengine.PathsOutsideRunRecords`, so every transition commits it and a write there never counts as a dirty path.
  Every file in it is written through `internal/state`.
  `seedWeftArtifactExcludes` adds a `**/_lym/kept/**/.tmp-*` line to the records repository's `.git/info/exclude`, so a commit that races an atomic write never stages a temp file.
  The line is an exclude entry because `PATTERN-fabric-boundary` allows no tracked `.gitignore` on the records side.
- **Parent asks.**
  Every locked update of the live parent-review ask record in `internal/burlerengine` also writes a whole-file copy of the record and a copy of each done ask's report into `kept/asks`, reports first.
  A read or write that finds no live record but a tracked copy seeds the live record and the live reports from it under the record's lock.
  After an adopt or takeover, ask numbers continue past the copy's latest ask and a done ask's report reads.
- **Landing fixer reports.**
  The landing fixer's gate check copies the report each turn left in scratch into `kept/landing-fixer`, whatever its verdict.
  A fix review session's report is copied there when the session ends.
  `shedrun.KeepLandingReport` names a copy `<row>-e<entry>-<kind>-<seq>` with `seq` the next free number, so a copy never replaces another.
- **Landing record and index row.**
  Finalize writes a landing record (kept tip, landing commit) through `internal/landingshed`, and an index row before `pushRecords`, so its own records push carries both.
  The row holds the slug, board handle and title, recipe, parent branch, landing commit and time or the reason it has none, the pull request URL, the drift verdict and the kept-record paths.
  The types, writers and the one reader live in `internal/shedrun`, read tolerantly of unknown keys.
  A resumed Finalize rewrites a byte-identical row.
- **`lym report landed`.**
  With no argument it lists every archived run: slug, tag, tip time, landing time and commit or the row's reason, and the kept records held.
  `--slug` prints that slug's runs with their full index rows.
  `--slug <slug> --extract <dir>` writes the first run, or the run `--tag` names, into `<dir>` at `_lym/`-relative paths (decision record, plan, reviews, landing, drift and kept).
  A tag without an index row is listed as not landed unless its history holds a Finalize entry with outcome Done, in which case its line is derived from the tag's tree and marked as derived.
- **Archive tags are kept.**
  `PATTERN-pair-remote` states that no code deletes an `archive/<slug>/*` tag; `PATTERN-run-records` lists the new tracked records.
- **`pullrequest.API.Merge`** now returns the merge commit SHA GitHub reports, recorded by `Finalize.mergeOnGitHub`.

## Design decisions

- The index row is one file inside each archive tag, not a row in a shared hub file, so no landing writes a file every other landing would also write.
- The landing commit is found from the kept tip, never the parent's head, because the head moves as other runs land.
  The kept tip is written before each merge-in of the parent, except when it is already held and the task's tip is an ancestor of the parent's head (a fast-forward), or is still the commit the last merge-in left.
  `internal/fabricengine`, beside `Fabric.HoldsWork`, finds the oldest first-parent commit that has the kept tip as ancestor, then falls back to the oldest first-parent commit holding the task's work for a squash.
  A task with no net code change, or no qualifying commit, gets a row with no landing commit and time that says which applies.
- A record's landing commit is read back only when it is an ancestor of the parent's head, so a parent reset past a discarded local merge replaces it.
- Extraction writes regular files only, lists symlink and submodule entries as skipped, and writes into a new sibling directory renamed onto `<dir>`.
  It refuses a non-empty `<dir>`, a symlink or non-directory `<dir>`, the working directory or one holding it, a `--tag` outside the slug, and an existing sibling.
  Each refusal names its way forward.
  It reads local tags only and never fetches or writes a ref.
- Landing fixer copies are skipped for a turn that never reaches the gate check (timeout, kill).

## To check by hand

- `internal/gateslot.TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld` failed once in an integration run and passed on a rerun.
  The diff does not touch `internal/gateslot`, so the failure is unrelated to this change.
- When the parent push is refused as protected after Finalize answered Done, the index row may name the discarded local merge; no later step corrects it.
- No test enforces the retention rule: grep the diff for a deletion of an `archive/` tag.
- Run `lym report landed` and `lym report landed --slug <slug> --extract <new dir>` against a real records repository with older archive tags.

## Merge danger

**Door:** one-way
**Blast radius:** landing
