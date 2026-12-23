---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/retro/retro-20261223-153109/report.md:9
    summary: The report's outcome says proposal 1 is acted on but gives no landing commit or slug, which the index's definition of the field requires.
    fix: "In docs/research/retro/retro-20261223-153109/report.md, add the slug after the acted-on item of `outcome`, so it reads \"open; proposal 1 is acted on (`retro-reads-every-account`), as `retro.sh` now reads every account's transcripts and fails when it finds none;\". Make the same insertion in the entry's Outcome line at docs/research/README.md:489 so the two agree. Change nothing else in the report."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: tools/retro/retro.sh:39
    summary: The task fixes a defect, transcripts missed with exit 0, but no commit of the range carries a Root-Cause trailer.
    fix: "Put a `Root-Cause:` trailer on the new commit that carries this round's other fixes, never by amending. It names the defect the diff removes: retro.sh searched the single transcript root ~/.claude/projects and never checked that it had found a transcript, so sessions under a numbered account were missed and the script exited 0."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: tools/retro/figures.jq:28
    summary: The Runs table's cost sums usage records only, so a main session with no usage record is left out with no unpriced mark, against the header's rule for a null cost.
    fix: "In tools/retro/figures.jq line 28, hand total_cost one null per main session of the run that has no usage record: `([$usage[] | select(.slug == $s) | .cost] + [$main[] | select(.slug == $s and (.session as $id | any($usage[]; .session == $id) | not)) | null] | total_cost)`. In tools/retro/retro.sh line 20, say that cost is also null for a session with no usage record or whose record holds no price. The expected Runs row of the existing test stays `$2.3 + unpriced`; add no test."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/retro/retro-template-task.md:34
    summary: The stencil does not say that one session can lie under two accounts, so the agent can open an older, shorter copy than the one figures.md numbers its turns by.
    fix: "In contracts/stencils/retro/retro-template-task.md, after the sentence that ends \"a fork's lies under `<session>/subagents/`.\", add on its own line: \"When several accounts hold a copy of one transcript, read the most recently written, which is the one `figures.md` counts.\""
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: tools/retro/retro.sh:102
    summary: Commit 5edcdbc6b rewrites the usage-record read into one xargs git show and one jq, which no point of the board entry asks for.
    fix: "In tools/retro/retro.sh lines 102 to 105, restore the per-record loop of the review base (`while read -r path; do git -C \"$records\" show \"$tag:$path\" | jq ...; done >> \"$out/usage.jsonl\"`), keeping `cost: .cost_usd`, and drop the sentence on one `git show` from _lym/landing/summary.md. Unverified: whether the package's test cost baseline forced the rewrite, since neither the commit nor the description says so. If the gate fails on that cost with the loop restored, keep the rewrite and state that reason with the gate's figure in _lym/landing/summary.md."
---

# Round 1 review: the retro script reads every account

The change does what the board entry asks.
F1 blocks only because every breach of a listed constraint does; it is a one-line edit.

I ran the script over `tent-out-1-exits` and `merge-in-landing-old-commit`: it found 21 main sessions and 16 forks and exited 0.
Over an unknown run it exited 1 and named the three roots.
`lym gate test --tier 1 ./tools/retro` passed, one test run and none skipped.

### [BLOCKING] The study's outcome names no commit or slug

**Location:** docs/research/retro/retro-20261223-153109/report.md:9

**Issue:** `docs/research/README.md` defines `outcome` as "what was done because of the study, each item with its landing commit or slug", and `PATTERN-research-preamble` says "The index defines each field."
The new outcome names neither for proposal 1.
Some older outcomes have the same gap; the diff writes this one.

### [MEDIUM] No commit names the root cause

**Location:** tools/retro/retro.sh:39

**Issue:** The board entry describes a fault and asks for its removal, and the answer key is a decision record alone.
The rubric then requires a `Root-Cause:` trailer in the range.
Neither `658db8da8` nor `5edcdbc6b` has one.
The entry's `enhancement` label does not change what it asks for.

### [LOW] A session with no usage record vanishes from the run's cost

**Location:** tools/retro/figures.jq:28

**Issue:** `figures.jq` says a null cost is shown as unpriced.
The Runs cell sums `$usage` alone, so a main session with a transcript but no usage record leaves a plain `$x` that reads as complete.
Session `9e99173a` of `tent-out-1-exits` is such a session; its run shows `unpriced` only because its other records lack prices too.
I ran the fix's expression on both real runs: it adds one null for that session and none for the run whose records are complete.

### [LOW] The stencil does not say which copy of a transcript to read

**Location:** contracts/stencils/retro/retro-template-task.md:34

**Issue:** `CarryTranscript` copies a resumed session to another account and leaves the source in place.
The script counts the newest copy, but the stencil says only that a run's sessions can be split over accounts.
An agent that opens the older copy may not find the turn `figures.md` names.

### [LOW] The usage-record rewrite is unrequested

**Location:** tools/retro/retro.sh:102

**Issue:** Leaving unpriced sessions out needs only `cost: .cost_usd`.
The commit gives the process count as its reason and names no requirement behind it.
The rewrite reads the same records in the same order, so the finding is about scope, not correctness.

## Focus questions settled

- **Roots:** registered accounts always sit at `~/.claude-account<n>`, so the glob covers every account the hub lists.
  A session under a retired list's custom directory or an `env` module `CLAUDE_CONFIG_DIR` is not found by default; `PROJECTS` can name it, and the entry asks only for listed accounts.
  A directory that is no longer registered adds only transcripts of the named runs.
- **Merge:** not a defect. The newest copy wins, ties go to the first root as in `newestTranscript`, sessions sort before their forks, and unmatched globs and missing roots do not abort.
  A malformed transcript aborts the script, as it did before.
- **Exit status:** not a defect. Every transcript file yields a session row, so an empty `sessions.jsonl` means none was found.
  The stencil already tells the agent to report a failed script and go on.
- **Unknown cost:** medians and outliers are right; the Runs sum has the gap in F3.
- **Commit 5edcdbc6b:** correct for no records and for many, and a failure still aborts through `pipefail`; its scope is F5.
- **Test:** it covers the default roots, a stale copy, a split run, an unpriced session in a mixed row and exit 1.
  It does not cover a colon-separated `PROJECTS`, a fork under another root than its session, or an all-unpriced row.
  None of these broke before or is critical, so no test is asked for.
- **Fork ids and documents:** `shown_id` and the stencil agree, and `docs/overview.md` stays true.

## Rejected

- The default roots miss a custom `CLAUDE_CONFIG_DIR` or a retired account directory: the entry asks for the accounts the hub lists, and `PROJECTS` covers the rest.
- `~/.claude-account[0-9]*` also matches a name such as `.claude-account1.bak`: only the named runs' transcripts are read, and the newest copy wins.
- The change description's sentence on one `git show` carries no before and after figures: it describes the mechanism and claims no measured gain.
- Missing test rows for a colon-separated `PROJECTS` and an all-unpriced row: the test-economy rule admits neither.
