# The snapshot reader serves pull, push, commit, merge, handover, replay, bolt, anchor change, landing and the exported reads

`fabric-reader-rest` · Task · enhancement, fabric · starting · Worktree-Create

Decision record: [Sketch](decision-fabric-reader-rest.md)

Depends on: [`fabric-reader-first`](design-fabric-reader-first.md)

Filed from the Sketch `fabric-engine-redesign`.

Takes: fabric-reader-first's reader and field registry
Delivers: the rest of D2: pull, hub pull, bolt pull, push (classified, anchored, parent tips), commit of records, merge and its lifecycle, handover, replay, code-tip settle, anchor change and landing read through the reader; a field whose read fetches fetches its side at most once a phase and again only when `Reread` names it, a rejected push and a core backoff wait included, while a by-SHA or by-ref tip fetch stays a separate typed read; the working tree's status one `git status` per side and phase; the exported reads no verb runs through `runRule`, the run listing's among them, use the reader built for the call; a detached child reads its own snapshot under its own lock; every per-verb read closure and `*reads.go` reader is deleted; D8 and D9 bound the change
Exports: nothing new beyond fabric-reader-first's reader

The part changes these packages:

- internal/fabricengine (about 1100 changed lines)
