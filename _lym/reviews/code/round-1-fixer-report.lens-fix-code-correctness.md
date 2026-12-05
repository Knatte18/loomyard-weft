```yaml
lens: fix-code-correctness
outcome: reported
```

Lens: fix-code-correctness. I walked each changed branch through a concrete input and did not re-read any file.

**MEDIUM: `GrantCarried` rests on file modification times, so a checkout can misread a same-generation grant as carried.**
- Changed text: `internal/shedadapters/escalationfacts.go`, in `ReadEscalationFacts`: `facts.GrantCarried = grant.At.Before(info.ModTime())`.
- Input: a task branch is cloned or checked out while an escalation is pending and its grant is on disk.
  - Git gives every file the checkout's modification time, in arbitrary order, so the escalation file can read newer than `grant.At`, which is a stored timestamp.
  - `GrantedHere()` then returns false for a grant recorded at this round.
  - `AwaitsOperator` stays true, since `GrantedHere` no longer drops the mark, so the round goes to the operator.
  - A retried `continue --extra-round` skips the "grant stands" return and hits `ExtraRoundOpen`'s `GrantRound != 0` refusal, which says to hand the stop on.
  - That is the failure F1 set out to remove, now reached through the carried-grant check.
- Same limitation as the fixer-report age check in `deferredReviewFindings`, which tolerates it. Here it decides who settles the stop.

**LOW: the carried-grant fix has no test of the consumers' rule beyond `RuleBudget` and the facts read.**
- Changed text: `internal/arbiterstop/extraround.go`, in `AwaitsOperator`, and `internal/shedarbiter/rulings.go`, in `extraRoundReading` and `rulingPrecondition`.
- These use `GrantedHere()`, and no test sets `GrantCarried` for them.
- The new `GrantedHere` branch of `extraRoundReading` that reads "its continue is recorded" (`Decision != ""`) has no test either.
- Per the rubric this is not a finding unless a break lands wrong behaviour. A break in `AwaitsOperator` does: a carried grant would drop the operator mark.

Everything else holds:
- `grantExtraRound`'s early return for a standing grant lets the continue's cap check pass, because `granted` reads 1.
- The `grantStands` suffix is set only after this call records a grant, so earlier refusals stay unchanged.
- The `finalizeCirclingVerb` and `circlingVerb` callers of `refuse` still work.
- Named-return shadowing in `grantExtraRound` is fine.
- `RuleBudget` is equivalent to the old test when `GrantCarried` is false.
- `os.Remove` after a failed grant write is correct.
- The test red-check was confirmed in the parent's log.

Tool calls: none; the context already held everything.
