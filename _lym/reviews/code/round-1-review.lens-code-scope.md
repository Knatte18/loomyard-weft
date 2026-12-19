```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to the goal points and added decisions of the decision record.

**Decisions** (the record alone is the answer key)
- G1, Goal "Change" bullet 1: per package, list the git processes a tier1 run starts, grouped by subcommand and by caller.
  - Built by: no change.
- G2a, Goal "Change" bullet 2, first half: move reads onto the in-process go-git reader in `internal/gitrepo`.
  - Built by: no change.
  - Narrowed by A1 (leave `internal/gitrepo` alone) and A2 (production git goes to separate tasks).
  - Not a finding.
- G2b, Goal "Change" bullet 2, second half: give each fixture one shared hub per test binary where tests build hubs per subtest.
  - Built by: C1, C2, C3, C4, C5, C7.
- G3, Goal "Change" bullet 3: in pairteardown and beamcli, fold narrow tests into a few broad flows.
  - Built by: C3, C4, C5, C6, C7.
- A1, "Measure with the git census; leave internal/gitrepo to git-reads-in-process":
  - Kept: no hunk touches `internal/gitrepo`.
  - The census before/after figures appear in `_lym/landing/summary.md`.
- A2, "Land the in-scope cuts; production git goes to separate tasks":
  - Built by: C1 to C7 (the pairteardown and beamcli cuts plus the loomcli template cut).
  - No production file changes, per the `--stat` of `100899c56..HEAD`.

**Changes**
- C1. loomcli: the local landing and parent push flows copy the queue hub, and the runs template goes.
  - Files: `runshub_helper_test.go`, `landlocally_integration_test.go`, `parentpush_integration_test.go`.
  - Traces to G2b and A2.
  - Forced edits: the `"four"`→`"fourth"` renames and the comment added to `finalize_queue_integration_test.go`.
- C2. loomcli: `pushedPairHubRegistration` goes, and the await tests push the prime themselves (`aheadawait_integration_test.go`).
  - Traces to G2b and A2.
- C3. pairteardown: the `primedPair` template comes in, and the Land and pause-intent steps fold into other steps (`handover_integration_test.go`).
  - Traces to G2b and G3.
- C4. pairteardown: the orphan steps copy `primedPair`, the review and bench tests copy `plainPairShape`, and the bench test runs over one task (`leftover_integration_test.go`).
  - Traces to G2b and G3.
  - Forced edit: `addLocalWork` takes `*testing.T` in place of `testing.TB`, since no template Build calls it any more.
- C5. pairteardown: the run cache step reads the template pair in place of adding one (`runread_integration_test.go`).
  - Traces to G3 and G2b.
- C6. beamcli: the dobby run, landings and relay tests become one flow, `dobbyrelay_test.go` is deleted, and the `writeTextFile` helper is added (`dobbypairanchor_test.go`).
  - Traces to G3.
  - The helper and the `dobbyRuns()`→`DobbyRuns()` message edits go with the fold.
- C7. beamcli: the deps and intake tests copy existing templates, the owner archive test runs both archives over one copy, and `beamRunHub` goes.
  - Files: `deps_integration_test.go`, `dobbyintake_integration_test.go`, `ownerarchive_integration_test.go`, `hubtemplates_integration_test.go`.
  - Traces to G2b and G3.

No change is unrequested scope. No commit in the range carries a `Pattern-Departure:` trailer, and none needs one.

**Findings**

1. **MEDIUM, scope.** Location: `_lym/landing/summary.md`.
   - Summary: goal point G1, the per-package list of tier1 git processes grouped by subcommand and by caller, is built by no change and appears neither in the diff nor in the change description.
   - The summary's table gives one total per package ("before | after | change"). Its "Design decisions" name only three callers in passing: `landingshed.Finalize`, fabric's pair add, and the landing reads and fetches.
   - Neither added entry drops G1. A1 allows the census calls that would produce the list.
   - Evidence:
     - `_lym/discussion/decision-record.md`, `## Goal` → `## Change`, first bullet.
     - `_lym/landing/summary.md`, the table and the "The remaining git cost sits in production code" bullet.
   - Fix: add the grouped listing for each of the three packages to the change description, using the census output the record already allows. Otherwise defer to the parent for a drop ruling.

Tool calls: none.
Throwaway repositories created: none.
