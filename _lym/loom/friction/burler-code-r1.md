# Fixing code review round 1 of the orch drift-defer change

The first `lym gate test --guards` run failed on the change under review, with only the F1 docs edit on top: `sandboxhub.Permits` had lost its only production caller, so the reachability guard in `cmd/lym` failed.
The review did not raise it, so the fix had to be made outside the findings before any commit could go green.

`lym loom lint-comments` refused hand-wrapped comment lines that broke at a comma inside a sentence, three times, and each refusal cost a second gate run.
