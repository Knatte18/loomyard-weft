```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

**LOW**: the new `steerPeerGrantDeny` text and its doc comment (`internal/shellguard/rows.go:400-404`, rendered into `settings-golden.json`) leave out one thing the row refuses, lifting a kept-off language row.
- The new text says "a lym peer verb that approves a peer, turns serving on or keeps a language row off is refused here".
- The row also refuses `lym peer keep-off all --remove`: `internal/shellguard/rows_integration_test.go:406` has `{"peer-grant", "keep_off_remove", "lym peer keep-off all --remove", true}`.
- `--remove` turns a row back on, so an agent refused for it gets a reason that describes the opposite action. The old wording, "changes which work this machine takes or hands out", covered it.
- A wording such as "changes which language rows are kept off" would cover both.

Nothing else found:
- **`SetSlots`:** both callers take the new return values. `replaced` is read inside the locked callback, and an error returns 0. The engine assertion (old cap 1, new cap 3) fails without the assignment.
- **`runSlots`:** `previous_slots` now comes from the locked read. The question shown before the yes still uses the unlocked read, which the review's fix did not ask to change.
- **New refusal rows:** all three failed with their conditions broken.
- **Docs and help text:** the conditions they now state match `slotsOnlyWayForward`.

I made no tool calls and created no throwaway repositories.
