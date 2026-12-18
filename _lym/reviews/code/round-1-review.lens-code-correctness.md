```yaml
lens: code-correctness
outcome: reported
```

I reviewed the code-correctness lens: every Go function and branch the diff adds or changes, each run on a concrete input.

**Functions and branches, with the case run:**

1. `internal/loomcli/callrules.go` `callRulesCmd`:
   - **Cwd inside a hub worktree:** `specverb.HubOfCwd` resolves the hub, `stencilstore.Read(SpecsDir(hub), "loom-run-calls-spec")` reads the spec and the verb prints it with exit 0. Correct.
   - **Cwd in no worktree:** `HubOfCwd` errors with a way forward, printed as the JSON error. Correct.
   - **An existing hub whose specs directory lacks the new file:** the root seed pass (`cmd/lym/stencilseed.go:135`, `seedSubtree` over `specs.Registry()`) writes it from the registry before the verb runs. This is the same path `description-rules` relies on. Correct.
   - **Extra argument:** `cobra.NoArgs` refuses it. Correct.
2. `internal/loomcli/cli.go` `resolvePersistentPreRun`, `cmd.Name() == callRulesVerb`: the check returns nil before the `err` check, as `description-rules` does, so a cwd holding no loom run is not refused. The reconcile still runs before the skip, as the comment says. Correct.
3. `cli.go`, `AddCommand` with `callRulesCmd()`: it is registered once and its name clashes with no other verb. Correct.
4. `contracts/specs/specs.go` registry entry `{LoomRunCallsSpecName, &amp;LoomRunCallsSpec}`: the embed file exists and the name matches the file. `specs_test.go`'s order list puts it right after `loom-final-summary-spec`, matching `entries`. Correct.
5. `contracts/orchrole/orchrole.go` embeds and `OnDemand`: the three deleted files are dropped and `role-review-request.md` is added under its own key. The map keys are the file names `RenderRoleFile` writes. Correct.
6. `internal/orchengine/prompt.go` `removedRoleFiles`, checked through `RenderRoleFile` (prompt.go:146-150):
   - **A stale `role-code-review.md` beside the role:** removed. Correct.
   - **The file is absent:** `ErrNotExist` is ignored. Correct.
   - **The remove fails with EACCES:** the error is wrapped and returned. Because the on-demand files are written first, the old role file stays on disk and still names the three removed files, which exist again only if the remove failed. Consistent.
7. `contracts/orchrole/orch-role.md`, `{{- if or .discussion_review .code_review .drift_judge}}`: `roleValues` fills each key as `""` or `"on"` (prompt.go:160-167).
   - **All three `""`:** `or` returns `""`, which is falsy, so no pointer. Correct.
   - **Only `drift_judge` `"on"`:** the pointer renders. Correct.
   - **Keys present but empty:** none is missing, so there is no template error. Correct.
8. `request_unpointed`, with `code_review` on and the other two review requests off: the pointer to `role-review-request.md` renders and `request_unpointed` is `"on"`. A later `[drift-judge request]` mail then sends the orch to "the `role-*.md` file beside this one whose opening lines name that mail". After its leading comment is stripped, `role-review-request.md` opens with "one of the requests below", and the mail tags appear only in the table. The fallback lookup's wording no longer matches how this file names its mails. This is finding F1 below.
9. `internal/orchengine/prompt_test.go`, the `requestsOfFile` / `slices.ContainsFunc` branch:
   - **`requests={code_review:true}`:** `wantNamed` is true for `role-review-request.md`. Correct.
   - **No requests:** `wantNamed` is false. Correct.
   - **`role-row-reached.md`:** maps to its single request, as before. Correct.
   - **`removedFiles`:** the deleted files are added and none of them is still written. Correct.
10. `contracts/stencils/jobtexts_test.go`, the three new rows: `ownedBy(specs.LoomRunCallsSpecName)` compares against the registered spec key that `registeredBodies` uses.
    - Phrases checked against the spec:
      - "stayed unchanged for the configured" (spec line 21);
      - "found no progress on recurring gating findings" (line 12);
      - "a run-level call decides how a run goes on": the spec has "A run-level call decides…" with a capital A. Matching depends on whether the scan ignores case, which I did not verify.
      - "is an unverified label";
      - "refuse every caller";
      - "to added entries alone".
    - No old copy of those phrases is left in the stencils I read. Correct, as far as read.
11. `contracts/stencils/jobtexts_list_test.go`: dropping the `orch-role-code-review + orch-role-record-review` entry matches the deleted files. Correct.

**Findings:**

- **F1**
  - Severity: LOW. Class: consistency.
  - Location: `contracts/orchrole/role-review-request.md:6-9`, read with `contracts/orchrole/orch-role.md:63-66`.
  - Summary: the `request_unpointed` fallback sends the orch to "the `role-*.md` file beside this one whose opening lines name that mail". The rendered `role-review-request.md` names its three mails only in the table, after "one of the requests below". The three deleted files each named their mail in their first sentence, so a session following the fallback for a mail from a newly released run may not recognise this file as the one.
  - Evidence: role-review-request.md line 6 ("opens one of the requests below") and lines 8-12 (the table); orch-role.md lines 63-66.

I found no other wrong result, swallowed error or failure-path inconsistency in the Go changes.

**Tool calls:**
1. `internal/orchengine/prompt.go` for `RenderRoleFile`, `removedRoleFiles` and `roleValues`: the manifest held only the diff hunk, not how the values are filled or how a remove error is handled.
2. Grep for a stencilstore seed entry in cmd/internal (no match): to find where a new spec reaches an existing hub's specs directory.
3. Grep for stencilstore `Seed`/`Sync`/`Refresh` callers (no match): same reason.
4. stencilstore's exported functions and `specs.Registry()` callers: found the root seed at `cmd/lym/stencilseed.go:135`, which the manifest lacked.

I created no throwaway repository.
