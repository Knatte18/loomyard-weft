```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set — per change, the set found, covered or not**

1. **Relay move `autonomyengine` → `relayengine`** (`WriteTick`, `ReadTick`, `PathsAt`, `ProgramName`, `StaleAfter`, `Sender`, `StampSeparator`, `AnswererPrompt/Spec/Role`): callers `orchroute/runpost.go`+test, `creelcli/daemon.go`+`cli_test.go`, `orchcli/notify.go`+halt test, `shuttleparity/producers_test.go`, `beamcli/dobbydeps*.go`, `boardcli/releaseoffers.go`, stencil comments (answerer, hand-on, reply, reply-answerer, verdict-*) — covered. Stale leftovers: `creelcli/cli_test.go:846` subtest name, `orchcli/notifyhalt_integration_test.go:91` comment, `beamcli/dobbydeps_integration_test.go:296` doc and `:409` comment — not covered (NIT).
2. **RELAY sender beside AUTONOMY, `[relay]` line prefix**: `orch-role.md`, `role-chases`, `role-raddle-split`, `role-run-calls`, `beam-triage-spec.md`, `board-policy.md`, both glossaries, `orchengine/doc.go`, `docs/overview.md` — covered. `beamcli/cli.go:93` and `:259` long help — not covered (LOW). Stencils and role text name no `accept-held` or held verdict — covered.
3. **Answerer now the run relay's**: glossary, beamsetting, `dobbyengine/config.go`, stencils — covered; `docs/overview.md:2714-2726` — not covered (LOW).
4. **Tick/relay files moved to `.lym/relay/`**: `lymdirs`, `PATTERN-lym-files.md` — covered.
5. **`PlanReleases` moved to `boardengine`**: `boardcli/releaseoffers.go`, `boardcli/doc.go`, `boardengine/doc.go`, release_test — covered.
6. **New `agentname.ProgramRelay` + board guard `checkRelayWrite`**: `board.go` critical section, `boardengine/doc.go`, taskguard_test rows — covered.
7. **Knock-off gains the note-close command (`OperatorStepNote`, `CloseOperatorStepNote`)**: `dobbyengine/doc.go` knock-off bullet, knockoff_test row, relay held_test — covered.
8. **New `stopclass.RunsModule`**: its one caller `autonomyengine/module.go`; `PATTERN-autonomy-module.md` names it — covered.
9. **Declared PATTERN changes**: `PATTERN-autonomy-module` and `PATTERN-run-relay` land in `PATTERN.md` with the declared text, both backgrounds present — covered. Four undeclared entries edited — finding 1.

**Findings**

1. **BLOCKING · scope** · `PATTERN.md:5,32,44,51` (+ `pattern/PATTERN-code-conventions.md:3`, `PATTERN-fabric-core.md:3`, `PATTERN-run-fsm.md:4`, `PATTERN-hub-events.md:3`) — Commit 8e72ea30e ("bring PATTERN.md back under its headroom line") deletes binding rule clauses from four entries the directive does not declare: `PATTERN-code-conventions` loses "a branch lym owns in its records namespace is one named constant in fabric", `PATTERN-fabric-core` loses "seams speak fabric's vocabulary", `PATTERN-run-fsm` loses "a background pusher bringing every commit to origin in order", `PATTERN-hub-events` loses "from each verb's choke point and dobby" and "lines merge by id on replay and drop past `report.event_retention_days`". No `Pattern-Departure:` trailer explains it. Evidence: diff 034/001 hunks at `PATTERN.md` lines 9, 18, 27, 36 of the piece; `git show --stat 8e72ea30e`.
2. **LOW · consistency** · `docs/overview.md:2714-2726` — The answerer paragraph still reads "The module starts one cold answerer…" and "The module relays an answer to the asker as a reply signed as the module"; it now follows the new autonomy-module paragraph (`:2682`), so "the module" reads as the autonomy module, while the answerer is the run relay's and the reply is signed as the original's holder (RELAY or the taken-over AUTONOMY). Evidence: `docs/overview.md:2714,2723`.
3. **LOW · consistency** · `internal/beamcli/cli.go:93` and `:259` — `lym beam pr`/`describe` long help names "an instruction in the autonomy module's mail" as the exception and has the orch "run it as the autonomy module's mail says"; the dobby's lines (the landing's included) now reach the orch through the run relay, and the module carries only draft offers. Should name the run relay's mail (as `orch-role.md:330` now does). Evidence: `internal/beamcli/cli.go:92-93,258-259`.
4. **NIT · consistency** · test text left stale by the move: `internal/creelcli/cli_test.go:846` subtest name says the post "goes to its dobby's autonomy module" while its body now asserts `relayengine.ProgramName`; `internal/beamcli/dobbydeps_integration_test.go:296,409` doc/comment say the tick record is left by "its autonomy module" while the assertion reads the relay's record; `internal/orchcli/notifyhalt_integration_test.go:91` comment "its autonomy module has read once" over the relay client. Evidence: those lines and the diff 019/023 hunks.

**Tool calls**
1. grep "autonomy module" prose across contracts/internal/docs/pattern — to find stale prose outside the diff.
2. Read `docs/overview.md` answerer paragraph + repo-wide grep for `autonomyengine`/`autonomy/tick`/`autonomy/relay` — context held only the diff's hunks of the overview.
3. grep stencils/specs/role files for "module"/`AUTONOMY` — stencil-wording check.
4. grep Go comments for "autonomy module" — callers/help text outside the diff.
5. Read `beamcli/cli.go`, `dobbydeps_integration_test.go` comments, `autonomytable.go` and that test's diff — to confirm each stale site.
6. grep contracts/heddle for `accept-held`/held verdict/`:AUTONOMY` — acceptance wording check.

No throwaway repositories created.
