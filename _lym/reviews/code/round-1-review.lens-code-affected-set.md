```yaml
lens: code-affected-set
outcome: reported
```

**Per-change list (code-affected-set)**

1. `ApplyOrder.Placed` → `ApplyOrder.Moved`, JSON key `placed` → `moved`. Set: `apply.js` (reads `input.moved`), `flow.go:283` placeLocked, `retile.go` planRetile, `contract_test.go:248`, `scripts_test.go:24/43`, `flow_test.go:135` harness and `:273` row; no `internal/kwinplace/testdata` file holds `placed`. Remaining `Placed:` hits (`planner.go:191`, `planner_test.go:299`) are `Placement.Placed`, unchanged. Covered.
2. `apply.js` header comment ("moves the told windows"). Covered; matches the new loop.
3. Mode lookup moved into `windowPlacementMode`; its errors drop "then open the window again". Set: caller `placementRequest` (updated); no test asserts either message (grep found no assertion; `placewindowchild_integration_test.go:146` checks parent/mode/tile only). The other place-window errors (`placewindowchild.go:135/139/148`) keep "open the window again", still apt for that verb. Covered.
4. New reed verb `retile`. Set: `cli.go` header and pre-run skip list, `AddCommand` list, `reedcli/doc.go`, `docs/overview.md` kwinplace line; `clitree_test` form checks (Short, audience, `maxLongBytes` = 2000 at `cmd/lym/clitree_test.go:169`) are gate-owned and the Long is ~1.2 KB. Named-constant rule: not covered (F1).
5. kwinplace package doc retile paragraph. Partially covered (F2).
6. `docs/overview.md` line 349. Covered, with a wording slip (F4).
7. `PATTERN-daemon-wakeups` window-placement wait list (`pattern/PATTERN-daemon-wakeups.md:109`). Retile adds only a lockWait-bounded blocking acquire, not a periodic wake; not a list member. Covered.
8. Commit messages and departures: no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers in range; none needed. Covered.
9. Declared PATTERN changes: none declared. Nothing to check.
10. Summary merge danger: `two-way` door holds (each binary embeds its own `apply.js` and fills its input in-process, so the key rename reaches no other binary); blast radius too narrow (F3).

**Findings**

- **F1 — BLOCKING — consistency — `internal/reedcli/cli.go:167` (with `internal/reedcli/retile.go:187`)**
  The verb name `retile` is a repeated literal — `Use: "retile"` and the pre-run's `cmd.Name() == "retile"` — which `PATTERN-code-conventions` ("a name or path that can go stale is one named constant … never a repeated literal"; existing literals are debt and a change "never adds another") forbids. A rename of `Use` alone would silently drop the verb from the skip list and make it run the reed pre-run and `reed.yaml` load. `kwinplace.ChildVerbName` on the same line is the precedent for a named constant.
  Evidence: `pattern/PATTERN-code-conventions.md` "Named constants"; diff `003-internal-reedcli.diff` lines 29 and 187.

- **F2 — LOW — consistency — `internal/kwinplace/doc.go:45-46`**
  The package doc's list of when a retile leaves a window (placement running, mode off, minimized, no home that is still a desktop) omits "mode cannot be read" and "home has no zone left", which `Retile`'s own doc (`retile.go:197-198`), the verb's help and the summary all state.

- **F3 — LOW — consistency — `_lym/landing/summary.md` `## Merge danger`**
  Blast radius names only `kwinplace`, but the diff also changes `internal/reedcli`: `place-window`'s mode lookup and its error text (`placewindowchild.go` moved into `windowPlacementMode`) and the pre-run skip list. A fault there breaks every window's opening placement, so the radius names less than the diff can break.
  Evidence: diff `003-internal-reedcli.diff` lines 62-110, 27-29.

- **F4 — NIT — consistency — `docs/overview.md:349`**
  The `internal/kwinplace/` row says it holds "the `lym reed retile`"; the verb lives in `internal/reedcli` (`retile.go`), while kwinplace holds the retile flow (`Flow.Retile`).

**Tool calls**
1. grep for `placed`/`Placed:` across kwinplace, reedcli, testdata, the dropped message text, and verb lists in contracts/cmd/plugins — context lacked readers outside the read files.
2. grep docs/contracts/plugins/pattern for window placement / kwinplace mentions — context lacked docs describing the changed behaviour.
3. grep the specific pattern files and overview for kwinplace lines — needed exact lines found in call 2.
4. read `PATTERN-daemon-wakeups.md` lines 90-124 — needed to judge whether retile's new wait belongs in its list.
5. grep overview reed rows and the `Long` byte cap in `clitree_test.go` — context lacked the CLI form limit and the reedcli doc row.
