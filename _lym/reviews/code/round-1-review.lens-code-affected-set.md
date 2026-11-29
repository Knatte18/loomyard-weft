```yaml
lens: code-affected-set
outcome: reported
```

Task: affected-set lens, checking what the diff forces outside the lines it touches.

**Set per change**

| Change | Set found | Covered? |
|---|---|---|
| `OriginParentRunStatus` and `OriginBattenStatus` return bytes, place and found | `adoptcli/deps.go`, `pairteardown/handover.go`, `TestOriginRunStatus`, the new shed test | covered |
| `fabriclayout.TakeoverEntry` replaces the shed type (`ReadUpstreamTakeover`, `TakeoverError.Entry`, `HandOverRequest.Entry`) | `loomcli/landingdeps.go`, `pairteardown`, `PushRun`, `adoptcli` test, fabric tests | covered |
| `RunLocks.StatusLock` and `StatusCodec.Takeover` added | only production installer is `fabriccli/requiredseams.go`; one engine test sets `RunLocks`; `fabricengine/doc.go` required-seams text; `shedengine/doc.go` | covered |
| New up-front seam refusals (takeover, takeover read, both push verbs) | `TestInstallRequiredSeams`, function docs, `fabricengine/doc.go` | covered; the packages are outside the way-forward entry |
| `fabricengine` stops importing shed for these reads | `doc.go` sentence on the replay's Finalize check, worded as card 4 asks | covered |
| Takeover tests moved to `shedengine` | `PATTERN-run-fsm.md` held-by line, shed `TestMain` hermetic git | covered |
| `plantTakeover` and shed types leave fabric's tests | `docs/research/no-fake-other-modules` inventory; `internal/testkit/takeoverkit` | **not covered** (findings 1 and 2) |
| `MergeIn`'s unmappable self-abort removed | `ErrUnmergeableState`, `mergeresolve`, `fabricengine/doc.go` | `doc.go` covered; type and caller **not covered** (finding 3) |
| Merge reasons, record, outcome strings and path mapping moved to the core | comments and docs naming the old symbols, the vocabulary tests, scans | covered; the search found no stale name |
| Hand-over, takeover, discard, integrate and task patch symbols moved or deleted | comments, `pattern/`, `docs/` | covered |
| Merge, takeover, hand-over and discard signatures, errors and results | `mergeresolve`, `landingshed`, `fabriccli`, `loomcli`, `battencli` | unchanged for callers |
| Declared PATTERN changes, `Pattern-Departure` trailers | none declared, none in the range | nothing to check |

**Findings**

1. **BLOCKING, class consistency.** `internal/testkit/takeoverkit/doc.go:1-3`
   - The diff removes `fabricengine`'s only use of `takeoverkit` (`plantTakeover` in `rejectedtakeover_integration_test.go`).
   - `internal/pairteardown/handover_integration_test.go:115` is now the kit's only user.
   - This breaks `PATTERN-test-isolation`'s Testkit section: kits are for support "used by two or more packages", and "a fixture used by one package stays in that package's `_test.go` files".
   - The package doc is also false now, since it says the kit "serves the tests of fabricengine and pairteardown".
   - Evidence: `git grep` at the base shows two users, and at `HEAD` one.
   - Fix: move `WriteTakeover` into `pairteardown`'s `_test.go` and delete the kit, along with its row at `docs/research/no-fake-other-modules.md:58` and its section in `loom-landing.md:189-193`.

2. **LOW, class consistency.** `docs/research/no-fake-other-modules/fabric-batten.md:14`
   - The row still lists `shedengine.Takeover` literals and `takeoverkit.WriteTakeover` in `fabricengine`'s `archiveparent_`, `handover_`, `takeoverrun_` and `codetipsettle_integration_test.go`.
   - A grep of `internal/fabricengine` for `shedengine.Takeover` now finds nothing, and `takeoverkit` is no longer imported there.
   - The diff edited row 9 of this table (line 10 of the file) for the same removal but left this row.
   - `PATTERN-test-stand-ins` points to this inventory as the list of standing fakes.
   - Fix: drop the row.

3. **LOW, class consistency.** `internal/fabricengine/mergeerrors.go:123-132` and `internal/mergeresolve/mergeresolve.go:81-91`
   - The diff deletes the only place that constructed `*ErrUnmergeableState` (the unmappable branch in the old `mergeIn`).
   - A grep now finds only the declaration, `mergeresolve`'s `errors.As` arm and their tests.
   - The type's doc still says it reports a merge with conflicts outside the fabric-managed tree.
   - `mergeresolve`'s comment still says `MergeIn` "has already aborted the whole attempt" with it.
   - The branch could not fire before either, since `mergeIn` passed no records-side paths, so behaviour is unchanged.
   - Fix: delete the type, its pinned-string row, the `mergeresolve` arm, comment and test row.

**Tool calls**
1. `fabricengine/doc.go` takeover, seam and facade paragraphs, plus greps for shed imports and seam installers: the manifest held only the doc diff and no installer search.
2. Greps for `ErrUnmergeableState`, the stand-in inventory rows and `takeoverkit` importers: the manifest lacked the inventory rows beyond the edited one and the kit's users.
3. Grep for deleted test names and files, and for `shedengine.Takeover` in fabric tests: the earlier stale-name search covered production symbols, not these.
4. `takeoverkit` sources and its users at base and `HEAD`: the manifest never read the kit.
