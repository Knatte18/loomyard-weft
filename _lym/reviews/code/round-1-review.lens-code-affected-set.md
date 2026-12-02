```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Per change, the set found, covered or not**

1. **`Proposal.SettledRisks` / JSON `settled_risks` (`internal/raddleparser/proposal.go`)**
   - Spec key list (`contracts/specs/raddle-proposal-spec.md:34-37`): covered.
   - Raddle stencil (`contracts/stencils/raddle/raddle-template-agent.md:28,78-82`): covered.
   - Raddle-Review rubric (`contracts/stencils/loom/loom-rubric-raddle-review.md:66,97`): covered.
   - Package doc (`internal/raddleparser/doc.go:20-21`): covered.
   - Proposal readers in `internal/loomshed/raddlefile.go:385,411,497,629` and `internal/loomcli/decision.go:1955`: none reads the field, and none needs to. Filing splices only `part.OpenRisks` into each part's record, so a settled risk drops out of the part records, as intended.
   - The spec's JSON example (`raddle-proposal-spec.md:150-180`) has no `settled_risks`. The key is optional, so it is covered.
2. **`risk-uncarried` exemption and the new `risk-settled-invalid` check (`check.go`)**
   - Spec check list (`raddle-proposal-spec.md:94-100`): covered.
   - Check constants block: covered.
   - `TestCheck` rows and fixture (`check_test.go`, `fixture_test.go`): covered.
   - Board re-check at approval and filing (`internal/raddleparser/recheck.go:28-60`, called from `internal/loomshed/raddlefile.go:489`): not covered. See F1.
3. **New refusal messages**
   - PATTERN-refusal-way-forward: each new message carries a `way forward:` clause. Covered.
4. **Stencil rule changes (fewer parts, risk dependencies, darn light/solid)**
   - Rubric "split files as few parts" and "recipe and profile fit" bullets, and its `design` class: covered.
   - `plugins/ly/skills/board-policy/SKILL.md:45-48` still lists `solid` for "a wide change, a bundle". That rule governs tasks made from notes, which the operator decision keeps on two rounds, so no edit is forced. Covered.
   - Hits under `docs/research/raddle/raddle-split-quality.md` quote the old stencil, but that file is a measurement report and stays as it is. Covered.
   - No other doc (`docs/overview.md`, glossary, `plugins/ly/skills/board/SKILL.md`) states the old part-count or `solid` rules. Covered.
5. **Lens text rewrites (`template.yaml`, `sets/*.yaml`)**
   - Pins in `config_test.go`: covered.
   - The old sentences survive only under `docs/research/**`, in bench data and prompts, which are measurement records. Covered.
   - No other copy of the lens texts exists in the repository. Covered.
6. **Commit messages and departures**
   - No `Pattern-Departure:` or `Loosened-Check:` trailers appear in the range.
   - The message of 8da6e0727 matches the code's refusal cases.
   - No changed repository document names the tooling outside its own subject.
   - The directive declares no PATTERN changes, so nothing is due under "Declared PATTERN changes landed".

**Findings**

- **F1. LOW, design.**
  - Location: `internal/raddleparser/recheck.go:28` (`RecheckBoard`).
  - Summary: the second look at the board at filing does not re-judge `settled_risks`. Raddle-File runs only `RecheckBoard` (`internal/loomshed/raddlefile.go:489`). A settled risk's task that reopens between approval and filing therefore passes, and the risk is filed in no part.
  - Evidence: `recheck.go:22-27` says it judges the board "for changes since the proposal was read" but covers only `board_checked`, unchecked entries and slugs. The open-task rule lives only in `Check` (`check.go:232-279`, `openWork`). Under `raddle-proposal-spec.md:91`, only the gate, `raddle-propose` and `raddle-approve` run `Check`.
  - Fix: in `RecheckBoard`, add a `CheckRiskSettledInvalid` failure for each `SettledRisks` entry whose backticked slugs include one that `openWork` reports open. The board context is the same type, so this reuses the backtick parse and the `openWork` logic. Add a `TestRecheckBoard` row that reopens done-task.

Tool calls:
1. Grep for stale lens wording across the repository, the risk rules in the spec and rubric, and raddle docs. My context held no repo-wide search for these strings.
2. Grep raddle docs for old split and profile rules, and find the sites that render proposal parts. Proposal consumers outside raddleparser were not in context.
3. Read `internal/loomcli/decision.go` around `raddleBoardFiling` and `internal/loomshed/partcheck.go`. These were the proposal consumers the second grep surfaced.
4. Read `internal/raddleparser/recheck.go` and the call sites of `Check` and `RecheckBoard`. I needed the filing path's board look, which was not in context.

I created no throwaway repositories.
