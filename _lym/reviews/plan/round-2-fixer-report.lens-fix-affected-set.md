```yaml
lens: fix-affected-set
outcome: reported
```

Fork task (fix-affected-set lens): re-run each finding's own search and check that the fix covers every member of the set.

Findings I left unchecked: none.

no findings

- F18: one `nilLegal` row covers every test in the set. Only `envkit.NilSeams` reports nil seams under `ConfigDirs`, and no other nil allow-list exists outside `internal/testkit/envkit/envkit.go`. All the `NilSeams` callers (the envkit tests, the loomcli wiring tests and battencli `wire_seams_test`) go through that one map. So the row `ConfigDirs.OpenLayer` together with the new `nilLegal` line under **Edit:** in card 22 covers them all. `collectSeamStructs` in `envkit_test.go:265` also reads `nilLegal` and only descends into struct fields, so a pointer-to-func field adds no seam struct.
- F17: the only plan text that still pointed at card 18's `TestArea` subtest was card 18 itself and the two places in `00-overview.md` (the "widened by cards 14 to 18" list and the creel spawn-refusal clause). All three are changed. No other card names `spawnDaemon`, the outbound worker or card 18's subtest.

Tool calls:
1. grep across `internal` and `cmd` for `NilSeams`, `walkNil`, `nilLegal` and `ConfigDirs`, plus grep of the plan cards for card 18, `outbound worker` and `spawnDaemon`. I needed every caller and every plan reference, and my context held only the ones the review named.
2. grep for test files that use reflection or `NilSeams` together with Dirs, and for any other nil allow-list. I needed to know whether a second walker exists beyond the ones the review named.
3. grep for reflection in the remaining matching test files, and read `envkit_test.go:265-295`. I needed to rule out another walker over `Dirs` and to see how `collectSeamStructs` handles `nilLegal`.

No throwaway repositories were created.
