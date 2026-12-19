```yaml
lens: forced-edits
outcome: reported
```

Lens: forced-edits. I checked what each card's change makes wrong outside the members it names, and whether its handles and glyphs are right.

**BLOCKING: card 8 (`8-boardengine-reconcile-flow`) deletes helpers that a file it keeps still calls.** The card deletes `publishReconcilePairs` and `addPublishedPair` as "helpers only they used", and it keeps `hubtemplates_integration_test.go` "since the flows copy its registrations". Those registrations call `publishReconcilePairs` at `internal/boardengine/hubtemplates_integration_test.go:22` and `:32`. `publishReconcilePairs` calls `addPublishedPair` at `originreconcile_integration_test.go:64`. The package's tests stop building after card 8. Fix: keep both helpers, moving them into `broadrig_test.go` or beside the registrations, and drop them from the card's deleted list.

**MEDIUM: card 20 (`20-creelcli-shared-hub`) replaces `rig.addHub` with `newHubRig(t, hub)`, which cannot do what `addHub` does.**
- **Shortname:** `addHub` calls `fabricengine.WriteShortname` with the shortname its caller passes (`internal/creelcli/cli_test.go:390-408`). The `hubs` steps and the cross-hub step depend on that name (`cli_test.go:532`, `:546`, `:568`, `:622`). `newHubRig`'s head takes no shortname, and the card's Intent never says who writes it.
- **Clocks and client seam:**
  - `addHub` gives the second hub the first rig's `clientClock` and leaves the process-global client `seam` alone.
  - `newHubRig`, as the card words it, builds a fresh client clock and installs a new seam on every call.
  - The cross-hub post-and-wait step (`:620`) would then run its two hubs on different client clocks.

  Fix: give `newHubRig` a shortname parameter, or keep a second-hub constructor that shares the first rig's client clock and seam. State that in the Intent.

**LOW: card 20 leaves a stale comment.** The comment on the `rig` struct's `bridge` field reads "a rig made by addHub has none" (`internal/creelcli/cli_test.go:323`). Card 20 deletes `addHub` but its Intent does not reword that comment.

**LOW: card 5 (`5-boardengine-sync-flow`) makes `boardtest`'s `doc.go` wrong.** `internal/boardengine/boardtest/doc.go` says the git and integration suites are behind the `integration` tag "(see sync_test.go and bench_cli_test.go)". Card 5 deletes `boardtest/sync_test.go` whole and lists no edit to `doc.go`. Since the card changes only test code, `doc-go-unlisted` will not catch it.

**LOW: card 9 (`9-boardengine-verb-families`) deletes tests that carry `//testtiming:keep` directives.** Two of the tests it deletes have keep reasons saying they pin what no covering test asserts:
- `TestPromoteMakesNoteATaskAndIsIdempotent` (`internal/boardengine/board_test.go:310`)
- `TestPromotePreservesRecipeAndLabels` (`board_test.go:357`)

The Intent does not say whether the directive and its reason move onto `TestPromoteVerbs` or are dropped. Card 10's redundancy report will then read the family test without the kept reason.

**LOW: card 18 (`18-creelengine-rig`) lists only part of what it moves.** Its Move names `newEnv`, `env`, `newRig`, `newFlaggedEnv` and `newHubPair`. The Intent also moves:
- `env`'s methods from `verbs_test.go` and `deliver_test.go`;
- the type `newRig` returns, with its `options`, `start`, `spawn`, `client` and `rawExchange` methods (`server_test.go`).

None of those has a glyph on the card.

**LOW: card 25 (`25-slackengine-rig`) lists only part of what it moves.** The Intent moves `manualClock`, `fakeDialer`, `fakeSocket` and `fakeLive` from `holder_test.go` into the rig, but they are not under `**Move:**`. The constructors and methods of the four stand-ins it does list are not named either.

Outside this lens:
- Card 17's Intent leaves a decision to run time: whether `Store.Hold`'s duration check moves after the target read "only if that changes no outcome". That is a research step the plan should settle.
- Card 17's `checkHoldRequest` gives two refusal texts only as "the text `Store.Hold` returns today", not as literals.

Tool calls:
1. `lym quarry resolve` over the plan's existing Edit, Delete, Move and Uses glyphs, to confirm they resolve. My context held only subagent spellings. All resolved.
2. The same resolve for the remaining glyphs, because the first call's output filter failed.
3. A repo-wide grep for the deleted helpers and tests, to find callers and prose outside the cards' targets. My context held no callers outside the defining files.
4. A grep for `//testtiming:keep` in the five packages, mentions of `verbs.go`, and a read of `boardtest/doc.go`. These are reasons and docs the exploration had not read.
