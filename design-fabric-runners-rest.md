# Every verb runs through the runner registry; runRule takes no runner map, and the engine runs git only through gitrepo outside destroy.go and housekeeping.go

`fabric-runners-rest` · Task · enhancement, fabric

Decision record: [Sketch](decision-fabric-runners-rest.md)

Depends on: [`fabric-runners-first`](design-fabric-runners-first.md), [`dead-warpworktreedirty`](design-dead-warpworktreedirty.md)

Filed from the Sketch `fabric-engine-redesign`.

Takes: fabric-runners-first's registry and action fields
Delivers: the rest of D3: the remaining verbs run through the registry, action kinds that run one git effect merge in fabriccore, `runRule` drops its runner map, and every steps struct, runner map, `keepingLastError` and `keepingFirstError` goes. D4's remaining steps: only destroy.go and housekeeping.go run git through `gitexec`, only destroy.go calls `ResetHard`, `gitrepo.New` is called only in the reader, the registry takes the reader's handles so a run opens each repository once a process, and gitrepo gains no destructive or `gc` method; D8 and D9 bound the change
Exports: nothing new; the engine's shape that fabric-engine-comment-cut documents

The part changes these packages:

- internal/fabricengine (about 1000 changed lines)
- internal/fabriccore (about 150 changed lines)
- cmd/lym (about 30 changed lines)
