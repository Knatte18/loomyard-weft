---
verdict: CONTINUE
rationale: "Round 3 carries three BLOCKING design findings (F25, F26, F27), each on a new key, while the five prior findings are resolved; no key open in an earlier round is still open, so the loop is progressing and not circling."
---

F25, F26 and F27 are each BLOCKING, which by itself requires another round.
I relabelled none of them.
F27 cites the declared text of `PATTERN-child-processes`, so it stays BLOCKING and design-class.

F25 concerns host secrets in the environment, as the earlier key `server-environment-inherits-host-secrets` does.
I filed it under a new key because the gap is the launcher's own environment, not how the server's is built.
That earlier key is not in the facts' list of keys open in an earlier round, so the mapping does not affect the verdict.

F26 is also filed under a new key and not under `unpinned-tmux-bus-and-pidfd-facts`.
It says the liveness check lets a wrong sender through, which is a design fault and not a missing pin.

The latest review has no `## Focus departures` section, so there is nothing to ratify.
No `PATTERN` entry conflicts with this prompt.
