# Weave plan-level verify stop names no failing test and no other cause

`weave-verify-stop-no-cause` · Note · bug, weaver

Imported from [issue #543](https://github.com/Knatte18/loomyard/issues/543).

**What happened.** A run halted `blocked` at Weave twice with a plan-level verify stop that names no failure: first after 2 verify fixers, later after 3.

> the plan-level verify stopped: every verify fixer is spent (3 ran) and the verify still does not pass. The verify command exited with code 1 and named no failing test.
> way forward: fix what the stop names, then re-step the Weave row

**Why it is abnormal.** The verify fails, yet the stop gives no cause, only a log path, and its way forward says to fix what the stop names when it names nothing. Fixers were spent on a failure with no named target.

**What to do.** When the verify exits non-zero with no failing test, extract the failing step (budget finding, vet, lint, build, host refusal) or the log tail into the stop reason. Start no fixer for a failure that no source edit can fix.

Provenance: test-cut-landing-fabric/loom-halt.md, test-cut-landing-fabric/loom-halt-2.md
