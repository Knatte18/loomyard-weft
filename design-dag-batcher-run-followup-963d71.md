# Declared card dependencies in the plan format

`dag-batcher-run-followup-963d71` · Task · enhancement, webster · running · Code-Burler-Review

Issue #440 asked that the batcher never place a card in a batch ahead of the cards it depends on, either by inferring the dependency or by a plan check that rejects undeclared ones. Task dag-batcher-run-stops infers what a card's refs signal, including an edge around refs the plan's language cannot parse. A dependency no ref expresses, such as one card relying on another card's measured figures, still gets no edge. Closing that needs a declared-dependency field in the plan format, a plan check that rejects a card whose undeclared dependency it can detect, and the dag batcher honouring declared edges. The plan format has no such field today, so this is a format change for its own task.

The arbiter of run dag-batcher-run-stops left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: Accept the gap. The dag batcher orders cards by the dependencies their refs signal, including the new edge around a card that names an unparsed glyph ref. A dependency no ref expresses stays invisible to the batcher, as the landing summary states. This run adds no plan check for undeclared dependencies.
