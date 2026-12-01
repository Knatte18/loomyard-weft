# Card 10 — pattern-close-out

**Create:**
- `pattern/PATTERN-fabric-core.md`

**Edit:**
- `PATTERN.md`
- `pattern/PATTERN-fabric-boundary.md`
- `cmd/lym#testOnlyCodeAllowed`

**Uses:**
- `plan:internal/fabriccore#TestFabricTests_ImportNothingAboveFabric`
- `plan:internal/fabriccore#TestFabricProduction_ImportsNothingAboveFabric`

**Intent:**
The two PATTERN changes the decision record declares land here, beside the guards they cite (D9).

In `PATTERN.md`'s "Fabric and git" section, `PATTERN-fabric-boundary`'s line becomes, whole:

```markdown
- `PATTERN-fabric-boundary` — Changing fabric or running git on warp or weft: fabric is `fabricengine`, `fabriccore`, `fabriclayout` and `fabriccli`; only `fabricengine` runs git; all but `fabriccli` import nothing above fabric; fabric learns nothing of IDEs, shuttle, shed, the board or heddle. (test) — [background](pattern/PATTERN-fabric-boundary.md)
```

and the new entry follows it directly:

```markdown
- `PATTERN-fabric-core` — Deciding a fabric verb: rules only in `fabriccore`, from a phased snapshot to an action list, no git or I/O, tested at tier0; `fabricengine` reads and runs them under the verb's locks; fabric's tests import no module above fabric; seams speak fabric's vocabulary. — [background](pattern/PATTERN-fabric-core.md)
```

Both rule texts are under the entry cap, and the two lines grow the overview by about 450 bytes, well inside its headroom.

`pattern/PATTERN-fabric-boundary.md`:
its opening line takes the new rule text;
its "Fabric isolation" section names fabric as the four packages, says `internal/fabricengine`, `internal/fabriccore` and `internal/fabriclayout` import nothing above fabric, defines "above fabric" as D12 does,
and says `internal/fabriccli`'s imports of modules above fabric stay the debt the section names, extended only by the seam installer's imports of the adapters it installs (D13);
"Held by review alone; no test enforces it." gives way to the two guards that enforce the import rule, `TestFabricTests_ImportNothingAboveFabric` and `TestFabricProduction_ImportsNothingAboveFabric`, while knowing nothing of IDEs, shuttle, shed, the board or heddle beyond imports stays held by review.

`pattern/PATTERN-fabric-core.md` is the new entry's background, in the shape of the other background files (the rule line, then its sections):
the snapshot of plain data read in phases where today's code reads, each answer a refusal, an action list or a request for the next phase (D2);
the action list whose list ends at an answer a rule branches on, the outcome classes the engine maps errors to, and the wait action (D3);
the guards, locks and the mutation record staying in the engine at execution (D4);
the detached children as verbs of their own, handed facts and verdicts and never an action list (D2);
the required and optional seams in fabric's vocabulary, the one installer and the sequential rule for a test that sets one (D13);
and the tests: the core at tier0 only, the engine's tests per action kind and per flow shape, and fabric's tests importing nothing above fabric, held by `TestFabricTests_ImportNothingAboveFabric` (D6, D12).
It names the core's output the "action list" and its input the "snapshot", never a plan (D11).

The fabric-core chain's temporary test-only-code allowance closes here, as this is the chain's last part.
No fabric-core chain entry stands in `testOnlyCodeAllowed`: `internal/farmwire.Mux.Register` is a farm part's, and `internal/fabricengine.IsPushRejected` is a permanent entry.
So the var's doc comment keeps its temporary kind of entry for the farm parts alone, dropping "a fabric-core chain part or".
`pattern/PATTERN-test-only-code.md` holds no allowance text for the chain and needs none, so that file is not changed.

**ImpactSummary:** documentation only: `PATTERN.md` and two `pattern/` background files state the fabric boundary and the core rules, and `testOnlyCodeAllowed`'s doc comment drops the closed chain; no behaviour changes.

**Commit:** 10: PATTERN: fabric-boundary names fabric's four packages; add fabric-core
