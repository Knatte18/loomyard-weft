```yaml
lens: forced-edits
outcome: reported
```

Forced-edits lens: the changes each card forces outside the members it names. Every listed glyph resolves (`lym quarry resolve` answers `found` for every existing glyph the cards cite).

**Findings**

1. **LOW**: card 6 adds `internal/strandbroker` and card 8 adds the hidden `broker-run` verb, but no card lists `docs/overview.md`.
   - The doc's package tree has one line per `internal/` package, and `internal/strandbroker` gets none.
   - The creel lines describe the protocol and the daemon without the broker verbs or their seam: `docs/overview.md:431` (creelcli), `docs/overview.md:432` (creelengine, "the socket protocol, over a delivery seam") and the creel feature entry at `docs/overview.md:1120`.
   - The tree also has a line for `internal/loomcli`, whose list of hidden verbs `broker-run` now joins.
   - Proposed fix: list `docs/overview.md` under `**Extends:**` on card 6 (new package line), card 4 or 9 (creel broker verbs) and card 8 (the loom hidden verb).

2. **LOW**: card 1 leaves a load-bearing assumption in reed's doc false.
   - `internal/reedengine/doc.go:250-252` says: "Untracked-pane reap gate: every pane in a reed session is either Selvage or a bound strand's pane."
   - After card 1, a pane a live identity record binds is also spared, even when no reed.json strand binds it.
   - Card 1 lists `internal/reedengine/doc.go` but only adds "the record reads of reconcile and resume beside its identity paragraph"; it does not name this bullet.
   - Proposed fix: card 1's Intent names rewriting this bullet as well.

3. **LOW**: card 7 lists `internal/runproc/doc.go` under `**Extends:**`, but the change rewrites an existing sentence.
   - `internal/runproc/doc.go:8-10` lists the roles of the hub's own processes: "The hub's own processes register under `HubOwner`. Their roles are `RoleSync`, `RoleSlackRelay` and `RoleBoardServer`. `RoleFarmListener` and `RoleFarmStarter` are theirs too."
   - Card 7 registers `RoleBrokerRunner` under `runproc.HubOwner` for a prime start, so that sentence changes rather than gaining a line.
   - Proposed fix: move `internal/runproc/doc.go` to `**Edit:**` on card 7, per the rubric's "`Extends` on a ref the card rewrites".

4. **LOW**: card 7 does not say whether `RoleBrokerRunner` joins `subjectPassSpared`.
   - `internal/runproc/end.go:114-121` spares the hub-wide roles `RoleSync`, `RolePush`, `RoleSlackRelay`, `RoleFarmListener` and `RoleFarmStarter` in `EndSubject`'s pass over the subject's own records.
   - Left out of that list, a runner registered under a beam's slug is ended with the beam's own processes. That is consistent with D5's owner choice, but the card leaves it unstated.
   - Proposed fix: card 7's Intent states that the role is not added to `subjectPassSpared`, and why.

**Checked, no finding**
- Every caller of `planReconcile` and `ownWindowsHoldingNoStrand` is in a member card 1 lists: `internal/reedengine/reconcile.go:128`, `internal/reedengine/reconcile.go:220`, and the call at `internal/reedengine/reconcile_test.go:274`, which is inside `TestPlanReconcile`.
- No glyph is wrong and no `Create` handle names the wrong package.

**Tool calls**
1. Grepped the callers of `planReconcile` and `ownWindowsHoldingNoStrand` and resolved card 3's, card 5's and card 8's glyphs; the exploration had neither the test-side callers nor those glyphs.
2. Read the call site at `reconcile_test.go:270-290` and grepped the `runproc` role lists, to see whether a new role must be registered anywhere.
3. Read `runproc/end.go:100-135`, `runproc/doc.go:1-30` and the hidden-verb test references, which the exploration had not read.
4. Grepped the docs for package indexes and the reap wording, checked which `doc.go` files exist, and looked for import guards.
5. Read `docs/overview.md`'s package lines and `reedengine/doc.go:240-260`, to confirm the stale descriptions.
