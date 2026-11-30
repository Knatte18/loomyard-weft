```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the range to the decisions that ask for it.

**Per change → decision (plan card)**

| Change | Traces to |
|---|---|
| Shed status-bytes test and `plantTransitions` | D13 (card 1) |
| `hubforge/trailers.go` | Forced by card 1; its `Pattern-Departure` trailer names an entry that does forbid the card's spelling |
| `internal/stencilsource`, four path reads, `stencilcli` and `cmd/lym` retargets, moved tests | D13, D12 (card 2) |
| Widened seams, `RunStatusRows`, `fabriccli` adapters and test | D13 (card 3) |
| Code-tip settle flow, `upstreamrun` through the codec, moved and refusal tests | D2, D3, D13, added entry "Plan keeps D2 and D3" (card 4) |
| Ended-set and Finalize rules, pull and replay seam refusals, `pushClassified` refusal pass-through, `landing.go` and `originreconcilemoves.go` edits | D13, D6, D12; the last two files are forced (card 5) |
| Replay flow, `IsSeedCommit` moved, `OutcomeReplayDirty`, board and heddle test moves | D2–D4, D6, D12 (card 6) |
| Pull flow | D2–D4, D6 (card 7) |
| Bolt pull and hub pull flows, test moves | D2–D4, D6, D12 (card 8) |
| Fast-forward and parent-tips flows | D2, D3, D6 (card 9) |
| `HeadAnswerKept` | D3 (card 10) |
| Reconcile flow, three tests deleted | D2–D4, D6, added entry on test cuts (card 11) |
| `doc.go` and comment updates, `boltreplay_test.go` allowlist, test seam fills | Forced by the above |
| `docs/research/platform/landlock-resolve-unix-probe/main.go` | None (finding 2) |

**Per decision → changes**

| Decision | Built by |
|---|---|
| D2, D3 | Cards 4, 6–9, 11 |
| D4, D5 | Runners keep today's locks and guards; per-verb mutation assertions in cards 5–9 and 11 |
| D6 | Core tables and seam tests, cards 4–11 |
| D7 | `RunStatusRows` in the layout package; no other retarget is due here |
| D9 | This is part 5; the engine edits outside its concern are forced |
| D11 | The new core code says "action list" and "snapshot" |
| D12 | Test moves in cards 2, 4–6, 8; the remaining `boardengine` and `fabriccli` test imports are the ones the plan leaves |
| D13 | Cards 1–5; no concern production file still imports `shedengine`, `shedrun` or `stencilstore` |
| Added: push-retry-not-halt waits | None in this range (board edge, no code due) |
| Added: hubforge, boardkit, envkit import sets | Respected; nothing to build |
| Added: secret-path fact | None in this range (`Commit` is part 7) |
| Added: sequential seam rule | The two new seam-unsetting tests and the moved heddle clone test follow it |
| Added: restructure cuts fabric's test code | **Not built** (finding 1) |
| Added: Plan keeps D2 and D3 shape | Cards 4–9, 11 |

**Findings**

1. **BLOCKING · scope · `internal/fabriccore` and `internal/fabricengine` test files.** Fabric's test code grows, although the added entry "The restructure cuts fabric's test code" and its acceptance criterion require this part to shrink it.
   - `git diff --numstat` over the range gives `fabricengine` tests +417/−1385 (net −968) and `fabriccore` tests +1298/−0. The two together are net **+330**, or +398 with `fabriccli`'s +68.
   - That is after the tests moved out to `boardengine`, `shedengine`, `heddleengine` and `stencilsource`, so the cut inside fabric is not even covered by relocation.
   - The entry says "review raises a part whose test code grows or barely shrinks".
   - Evidence: `_lym/discussion/decision-record.md`, that added entry and the acceptance bullet "each part's fabric test code shrinks"; the numstat output.
   - The fix lies in pruning duplicate rows and tests. Examples to check are the new `fabriccore` flow and verdict tables, and the engine tests whose rule a core row now holds.

2. **LOW · scope · `docs/research/platform/landlock-resolve-unix-probe/main.go:25-96`.** Commit `fabcbe373` moves a research probe's socket directory to `lymtemp`, which no decision or card asks for.
   - No change of this task forces it. The probe arrived with the parent tip (`42dbd22ee`).
   - The commit message gives a reason (the bare-temp scan in `cmd/lym` fails on it) but carries no `Pattern-Departure` trailer.
   - It is a gate fix for the parent's breakage, so the handler may judge it acceptable.
   - Evidence: diff piece `002` and the commit message of `fabcbe373`.

**Tool calls**
1. `git diff --numstat` over `*_test.go`: the manifest had no line counts per package.
2. `grep` for imports and board-helper callers in the concern's files: the diff shows only changed hunks, not which imports remain.
