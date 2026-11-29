# The landing queue's session-turn rows drive the real resolver and seats over llmrec worlds

`queue-rows-on-llmrec` · Task · enhancement, loom · draft

Decision record: [Sketch](decision-queue-rows-on-llmrec.md)

Depends on: [`llmrec-landing-scenarios`](design-llmrec-landing-scenarios.md), [`weaver-tuning`](design-weaver-tuning.md), [`pause-lift-own-stops-only`](design-pause-lift-own-stops-only.md)

Filed from the Sketch `recorded-llm-session-standin`.

Takes: the four recorded scenarios and their kit definitions from llmrec-kit-seams and llmrec-landing-scenarios, and the no-recording world
Delivers: D7 whole in internal/loomcli: the rows on resolvingShuttle, fixingSeats, spentFixerSeats, finalizingSeats, the default seats and the fix-review rows moved onto llmrec worlds in a file whose build constraint compiles it only on the recordings' OS; failingGate and culprit as package-level helpers; the bisect row kept on fail.txt; every moved row's model choice and turn limit from the kit; the no-recording world as the deps' default; no shedfake shuttle, fixer seat fake or exception comment left in finalize_queue_integration_test.go.
Exports: none

The part changes these packages:

- internal/loomcli (about 900 changed lines)
