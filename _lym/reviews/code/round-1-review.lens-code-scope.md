```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: I traced the diff's changes to the five Work items and the Cap of the board entry under `## Goal`. The record has no `Added after Discussion` entries.

**Per change → decision**
- `docs/research/README.md`, the preamble section with its field definitions, the unknown rule and the agreement rule → W1.
- README, the same-landing update rule → W5.
- The 194 listed reports under `docs/research/`, outcome line moved into the yaml block → W2, also W1's "moves into the block". The changed set equals the listed set, and no unlisted file changed, as the Cap asks.
- `burler-fork-review-audit-2026-10-16/report.md`: the title moved above an existing yaml block → forced by W2, since the preamble must sit right under the title.
- README, eight index outcomes prefixed with `superseded;` or `declined;` → forced by W4's index-agreement refusal. The outcome text is otherwise kept, as W1's "the index line keeps its outcome" asks.
- `internal/runprofile/template.yaml`, the `research` block and `docs` losing `report_dir` → W3.
- `runprofile.go` with `ResearchProfile`, `doc.go`, `runprofile_test.go`, `boardcli/verbs_test.go` → forced by W3.
- `internal/darnengine/spec.go` `reportPassage`, `doc.go`, `spec_test.go`, `contracts/stencils/darn/darn-fragment-report.md` → W3.
- `internal/heddleengine/board-policy.md` → W3, the board policy.
- `contracts/stencils/raddle/raddle-template-agent.md` → W3. It is lym's own rule that sends measuring parts to `docs`.
- `internal/retroengine` `TaskProfile` and its test → forced by W3. The retro task commits a report, and `docs` no longer has a `report_dir`.
- `internal/fabriccli/roleguard.go`, `doc.go`, `roleguard_test.go`, bench-pair guard → forced by W3. Benches move to `research`.
- `docs/overview.md`, the profiles and retro lines → forced by W3.
- `PATTERN.md` Docs section, `pattern/PATTERN-research-preamble.md`, `cmd/lym/researchpreamble_test.go` → W4.
- Commit `b98f43179`, comment line breaks → forced by the comment lint on the W4 and W3 Go changes.

**Per decision → changes**
- W1: the README preamble section, and the moved outcome lines.
- W2: the 194 report preambles.
- W3: the profile template and constants, the darn report passage, the board policy, the raddle stencil, retro, the bench-pair guard and the overview. **Partly unbuilt:** the hub rules are not changed (finding 1).
- W4: the PATTERN entry, its background file and the check test.
- W5: the README update rule, also restated in the PATTERN entry.
- Cap: respected.

**Findings**

1. MEDIUM · scope · `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/config/board.yaml:5`, outside the diff, and `_lym/landing/summary.md` "Hub rules outside this repository".
   W3 asks that "the hub rules that send an exploration to darn `docs` name `research` instead". The hub's `research` label still reads "a measurement, bench or study; runs as darn with profile docs, never as loom", and the summary says the orch-rules line is unchanged too and "needs a hand edit".
   Evidence: decision record `## Goal`, Work item 3, last line; `board.yaml:5`; `summary.md:57-58`.
   Fix: make the change through lym's own verbs: the board label description through `lym config board`, and the orch rules line through `lym heddle set`. Where the writer's surface cannot reach them, leave the code as it is and defer to the run's parent for a ruling. In both cases the change description names what was done.

No unrequested scope was found: every other change traces to a Work item or is forced by one.

Tool calls:
1. Read diff piece `009-docs-research-burler-burler-fork-review-audit-2026-10-16.diff`, to judge the one report whose change goes beyond the preamble; my context did not hold that piece.
2. Grepped the hub's `_bolt/_lym` config and heddle for rules still sending explorations to `docs`, to check W3's hub-rules half. It lives outside the worktree, so the manifest lacked it.

I created no throwaway repositories.
