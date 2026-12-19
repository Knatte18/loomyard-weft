# Card 11 — planglyph-git-classification

**Create:**
- `internal/planglyph/gitquery.go`
- `plan:internal/planglyph#gitQueryFacts` -> `type gitQueryFacts struct`
- `plan:internal/planglyph#gitQueryError` -> `func gitQueryError(f gitQueryFacts) error`
- `plan:internal/planglyph#TestGitQueryError` -> `func TestGitQueryError(t *testing.T)`

**Edit:**
- `internal/planglyph#Delta`
- `internal/planglyph#EncloseAt`

**Uses:**
- `internal/planglyph/doc.go`
- `internal/planglyph#ErrQuarryUnavailable`

**Intent:** Move the classification of a quarry query that ran git into one pure function over facts, `gitQueryError`, which `Delta` and `EncloseAt` both call (D2).
Behaviour and error texts stay exactly as they are; the diff of the two callers only extracts the decision and calls it.

`gitQueryFacts`, declared in the new file `gitquery.go`, holds what the caller read after the query:
- `GitFailure`, the `quarryGit` runner's captured failure, a git call that failed other than by git rejecting it;
- `QuarryErr`, the error quarry's method returned;
- `Op`, the operation as the messages spell it, `delta <from>..<to>` for `Delta` and `enclose at "<rev>"` (`%q` of the revision) for `EncloseAt`;
- `CountedAs`, the word of the length message when the answer must hold one result per target, `enclose` for `EncloseAt` and empty for `Delta`, which checks no length;
- `Results` and `Targets`, the answer's length and the target count.
`gitQueryError` returns, in today's precedence:
1. a set `GitFailure`, whatever quarry answered, even a success: `fmt.Errorf("planglyph: %s: %w", Op, GitFailure)`, which wraps the failure as itself and is not `ErrQuarryUnavailable`;
2. else a set `QuarryErr`: `fmt.Errorf("%w: %s: %v", ErrQuarryUnavailable, Op, QuarryErr)`;
3. else, with `CountedAs` set and `Results != Targets`: `fmt.Errorf("%w: %s returned %d result(s) for %d target(s)", ErrQuarryUnavailable, CountedAs, Results, Targets)`;
4. else nil.
The result is an `error` value because both callers return their error unchanged and their callers branch on it with `errors.Is(err, ErrQuarryUnavailable)`; the shared decision on it is in the overview.
`Delta` and `EncloseAt` keep opening the repository, logging the spawn and running the query, build the facts, and return `gitQueryError`'s answer, `Delta` with an empty answer and `EncloseAt` with nil results when it is not nil.
The file's header comment says it holds the classification both git-running queries share; `doc.go` names no file and stays as it is.
`delta.go`'s header comment, which calls `Delta` the one place its error is folded into `ErrQuarryUnavailable`, is reworded to say `Delta` is the package's one `DeltaGit` call site and classifies its answer through `gitQueryError`.

`TestGitQueryError` is one `tier0` table test, in `repo_test.go`, whose rows build `gitQueryFacts` by hand with a local test error type and call no git:
- git failed and quarry answered with no error: the error matches the captured failure with `errors.Is` and `errors.As`, and `errors.Is` does not match it to `ErrQuarryUnavailable`;
- git failed and quarry failed too: the git failure wins, as above;
- quarry alone failed: `errors.Is` matches `ErrQuarryUnavailable`;
- an `enclose` answer one result short: `errors.Is` matches `ErrQuarryUnavailable`;
- no failure and a full answer: nil.
Each row also asserts the exact message, taken from the literals above.
The flows of the real-git `tier1` test keep reaching both callers.
`internal/planglyph/repo.go` and `delta.go` are not ratchet-listed in `cmd/lym/filelength_test.go`, so no ratchet entry changes.
Estimate: under 0.1 seconds added to one `tier0` run.

**ImpactSummary:** Two exported planglyph functions keep their signatures and errors while their shared decision moves into one new file; their callers in other packages see no change.
