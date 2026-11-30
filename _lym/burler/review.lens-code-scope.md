```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens — tracing each change in the diff to the decisions that ask for it.

**Per change → decision (card)**

| Change | Traces to |
|---|---|
| Heddle `Passage`/`FileEntries`, `Standing` reader seam, `cmd/lym` closure, `passageItems` slug names, `claude-file`/`codex-file` target `Engine` | D1 (card 1) |
| Manifest record, `MissingItems`, run-root copy, sweep and strand lookup skipping `manifests`, new seam-struct fields | D1 (card 2) |
| Claude `Prepare` manifest, `ListedSkills`, hook `Plugin`/`Hook` | D1 (card 3) |
| Codex `Prepare` manifest | D1 (card 4) |
| No warning for an unrun hook | D10 (card 4) |
| `LaunchSeams`/`NewWithSeams`, `registeredConstructors`, provider-seam pattern sentence | D10 (card 5); the helper is forced |
| `shuttleparity` comparison and seat catalog, `seatengine.Specs`, `FixReviewSeatTable`, `SeatTables` | D1, D10 (card 6) |
| `ReferenceEngine`/`ComparedEngine` constants | Added entry on engine-name constants; `Pattern-Departure:` trailer on d308755f2 |
| Fork-deny gate in `Compare` | Added entry on the webster fork deny |
| Parts-plan stand-in built via `lymcwd.NamedWorktree` (fix commit) | Forced by card 6 under `PATTERN-cwd-resolution` |
| Producer table and literal scan | D1 (card 7) |
| `RenderDriverPrompt` and command helpers moved to `loomengine`, `battenwatch.go` split, stencil header comments, related comment edits | Forced by card 7: the producer test may not link tree-sitter through `loomcli`; the commit body says so |
| `lym shuttle manifest`, `Report`, `docs/overview.md`, allowlist entry removals | D10 (card 8) |
| `PATTERN-engine-parity` entry and background | Declared PATTERN change (card 9) |
| Doc comments (`heddleengine`, `shuttleengine`, `shuttleengines`, engine `doc.go` files, `passages.go`) | Forced by the traced changes |

**Per decision → changes**

| Decision | Built by |
|---|---|
| D1 | Cards 1–4, 6, 7 and 9. The producer entries' skills, forks, requirements, interactive and publish-deny settings agree with the production literals as grepped. |
| D10 | Cards 4 (unrun warning), 5, 6 (shared probe and runner) and 8. I found no write outside the run directory in Claude's creel-flag path, which only builds a string. |
| D11 | None in the diff, by design: the added entry of 2026-11-17 has the orch write the board and drops card 10. |
| Added 2026-11-16, assist-trial schedule | Nothing to build |
| Added 2026-11-16, round-3 review findings | The D1 literal definition is built in the scan; no inline-render split was needed; the D12 points are outside this task |
| Added 2026-11-17, D11 on the `codexengine` project | Board only |
| Added 2026-11-17, D11 done by the orch | Board only; no card writes the board |
| Added 2026-11-17, every seat compared | `TestSeats_*` and `TestProducers_*` have no `Unmet` skip; `PrepareEach` skips nothing |
| Added 2026-11-17, fork deny | `Compare` gate and the `ForkDenyOnAnEngineWithForks` row |
| Added 2026-11-17, plan review closed at the cap | Seat `ModelChoice` is the engine alone, `testmain_test.go` exists, exported constants exist, interim allowlist entries are gone at HEAD |
| Added 2026-11-17, engine-name constants | Constants plus trailer |

**Findings:** none. Every change traces to a decision or is forced by one that does, and every decision with diff work has a change that builds it.

Tool calls:
1. `creelFlagDirForHook` in `claudeengine`: the manifest did not cover its body, and D10's write bound depends on whether it creates a directory.
2. Grep of the key fields of production `shuttleengine.Spec` literals: the producer literals were not in my context, and D1 requires the same role and skills.
