```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I list what reads or asserts it and whether the diff leaves it right.

**The set, per change**

- **New `parts_reason` key** (`Proposal.PartsReason`, json `parts_reason,omitempty`). Covered.
  - Parser: unknown keys are refused by struct, so the new field is enough. Pinned in `TestParse_OptionalKeys`.
  - Spec key list: `contracts/specs/raddle-proposal-spec.md:38-40`.
  - Stencil: `raddle-template-agent.md:68-70`.
  - Other parsers of stored proposals read through `raddleparser.Parse` and pick the key up: `internal/reportengine/raddle.go:118` and `storedPartPackages`.
  - Merge danger toward older binaries is in the change description (handler's domain).
- **New check `cost-runs`, a stricter rule for what `cost.line` must contain.** Covered.
  - Every fixture that carries a proposal cost line is updated: `fixture_test.go:61`, `loomshed/raddlecheck_test.go:67` and `loomcli/raddleverbs_test.go:44`.
  - The `raddlefile_test.go:360,536` rows edit `Cost.Line` to text with no run count. They run with `Filing` true, so the check is skipped and they stay valid.
  - Spec `line` definition, check list and example are updated (`spec:70-71,125,179`). The stencil bullet is at `:71-74`; `doc.go` is updated.
  - Callers that run the check: `raddleverbs.go:118` (propose), `:192` (approve) and `raddlecheck.go:113` (gate) all pass `filing=false`, so it applies there. `raddlewiring.go:194` passes `filing=true` and skips it.
  - Check names are listed only in the spec and in `check.go`; a repo-wide grep found no other doc or test that enumerates them.
- **New check `parts-over-bound`, with the `partsBound` constant set to 3.** Covered.
  - Spec `:126,129-130`, stencil `:68-70`, `doc.go`, the `BoardContext` doc and the `TestCheck` rows are all updated.
  - The refusal names its way forward, as PATTERN-refusal-way-forward requires.
- **Raddle-File skip list widened.** Covered: the spec at `:129-130` and the `BoardContext` doc at `check.go:121-123` both name the two new checks.
- **Stencil split rules.** One gap, F1 below.
  - The new rules are the serial-merge rule, mechanical work as one part, at most three parts, and stating the run count.
  - Readers of these rules:
    - the stencil's own kept rules on size and cuts at `:58-63,78-79`;
    - the orch approval text at `orch-role.md:244-247`;
    - `autonomy-answerer.md:47`, which passes approval to the orch and needs no change.
  - No Go code fills or pins the changed prose: `specs_test.go:25` pins only spec names, and no stencil test pins raddle prose.
- **Change to how package size is counted** (stencil `:140`: "never the lines a tool moves or writes"). Covered, but loose: no gap that is worth a finding.
  - Spec `size` (`:54`) is "the rough number of changed lines" and `darn-over-size` (`:127`) "sums past 2,000 changed lines". Neither counts moved lines explicitly, so they do not contradict the stencil.
  - The checks have no way to tell tool-moved lines from others. The `darn-over-size` cut now relies only on the writer's own count.
- **Orch-role approval text.** One gap, F2 below.
  - It now names a merge of serial same-package parts and of mechanical work split by steps.
  - It does not tell the approver to weigh `parts_reason` or the run count and per-run cost on `cost.line`, which the stencil adds so the approver can see them.
- **Repository rules.** No finding.
  - No PATTERN changes are declared, and `PATTERN.md` and `pattern/` are untouched.
  - Commit messages carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed.
  - `docs/research/raddle/raddle-stencil-tune.md` records a `too-many-parts` fault but recommends no parts bound or run-count statement. This change does not act on a study, so PATTERN-research-preamble asks nothing here.

**Findings**

- **F1. MEDIUM · consistency · `contracts/stencils/raddle/raddle-template-agent.md:58-70`.**
  - The stencil keeps "past about eight packages, cut into chained darns wherever a seam holds" (`:61`).
  - It now also says mechanical work is "one part … never one part per phase, step or batch of files" (`:66`) and "File at most three parts" (`:68`).
  - It never says which rule wins when:
    - mechanical work spans more than about eight packages. This is the issue's own case, one C# project split into eight.
    - chained darns forced by the size cut would pass three parts.
  - The agent can read the package cut as licence to split a tool run into batches, which the new rule forbids. Or it can file more than three chained darns without knowing it needs `parts_reason`.
  - Evidence: stencil lines 61, 64-67 and 68-70.
- **F2. LOW · consistency · `contracts/orchrole/orch-role.md:244-247`.**
  - Board entry item (3) asks for the run count and per-run overhead "so the approver sees the cost". Item (4) allows the bound to be raised only with a stated reason.
  - The approver's instructions were extended only with the two merge cases.
  - They do not tell the orch to weigh `parts_reason` on a split of more than three parts, or the per-run cost on `cost.line`. Those are the two things added for the approver.
  - Evidence: orch-role diff lines 9-10, stencil `:69,73`.

Tool calls:
1. Grep for every file holding `next_best` and for readers of the existing check names, to find stored proposal fixtures and other docs listing checks. My context had only the touched files.
2. Grep for raddle mentions in docs, stencils, skills and pattern files, and for Go readers of `Cost` and the cost line, to find docs and code that describe or read the changed shape.
3. Grep for raddle split wording in the overview, the board skill, the autonomy answerer, triage and the glossary, to check whether any states split rules the diff makes stale.
4. Read the preambles of the raddle research studies, plus fewer-parts and bound mentions in them, to check PATTERN-research-preamble.
5. Grep the loomengine/seatengine mode text, stencil and spec tests, and the store parsers, to find Go-filled approval text, prose pins and other `Parse` callers.
6. Grep the studies for `too-many-parts` and a parts-bound recommendation, to settle whether this change acts on a study.

I created no throwaway repository.
