```yaml
lens: leanness
outcome: reported
```

Task: review the decision record and support log through the leanness lens, looking for content to move or cut.

**MEDIUM — D2, a rejected alternative sits in Decisions.** The sentence "No core package is added: every one of these tests is already `tier0` or spawns no git, so a split package would buy no tier" argues against an option the design did not take. The spec says Decisions carry the decision and its rationale only, and a rejected alternative goes to the support log, which already has it as "A `shuttlecore` package for the moved rules". Fix: keep the constraint the plan writer needs, that rules stay in their own package under the engine's directory, and cut the "would buy no tier" reasoning.

**LOW — D1 repeats Scope.** "The plural `shuttleengines` and the parity and CLI packages lie outside that path" says again what Scope's Out list already says. Cut it from D1's rationale.

**LOW — D3's rationale argues against an alternative.** "Moving those sites changes a PATTERN entry and an audited tripwire for no cut" is the support log's rejected alternative restated. The Bound line plus "since `PATTERN-shuttle-provider-seam` names them" already carry the requirement.

**MEDIUM — Constraints restate the decisions.** The bullets for `PATTERN-test-stand-ins` ("no new stand-in kind (D4)…") and `PATTERN-shuttle-provider-seam` ("rules stay under its directory (D2)… completion-signal sites stay put (D3)") point back at decisions that already state the same rule and bound. The bullet "No package spawns git in any tier today… the git figures are stated to meet the entry's done-when" repeats D7's rationale. Keep the before-figures table and the `PATTERN-test-speed`, `PATTERN-test-only-code` and `PATTERN-file-length` bullets, which add something new. Cut the restatements, or shorten each to a pointer.

**LOW — Auto-mode assumptions repeat D1, D2 and D4.** Three of the four bullets restate those decisions word for word in substance. Only the no-regrowth-cap bullet adds anything. Keep that one and either drop the others or cut each to a pointer, such as "D1, D2, D4 were auto-picks".

**LOW — Notes for the plan writer: the last bullet is exploration narrative.** The list of the root package's test families duplicates the families D2 already names, and Plan explores the code itself. It is harmless as a hint, so trim it at most. The first bullet restates the entry's "How to run it", which Plan also reads; its only new content is the split of the root package into several cards with its rig card first. Keep that and cut the restatement.

**LOW — D7 against the Constraints table: two sources for the before figures.** D7 says the before figures are "those at the run's merge base", while Constraints pins them at `215fa5d7b`. That is no error, but the table states figures that will be measured again at landing. A one-line note in Constraints that the table is the Discussion-time snapshot and D7's merge base is authoritative would remove the doubt.

Nothing that belongs in the record was found missing or misplaced in the support log. The Open risk and the Acceptance criteria are lean.

Further tool calls: none.
