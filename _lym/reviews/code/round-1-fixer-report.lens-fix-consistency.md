```yaml
lens: fix-consistency
outcome: reported
```

No findings.

- **F1 and F2 agree with their siblings.** The F2 text in `internal/gateslot/doc.go:84-85` matches the `ChooseMachine` doc in `internal/gateslot/chooser.go:95-96`.
- **No twin left stale.** `moveLine` has one caller, at `internal/gatecli/farmchoice.go:110`, and it passes the pin the same way `weighMachines` does at line 199. The doc comment on `placeTier` in `farmchoice.go` does not describe the move line's reason, so it needs no edit.

Throwaway repositories created: none.

Tool calls made:
1. Grep of `internal/gateslot/*.go` and `internal/gatecli/*.go` for pin-related wording (excluding tests). My context lacked `chooser.go` and any other text on pinning.
