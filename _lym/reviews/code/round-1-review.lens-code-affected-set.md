```yaml
lens: code-affected-set
outcome: reported
```

The code-affected-set lens: what the diff's changes force outside the lines it touches.

**Per change, the set found:**
- `addLandedPair`, `landedPair.slug` and the `seedEntry` closure removed, `copyLandedPairHub`, `seedLandedEntry`, `requireRemoveRefused` and `landedPairHub` added: grep finds no other callers in Go, docs or pattern. Covered. The `TestCommand_RemoveScenario` doc comment does not match its own body (F2).
- Slugs `push-and-unwire-pair`, `merge-target`, `seams`, `standing-landing` and the anchor slugs became `hubforge.TemplatePairSlug`: no reference outside the changed files. The study's `TestCommand_RemoveScenario` line at `docs/research/test-git-call-sources.md:185` is a measurement report and is exempt. Covered.
- Anchor pair-move steps no longer share a sub/-tracking prime. The file header and the `TestCommand_Anchor` doc comment still describe the old setup (F3).
- The hub-mutation step now copies its own hub. The test doc comment was updated; the file header still says the scenario runs against one real hub (F4).
- The merge scenario's last step now copies its own hub. The test doc comment was updated, and the file header still says "against one real hubforge hub" (`mergescenario_integration_test.go:2`). Same kind as F4 and filed with it.
- The `requiredseams` slug change: the `isReserved(slug)` assertion holds for `pair`. Covered.
- battencli `oneRepositoryHub`: the template file header ("several tests or table rows") holds with two copiers. The test comment about caching the prime's layout still holds for a copy. Covered.
- `newAnchorPairHub`'s trace-sink cleanup: same order as `newAnchorCLIHub`/`trackSubOnPrime` (RLock, copy, sink reset). The other `SetDurableSinkDir` callers are the bypass push, the teardown child and anchor's ReopenLog; none is newly reached from a copy without a reset. Covered.
- Study preamble and index entry: both changed in the same diff with the same text, `status: open` kept and the report body untouched, as `PATTERN-research-preamble` asks. The research-preamble test is the gate's. Covered.
- PATTERN declared changes: the directive declares none. Nothing to check.
- Commit trailers: the range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers (F1).

**Findings:**

- **F1, MEDIUM, design.** `internal/fabriccli/hubmutation_integration_test.go:136-139` (base): the diff removes the exit-0 check of `remove` on a pair after `unwire --apply`, and no `Loosened-Check:` trailer names it.
  - Evidence: the base step ran `runFabric(... "remove", slug)` with `t.Fatalf` on a non-zero exit (diff piece 003, lines 273-275). `git log --format=%(trailers)` over the range shows no trailers at all.
  - The `add` check is still held by `AddLeftoverWarpIsBarePreflightError`'s first add. No other test removes an unwired pair; `unwire` is otherwise only in `roleguard_test.go` and `argsarity_test.go`.
  - Fix: run `remove` of the template pair at the end of the step on its own copy, or add a commit whose `Loosened-Check:` trailer names the dropped check and a measured cause. The cause can be read from the census files already in `.scratch`.
- **F2, LOW, consistency.** `internal/fabriccli/removelanding_integration_test.go:470`: the doc says the scenario drives remove and teardown "each step over its own copy of a hub". In the body, the settling step and the owed-landing step share `owedHub` (lines 475-477 of the diff piece).
  - Fix: say that each step copies `landedPairHub`, and that the settling and the owed landing share one copy.
- **F3, LOW, consistency.** `internal/fabriccli/anchor_integration_test.go:5-6` and `:141-142` are stale:
  - The file header says "A hub's prime warp tracks sub/ and is pushed before any second clone is made. That makes sub a directory git tracks in every checkout." The pair-move hubs from `newAnchorPairHub` track sub/ only on the pair's warp, unpushed (lines 44-55).
  - The `TestCommand_Anchor` doc says "On one, pairs move, a child forks across its parent's move and a killed move is resumed", but each step now copies its own hub (line 148).
  - Fix: reword both to name the pair-move steps' own copies, with sub/ tracked on the pair's warp.
- **F4, NIT, consistency.** Two file headers still say "one real hub" now that one step of each scenario copies its own:
  - `internal/fabriccli/hubmutation_integration_test.go:2`: "The scenario runs against one real hub."
  - `internal/fabriccli/mergescenario_integration_test.go:2`: "end-to-end against one real hubforge hub".
  - Each test's doc comment was updated. Fix: name the step that copies its own hub, or drop "one".

Tool calls:
1. Grep of the repository for removed helper and slug names and for the changed test names in docs and pattern. My context had no search outside the changed files.
2. `mergescenario_integration_test.go` header and `git log` trailers over the range. My context held neither the file header nor the trailer list.

I created no throwaway repositories.
