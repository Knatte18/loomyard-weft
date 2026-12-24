```yaml
lens: code-affected-set
outcome: reported
```

Task: fork review, lens code-affected-set. I looked for what the diff's changes force outside the lines it touches.

## List: per change, the set found

- **`SettleRunning`/`StartNext` signatures, new `Reports`/`PostFailed`:** covered. The set is `actioncli.DobbyActions`, `beamcli.hubActions`, `actions_test.go`, `keeper_test.go`, the action flow and the `dobbyengine` doc.
- **`LandLockHeld` returns the action:** covered. The set is `hibernatecli/deps.go`, `hibernateengine/request.go`, `watch.go`, `world_test.go` and `doc.go`. `beam stop --all` gets the reason through `PauseHub` and `Withheld`, and its help text still holds.
- **`RunRecord` keys (`ended`, `holds_land_lock`, `stopped_by`):** covered. All are optional and read tolerantly.
- **`replaces_lym`:** covered. The set is the config spec, parser, unknown-key refusal, template, package doc, config test and overview. The overview's `set-action-script` row already covers "any other key of that module".
- **Event kinds `action-start` and `action-settle`:** covered. The set is `importance.go`, `doc.go` and the importance test. I found no reader that needs a per-kind entry.
- **Relay kind `action-failed`:** covered. The set is the verdict, kind stencil, closing stencils, registry, relay doc, `beamcli` doc and `TestDisposition_ByKindAndLevel`.
- **`closingStencils` map replaced by a function:** covered, no other reader.
- **`State.ActionsTold`:** covered, additive.
- **`selfexec` additions:** covered. `CheckWith`, `Replaced` and `Reexec` are unchanged for their other callers.
- **`WaitedOnBy`:** covered. The render path shares `stillWaitsOn`, so the README and hub view columns are unchanged.
- **`lym action` is no longer all hidden:** group help, package doc, overview and sandbox exclusion are covered. **Not covered:** the board refusals that tell a caller to wait for a script (finding 2) and the PATTERN index entry (finding 3).
- **Forgotten-draft notice and its stencil text:** **not covered** against the settlement table (finding 1).
- **Operator variant of the failed-action instruction:** the frame it is rendered into is only partly matched (finding 4).
- **PATTERN changes:** none were declared, so none are missing. `pattern/PATTERN-action-scripts.md` is updated. `PATTERN-run-relay`, `-hub-events`, `-daemon-wakeups` and `-child-processes` still hold.
- **Commit messages:** no departure trailer, no measured claim and no claim of a bug fix, so nothing to check there.

## Findings

1. **BLOCKING, design.** `contracts/stencils/autonomy/autonomy-kind-notice.md:10-11`, with `internal/dobbyengine/actionreports.go` (`actionNoticeLine`).
   - **Summary:** the forgotten-draft notice tells the orch to release a draft action at every level, but the settlement table gives that step to the operator at `halts`.
   - **Evidence:** `docs/overview.md:2775`, row `release-draft`, covers "a draft action whose script does not leave the release to the operator". Its cells are `operator` at `halts` and `orch, reports` at `full`.
   - **What the diff says instead:** the stencil says "release it as the line says once nothing in its entry holds it back, unless the line leaves that to the operator". The line leaves it to the operator only for an `operator_release` script; otherwise it prints the release command as the way forward. Neither names the row or `lym beam autonomy`.
   - **Rule broken:** `PATTERN-autonomy-table`, "Who takes a step at an autonomy level … is decided only by `internal/stopclass`'s settlement table". D8 asks only for one line per episode and does not license the change of who releases.
   - **Fix:** have the stencil name the `release-draft` row and point at `lym beam autonomy` for who releases, and word the line's way forward to match.
   - **Not affected:** the release of a failed action. D8 gives that to the orch explicitly, and the row covers drafts only.

2. **LOW, consistency.** `internal/boardengine/actionguard.go:179`, `:277`, `:316`.
   - **Summary:** three refusals about a running action still give "wait until its script has ended" as the only way forward, although this diff adds the verb that ends it.
   - **Why it matters:** D10's rationale is a hanging script, and that is the case where waiting does not help.
   - **Fix:** name `lym action stop <slug>` as the other way.

3. **LOW, consistency.** `PATTERN.md:49`.
   - **Summary:** the background file gains two rules, that only `lym action stop` ends a running action and that the dobby reports each state once. The index entry still speaks only of running a script.
   - **Why it matters:** the index line is what tells a reader to open the background, so someone about to end a runner or post about an action is not pointed there.
   - **Fix:** add stopping and reporting to the entry's text.

4. **LOW, consistency.** `contracts/stencils/autonomy/autonomy-action-operator-release.md:2`.
   - **Summary:** the text tells the orch to report the cause "so that they can decide on the release", but names no channel, and the frame around it forbids relaying the item to the operator.
   - **Evidence:** `autonomy-verdict-orch.md` says "Do not relay it to the operator, unless the rules below make it a knock-off". `putsStepToOperator` in `internal/relayengine/item.go:116-118` is false for this variant, so the reach section is left out.
   - **Fix:** render the reach for this variant too, or say in the stencil where the cause is reported.

## Tool calls

1. Grep for readers of the hub event and relay kinds: the context held their definitions, not every consumer.
2. Grep for docs, stencils and messages about actions, `operator_release` and the land lock: the context lacked the texts outside the changed packages.
3. Grep for the runner role, job name, watcher and `WaitedOnBy` symbols: the context lacked their users in other packages.
4. `docs/overview.md` action text and autonomy table, plus the orch role's lines on dobby mail and actions: not in the manifest.
5. `internal/fabriccli/anchor.go`, the `beam stop` help, hibernate texts and the hub view's action rules: not in the manifest.
6. The full `release-draft` row, `PATTERN-autonomy-table` and the orch role's draft and knock-off rules: call 4 had cut the row short, and the background file was not in the manifest.

No throwaway repository was created.
