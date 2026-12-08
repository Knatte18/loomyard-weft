```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: checks that the change set agrees with its siblings and that no changed text left its twin unchanged.

**MEDIUM: docs/area-contract.md, restored `### First boot` section, step 1 ("With the area started, run `lym reed attach`…")**
The restored section names a step no one can carry out today, and it contradicts the opening of the same page.
- Evidence: docs/area-contract.md:8-9 says "`lym area start` refuses, and so does a hub start while `area.enabled` is on: no hub runs in an area until lym hands its area to tenter."
- The rewritten docs/overview.md lines 1099-1101 say the same about `lym reed attach` from a host shell.
- So steps 1 and 4 (`lym beam start` again) describe a flow that ends at the confinement refusal.
- The section could keep the login rule and state that the walk applies once an area can start.
- The overview's pointer at "[area-contract.md] walks through an area hub's first boot" should then stay true.

**LOW: internal/areacli/guard.go:34-37, `exemptInvocations` doc comment, left as it was**
This comment is the twin of the way-forward text the fix removed, and it still says the old thing.
- The comment still reads "The beam start is exempt so that it starts the area and runs inside it, as BeamStartFromHost does."
- The F2 fix removed that same promise from the refusal's way forward, and the rewritten overview says a host `lym beam start` refuses with `lym area start`'s refusal.
- The F2 and F3 fixes leave this sibling describing a start that no longer happens.
- Evidence: grep hit internal/areacli/guard.go:37, and internal/areacli/doc.go:88 says the same of `BeamStartFromHost`.

No other twin was missed:
- `hubServerWayForward` has no other reference.
- No doc outside the research index still claims `lym area session` acts.
- The summary.md "What refuses" lines agree with the F2 and F6 code.

I created no throwaway repositories.

Tool calls:
- One grep across `.go` and `.md` files for "run inside the area", `BeamStartFromHost`, `hubServerWayForward` and "area session". My context held only the files the findings named, not their siblings across the repository.
