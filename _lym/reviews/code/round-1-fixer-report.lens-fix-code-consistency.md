```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked that the change set agrees with its surroundings (siblings, tests, docs, cross-references).

**Sets left unchecked:** F11. I did not rerun the search over the diff's docstrings and judged them from context only. F3, F9 and F10 were rerun. F1, F2 and F4 are not set-keyed, but I searched their sibling claims.

**Findings**

1. **MEDIUM.** `pattern/PATTERN-landing.md`, "Behind the queue", was not updated for F3 or F4.
   - It says a run waits "once per process and once more after each fixer session".
   - A wait that a covering pause ended no longer counts (`finalize_stand.go`), and `internal/landingshed/doc.go` now says so.
   - It also does not say that a pull-request landing gets a `failed` queue entry for the wait.

2. **LOW.** `internal/landingshed/fixreview.go` docstrings are stale after the carried ranges.
   - `fixReviewInputs` says "Baseline and Head bound the fixer's commits, the only range the agent reviews."
   - `runFixReview` says "over the fixer's commits, baseline..head".
   - The agent now also reads the carried ranges named in `CapReason`.

3. **LOW.** Halt and acceptance texts still name only `Baseline..head`.
   - When a change is judged from carried ranges alone (`Baseline == head`, the case in the new "over the caps … gate failing" test row), `haltReviewCapped` prints "fixer commits: X..X".
   - The `HaltFixReviewChanged` way forward in `finalize_judge.go` prints the same empty range.
   - `fixaccept.go:63` writes "the merge fixer's change since <Baseline>" into the change description. After the rebase past the parent merge, that leaves the carried commits out.
   - `haltReviewCapped` does name the carried ranges through `capReason`; the other two texts do not.

4. **LOW.** `contracts/stencils/landing/landing-template-fix-review.md`: "every range the line above says the fixer also committed" points at the wrong place.
   - `{{.cap_reason}}` is in the intro paragraph before "## What to read", not on the line above that bullet.

5. **LOW.** `internal/landingwait/doc.go`: "Such a stretch is queued behind another run's turn…" lost its referent.
   - The new third alternative ("or a wait with no lock held…") now sits between it and "a stretch of the parent lock wait", so it reads as describing the lock-free wait.

**Tool calls**
- `grep` for "no queue entry", "lock_queue", "fixer commits" and "attempt record": the sibling sites outside the changed files were not in context.
- `grep` for `failed`-outcome claims and `Baseline` users: `pattern/`, `fixaccept.go` and `fixerrun.go` were not in context.
- `Read` of `pattern/PATTERN-landing.md`: it was not in context.
- `grep` of docs, contracts, `fixaccept.go` and `template.yaml`: none of them were in context.

I created no throwaway repositories.
