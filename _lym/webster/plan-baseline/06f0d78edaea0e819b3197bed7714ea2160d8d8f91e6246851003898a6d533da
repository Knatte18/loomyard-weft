# Card 7 — add-preflight-rules

**Create:**
- `plan:internal/fabriccore#AddParentFacts` -> `type AddParentFacts struct`
- `plan:internal/fabriccore#RefuseAddParent` -> `func RefuseAddParent(facts AddParentFacts) *Refusal`
- `plan:internal/fabriccore#AdoptCheckedOut` -> `type AdoptCheckedOut struct`
- `plan:internal/fabriccore#FindAdoptCheckedOut` -> `func FindAdoptCheckedOut(codeEntries, recordsEntries []fabriclayout.WorktreeEntry, codeBranch, recordsBranch string) *AdoptCheckedOut`
- `plan:internal/fabriccore#NewPairAnchor` -> `func NewPairAnchor(requested, forkAnchor string) string`
- `plan:internal/fabriccore_test#TestAddPreflightRules` -> `func TestAddPreflightRules(t *testing.T)`

**Extends:**
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#resolveAddParent`
- `internal/fabricengine#refuseAdoptLocalCheckedOut`
- `internal/fabricengine#newPairAnchor`
- `internal/fabricengine_test#TestAdd_FromParentPair`

**Uses:**
- `internal/fabriccore_test#checkVerdicts`
- `internal/fabricengine#samePath`
- `internal/fabricengine#ErrAdoptLocalCheckedOut`

**Intent:** Move the pre-flight rules of `addparent.go`, `addadopt.go` and `addanchor.go` into `internal/fabriccore`, as rules card 8's add flow calls (D2, D6).
Each refusal's text and type stay as today (D5).

`AddParentFacts` holds what `resolveAddParent` reads: the named parent, its worktree path, whether a non-prunable entry stands there and whether it is the main one, `HeadRead bool`, set once the HEAD facts are read, whether its HEAD is detached or unborn, its branch, the pair's branch names (`PairBranchNames`) and whether the branch's records branch exists.
`RefuseAddParent` refuses, in today's order, a parent with no linked worktree, the prime, and, only when `HeadRead` is set, a detached or unborn HEAD and a branch that is neither a pair name nor one with a records branch.
Each refusal's text is today's, split at "; " before "way forward:" into `Reason` and `WayForward`, and `WayForward` starts with the words `way forward: `, as the core's existing refusals spell it (`internal/fabriccore/pushside.go`), so `Refusal.Error`, which joins the two with "; ", prints today's message.
The reads keep today's order against the refusals: `resolveAddParent` reads the worktree list, asks `RefuseAddParent` with only the entry facts set and `HeadRead` unset, so the no-worktree and prime refusals come first and the HEAD refusals cannot fire on the zero branch, and only once that passes resolves the worktree and reads its HEAD and asks again with every fact and `HeadRead` set.
So those reads keep their own errors ("resolve the worktree of --parent", "read HEAD of --parent", "read HEAD commit of --parent") and never pre-empt the first two refusals, as today.

`FindAdoptCheckedOut` is `refuseAdoptLocalCheckedOut`'s rule: the first non-prunable code entry on the code branch, else the first non-prunable records entry on the records branch, as an `AdoptCheckedOut` of branch, path and whether it is the records side; nil when none.
The engine reads the code entries, and the records entries only when the records branch exists locally, drops the reused records worktree's own entry by `samePath` before the call, and maps the answer to today's `*ErrAdoptLocalCheckedOut`.

`NewPairAnchor` is `newPairAnchor`'s last step: no move for an empty request or one equal, after `filepath.Clean`, to the fork point's anchor.
`newPairAnchor` keeps the wired-names load and the two validations, `validateAnchorTarget` and `lymcwd.ValidateAnchorRel`, which read the checkout, before it.

**Tests.**
`TestAddPreflightRules` (tier0, parallel) has a row for each parent refusal, each refusal's printed message, and a forkable parent, including a branch another prefix made that has a records branch, and a forkable parent's first call, with only the entry facts and `HeadRead` unset, answering no refusal; for each adopt answer, a prunable entry passed over and none; and the anchor's empty, equal and other requests.
It adds about 0.05 seconds to a tier0 run.
`TestAdd_FromParentPair` keeps two refusal rows on the real hub: a parent with no worktree, which reaches the not-found refusal ahead of the worktree reads, and the detached parent, which reaches a refusal after them; both show a refusal leaves nothing created.
Its other refusal rows are the parent rows.

`internal/fabriccore/doc.go` gains: the rules that refuse a parent an add cannot fork from or a branch another worktree holds, and that say whether a new pair moves to another anchor.

**ImpactSummary:** three pre-flight helpers delegate their decisions to new core rules; their one caller, `Topology.Add`, sees the same errors, and one tier1 table shrinks to a row.

**Commit:** 7: fabric: move the add pre-flight rules into fabriccore
