<!-- This is the Plan-Write prompt's paragraph on the snapshots of the dependencies a run plans ahead of.
     internal/loomengine's PlanTable fills it into loom-template-plan's ahead_snapshots marker
     while the run's plan-ahead record exists and is not marked merged; otherwise that marker renders as nothing.
     snapshot_dirs is the list of snapshot directories, one bullet each.
lym-stencil: sha256=c9fedca740f9b96c9990cb90baf9c2acdaae9815db3e05d579f68fa1ea95add2 build=055ad6cdef701a1c5d428abaf31314b6ed4266bf time=2026-12-02T10:08:54Z -->

This run plans ahead of dependencies that have not landed yet.
Each directory below is one dependency's snapshot:
its decision record and its approved plan, as its records branch held them.

{{.snapshot_dirs}}

Read each snapshot as design context your plan builds on, never as scope.
The decision record stays your only source of scope and of the decisions your plan carries out,
and no card carries work a snapshot plan holds.
A snapshot plan creates symbols and files the tree does not hold yet, and the plan gate reads each of them as present.
Name such a symbol by its plain glyph or path, never by the dependency's `plan:` handle:
write `<unit>#<Member>` for the dependency's `plan:<unit>#<Member>`.
A card may rename a member a snapshot plan creates through a `Create` declaration;
a member it creates any other way, as a glyph `Create` target or a `Rename` `New` side, is renamed only after that dependency merges.
