# Instructions: under full autonomy the orch releases bug fixes itself; timed gate calls pin a host

`full-auto-orch-releases` · Task · enhancement, orch, dobby, board, stencil

Depends on: [`hub-event-writers`](design-hub-event-writers.md)

Darn bundle of instruction changes (operator, 2026-12-03: mix everything together for fewer runs).

# Part: full-auto-orch-releases

### Seen (2026-12-03)

Under `beam.autonomy: full` the orch still put the dobby's bug triage (B1, B2, B3) to the operator and waited for a release.
The operator: "If you are in full auto, everything should happen in full auto. If you stop and ask for approval, it is not full auto."
The board policy holds that only the operator promotes and releases a task, and the role's full-autonomy rules do not lift that.

### Idea

Under `full`, the orch triages the dobby's bug notes and promotes and releases them as darn tasks itself,
bundling by package as the board policy says, and reports what it released afterwards.
The board policy and the orch's full-autonomy role say so, and the dobby's triage notice under `full` asks the orch to release, not to propose.
Larger calls stay with the operator: motif or project work, design choices, and anything a severe halt covers.
