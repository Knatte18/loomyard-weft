# Card 1 — pytest-tier-config

**Create:**
- `plan:internal/gateslot#CounterPytest` -> `const CounterPytest = "pytest"`
- `plan:internal/gateslot#ResultsJUnit` -> `const ResultsJUnit = "junit"`

**Edit:**
- `internal/gateslot#Tier`
- `internal/gateslot#decodeTier`
- `internal/gateslot#TestLoadConfig`
- `internal/gateslot/template.yaml`

**Uses:**
- `internal/gateslot/doc.go`

**Intent:** Let a tier declare `counter: pytest` with `results: junit`, the config half of D3.
`CounterPytest` names the counter value and `ResultsJUnit` the `Tier.Results` value that makes the gate ask pytest for a JUnit XML file.
`decodeTier` accepts `pytest` beside `go-json` and `vstest`.
A `pytest` tier must set `results: junit`, since its counts come from that file alone:
the refusal reads `config key "gate.tiers.<tier>.counter": "pytest", but no results junit is set; want results junit, ...`
in the shape of the other `refuse` lines, with the way forward to set it.
`results: junit` needs counter `pytest` and `{args}` in the command, the same two checks `ResultsTRX` makes against `vstest`,
since the gate puts its `--junit-xml` word at the front of `{args}`.
The missing- and unknown-counter refusals now name all three counters (`want go-json, vstest or pytest`),
and the unknown-results refusal names both values (`want trx, junit or no results`).
`grep -rn "want go-json or vstest\|want trx or no results" internal` finds the rows of `TestLoadConfig` that assert the old text;
they take the new text, and new rows cover:
a pytest tier with results junit and `{args}` loads;
a pytest tier with no results is refused;
results junit on a vstest tier is refused;
results junit on a command with no `{args}` is refused.
`Tier.Counter`'s and `Tier.Results`' doc comments name the new values,
and `template.yaml`'s comment lines for `counter` and `results` describe `pytest` and `junit` beside `vstest` and `trx`.
The rows add under 0.05 seconds to one `tier0` run.

**ImpactSummary:** One validation function and its config doc gain a third counter and a second results value; only `TestLoadConfig`'s refusal rows change text.
