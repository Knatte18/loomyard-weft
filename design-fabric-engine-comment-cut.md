# The engine's comments keep only contract and reason, doc.go documents the package, and PATTERN-fabric-core and PATTERN-gitrepo-client-boundary follow the design

`fabric-engine-comment-cut` · Task · enhancement, fabric, pattern · draft

Decision record: [Sketch](decision-fabric-engine-comment-cut.md)

Depends on: [`fabric-runners-rest`](design-fabric-runners-rest.md), [`tests-broad-not-every-corner`](design-tests-broad-not-every-corner.md), [`beam-pull-request-modes`](design-beam-pull-request-modes.md)

Filed from the Sketch `fabric-engine-redesign`.

Takes: the engine as fabric-runners-rest leaves it; PATTERN.md and `pattern/PATTERN-fabric-core.md` after tests-broad-not-every-corner and beam-pull-request-modes land
Delivers: D6: engine comments cut to a function's contract where name and signature leave it open and a non-obvious reason, rule detail that lives in the core removed, and `doc.go` documenting only the reader, the runner registry, the guard and lock placement and the seams. D10: PATTERN-fabric-core's line and background take D2, D3 and D7, drop "fabric's tests import no module above fabric" and the rule that a narrow engine test whose rule a core row covers is deleted, with the Tests section rewritten to D7; PATTERN-gitrepo-client-boundary's line and background state that fabric parses no git output, gitrepo and dotgit do
Exports: nothing

The part changes these packages:

- internal/fabricengine (about 300 changed lines)
- PATTERN.md (about 4 changed lines)
- pattern (about 60 changed lines)
