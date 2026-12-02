```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points.

**Decisions.** The answer key is the decision record alone. The record's `Added after Discussion` section is empty.
- G1: give the cold fixer the commits of earlier cards.
- G2: tell it to prefer updating a moved allowlist entry over changing behaviour.
- G3: or to report the choice instead of making it.

**Changes and what they trace to:**
1. **Earlier-commit list for the card fixer: traces to G1.**
   - `internal/gatecli/cardfixer.go`: `earlierCommitList`, `renderEarlierCommits`, `noEarlierCommits`, `unreadEarlierCommits`, `shortSHALength` and the `cardFixerKit.earlierCommits` field.
   - `internal/gatecli/detachfixer.go`: the `earlier_commits` value.
   - `contracts/stencils/gatefix/gatefix-body-card.md`: the `## The earlier commits` section and the header comment's marker list.
2. **New shared fragment, included in the card body: traces to G2 and G3.**
   - `gatefix-fragment-stale-allowlist.md`, its embed var and registry entry in `stencils.go`.
   - The `{{template "gatefix-fragment-stale-allowlist"}}` line in `gatefix-body-card.md`.
   - The fragment's line "update the entry … change nothing in the code it allows" builds G2. "change neither: leave the failure, and name in your reply …" builds G3.
3. **The same fragment in the other code-changing cold fixer bodies: traces to G2 and G3.**
   - `gatefix-body-darn.md`, `weaver-body-verify-fix.md` and `webster-body-verify-fix.md`.
   - The entry's headline speaks of "the cold gate fixer" in general.
   - Each of these bodies is joined behind `gatefix-frame-cold` through `gatefixer.RenderPrompt` (`websterengine/verifyfixer.go:211`, `weaverengine/verify.go:319`, `loomcli/gatefixer.go:269`).
   - So this is a reading of the entry's own wording, not added scope.
4. **Forced edits:**
   - Forced by change 1: `shuttleparity/producers_test.go`, which fills `earlier_commits` because `FillOptional` requires the marker. Also `doc.go` (the runner's fixer paragraph describes the body), the `detachfixer.go` doc comment, the `TestRenderEarlierCommits` and `TestRunWithFixer` assertions, and the `cardfixer_test.go` header.
   - Forced by changes 1 and 2: the `markers_test.go` rows, for the new marker and the new registered stencil.
   - Commit `31e2aa3f3` rewraps comments and fills the parity value. Both are forced by the first commit (the comment lint and the parity render).
5. **No change traces to nothing.**

**Each decision and what builds it:**
- G1: built by change 1.
- G2: built by changes 2 and 3.
- G3: built by changes 2 and 3.

**Findings:** none.
- Every hunk traces to a goal point or is forced by one.
- Every goal point is built.
- The record carries no `Added after Discussion` entry to check.

Tool calls: none.
Throwaway repositories created: none.
