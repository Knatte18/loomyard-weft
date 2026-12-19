---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:993
    summary: "The goal's \"Measure with `lym gate report`'s package_costs row\" is built by no change; the change description says no before-and-after run was made, so no figure shows the counts of internal/boardengine, internal/loomcli, internal/battencli or internal/landingshed fell."
    fix: "Run `lym gate test ./internal/boardengine ./internal/loomcli ./internal/battencli ./internal/landingshed --tier 1` and `lym gate test ./internal/loomcli --tier 2` on the branch's tree, read each package's newest git_calls from `lym gate report`'s package_costs, and replace the `## To check by hand` bullet that says no before-and-after run was made with the after figures beside the before figures the task names (boardengine 4,090 tier1, loomcli 7,157 tier1 and 8,281 tier2, battencli 5,464 tier1, and the landingshed baseline row the report holds, 2,193 at the time of this review). Unverified: whether those runs land a fresh package_costs row for each package, since this review found none newer than the branch's commits for those four packages."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-test-isolation.md:278
    summary: "The background still says a one-repository template copy force-pushes its folded board commit to the board's upstream ref, while internal/hubforge now writes that commit into the bare in process and its own doc.go says so."
    fix: "In pattern/PATTERN-test-isolation.md line 278, replace \"and a copy force-pushes its folded board commit to that ref, so origin's code branch keeps the code commit.\" with \"and a copy writes its folded board commit to that ref in origin, so origin's code branch keeps the code commit.\", matching internal/hubforge/doc.go."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gitrepo/gitrepo.go:230
    summary: "StageAndCommit's doc comment says a pre-commit hook of the repository runs even when nothing is staged, but PATTERN-gitrepo-client-boundary's Repository programs rule says no hook of the repository's own runs under lym's git, whose core.hooksPath holds fabric's post-checkout hook alone."
    fix: "In internal/gitrepo/gitrepo.go, replace the two lines \"// It commits first and checks the index only when the commit fails,\" and \"// so a pre-commit hook of the repository runs even when nothing is staged.\" with the one line \"// It commits first and checks the index only when the commit fails.\""
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/pull.go#fetchesInOneRun
    summary: "fetchesInOneRun ignores fetch.all: with fetch.all=true a plain `git fetch` fetches every remote, while the one-run `git fetch --prune origin` fetches origin alone, so the other remotes' tracking refs stop refreshing."
    fix: "In fetchesInOneRun's loop over entries, add a case for \"fetch.all\" that parses the value with dotgit.ParseConfigBool (returning false on a parse error) and returns false when it is on, so Fetch keeps the two-fetch path; name fetch.all beside the pruneTags settings in the doc comments of Fetch and fetchesInOneRun, in the pull.go file header and in internal/gitrepo/doc.go's Fetch bullet."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/seedlocalbares.go:65
    summary: "The diff names the auto-gc switch-off pairs autoGCOffSettings in housekeeping.go, but initQuietBare in the same package still spells the same pairs as a literal, so the two lists can drift (PATTERN-code-conventions)."
    fix: "In internal/fabricengine/seedlocalbares.go's initQuietBare, replace `[][2]string{{\"gc.auto\", \"0\"}, {\"maintenance.auto\", \"false\"}}` with `autoGCOffSettings`, the package-level var internal/fabricengine/housekeeping.go declares in the same package."
  - id: F6
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: cmd/lym/main_integration_test.go:338
    summary: "The added testmain.KillPushersOnCleanup in TestBinary_RunsFabricVerbsWithTheSeamsInstalled traces to no goal item, and neither its commit nor the change description names the change of this diff that makes the binary start a detached pusher."
    fix: "Name in the change description's `## What changes` which change of this diff makes the stencil seed pass start a detached pusher in that test, so the cleanup reads as forced by it; when no change of this diff causes it, keep the edit and add a bullet to the change description saying the test left a pusher running before this change too."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:1003
    summary: "The blast radius names gitrepo, but the diff also changes fabric's store config writes in internal/fabricengine/housekeeping.go, and a wrong answer from the changed gitrepo reads breaks the fabric verbs that act on it."
    fix: "Change the `**Blast radius:**` line of the change description's `## Merge danger` section to `**Blast radius:** fabric`."
---

The diff moves several reads of the shared git layer in process, runs one fetch where one fetch does the work of two, skips auto-gc config writes a store already holds, and replaces the template copy's force push with in-process writes.
The code paths hold up against git's behaviour in the cases this round ran, bar the `fetch.all` gap.
The work items reach internal/boardengine, the landing code and internal/battencli only through internal/gitrepo, internal/fabricengine and internal/hubforge.
The board entry asks for the effect to be measured through package_costs, and that measurement is missing.
The two carried test edits already hold at the review base, as the change description says.

### [MEDIUM] The package_costs measurement the goal asks for is missing

**Location:** `_lym/landing/summary.md:993`

**Issue:** The board entry's goal says to measure with `lym gate report`'s package_costs row.
The change description's `## To check by hand` section says "No before-and-after run was made in this change."
`lym gate report` holds no package_costs row for internal/boardengine, internal/loomcli, internal/battencli or internal/landingshed that is newer than the branch's commits.
Items 2 to 4 are built only through the shared layer, so no figure shows whether they cut those packages' counts.

### [MEDIUM] PATTERN-test-isolation's background still says a copy force-pushes

**Location:** `pattern/PATTERN-test-isolation.md:278`

**Issue:** The line reads "and a copy force-pushes its folded board commit to that ref, so origin's code branch keeps the code commit."
The copy now writes that commit in process through `foldRelocatedBinding` and `publishAmendedHead` in internal/hubforge/template.go.
internal/hubforge/doc.go was updated to say "a copy writes its folded board commit to that ref in origin", but this rule document was not.

### [LOW] StageAndCommit's doc names a repository pre-commit hook that never runs

**Location:** `internal/gitrepo/gitrepo.go:230`

**Issue:** The new doc lines say "so a pre-commit hook of the repository runs even when nothing is staged."
The Repository programs section of PATTERN-gitrepo-client-boundary's background says a hook in a repository's own hooks directory never runs under lym's git.
Every git child takes lym's `core.hooksPath`, which holds only fabric's post-checkout hook.

### [LOW] The one-run Fetch ignores fetch.all

**Location:** `internal/gitrepo/pull.go#fetchesInOneRun`

**Issue:** With `fetch.all=true`, the old plain `git fetch` fetched every configured remote.
The one-run `git fetch --prune origin` names origin, so the other remotes are no longer fetched.
The code-correctness lens saw this on git 2.53 in a throwaway repository.
The conditions in `fetchesInOneRun` check only the refspecs, the branch's remote and the two pruneTags keys.

### [LOW] The auto-gc settings list is still a literal in initQuietBare

**Location:** `internal/fabricengine/seedlocalbares.go:65`

**Issue:** `autoGCOffSettings` now names the gc-off pairs in internal/fabricengine/housekeeping.go.
`initQuietBare` repeats the same pairs as a literal, so a change to one list misses the other.

### [LOW] The pusher cleanup in the built-binary fabric test traces to no goal item

**Location:** `cmd/lym/main_integration_test.go:338`

**Issue:** Commit 9ab9c143e adds `testmain.KillPushersOnCleanup` and rewrites the test's doc comment to say a stencil seed pass can start a detached pusher.
No change in this diff touches the stencil seed pass.
Neither the commit body nor the change description ties the edit to a change this diff makes.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:1003`

**Issue:** The `## Merge danger` section gives "**Blast radius:** gitrepo".
The diff also changes internal/fabricengine's `disableStoreAutoGC`, which every pair add runs.
The changed gitrepo answers feed fabric's verbs: ancestry, `HasUnpushed`, `MergeHeadPresent`, `StageAndCommit` and `Fetch`.

## Rejected

- hubforge writing the tracking ref and reflog by file, outside gitexec and gitrepo (PATTERN-gitrepo-client-boundary): this is test support on a fresh copy that no other process can see. The kit already ran raw git through gitkit before this change, and the rule's remote-refs lock covers writes by fetch, pull or push.
- `appendPushReflogEntry` collapses runs of spaces inside an identity name: no reader of the copy's reflog compares the identity, and template identities carry no such runs.
- `CommitsNotIn` and `FirstParentsNotIn` erroring on equal ends that name an annotated tag, where git answers empty: every caller in internal/fabricengine passes commit SHAs.
- The housekeeping skip writing again for an equivalent spelling such as `maintenance.auto=no`: that write is redundant, not wrong, and the config git reads stays the same.
