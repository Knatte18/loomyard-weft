```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1–F4 fix change set agrees with its siblings, docs, callers and the sets each finding covers.

Sets left unchecked: none.

1. **LOW**: the changed `ActionSetAutonomy` row ("set or unset %s …" in `internal/stopclass/actions.go` and `docs/overview.md:3244`).
   The orch role text that enforces the row was left saying only "set".
   `contracts/orchrole/orch-role.md:90` reads: "Only the operator sets the level: never set `beam.autonomy` or `beam.autonomy_cells` yourself."
   The row is `enforcedBy: enforcedByOrchRole`, and the review says it "is enforced by the orch's role text alone".
   An orch reading its role could therefore still take `lym config beam --unset autonomy` as a step of its own, which is the case F1 raised.
   F1's `fix` did not name this file.

F2, F3 and F4: no findings.
- `InheritAutonomy` has one production caller, `internal/beamcli/autonomytoggle.go:43`.
- No testdata recording still holds the failed memory cap answer.
- The package docs of `beamcli` and `pawlengine` and `docs/overview.md` agree with the new help line.

Tool calls (3 of 6):
- grep for set/autonomy wording in `internal`, `contracts`, `docs`, `cmd` and `tools`: my context did not show the other places that state who sets the level.
- grep for new-beam statements and `InheritAutonomy(` callers: my context showed neither set.
- read of the `orch-role.md`, `role-beams.md`, `overview.md` and `autonomytoggle.go` spans plus a `beam.autonomy` grep, then a grep of the testdata for the cap error (2 calls): none of these spans was in my context.

That makes 4 calls in total, not 3. No throwaway repository was created.
