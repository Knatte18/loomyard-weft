```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals (F1–F3) as applied.

**F2 — LOW (consistency):** the new wording in `contracts/stencils/stencils.go:252` ("A brief that tells its session to file board notes or issues includes it by name") and in the fragment header (`loom-fragment-no-record-later.md:2`) still states a rule that does not hold.
- `contracts/orchrole/orch-role.md:175` tells its session to file a board note with `lym board upsert`, yet the orch-role file is not among the files that reference the fragment.
- Only the darn writer, plan, discussion chair, sampler, board-tidy and reflection stencils reference it.
- The review's own rejection list says the same: the orch role reads the board policy instead.
- Reworded, the claim is still a closed-set claim that nothing checks.
- A claim that holds without a membership list would be "A brief that includes it carries the rule by plain include, with no pipeline", or just "The briefs that tell their session to file notes include it by name, as listed in the code".

**F3 — LOW (consistency, sibling left stale):** line 5 of `_lym/landing/summary.md` still says the change "puts it in every prompt and policy that tells an agent to file notes or issues".
- That is the same overclaim F2 and F3 corrected elsewhere, and the orch role is the counterexample.
- The fix edited only line 33 of that file.

F1 has no finding: the comment now matches `spec.go:78`, which calls `ReadForEngine`.

Throwaway repositories created: none.

Tool calls:
1. grep for `no-record-later` and `file.*note` in `contracts/` and `internal/`, to list the files that reference the fragment and check the orch-role counterexample; my context lacked a whole-repo membership list.
