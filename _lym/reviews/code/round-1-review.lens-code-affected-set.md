```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each change in the diff, find what reads, calls or describes it, and report anything the diff left wrong.

**Per change, the affected set and whether it is covered**

- **`hubissues` (`Issue.Author`, `IssueComment.Author`, `IssueRead`, `ReadIssue`, `ReadOpenIssues`, `TokenLogin`)**
  - Callers in `boardcli` `intake.go` and `intakestart.go`: covered.
  - `hubissues/doc.go`: covered.
  - `docs/overview.md:310`: covered.
  - The `boardcli` fake inbox gains `user` and `/user`: covered.
  - The non-strand `intake list` still uses `ListOpenIssues` plus `ListIssueComments`: unchanged, so covered.
- **`githubclient.Login`**
  - Its only caller is `hubissues.TokenLogin`: covered.
  - `githubclient/doc.go` is left contradictory: finding F2.
- **`boardengine` `outsider_text` (Task field, `replayFields` row, `addEntry` clash skip, `MergeTasks` carry, `UpsertPayloadKeys` doc line)**
  - `task.go`, `store.go`, `replay.go` and `doc.go`: covered.
  - No Go, JS or markdown field list outside `boardengine` mirrors Task's fields (searched on `beam_color` and `record_body_sha256`): nothing to update.
  - `docs/overview.md:505` names the mark: covered.
- **`Config.IntakeListing` and `checkIntakeStrand` in the write section**
  - `boardcli/cli.go` wires it: covered.
  - Other writers build their own `boardengine.Config`. `retrocli/cli.go:245` `openBoard` sets `StrandName` "so the board's guard judges a new task as it does on `lym board`", but does not set `IntakeListing`: finding F1.
- **`intakeCommand` signature and the new `start` subcommand**
  - `boardcli/cli.go`: covered.
  - `intake_test.go` call sites: covered.
  - `boardcli/doc.go`: covered.
  - The `ly:board` skill's Intake section is not updated: finding F3.
- **`agentconfig.RoleIntake` and `template.yaml` skills**
  - The roles list and the template: covered.
  - `efforts` is optional per role.
  - No `shellguard` or role registry keyed to `board-tidy` exists that `intake` would also need.
- **The `beam-template-intake` stencil and its registry and `roleOpeningStencils` rows**
  - `stencils.go`: covered.
  - The `shuttleparity` producer: covered.
  - `beam-template-board-tidy` is named only in `stencils.go` and `tidy.go`, so there is no further index to update.
- **`role-intake.md` rewritten from a fork to an agent**
  - `orch-role.md:484` still says "start an intake fork": finding F4.
  - The stencil drops one rule the old fork had: finding F5.
- **`lymdirs.IntakeRecordName` and `IntakeReportDirName`**
  - `intakestart.go` and `PATTERN-lym-files.md`: covered.
- **Commit messages and departures**
  - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer in the range, and none is needed: no bug fix and no loosened test.
  - The repository's own docs name lym only as their own subject.
- **Declared PATTERN changes**
  - The directive declares none. The `PATTERN-lym-files.md` background edit is a doc change the new cache forces.

**Findings**

- **F1 — BLOCKING, design.**
  - Location: `internal/retrocli/cli.go:245-253`, the `openBoard` function.
  - `lym retro` builds a board with `StrandName` from the environment but no `IntakeListing`. From the intake strand, whose name has no slug, it can file and release a task (`UpsertTask` then `SetStatus`, `cli.go:163,167`) with neither guard firing.
  - D5 says every task creation and release from that strand is refused. Its rationale names exactly this hole: "the run-agent check would let it create or release a task".
  - Fix: one shared filler that sets both `StrandName` and the intake-listing reader, used by `boardcli` and `retrocli`.
  - Evidence: `retrocli/cli.go:159-167` and `243-253`; `boardcli/cli.go` diff lines 201-212.
- **F2 — LOW, consistency.**
  - Location: `internal/githubclient/doc.go:6-10`.
  - The doc keeps "The package exposes no per-operation wrapper methods, only auth and client construction", then adds that it makes one read, `Login`. The first sentence is now false.
  - Evidence: diff `009` lines 5-10.
- **F3 — LOW, consistency.**
  - Location: `plugins/ly/skills/board/SKILL.md:234-265` (Intake section).
  - The intake agent and the orch both load `ly:board`. The skill still tells the reader to "Take each open issue onto the board", with list and import.
  - It does not name `lym board intake start`, the strand's bound to its listing, `outsider_text`, or that a note split from a comment must name its issue in `"issues"`, which the guard now requires.
  - It contradicts `role-intake.md`, where the orch never imports and runs `start`.
  - Evidence: `SKILL.md:236-262`.
- **F4 — LOW, consistency.**
  - Location: `contracts/orchrole/orch-role.md:484`.
  - It says "never run `lym board intake` or start an intake fork on your own". Intake is now an agent started by `lym board intake start`, and there is no fork any more.
  - Evidence: `orch-role.md:482-484`.
- **F5 — LOW, consistency (Stencil wording).**
  - Location: `contracts/stencils/beam/beam-template-intake.md`, the "What you never do" section.
  - The fork's old rule "merges, promotes, starts or re-scopes nothing" loses "starts". The stencil lists promote, release, merge, remove, re-scope and type label, but nothing forbids starting a run.
  - D2 asked to carry the rules over "with the same conditions".
  - Evidence: diff `001` line 66 (old) against diff `002` lines 63-68 (new).

**Tool calls**

1. Searched `plugins`, `contracts` and `docs` for intake mentions, "intake fork" or "intake list", and files naming `record_body_sha256`: to find the docs, skills and field lists outside the diff.
2. Read `orch-role.md:478-490`, `SKILL.md:230-275` and the intake lines of `getting-started.md`: to judge the stale text the first search pointed to.
3. Searched for field-list mirrors (`beam_color`, `"released"`), tests of `UpsertPayloadKeys` or `replayFields`, and role registries keyed `board-tidy`: to see whether the new field and role need registering elsewhere.
4. Searched for files naming `beam-template-board-tidy`, and read `docs/overview.md`'s intake lines: to check the stencil registries and the overview's coverage.

No throwaway repository created.
