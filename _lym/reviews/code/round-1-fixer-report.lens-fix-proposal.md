```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals the fixer carried out (F2, F3, F4, F7).

**LOW: `internal/farmserve/doc.go`, the sentence added for F2.**
"It removes GOTMPDIR too, so a sent one cannot point a run's temp files outside the run." follows "A command that sees one starts in a scope of that bus, which the farm has none of." The nearest subjects for "It" are "A command" and "the farm", but the thing meant is the override set, named two sentences earlier. Read as written, it says the command or the farm removes `GOTMPDIR`. Naming the subject fixes it: "The override set removes GOTMPDIR too, …".

I found nothing wrong in the proposals themselves:
- **F2:** `FinalEnv.Apply` drops sent and tier-env entries named in `Unset`. The earlier grep showed no `gaterun` code outside tests naming `GOTMPDIR`, so nothing there relies on setting it. `slices.Clone` keeps `sessionBusEnv` unmodified, and removing the variable in a .NET run does no harm.
- **F3:** both rewritten comments still give the reason for the cap without the host figure, and the over-cap bound is still stated beside the constants.
- **F4:** `gate` is one word naming what can break, as the final-summary spec requires (`loom-final-summary-spec.md:44`), and the farm server is part of the gate.
- **F7:** on Linux `!killed && err == nil` covers the unread start time, as well as a group that has already gone. On Windows it warns on each cancel that wins this race, which is accurate because no process group is killed there.

Tool calls:
1. Grep for "Blast radius" in `internal`: my context lacked the definition of the label's value.
2. Read part of `summaryparser/description.go` and grepped the specs and stencils for "radius": my context lacked the validator's rule and the spec's meaning of the word.
