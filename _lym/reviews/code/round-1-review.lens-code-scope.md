```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to a Goal point of the decision record.

Decisions (from the board entry's `## Goal` → Idea; the record has no `Added after Discussion` entries):
- G1: name the parked tasks in the line.
- G2: leave the clause out when no task is parked.

Per change:
- **C1**: `raddleFiledNotice` takes `parked` and adds the park clause, with the slugs, only when `parked` is non-empty (`internal/loomshed/raddlefile.go:624-630`). This builds G1 and G2.
- **C2**: the `Parked` seam on `RaddleFileDeps` (`raddlefile.go:93-94`), and `finish` building the part slugs, calling `Parked` and halting on its error (`raddlefile.go:583-591`). Forced by C1, which needs the parked slugs from the board at notice time.
- **C3**: the live `Parked` in `internal/loomcli/raddlewiring.go:271-288`, which reads `ListTasksFull` and tests each slug with `boardengine.NewParks(...).Of`. Forced by C2, since it is the production seam.
- **C4**: `{"RaddleFile.Parked", deps.Parked}` in the required seam list (`internal/shedrecipe/entries_raddle.go:126`), plus filling `Parked` in `internal/shedrecipe/fixture_test.go:158` and `internal/testkit/envkit/envkit.go:450`. Forced by C2, because every `RaddleFileDeps` constructor needs the new seam.
- **C5**: one line in the `internal/loomshed/doc.go:197` package doc saying what the notice says about parks. Forced by C1, which changes the behaviour the package doc describes.
- **C6**: the fixture's `parked` field, its `Parked` seam, and the `NoticeNamesTheParkedTasksAlone` table test (`internal/loomshed/raddlefile_test.go:76-77, 134-136, 274-296`). Forced by C1 and C2; it pins G1 and G2.

Per decision:
- G1 is built by C1, carried by C2 and C3, and tested by the `OneParked` row of C6.
- G2 is built by C1 and tested by the `NoneParked` row of C6.

Findings: none. Every change traces to G1 or G2 or is an edit a traced change forces. No Goal point is left unbuilt. The diff makes no change outside the Goal: release behaviour, the filing write and the other notices are untouched.

Tool calls: none; the inherited context held everything this lens needed.
