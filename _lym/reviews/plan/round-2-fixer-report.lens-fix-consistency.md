```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F15/F16 plan edits against sibling text.

1. **MEDIUM.** `00-overview.md`, "staged facts" decision, the added list's `boardengine.RootSubject`.
   - `landingshed` cannot fill this fact from the declaring constant without a change no card makes. `landingshedAllowedImports` (`internal/landingshed/seam_enforcement_test.go:21-54`) has no `internal/boardengine`, and `TestToldGeometryInvariant_AllowlistOnly` enforces the list.
   - Today `ownerHaltReason` writes the literal `"root"` (`finalize_owner.go:162`).
   - Card 5, which moves that function, neither edits the allowlist nor mentions `boardengine`. Card 2 adds only `landingcore` to the list.
   - So the decision either cannot be carried out or breaks the guard. Either card 5 must add the allowlist entry (I did not check for an import cycle or a rule against that import), or the decision must say where `landingshed` gets the root name.

2. **LOW.** `00-overview.md`, push tracking decision: "those whose call lines the commit meets keep their old names as bindings".
   - Card 23 step 3 binds all three of `newBareRemote`, `newRepoWithRemote` and `cloneFromBare`.
   - `7fb00112a` rewrites only the `cloneFromBare` call line (`ownbranch_integration_test.go:292`), so the decision reads as covering fewer builders than the card does.

The rest of the change set agrees with its siblings. Card 2's `Stop` bullet matches the new decision text and cards 4 and 5. A grep of cards 10 to 13 for names declared from other packages found nothing that conflicts.

No throwaway repositories created.

Tool calls (1 of 6):
- One Bash call read `landingshedAllowedImports`, grepped `landingshed` for `boardengine` imports, and grepped cards 10 to 13. My context lacked the allowlist and those cards.
