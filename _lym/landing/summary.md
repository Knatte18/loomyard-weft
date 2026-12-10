# Drop the code-tests lens and cap Code-Review at one round

The study in `docs/research/arras-code-perch-yield.md` found that the `code-tests` lens raised no defect in 209 findings:
every one asked for more or stricter tests, against the aim of fewer, broader tests.
It also found that a second Code-Review round adds almost nothing.
This change acts on both findings and keeps the reviewer models as they are.

- `code-tests` leaves the `review-code` fan in `internal/lenses/template.yaml` and `internal/lenses/sets/csharp.yaml`,
  and the example fan in `docs/dotnet-hub.md`.
- In `internal/runprofile/template.yaml`, the `solid` and `wide` profiles drop Code-Review from 2 and 3 rounds to 1,
  with the hard cap at 2, in both their `darn` and `sampler` blocks.
  `speed` and `light` already ran at most one round.
  The template header and `internal/runprofile/doc.go` state the one-round cap.
- The study's metadata and `docs/research/README.md` mark it acted on.

## Design decisions

- The `code-tests` lens definition stays in `internal/lenses/template.yaml`, so a hub fan that still names it loads.
  `TestConfigTemplate_DecodesAndIsSelfConsistent` now counts it as a procedure lens no seeded fan names.
- The profile-reconcile tests in `internal/configcli` and `internal/hubreconcile` plant an older template by string replacement.
  Since `solid`'s `darn` block now reads the same as `light`'s, `solidDarn` is defined as `lightDarn`:
  the first replace turns `light`'s block solo, so the second replace finds `solid`'s.
  Their expected reconcile lines follow the new template values (`hard_max_bounces: 4 -> 2`, template `max_bounces` 1).
- `internal/loomcli/riskbudget_integration_test.go` expects the high-risk `wide` profile's Code-Review budget of 1 round under a cap of 2.

## To check by hand

- A hub whose own lenses config lists `code-tests` in its `review-code` fan keeps running it; nothing in this change removes it there.
- A hub whose profiles file tuned `solid` or `wide` Code-Review rounds but left the hard cap at the template's value
  ends with its rounds above its hard cap.
  Reconcile keeps the tuned `max_bounces` but moves the untouched `hard_max_bounces` to the new template's 2:
  the reconcile tests expect `max_bounces` 5 under `hard_max_bounces` 2 on such a hub.

## Merge danger

**Door:** two-way
**Blast radius:** code-review
