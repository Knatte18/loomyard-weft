```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix change set for consistency with its surroundings (lens fix-consistency).

**LOW** — `docs/overview.md:1096`, the line "`lym area show` prints the area's contract, read from the ruleset the area applies". Finding F3 was fixed in `docs/area-contract.md` and in `showCmd`'s Long text, but this twin still says the contract is read from the ruleset the area applies.
- Evidence: `describeArea` computes `areaengine.Ruleset(geom, file)` fresh from the current area file and machine. The fixed text says the contract comes from the area file and machine "as they stand when the command runs", and that a running area keeps its own ruleset until restarted.
- Fix: reword `docs/overview.md:1096` to the same claim, for example "computed by the same code that builds the area's ruleset".

No other inconsistencies found:
- `internal/areacli/doc.go` still says "show reads nothing in the hub for it", and F1's change keeps that true.
- The `describeSession` doc comment matches F5's `RequireWarpWorktree` refusal.
- The `docs/area-contract.md` farm-folder sentence matches the doc comment "named whether or not it exists".
- `TestRuleset`'s `ContractOf` subtest reuses the geometry and file `contract_test.go` built, with the same expected lists.

Throwaway repositories: none created.

Tool calls:
1. `grep` of `docs/overview.md`, `internal/areaengine/doc.go` and `internal/areacli/doc.go` for "same ruleset", "reach the home folder" and "contract". My context lacked the sibling docs.
2. `sed` on `docs/overview.md` lines 1092-1100, to read the full text of the sibling line the grep found.
