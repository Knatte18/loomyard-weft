---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "Took the fix's second form, a separate list of misshapen lines, and widened its proposed pattern: `^\\s*[-*] \\[[^\\]]*\\]\\(` still skipped `+` and numbered items, a bullet followed by two spaces and a name holding brackets."
  - id: F10
    disposition: fixed-differently
    reason: "fabric-core-records-guards ran on jacquard (its archived seed.json), so `darn writer` would be false. Its weaver journal puts the report's card in a weaver batch and every weaver usage record names claude-sonnet-5-5, so the field reads `fabric-core-records-guards, weaver on claude-sonnet-5-5`. The other fourteen read `Claude, model unknown`: no model for their writer was found in the report, the adding commit or the run record."
  - id: F11
    disposition: fixed-differently
    reason: "Did not compare every row by prefix, which would let any row pass with extra text after its wanted line. The test cuts each failure at `: yaml: ` and keeps exact equality."
  - id: F12
    disposition: fixed
---

## Changes

- F1: the report row of `TestDarnSpec` no longer asserts `status: open`.
  Red-checked: with `reportIndexName` changed to another file name, the row failed on the missing `docs/research/README.md`.
- F2: the report passage applies the preamble only when the index defines one; the comments in `internal/darnengine/spec.go`, `internal/darnengine/doc.go` and `internal/runprofile/doc.go` and the change description say the same.
  After the self-check the passage also stopped listing this repository's preamble fields: the index gives their place and content, and the passage keeps the `open` status and outcome.
- F4: the change description's door is `one-way`.
- F5: the comments in `internal/fabriccli/roleguard.go` and `internal/battenshed/doc.go` name the research run.
- F6: the README says an index outcome may be shorter than the preamble's.
- F7: the check refuses an `unknown` outcome, and a missing `status` or `outcome` is no longer told to write `unknown`; the PATTERN entry states the rule.
  Red-checked: with the refusal disabled, `TestResearchPreamble_FailuresNameTheBreak/UnknownOutcome` failed. No listed report holds the value: the live check passes.
- F8: a successor link must name a file other than the report itself (`linksAnotherFile`).
  Red-checked: with the two conditions removed, the rows `SupersededLinkingItself` and `SupersededLinkingADirectory` failed.
- F9: a list item that opens with a link outside the entry shape fails with its line number.
  Red-checked: `IndexEntryInAnotherShape` failed with the lines not collected, and again with the narrower pattern the review proposed.
- F10: the fifteen `by` fields state the model or that it is unknown.
- F11: the `ExtraField` row no longer pins the decoder's error text.
  Red-checked: with `KnownFields(false)` the row failed. The other rows passed under the unchanged exact comparison.
- F12: the PATTERN entry says `extra` field.

After the round, a comment check rejected a wrapped comment line in `cmd/lym/researchpreamble_test.go` (the F8 helper's comment) and in the header of `internal/fabriccli/roleguard.go` (F5), and ran no test.
Both comments are now one sentence per line, each in its own commit.

The gate passed on `./cmd/lym`, `./internal/darnengine`, `./internal/fabriccli`, `./internal/battenshed` and `./internal/runprofile` before that repair, and on `./cmd/lym` and `./internal/fabriccli` after it.
The loosened assertions of F1 and F11 carry `Loosened-Check` trailers.

## Self-check

- fix-code-correctness, MEDIUM, the F9 pattern misses other list shapes: fixed as proposed (widened).
- fix-consistency, MEDIUM, `.claude/skills/board-policy/SKILL.md` still names profile `docs`: deferred, see below.
- fix-consistency, MEDIUM, the F9 shape rule claims more than the code holds: fixed as proposed (merged with the correctness finding).
- fix-consistency, LOW, the "No config reinterpretation" heading against the one-way door: fixed with own change, retitled to "No migration code for `profiles`".
- fix-proposal, MEDIUM, the F9 pattern misses other list shapes: fixed as proposed (merged).
- fix-proposal, LOW, the report passage still hardcodes this repository's preamble fields: fixed with own change, as under F2.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

- Self-check finding on `.claude/skills/board-policy/SKILL.md`: its lines on benches and studies still name profile `docs`.
  The file is rendered by `lym heddle` and marked never to be edited by hand, and its shipped part follows `internal/heddleengine/board-policy.md`, which this branch already changed.
  What closes it: the orch or the operator renders it again from a build that holds the new policy, after landing.
  The change description now names this stale copy.

## Rulings

None.
