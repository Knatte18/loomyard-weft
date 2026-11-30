```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens over this round's fix, checking that each set-shaped finding is covered for every member.

Unchecked findings: none (F1–F4 all checked).

1. **LOW**: `tmuxkit_integration_linux_test.go`, `TestProcStartTicks_FollowsTheUptimeClock` (F1).
   - F1's premise has two members: the stat field read, and `Main`'s own read of the binary's start time. Only the first is now covered.
   - The test calls `procStartTicks(os.Getpid())` itself and never observes what `Main` passes to `afterRun`.
   - Replacing `runStart, _ := procStartTicks(os.Getpid())` in `tmuxkit.go` with `runStart := uint64(0)` would break no test. The review says this would restore the old bug silently.
   - The fixer-report should not claim that the `Main` side is pinned.

2. **LOW**: `_lym/landing/summary.md` lines 17–18 (F4).
   - The new sentence "The run that left the processes could not be identified from what the report kept." is followed by the retained "Which earlier run was killed is not recorded anywhere the report kept."
   - The two say the same thing.
   - The second still presupposes that a run was killed, which is the unevidenced claim F4 raised. F4's `fix` key did ask to keep that sentence.

The other sets are covered:
- **F2:** the descendant rule is stated in the package doc, the `afterRun`, `leftovers` and `earlier` field comments, the PATTERN bullet and the summary's Change section. My search found no other statement of it.
- **F3:** both the equal-ticks boundary and the grace-wait condition have a row.

Tool calls:
- `grep` over `internal`, `pattern`, `docs` and `cmd` for statements of the earlier-run rule: my context held only the tmuxkit and test-isolation sites, not a tree-wide search.
- `grep` of `_lym/landing/summary.md` for cause and rule claims: used to confirm the post-edit lines of the description.
