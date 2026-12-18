```yaml
lens: walkthrough
outcome: reported
```

**Decisions walked:**
- D1 — battencli `battencli-beam` (`AddPairWith` with `SkipPush` in `Build`): met; already works today (`internal/battencli/beamguard_integration_test.go:28-33`).
- D2 — fabricengine one-repo registration (no pair) copied by squash and archive-expiry tests: met for build/check/fold given D2's "follow the board's own upstream"; slot-key step broken (F2).
- D3 — pairteardown `TestReadRunPulled` start hub (`.` + pair `pulled` + second clone): build met; copy's second-board step broken (F1); purpose missed (F3).
- D4 — fabricengine tests via `newBroadHub` + `addBroadPair(<slug>)`: met.
- D5 — any writing test with `CopyRegistered`: met.
- D6 — part 1 filing: not walked past who files (F5).
- D7 — part 1 before run `lym gate test --tier 2 ./internal/fabricengine` on merge base: broken (F4).
- D8 — fabricengine at `builderCallCap` 66 with one new registration: premise broken (F6).
- D9 — doc updates: met.

**Findings**

F1 — MEDIUM — design — `decision-record.md` D3 (copy step "brings the second hub's board to that pushed tip")
`commitRelocatedBinding` amends the first board's HEAD T into a new commit T′ and force-pushes it (`internal/hubforge/template.go:475-480`). The second board still holds T, which is not an ancestor of T′, and its working-tree `.lym-warp` was rewritten by relocation (`template.go:593-595`), so it is dirty against T. A fast-forward or a Bolt pull (which replays "unpushed" T) does not land it on T′ clean; D3's own build-time catch-up is a plain bring-up and would be reused here. Fix: D3 states the copy fetches in the second board and hard-resets it to the pushed tip.

F2 — LOW — consistency — `decision-record.md` D2 (first paragraph)
D2 says the one-repository mark is "part of the shape's name, which keys the template slot". For registrations that is false: `slotFor` keys `templateSlots` by `Registration.Key` (`template.go:135-150`); `Shape.name()` keys only the closed `shapeRegistrations` map (`template.go:85-91`), which D2 says does not change. Two-origin and one-repository registrations are kept apart by their package-chosen `Key`, not the mark. Fix: restate, and drop the claim from Q3 and the D1/D2 criterion's "each copy gets its own template".

F3 — MEDIUM — design — `decision-record.md` D3 vs D4
Under D4's two-copy floor no second-clone template in the seven packages qualifies, so D3's mechanism saves nothing. Each second-clone start hub has exactly one copier: fabricengine `squashBoardFlow` (two callers, different hub kinds; `internal/fabricengine/broadsquash_test.go:36,39,59`), fabriccli anchor single row (`internal/fabriccli/anchor_integration_test.go:272`), fabriccli hubpull (`internal/fabriccli/hubpull_integration_test.go:97`), pairteardown (`internal/pairteardown/runread_integration_test.go:42`), boardengine single row (`internal/boardengine/boltreplay_integration_test.go:537`). The support log's Turn 1 and rejected alternative say the same. Fix: name the tests that would share a second-clone registration, or drop D3 and its tier1 row.

F4 — MEDIUM — design — `decision-record.md` D7 (measurement)
The before run lands on an unchanged merge-base tree that an earlier green gate run (e.g. the previous landing's Finalize, tier 2) may already cover; the gate carries it, and no new `latest` cost is written. Go's test cache is not the risk: tier 2 runs `-count=1` (`internal/gateslot/doc.go:59-66`; `gate.yaml` sets no `test_cache` for tier 2). The prescribed command omits `--no-carry` (`lym gate test --help`), which the study's own method uses (`docs/research/test-git-call-sources.md` Method). The `measured` time then exposes but does not prevent the skip. Fix: name `--no-carry` (and `--host local` as the study did) in D7 and its criterion, and say what the `measured` time guards.

F5 — LOW — decision — `decision-record.md` D6 ("The motif run files four parts")
Per `_bolt/_lym/specs/board/board-entry-types-spec.md:23`, parts are filed by a raddle run from a motif's stored record; the motif run itself does not file them. Fix: name raddle, or leave the filing to the parent.

F6 — LOW — consistency — `decision-record.md` D8 (rationale and fold)
fabricengine's test files already hold about 66 builder call sites, equal to the cap (`internal/fabricengine/builderbudget_test.go:18`; tool call 1), and its per-test pair adds already sit behind one site in `addBroadPair`/`addBroadPairWith` (`internal/fabricengine/broadrig_test.go:115-130`). Moving them into a build function removes no sites, while each `Build`'s add and each new copy call adds one. The fold D8 prescribes cannot route through the existing helpers as they stand: they take `*testing.T`, and `Build` is handed a `testing.TB` (`template.go:81`). The rationale "removes more sites than it adds" is false for fabricengine. Fix: state that the helpers move to `testing.TB` and that one copy helper replaces `newBroadHub`/`newBroadOneRepoHub`.

Tool calls:
1. grep of `Build` functions in loomcli/battencli registrations and a count of hubforge/gitkit call sites plus helper signatures in fabricengine test files — the manifest lacked whether option pairs already build in templates and the package's current site count vs its cap.

No throwaway repository created.
