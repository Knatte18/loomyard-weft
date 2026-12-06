# Card 8 — dobby-question-chase-id

**Create:**
- `plan:internal/dobbyengine#QuestionChaseID` -> `func QuestionChaseID(line string) (int64, bool)`
- `plan:internal/dobbyengine#TestQuestionChaseID_ReadsAQuestionStallsChaseLine` -> `func TestQuestionChaseID_ReadsAQuestionStallsChaseLine(t *testing.T)`

**Edit:**
- `internal/dobbyengine#daemon.chaseLine`

**Extends:**
- `internal/dobbyengine/doc.go`

**Intent:** Let the module tell a `[dobby chase]` line about a question it has forwarded, so it takes that line as no new item (D3).
The chase line's format is `dobbyengine`'s, so its reader lives beside its writer.
`chaseLine`'s question case builds its opening, `[dobby chase] <slug> <key>: the question #<id>`, from one named format string that `QuestionChaseID` parses back.
`QuestionChaseID` answers the question id a question stall's chase line names, and false for any other line, chase or not.

`doc.go`'s knock-off section gains one sentence: a question stall's chase line goes through the Orch seam, which the hub wiring hands to the autonomy module, and `QuestionChaseID` reads its id.

`TestQuestionChaseID_ReadsAQuestionStallsChaseLine` is tier0 (under 0.01 seconds added to one tier0 run), in package `dobbyengine`.
It renders the chase lines of a question stall with `QuestionID` 42 and of a driver stall through `(&daemon{}).chaseLine`, which reads no seam for those kinds.
It checks 42 and true for the first, false for the second, and false for a run notice line.

**ImpactSummary:** One method's question case now uses a named format; its output is unchanged, so `TestKnockOffs_StallChase` and every chase reader see the same line.
