```yaml
lens: interactions
outcome: reported
```

Task: review the decision record through the interactions lens (pairs of decisions acting on the same state).

**Pairs checked**

- D1/D11 delete-with-step × D3 steps 1–3 × D11 L1/L2/L3 split: **broken** (F1)
- D1/D11 delete-with-step × D4 flows × D11 T1/T2 split: **broken** (F1)
- D11 parallel parts (C2/C3, L3/L4, L5 with L2–L4) × D12 figures from the `latest` row: **broken** (F2)
- D2 and D7 "unreached rule keeps one table" × acceptance criterion 2 × D2 "Nothing else extends the kept lists": **broken** (F3)
- D10 × D11's rule on edits outside the package × `PATTERN-file-length`: **broken**, small (F4)
- D9 `pairRemover` and `queueUpkeepOrder` × D11 part contents: **broken**, small (F5)
- D9 `Push` removal × D8 push flow based on `TestPush`: held. The rebase steps go as dead-code tests; fixtures move to `PushRebaseFree` in G1, before G3.
- D9 `pushSleep` × D8 "Goes" list: held. One test sets the field (`pushretry_integration_test.go:113`), and it goes.
- D9 `ErrPullRebaseFailed` × D8 pull rows: held. `Pull` does not use it.
- D9 `CodeHasOrigin` × D6 "untouched": held. One production assignment, no fabricengine test file.
- D9 `spawnPairPush` stays × D5 add flow: held.
- D9 queue upkeep × D3 "queue upkeep order" goes: held. The loss is stated in D9.
- D3 step 5 × steps 1–4 on git calls: held as stated; both live in L1.
- D3 step 4 × flow's unset upstream: held. The step sets and undoes it.
- D3 step 1, cap zero × later passing steps: held. With no Baseline, a passing gate goes on to land.
- D10 "Stays" × D3 step 4 and the two kept fast-forward rows: held.
- D10 table × D3's config-default tests, both in L5: held.
- D4 claim table × D4 flow's done claim: held.
- D4 `TestReadRun` trim × named-test constraint: held.
- D5 deletions × D6 untouched × D7 trims: held for ordering, since D6 freezes the flows D5 and D7 rest on.
- D2 heap bound × D8 and the wait on `lym-long-lived-heap-cut`: held.
- D7, D8 × named-test constraint: held. Every test of these packages that a pattern background names is kept, renamed with its mention, or a guard.
- D12 give-up rule × D11 order: held.
- D12 tier2 row × the tier2 run constraint: held.
- Criteria for D3, D4, D5, D6, D8, D9, D10 against their decisions: held.

**Findings**

**F1 — MEDIUM, design. Location: D11 table, rows L1–L3 and T1–T2, against D1, D11's last bullet and acceptance criterion 3.**
- Summary: the parts add a broad step in one landing and trim the tests it replaces in a later one, which D1, D11 and the criterion forbid.
- D3 adds the real-gate, dirty-tree and moved-parent steps in L1. It keeps `TestFinalizeVerify_DirtyTreeHalts`, `TestFinalizeVerify_RetryMergeInIsBracketedAgain`, `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock` and others "each only for what steps 1 to 3 do not reach".
- D11 gives "gate, verify" tests to L2 and "pre-verify" to L3. L1 takes only the tests "no later part names", so it cannot trim these.
- D4 has the same split. T1 adds the ledger, busy, held-lock and owed-landing assertions to the tier2 flows. The matching rows sit in `TestTeardown_CallSequence`, a table over fakes, which is T2's.
- Effect: followed as written, L1 and T1 fail "a part that adds a step and leaves the narrow test for later is not done".
- Fix: move the rows each step replaces into L1 and T1 by name, or word the rule so a later named part may do the trim.
- Evidence: `decision-record.md:148`, `:216`, `:442-446`, `:458-459`, `:519-520`; `internal/landingshed/finalize_verify_test.go:284,322`; `finalize_preverify_test.go:47`; ledger row `SuccessfulRemovalDropsThePairsLedgerEntry` in `internal/pairteardown/teardown_test.go`.

**F2 — MEDIUM, design. Location: D12, against D11's parallel parts.**
- Summary: D12 takes each part's figure from the `package_costs` `latest` row, but that row is one per package and tier for the hub, and D11 lets two parts of one package run at once.
- With C2/C3, L3/L4 or L5 beside L2–L4, whichever worktree measures last owns `latest`. The row carries only counts, host and `measured`; no commit, slug or worktree.
- D12's proof is that the `measured` time "shows it is the new one". A sibling part's run minutes later is also new, so the check passes on the wrong tree.
- The no-rise rule then judges a part on another part's figure. A rise in one L part can be hidden or wrongly charged.
- Fix: read the count from the cost line of the part's own run log, as the support log's Turn 3 did, or state how the row is tied to the part's own run.
- Evidence: `decision-record.md:450-451`, `:465-471`; `lym gate report` output, whose `latest` object holds `host` and `measured` as its only identity; `support-log.md:21`.

**F3 — LOW, consistency. Location: acceptance criterion 2, against D2 and D7.**
- Summary: the criterion has no place for a table D2 and D7 tell the writer to keep.
- D2 keeps one table for a fabriccore rule no other test reaches, and D7 makes a whole group "Goes, unless D2's rule … keeps one table".
- Such a table is not on D7's kept list and guards none of W, G, P or U. The criterion admits only a listed test or one "named with its risk".
- D2 also says the W/G/P/U clause is the only thing that extends the kept lists, which contradicts its own bullet just above. The "may stay" cheap tables have the same gap.
- Fix: let the criterion accept a test named with the D2 bullet it stays under, and limit "Nothing else extends the kept lists" to match.
- Evidence: `decision-record.md:105-110`, `:291-293`, `:517-518`.

**F4 — LOW, consistency. Location: D11's "leaves its package only for" sentence, against D10.**
- Summary: D10 shrinks `finalize.go`, which forces an edit in `cmd/lym` that D11 does not allow L5.
- The guard fails a listed file that is under its entry, with "lower the entry to". L5 must therefore edit `cmd/lym/filelength_test.go`.
- D11 lets a part leave its package only for "the one-line edits D9 names and stale mentions". This edit is neither.
- Fix: name the ratchet entry as L5's edit in D10 or D11.
- Evidence: `decision-record.md:359`, `:430`; `cmd/lym/filelength_test.go:39` and the `lines < listed` case in `fileLengthFailures`; `pattern/PATTERN-file-length.md:8-9`.

**F5 — LOW, consistency. Location: D11 table, against D9.**
- Summary: two D9 removals have no part.
- G1 and C1 name their D9 items. No L part names `queueUpkeepOrder`, and no T part names the `pairRemover` interface.
- The test that holds the interface's fake, `TestRemoveThrough_HandsTheRequestToTheOriginRemoval`, goes "with nothing in its place". That fits neither T1's "narrow tests they replace" nor T2's "tables over fakes" clearly.
- Fix: add `queueUpkeepOrder` to L3, and `pairRemover` with its test to T2.
- Evidence: `decision-record.md:343-347`, `:212`, `:442-446`; `internal/pairteardown/removethrough_test.go:36`.

**Tool calls**

1. `cmd/lym/filelength_test.go` and `PATTERN-file-length`: context held only the pinned number, not whether a shrink forces an edit.
2. `lym gate report` row shape and help: context held extracted fields only, not what identifies a `latest` row.
3. Search for `pushSleep` and `ErrPullRebaseFailed`, and the files of the Finalize tests: context lacked the full user list and which file each test is in.
4. Test names in `pattern/` and docs matched against the five packages: context had only a truncated mention list.

No throwaway repository was created.
