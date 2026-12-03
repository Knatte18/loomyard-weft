# beam status -vv reads the dobby's saved listing, so it measures nothing about run listing

`beam-status-vv-saved-listing` · Task · bug, dobby, cli · running · Code-Burler-Review

Imported from [issue #386](https://github.com/Knatte18/loomyard/issues/386).

## What happened

A run's decision record named `lym beam status -vv` as the call that measures the cost of one run listing.
With the prime's dobby live, that command reads the dobby's saved listing record and builds no run listing of its own.
Six calls started no git process, so the CPU table first taken this way measured nothing about the change under test.

The decision, the first measurement and two reviews all missed it.
It showed only when the `execve` calls were counted, during the fixing of code review round 2.

## Why it is abnormal

A command prescribed as a measurement took a path that skips the work being measured, and the result passed as evidence.
Anyone timing run listing through `lym beam status` on a hub with a live dobby can draw the same false conclusion.

## What to do

- Make `lym beam status -vv` state whether it built the run listing itself or read the dobby's saved record, and the record's age.
- Consider a way to force a freshly built listing, for measurement and debugging.
- Consider having the Discussion and review guidance require evidence that a prescribed measurement exercises the changed path.

Provenance: task `fabric-branch-and-handle`, note `burler-code-r2.md`.
