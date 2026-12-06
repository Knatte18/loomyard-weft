```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens over the three prose changes.

**Per change, the affected set found, and whether each member is covered**

1. **New rule in `contracts/stencils/darn/darn-fragment-make-change.md:27-32` and `darn-fragment-make-change-gated.md:54-59`** (no after figures for a self-measuring entry; flag it to the parent; file the after measurement as a dependent note; name the note in the design decisions):
   - The fragment header comments (make-change.md:1-7, gated.md:1-9) say only that the writer asks its parent for the measurement calls. That is still true. Covered.
   - The `DarnFragmentMakeChange` and `DarnFragmentMakeChangeGated` doc comments (`contracts/stencils/stencils.go:61,71`) and the `DarnTable` doc (`internal/darnengine/spec.go:103`) say the writer asks its parent before the measurement calls. Still true. Covered.
   - The constants `measureNoSubagent` and `measureNoParentWayForward` in `internal/darnengine/spec_test.go:86-92` match lines the diff leaves in place. Covered.
   - `darn-template-write.md:99` says a follow-up goes on the board as a note, never a task. It agrees with "file the after measurement as a note". Covered.
   - The board engine lets a run agent write that note: `internal/boardengine/taskguard.go:29-35` refuses only task creation. `lym board set-deps` gives the note its dependency on the task (`internal/boardcli/cli.go:1283`). Covered.
   - Rules that require before and after figures for an improvement claim:
     - `darn-template-write.md:82`
     - `landing-template-describe.md:67`
     - `landing-template-describe-review.md:45`
     - `loom-rubric-code-review.md:113`

     Without in-run after figures, such a writer makes no improvement claim, so the new rule contradicts none of them. Covered.

2. **New rule in the Tasks section of `internal/heddleengine/board-policy.md:65-69`:**
   - `internal/heddleengine/doc.go:5,37-38` names the file, not its rules. Covered.
   - Notes rule `board-policy.md:13-14`: a waiting note names its entry in `depends_on` with `lym board set-deps`. This agrees with "a note of its own that depends on the entry". Covered.
   - `shipped.go` embeds the file at build time, so there is no generated copy to update. Covered.

3. **Commit 33587fb92's claims:**
   - The installed `lym` runs old code, and a branch build would become the config writer. Both stencils and the policy say the same.
   - The rule tells the writer to flag the entry to its parent: "say so in your post to your parent".
   - The new sentences sit before "Before any of them, ask your parent…", so the parent-approval-first rule still applies to the before calls.
   - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer is present. None is needed.

4. **PATTERN entries:** the directive declares no PATTERN changes, and no listed entry governs stencil or policy prose that this diff breaks. Nothing to land.

**Findings:** none.

**Tool calls**
1. `grep`/`sed` on `heddleengine/doc.go`, `darnengine/doc.go`, `spec.go:95-110`, darn `set-deps` mentions and the measurement-rule files: to find doc comments describing the changed rules, which the manifest lacked.
2. `grep` on `stencils.go` and `spec_test.go` for "measurement", plus board `set-deps` and run-agent guards: to check prose-asserting tests and whether a run agent can file a dependent note.
3. `sed` on `spec_test.go:80-110`, `stencils.go:55-75`, and a grep for `IsRunAgentSession`: to read the asserted constants and the doc comments in full.
4. `sed` on `boardengine/taskguard.go`: to confirm a run agent's note write is allowed.
5. `grep` for "after figures|before figures|gate measurements" across the repository: to find other texts that describe measurement entries.
6. `grep` of the matching lines in the four stencils found by call 5: to check them against the new rule.

I created no throwaway repositories.
