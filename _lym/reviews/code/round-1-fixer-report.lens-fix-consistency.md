```yaml
lens: fix-consistency
outcome: reported
```

Task: the fix-consistency lens, checking whether the change set and its siblings still agree.

**Findings**

1. LOW. `_lym/landing/summary.md:80`, in the Merge danger paragraph, still reads "a farm may refuse every run of a hub until it is started again from its shortcut."
   - F4 removed `forgetRefusedUpdate`, so a start from the shortcut no longer lifts a refusal. The reworded Design decisions bullet and `refusedWayForward` now name a changed caller build as the only lifting condition.
   - The twin sentence was left as it was.
   - Suggested wording: "...until the caller's build changes." Keep it off the `**Door:**` and `**Blast radius:**` lines, which the validator restricts.

Everything else I checked agrees:
- No reference to `forgetRefusedUpdate` or `swapHeld` remains outside tests.
- `enterProvision` has a single caller, in `provision`.
- The `doc.go` Update and Provisioning lines match the new code.
- The remaining "start the farm again from its shortcut" messages (`update.go:192`, `372`, `382`, `provision.go:454`, `474`, `serve.go:465`) are not recorded as refusals, so they stay correct.

Tool calls:
1. `grep` across `internal`, `cmd`, `docs` and `_lym/landing` for stale references to `forgetRefused`, `swapHeld`, `enterProvision(` and the shortcut and retry way-forward wording. My context shows the edited files but not the rest of the tree or the unchanged summary lines.

I created no throwaway repositories.
