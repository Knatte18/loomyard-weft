```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to the board entry's goal points and back.

**Decisions** (the answer key is a decision record alone, with no `Added after Discussion` entries and no rulings)

| Goal point | Built by |
|---|---|
| G1: the import payload carries the number of comments the operator vetted | C1, C2 |
| G2: the import refuses when the fresh read's count differs | C2, C3 |
| G3: the refusal names the new comments as the way forward | C3 |
| G4: an edit of the body or of an existing comment stays unseen, an accepted gap | No code needed. C5 states it in both `doc.go` files. |

**Changes**

| Change | Traces to |
|---|---|
| C1: `vetted_comments` replaces `vetted` in `intakeImportPayload`, the Use token, the decode map and `ImportRequest.VettedComments` | G1. Replacing the flag, not adding a count beside it, is a way of building G1: no vetting can then lack its count. |
| C2: `InboxIssue.CommentCount`, filled in `inboxIssue` from every comment read, pointers included | G1 and G2 |
| C3: the comparison in `importIssue` and the `vettingOutdated` refusal | G2 and G3. The deletion wording and the check on a trusted issue both follow from "differs". The entry names `intakeImport`; the check sits in the board call that function makes, so the behaviour is the one asked for. |
| C4: the session check in `ImportIssue` and the `WaitsForVetting` text | Forced by C1 |
| C5: `role-intake.md`, `autonomy-kind-intake.md`, `docs/overview.md`, `SKILL.md`, both `doc.go` files, doc comments | Forced by C1 and C3. The orch's rule never to count the comments itself serves G1, "the operator vetted". |
| C6: tests in `intake_test.go`, `intakestrand_test.go`, `intakeguard_test.go`, `dobbyintake_realgithub_test.go` | Forced by C1; the mismatch cases cover G2 and G3 |
| C7: the `import` help's success and failure sentences shortened | The shortening is forced by C1's help text under the 2000-byte Long cap. One dropped fact is not (finding 1). |

No goal point is unbuilt, and no change adds unrequested behaviour.

**Findings**

1. **NIT, class `scope`**, `internal/boardcli/intake.go:124`
   - **Summary:** to fit the cap, the help drops an output fact the task did not ask to change: that for a fold the printed `slug` is the entry folded into.
   - **Evidence:** the base text read "A success prints slug, issue, labels and dropped, the slug being the entry folded into for a fold." The new text at `internal/boardcli/intake.go:124` ends at "dropped". My search of both `doc.go` files, `SKILL.md` and `beam-template-intake.md` found no other statement of it. The cap's own message says to "move the long page into the package doc" (`cmd/lym/clitree_test.go:281`).
   - **Fix:** state the fact in the intake part of `internal/boardcli/doc.go`, or restore it in the help if it fits under the cap.

**Tool calls**

1. One combined command: a search for the fold-slug fact in the docs, `git show` of commit 45eecf2e6, and the base version of the import help. My context held only the squashed diff, so it showed neither whether the fact survives elsewhere nor what the second commit cut.

I created no throwaway repository.
