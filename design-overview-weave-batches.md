# Runs overview shows the Weaver batches: cards, time and tokens

`overview-weave-batches` · Task · enhancement, batten, weaver, webster · running · Code-Burler-Review

## Operator request (2026-12-06)

While an arras run is at its Weave row, the runs overview (`lym batten overview`, `internal/battencli/overview.go`) should show much more about the Weaver's work:

- the number of batches;
- which cards each batch holds, and the number of cards;
- how long each batch, and each of its agents, has taken;
- the tokens each batch and agent has used.

## Work

Read what the Weaver and webster already record per batch (`weaverengine`, `websterengine`, `_lym/webster/state.json`) and the usage records lym keeps per session.
Draw those figures in the run's cell of the overview while Weave runs, and keep the finished batches' figures once they end.
Add no new recording where an existing record already holds the figure.
