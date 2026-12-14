```yaml
lens: leanness
outcome: reported
```

Task: a leanness review of the hub-view decision record and support log, looking for content to move or cut.

- **MEDIUM — D1, D7 and D12 rationale contain rejected alternatives.**
  - D1's rationale argues against a per-hub server ("a per-hub server would serve the same cross-hub panels once per hub").
  - D7's rationale argues against counting packages or tests ("a count of them would be per language…").
  - D12's rationale argues against keeping two servers ("two servers for one board would split its writes").
  - Evidence: the discussion spec's compaction rule says `## Decisions` carries Decision and Rationale only and never a rejected alternative. All three already appear in the support log's `## Rejected alternatives`.
  - Fix: keep only the positive reason in each rationale. D7 still needs to keep the PATTERN-language-table constraint, which `## Constraints` already states.

- **LOW — `## Auto-mode assumptions` restates D1, D4, D6, D7, D9 and D12 nearly word for word.**
  - Evidence: each bullet repeats the decision's own statement, which breaks the say-it-once rule.
  - Fix: one line per pick that names the decision id and says it was self-picked, with no restated content.

- **LOW — `## Constraints` repeats PATTERN rules that the decisions already state.**
  - D3 already states cwd-resolution, sole parsers and owner-machine; D11 states github-auth; D7 states language-table.
  - Fix: keep each rule in one place, either in the constraint or in the decision, not both.

- **LOW — the "Facts settled here" constraint lists record fields, which is close to plan-level detail.**
  - It lists the fields of `gateslot.Holder`, `gateslot.RunRecord` and `farmwire.QueueHolder`, and how `FarmBarLine` composes its text.
  - Evidence: the writer's fence excludes interface shapes. These facts are already in `relevant.md`, which the plan writer reads.
  - Fix: keep only the facts the design rests on, namely that `expected_seconds` exists, that the throttle is machine-wide, and that the render writes `board.html`. Drop the field lists.

- **LOW — `## Notes for the plan writer` repeats Constraints.**
  - The `gatecli.FarmBarLine` note repeats the Constraints fact.
  - The `boardserve` model note repeats D1's "the lifecycle is the board server's".
  - Fix: cut both notes, or cut the duplicate in Constraints.

- **LOW — D10's tenting `n/a` sentence repeats the second Open risk.**
  - Fix: keep the behaviour in D10 ("shows `on` and `off`") and keep the dependency only in Open risks.

- **LOW — the third Open risk (`farm-two-machine-builds` "may add to" down reasons) names no conflict or question for the parent.**
  - Evidence: the panel shows whatever down reason the listener state record holds, so a new reason needs no change here.
  - Fix: cut it.

- **LOW (emphasis) — D15's acceptance bullet ("each part's landing leaves a view the operator can open and use") is too vague to check.**
  - Fix: name what part 1 must show, which is the `hubs`, `gate-runs` and farm panels on the Now layout, or drop the bullet. The D5, D6 and D8 tests already pin those panels.

I made no further tool calls.
