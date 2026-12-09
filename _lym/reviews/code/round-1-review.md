---
verdict: APPROVED
---

Review range: `git diff 8ca2841867059636adfbba4773508201302569f7..HEAD`, which is one commit, `a86120f33`.
The fasit is the decision record alone: the board entry T2 under `## Goal`, labelled `enhancement`, with no `Added after Discussion` entries and no rulings.

The diff makes the change the Goal's `## Expected` asks for.
On a beam's landing, `configChangeNotice` now skips every key whose base and parent values are both `configengine.AbsentValue`, in any module.
That covers `beam.pull_request` and `beam.window_placement` and the Goal's more general rule.
The beam landing is marked by a non-nil `PullRequest.BeamRecord`, which `internal/loomcli/landingdeps.go:94-95` wires only for the pawl recipe.
A task's landing is unchanged, and the existing first row of `TestFinalize_ConfigChangeNotice` still pins that it names `shuttle.model: base absent, tip x, parent absent`.

Focus points, each settled:

- Skip rule against the Goal: it matches. A key the tip removes has a base value, so it is still named. So are a key only the parent holds and a key only the base holds. An unparseable file reaches `unread` before the skip and is still reported.
- Sentinel: both comparisons use `configengine.AbsentValue`, the value `ChangedKeys` writes for a revision that lacks the key.
- Doc comment: every claim holds against the code. It names config keys in full, as `PATTERN-config-key-names` asks.
- New test row: it extends the existing table test, overlaps no other row, uses literal expectations and covers two modules. Nothing to raise under the test-economy rules.
- Ratchet: `wc -l internal/landingshed/finalize.go` gives 1711, the new entry, and the file shrank, as `PATTERN-file-length` requires.
- Commit message: its claim matches the diff. The entry is an enhancement, so no `Root-Cause:` trailer is due, and the range carries no other trailer.
- Change description: its claims match the diff. A `two-way` door fits, since the diff changes only the text of a notice to the orchestrator, with no record format, config meaning or outward push. Blast radius `landingshed` covers what the diff can break.

## Rejected

- code-correctness NIT on `internal/landingshed/finalize.go:976`: a key whose literal value is the string `absent` on both base and parent would be skipped on a beam's landing. Rejected: the collision lives in the `KeyChange` text encoding, which the notice already renders the same way, and no shipped config value is `absent`. Fixing it means changing `configengine`'s public `KeyChange` shape for a case no config produces, which is outside this task's scope.
