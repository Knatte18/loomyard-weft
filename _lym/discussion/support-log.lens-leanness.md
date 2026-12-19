```yaml
lens: leanness
outcome: reported
```

Lens: leanness. I looked for content in the decision record and support log that should be moved or cut. I made no further tool calls.

1. LOW, Scope "In". Most bullets restate decisions D1–D11 almost word for word (rule moves, rig, flows, caps, leaf section, `doc.go`, inventory rows). Examples: the bullet "`internal/fabriccore`: a fold of single-case tests into their tables" repeats D1's last bullet, and "A builder-call cap test in each package D7 names" repeats D7. Shorten each bullet to the package and a pointer to the decision that governs it. Keep the Out list as it is; it carries exclusions no decision states.

2. LOW, D1 bullets. Each bullet mixes the depth decided with the evidence behind it. For example, "its narrow tests are tier0 over hand-written stand-ins of `fabricengine`, `verifytree`, …" and "several integration tests re-check engine flows the engine's broad tests hold" are exploration findings, which the support log's Turn 1 already holds. Leave only the depth in each bullet and move the evidence to D1's Rationale. Completeness check: no requirement is lost, because D4 restates the stand-in list.

3. LOW, D6 `landingshed` bullet. "A PR landing, a fixer run and a conflict agent are in no flow, as each needs GitHub or an LLM (D4)" restates D4's kept standing fakes. A shorter "No flow covers what D4 keeps as standing fakes" carries the same constraint.

4. LOW, Notes for the plan writer. The first bullet's "the D8 before runs and line counts first" repeats D8's "The before calls run before the first card edits a test of the package." Drop it from the note or keep only the batch order.

5. LOW, Auto-mode assumptions. The first bullet ("Every design pick was made without the operator; the support log's question ledger gives each rationale") points the plan writer at a file it never reads, so it tells the writer nothing. Cut it. The second bullet, the batch-without-LLM bet, is a real assumption and stays.

6. LOW, third Open risk. The `test-cut-loom-plan` edit of `loom-landing.md` touches only the `loomcli` section, and D11 edits other sections. That is a text-only overlap of one file, which the board-scope rubric says is no finding, and it needs no action from the parent or the plan. Cut it, or move it to the support log.

7. LOW, Constraints. The `PATTERN-test-speed`, `PATTERN-test-isolation` and `PATTERN-test-only-code` lines paraphrase the PATTERN entries that every card's gate already enforces. They are harmless but could shrink to the entry names. Keep `PATTERN-landing`, `PATTERN-file-length` (with the named ratchet files) and `PATTERN-fabric-core`, since those carry design-specific limits.

8. LOW, not about leanness: D3's `gitrepo` bullet. It names unexported functions in prose (`resolvePushDestination`, "record-skip and keep-newer rules"). That fits the "no signatures" fence, and the citation check does not test these names. Still, the plan writer must find them again, and `relevant.md` does not list `internal/gitrepo/pushdestination.go` or `internal/gitrepo/push.go`. Adding them to `relevant.md` would help more than keeping the names in the decision.

Nothing in the decision record is deliberation narrative that belongs only in the support log; the rejected alternatives are already there. Every finding above is redundancy, none of them blocking.
