# validate-plan falls back to the import-path scan when no gate slot frees within a minute

`validate-plan-slot-wait-fallback` · Task · bug, loom, quarry, gate · draft

Imported from [issue #532](https://github.com/Knatte18/loomyard/issues/532).

**What happened.** From the note: "`lym loom validate-plan` could not get a gate slot within its one-minute wait on two tries and fell back to the import-path scan for caller-uncovered."

**Why it is abnormal.** On a busy hub the caller-uncovered check silently depends on load: the plan is judged by the weaker scan instead of the intended one, and a retry hits the same limit.

**What to do.** Queue for the slot longer, or run the check without a gate slot, and make the result say clearly that it is the weaker one.

Provenance: test-cut-cli-misc/burler-plan-r1.md
