```yaml
lens: code-scope
outcome: reported
```

**Task:** code-scope lens, tracing the diff to the record's decisions and `Added after Discussion` entries.

## Changes → decision

| Change | Traces to |
|---|---|
| `view.go`, `Outputs.Labels`, `renderFiles`, `migrateLoaded` | D1, D8 (cards 1, 2) |
| `unmetDependencies` and `noteSectionName` refactors | forced by D1 |
| `Expecting`, `StaleEntryError`, `checkExpected` | D8 |
| `board.html`, `viewer.go` | D2, D4, D10 page half, D11 retry |
| Replay claims, render doc updates, `rerender` Short | D3 (the last two forced) |
| `boardserve` handler, CSP, writes | D9, D10, D13 |
| `boardserve` lifecycle, state, launcher, `lymdirs` constant | D9, D11 |
| `cmd/lym` daemon-wakeups list and `PATTERN-daemon-wakeups` line | forced by D11 |
| `serve` and `open` verbs, openers | D5, D11, D12, D13 |
| `IsRunAgentSession` export | D12 |
| `RoleBoardServer`, runproc docs and test | D11 |
| `board open` task, two keys, ide test checks | D6 |
| Workspace-content seam, build-all-before-write, `BuildWorkspace` members | D6, plus the seam added entry |
| `WorkspaceTasks`, `ideengine.WorkspaceContent`, install in `main.go` | D6 |
| `docs/overview.md`, package docs | forced |

No change is unrequested.

## Decision → changes

| Decision | Built by |
|---|---|
| D1, D2, D3 | built (above) |
| D4 | `board.html` |
| D5 | `open.go`, openers |
| D6 | VS Code, fabric and ide changes |
| D8 | revision and check |
| D9 | `boardserve` |
| D10 | built, except the page's dependency editing (finding 1) |
| D11, D12, D13 | built |
| Added: README folds moot; no `launch.json`; phone goal; open chain and LY title stay out | nothing to build, and nothing was built |
| Added: D6 seam keeps the schema in `internal/vscode` | built as stated |
| Added: `board.html` and `board-data.js` stay committed | built |
| Added (arbiter and parent): `open`'s rerender refusal dropped | built, no such refusal |
| Added: opener waited on through `cmd.Wait` | `startDetached` |

## Findings

1. **MEDIUM, design:** `internal/boardengine/board.html` (`editDefaults`, `requestFields`).
   - D10's edit of "the slugs it depends on" is only half built on the page.
   - The edit form always opens with `depends_on` empty, and an empty value is omitted from the request. The operator can never clear a task's dependencies, and a typed list replaces dependencies the form never showed.
   - The projection carries only the unmet `waits_on`, not `depends_on`.
   - Evidence: `board.html:628-637` and `606-615`; `view.go:61-90`.

2. **MEDIUM, design:** `internal/boardserve/write.go:87-88`, trailer on commit `33a4724dd`.
   - Card 4 requires `POST /api/write` to refuse an unknown top-level key, and the diff drops that refusal under `Pattern-Departure: PATTERN-tolerant-records`.
   - The entry does not forbid the card's way. It covers readers of Go-written JSON records (`pattern/PATTERN-tolerant-records.md:3`), and this body is a request written by the page's JavaScript.
   - Its guard bans only `DisallowUnknownFields` (`:18-19`), and `:11-14` allows validating keys some other way.
   - So a misspelled top-level key is silently ignored.

3. **LOW, scope:** `internal/boardcli/open.go:231-247`, trailer on commit `edc8d6d50`.
   - `startOpener` moved out of the per-platform files, against card 6, under `Pattern-Departure: PATTERN-child-processes`.
   - The entry does not forbid the card's way. A platform file that logs its spawn imports `internal/logger`, which is all the guard asks (`cmd/lym/spawnobservability_test.go:2-4`).
   - The rubric makes such a trailer a finding.

4. **LOW, scope:** `internal/boardcli/serve.go:24,28`.
   - Two production bounds differ from the plan, and no trailer explains either.
   - The long-poll bound is 30 s; card 4 says 50 s.
   - The lock wait is 3 s; card 5 says five seconds.
   - Both still satisfy D10 ("under a minute") and D11 ("a few seconds").

## Tool calls

1. `grep` of `cmd/lym/spawnobservability_test.go`: the guard's rule was not in the manifest, and finding 3 turns on it.
