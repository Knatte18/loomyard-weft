# One runner registry per fabriccore action kind, with the ownership token store and the destructive runners in destroy.go, used by the first verbs

`fabric-runners-first` · Task · enhancement, fabric · starting · Worktree-Create

Decision record: [Sketch](decision-fabric-runners-first.md)

Depends on: [`fabric-reader-rest`](design-fabric-reader-rest.md)

Filed from the Sketch `fabric-engine-redesign`.

Takes: the reader's handles; fabriccore's `ActionKind` constants in action.go and the per-verb runner maps, of which `ActionRefDelete` alone has ten verb-owned runners
Delivers: D3's registry: one runner per action kind taking the reader's handles, each action carrying every input its runner needs as fields fabriccore sets, a difference between two verbs' runners of one kind set as an action field by the core, and a runner's produced facts written to the snapshot fields the core declares for its kind; the engine-private ownership token store beside `Mutations`, keyed by creation, which an inverse action names for destroy.go's gate; every destructive runner, a hard reset included, in destroy.go through its gate; each runner recording the mutation entries today's code records for the same effect. The verbs fabric-reader-first moved pass the registry to `runRule` and lose their runner maps and steps structs; `runRule` keeps its parameter for the rest; D8 and D9 bound the change
Exports: the registry and the action input and produced-fact fields in internal/fabriccore that fabric-runners-rest completes

The part changes these packages:

- internal/fabricengine (about 1150 changed lines)
- internal/fabriccore (about 300 changed lines)
- cmd/lym (about 30 changed lines)
