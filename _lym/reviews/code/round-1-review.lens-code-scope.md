```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record.

**Decisions.** The decision record has no plan and no `Added after Discussion` entries. Its goal points under `## Goal` (decision-record.md:4–6):

- **G1:** Close the gap. Walk every directory beneath a guarded directory and append-test every regular file there.
- **G2:** Before that lands, time the walk on a real account's plugin tree cache against the check's timeout.
- **G3:** The gap is stated in five places: the outcome in `docs/research/llm-code-run-unconfined.md`, its `docs/research/README.md` entry, the `internal/shuttleengine` package doc, and the `internal/tenting` `Check` and `probeScript` docs. Closing the gap makes those statements false, so they need rewriting.

**Changes and what each traces to:**

- **C1:** The `probeScript` walk in `internal/tenting/tenting.go:137-150` (`walk`, `uid`, `beneath`) and the new check at :182-184. Traces to G1.
- **C2:** `probeScript` `writes()` moves from `( … )` subshells to `{ true …; }` with `set -C`/`set +C` (tenting.go:109-121). `opens` and `writes` now sit in the `probe` string, which is eval'd so the walk can reuse them (tenting.go:109, 136-141). Forced by C1: the walk re-runs these functions in `find`'s `sh -c` batches. Dropping the subshell keeps each entry fork-free, which is what keeps the walk under the 30 s timeout of G2.
- **C3:** The deep-path row and the `deepFile` content check in `internal/tenting/probe_test.go:26, 74-92, 134`. Forced by C1, as the test of the new behaviour.
- **C4:** The refusal text in `internal/shuttleengine/tenter.go:262` adds ", or a file or directory beneath". Forced by C1: the refusal now fires for grants on paths beneath the ones it names.
- **C5:** The rewritten docs: `probeScript` (tenting.go:93-97), `Check` (tenting.go:556-558), `internal/shuttleengine/doc.go:70-71`, and the outcome text in `docs/research/llm-code-run-unconfined.md:26-29` and `docs/research/README.md:354-357`. Traces to G3.
- **C6:** The timing sentence in both research files ("8,841 entries … 0.4 to 0.7 s against the check's 30 s timeout") and in the commit message. Traces to G2.

**Each decision and the changes that build it:**

- G1: C1, with C2, C3 and C4 forced by it.
- G2: C6. The measurement is recorded in the commit message, the summary's table and the two research files.
- G3: C5. A grep finds no leftover "probed at its own path alone" statement in the five sites.

**Findings:** none. Every hunk traces to a goal point or is forced by a traced change, and every goal point is built by at least one change. No `Pattern-Departure:` trailer is needed.

Outside my lens, for the handler: the commit message says G2 was timed on "a copy of a Claude account's plugin tree … with every write failing as under a denying tent". That is a simulation, not the shipped `probeScript` running inside tenter. Whether that is valid evidence falls under the rubric's "A measurement that skips the changed path", which the handler or the correctness lens owns, not scope.

Tool calls: none. Throwaway repositories created: none.
