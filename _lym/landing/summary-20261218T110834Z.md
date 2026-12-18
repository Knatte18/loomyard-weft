# Name the parked tasks in the raddle filing notice

The notice a raddle filing sends once it has filed its entries always said that every filed task is released, "bar one under a park",
whether or not any filed task stood under a park.
A reader relaying that line took the clause as a fact about the filing.

The notice now names each filed task that stands under a park, and leaves the park clause out when none does:

- none parked: `...; every filed task is released; each starts once the tasks it depends on have landed`
- some parked: `...; every filed task is released, bar those under a park, each released once its park lifts: part-b; each starts ...`

## Changes

- `internal/loomshed/raddlefile.go`: `RaddleFileDeps` gains a `Parked` seam that returns, in their order, the slugs among those given that stand under a park.
  `finish` asks it for the filed tasks right before it sends the notice, so the line reflects the parks as they stand then,
  including a beam's tasks released in the same step.
  A failed read halts the row with the usual resume way forward, before the notice is marked sent.
  `raddleFiledNotice` takes the parked slugs and renders the clause only for them.
- `internal/loomcli/raddlewiring.go`: the live `Parked` reads every entry and answers each slug through `boardengine.NewParks`,
  which counts a park on the entry itself or on an enclosing project.
- `internal/shedrecipe/entries_raddle.go`: `RaddleFile.Parked` joins the required seams; the shedrecipe test fixture and `envkit` fill it.
- `internal/loomshed/doc.go`: the package doc states what the notice says about parks.

## Design decisions

- The parks are read at notice time through a seam, rather than returned by the filing write.
  A retry after a crash skips the filing write and still sends the notice, so a write-time answer would be missing on that path.

## Tests

`TestRaddleFile/NoticeNamesTheParkedTasksAlone` pins the exact notice with no task parked and with one parked.
It does not compile against the old code, which has no `Parked` seam, and the old fixed clause fails its no-park row.

## Merge danger

**Door:** two-way
**Blast radius:** loomshed
