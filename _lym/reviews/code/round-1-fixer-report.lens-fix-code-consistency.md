```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1 and F2 fixes.

Sets left unchecked: none. For F2, the other refusal texts naming a bare `decision rule` (`bouncer.go`, `bouncerdecision.go`, `darnwrite.go`, `landingshed/fixerrun.go`) belong to rows other than Describe, so leaving them is right. I took those rows from the file and function context and the review's "Ways forward" answer, not from tracing each caller.

1. **LOW: `parent-review answer` help differs from its refusal**
   - Changed text: `parentReviewWayDecision`, `internal/loomcli/parentreview.go:159`.
   - The help at `parentreview.go:368-372` gives the same way forward but omits the Describe clause. It still says that once the scope is closed the call "is recorded instead as a ruling with `lym loom decision rule <slug> --by parent`", which refuses at Describe.

2. **LOW: `decision add` help differs from its refusal**
   - Changed text: `decisionWayScopeClosed`, `internal/loomcli/decision.go:104`.
   - The help at `internal/loomcli/decisioncmd.go:71-74` says "From the first Code-Review round until Finalize … record any other call with "decision rule"". It has no Describe limit, although the refusal now states one.

3. **LOW: `rule` summaries still tie the verb to a closed scope**
   - Changed text: the F1 reorder in `internal/loomcli/ruling.go`, which now records a `--no-change` call at Describe on an open scope (hardener).
   - These still say the verb records a call "once its task's scope closed": the file header (`ruling.go:1`), `Short` (`ruling.go:199`), the opening of `Long` (`ruling.go:201-202`) and `decisioncmd.go:19-20`.
   - The exception appears only further down `Long` and in `doc.go:69`.

Calls made (5):
- `git grep "decision rule"` over `internal`, `contracts` and `docs`: the context had no full list of sites naming the verb.
- `git grep` for open or closed scope wording: the context lacked the `decisioncmd.go` and orchrole hits.
- `git grep "decision rule"` over `internal` and `docs/overview.md`, without tests: the first output was truncated.
- `git grep` context in `decisioncmd.go` around lines 20 and 151: that file was never read.
- `git grep` context at `decisioncmd.go:73`, plus `Describe` in `fixerrun.go` (no hits): neither was in the context.

I created no throwaway repositories.
