```yaml
lens: guard-reach
outcome: reported
```

Lens: guard-reach. For each guard, refusal and branch the cards add, I checked whether a real entry point can reach it.

**Findings**

1. **BLOCKING — Card 4, `AnchorApplyRule` "failure after the commit answers landed".** Not reachable as written. `moveWeftContent` returns `(committed bool, err)`, and a failure after the commit (the head read, or `seams.runFail(true)`) comes back with `committed=true` (`internal/fabricengine/anchormove.go:135-140`). The card has one `ActionWeftContentMove` runner that returns only an error. The core's `Outcome` carries only Class and Detail (`internal/fabriccore/action.go:338-343`). The same holds for `ActionWeftIntegrate`, where `integrate` returns `true, err` from `runFail(true)` (`anchorchange.go:484-486`). So the core cannot tell a failure before the commit from one after it. A failure after the commit would get the full inverse list and roll back a landed move. `TestAnchorChange`'s kept row for a seam failure after the commit would then fail. Fix: split the commit into its own action so that "after" is a separate action's outcome, or move the after-commit seam and head read into a following action.

2. **MEDIUM — Card 4, lock guard.** The weft write lock is not placed. Today `moveWeft` takes the weft write lock (`anchorchange.go:437-445`) and holds it across `unwireAtSource`, the move or integration, and the `.lym` settle. The card lists those as separate actions through `runRule`, but never says which phase or runner takes the lock or how long it is held. D4 requires locks held exactly where they are today. As written, a concurrent committer could run between the unwire and move actions.

3. **MEDIUM — Card 2, `CommitRule`'s merge-record and foreign-state refusals.** These branches are never reached. The card has the engine read answer a found record or foreign state "through those error values, which `runRule` returns as the read's error". `runRule` returns a read's non-transport error before it asks the rule again (`executor.go:750-753`). So the core rows "recorded merge refused" and "foreign state not read when a record stands" test a rule branch that no entry point reaches; the engine's read decides both. Either the read records flags and the rule refuses, which cannot yield the typed `*ErrMergeInProgress`, or the core rows should go.

4. **MEDIUM — Card 2, an invalid snapshot tag fails the weft side.** No mechanism is stated. Today `Commit` with warp files, weft files and an invalid tag lands the warp commit first. Only then does the weft side fail inside `commitWeftLocked` (`recordsgit.go:225-228`), giving a `PartialCommitError` with the warp SHA (`commit.go:249-257`). The card has the core compose the message through `CommitWeftMessage` (which returns an error) but never says where that error enters the flow. If the rule composes before listing the actions and refuses, the warp commit no longer lands and behaviour changes (D5). Card 1's deletion of `TestCommit_InvalidTag_OtherwiseEmpty_NothingCommitted` removes the only engine row on this path.

5. **MEDIUM — Card 9, failure branches of both guards.** No test reaches them. The card's only reaching inputs are "the five imports card 7 removes" and a hypothetical `internal/shedengine` import, and card 7 removes all five before card 9 lands. That leaves three things without a row:
   - the "above fabric" classifier (one of the four cut modules, or a closure holding `internal/fabricengine`);
   - the kit-admission rule (a kit admitted only when nothing it imports is above fabric save `internal/hubforge`);
   - the path naming in the production guard's message.

   `TestClosure` covers only the BFS. A tier0 row over a made-up graph should drive the predicate and the admission rule. Rows needed: `boardkit` refused, a kit importing only `hubforge` admitted, and an engine-to-cut-module edge failing.

6. **LOW — Card 9, production guard.** Half of the "above fabric" definition can never fire in a production closure. A package inside `internal/fabricengine`'s production closure cannot itself import `internal/fabricengine`, because Go rejects import cycles. So for that closure the definition reduces to the four cut modules and their importers. The card should say this, so the guard's reachable failures are stated truthfully.

7. **LOW — Card 3, `AnchorTargetRefusal`.** Reading every segment's link state before asking changes which error wins. Today a link at segment *i* refuses before any deeper prefix is read (`anchortarget.go:43-55`). With every prefix read first, a link at *i* that points at a file makes the read of prefix *i+1* fail with ENOTDIR. `fslink.IsLink` returns that error, because only not-exist is swallowed (`internal/fslink/fslink_linux.go:40-50`). The caller then gets "inspect …" instead of the link refusal. The engine should stop reading at the first link, or pass the link states lazily.

Calls beyond my context:
- `originreads.go` `readCodeTipFromHistory`: to confirm card 7's claim that the machine is read only when a status record exists. It holds.
- `lastTransitionCommit` and the `.Machine` readers, plus the `pushanchored` plant sites: to confirm the transition is found by trailer and that the push guards never read the machine. Card 7 holds.
- `fslink.IsLink`: to check its behaviour on missing paths and on ENOTDIR for finding 7.
