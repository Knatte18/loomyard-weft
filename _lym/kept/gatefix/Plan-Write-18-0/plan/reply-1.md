Fixed every blocking finding; `lym loom validate-plan` and `lym loom validate-plan --lens-review` both report ok.

- `card-missing-field/30`: added the `ImpactSummary:` field.
- `redundant-file-target/14`: replaced the file entry under Delete with member glyphs for the file's declarations. `waitState` stays under Edit, since it moves.
- `test-tier-unstated/2`, `/22`: reworded the Intent lines so each rig file states only `untagged`.
- `test-tier-unstated/28`: split the line so `dobbyrules_test.go` states only `tier0`.
- `seam-test-unlisted/7`: listed the named seam tests under Uses.
- `doc-go-unlisted/17`: listed `internal/orchengine/doc.go` under Uses.

Left as they are, all informational:

- `create-new-unit`: the new files are intended.
- `caller-uncovered/14` (`resultsOutput.Write`, `resultsOutput.ReceiveResults`): the hits are method names on unresolved receivers. `resultsOutput` is declared in the `farmserve_test` package of the deleted file, and the card deletes it with that file.
