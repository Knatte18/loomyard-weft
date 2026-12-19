```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of each set-premise finding (affected-set lens).

Unchecked:
- F2: I did not rerun the assertion search over `TestSetOwners` past `ownerset_integration_test.go:369`, or over `TestRegisterMachine`.
- F3: I did not rematch the `TestScheduler_HookWake` cases against card 14's wake rows.

No findings.

What I checked:
- F5: every card after card 1 reaches it through `After:`, directly or through another card.
- F12: every card that creates a test names its file.
- F4: the overview decision and cards 8, 12, 17, 19 and 24 no longer claim the second report run proves a deleted rule is held.
- F10, F20: each boardengine helper used across files is kept or moved by cards 3 to 6. The apparent `titled` use in `pushreplay_integration_test.go` returns a string, so it is not the `titled` of `boltreplay_integration_test.go`.

Tool calls:
1. Awk and grep over the plan cards, for the renumbered `After:` lists, report claims and test-file wording; my context lacked the files as they stand after `remove-card`.
2. Loop over the boardengine test files listing cross-file helper uses; my context held only the review's helper list and partial greps.
3. Grep for `titled` and the package lines of three test files, to check one cross-file hit; not in context.
4. Grep for `titled(` call sites and boltreplay helper users, to tell a real use from a name match; not in context.

I created no throwaway repositories.
