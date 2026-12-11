```yaml
lens: existing-paths
outcome: reported
```

Task: the existing-paths lens over the decision record. For each state, setting or file a decision changes, I traced the code paths that already write or read it.

**Paths traced, per decision:**

- **D2, the Bouncer hook moved to `blocking-escalate`:**
  - Spent-budget escalation in `shedadapters/bouncer.go:1625-1628` survives: `lym` at `full` and when the level did not read.
  - The test at `loomcli/wiring_test.go:259` (true when the level did not read) survives.
  - The hard-cap "operator's alone" mark in `bouncer.go:1778-1795` breaks.
  - Its readers break: `arbiterstop/extraround.go` `AwaitsOperator`, `arbiterstop/arbiterstop.go:133,233`, `sheddriver/driverules.go:305`.
  - A held override at `halts` or `off`, read by the Bouncer's automatic accept, breaks.
- **D2, the readers of `held`:**
  - `loomcli/circling.go:99`, `sheddriver/stopidentity.go:267`, `arbiterstop/heldround.go:23` and `sheddriver/drive.go:822` survive.
  - The `held` label in `autonomyengine/item.go:117` survives: no item kind maps to `accept-held`.
- **D8, writers and readers of `beam.autonomy_cells`:**
  - `lym config beam --set` breaks: `yamlengine` `splitPerNameEntryKey`, `perNameEntryLeaves`, and `configengine/layers.go` `templateValueAt` over an empty template map.
  - The local and machine layer refusals survive: `layers.go:410-412` and `:506-513`.
  - A worktree-layer write in a beam worktree from a task session breaks, since it has no strand guard: `configcli/configcli.go:270-290` against `hubwide.go:67-79`.
  - A default-layer write in the prime survives: `refuseHubWrite` refuses a task session.
  - The Finalize config notice breaks: `landingshed/finalize.go:927-964`.
  - The lookup over a beam that is not on this machine breaks: `dobbyengine/tasksetting.go:54-56`, the `Absent` field.
  - The run_settings and profile refusals survive: `boardengine/task.go:403-480` and `runprofile.go:31-44` already refuse per key.
- **D9, callers:**
  - Callers of rows closed to overrides that pass `read=true` survive: `loomengine/config.go:561-562`, `driftengine/config.go:121`, `boardengine/beammodes.go:380`, `dobbyengine/triage.go:86,473`.
  - The release-draft call in `autonomyengine/release.go:234` survives only if it reads overrides; D9 names the module.
- **D4 and D5, posts to `<shortname>:SLACK`:**
  - The dobby's wait reminders break: `dobbyengine/waitreminder.go:222,247`, posted through `beamcli/dobbydeps.go:933-950`.
  - The relay's outbound filter breaks, since it has none: `slackengine/outbound.go:184-232`.
  - The `[operator] held` line in `autonomyengine/held.go:180` survives.
  - The turn-end hook in `slackcli/hook.go:175` is replaced by D5 itself.
  - `promptHook` survives.
- **D6, inbound thread replies:**
  - `readThread` breaks: it skips the parent at `inbound.go:632` and a broadcast reply at `:635`.
  - `handle` skips bot posts at `inbound.go:682`.
  - The posted text breaks: escaped, with a mention prefix (`outbound.go:211-216`, `knockoffmention.go:117`).
  - The existing header readers break the "one parser" premise: `creelengine/slackpost.go:110` `openingSlug` and `reportengine/digest.go:21,307`.
- **D11:**
  - Re-render through `hubgeom/beammodes.go:39` `BoardSettingKeys`, which holds top-level keys per module, survives.
  - `RenderActions` with `orch, reports` survives under an override to `orch`.

**Findings:**

1. **BLOCKING · design · D2.** Moving the `FullAutonomy` hook to `blocking-escalate` keeps the Bouncer's hard-cap "operator's alone" mark at `full`, but D2 gives the accept to the orch.
   - `awaitsOperator` reads the same hook (`internal/shedadapters/bouncer.go:1778-1779`), so it still marks the round at `full`. The round's reason, notice and brief then name only the operator's ways forward.
   - `arbiterstop.AwaitsOperator` reads that mark without asking `accept-held` (`internal/arbiterstop/extraround.go:41-47`).
   - The arbiter is then refused with "only the operator settles it" (`internal/arbiterstop/arbiterstop.go:133,233`), even though the driver gate at `internal/sheddriver/drive.go:822` no longer fires.
   - The record does not say what becomes of this mark.
2. **BLOCKING · design · D2 and D8.** An override of `accept-held` to `held` at `halts` or `off` never reaches the Bouncer's automatic accept.
   - The Bouncer guards an open BLOCKING finding only through `blockingEscalates()`, which is `BlockingEscalates || FullAutonomy()` (`internal/shedadapters/bouncer.go:1625-1628`).
   - D2 wires that hook to `blocking-escalate`, which reads `none` at `halts` and `off` and which D8 closes to overrides.
   - So the auto-accept, the soft-cap accept and the `budget-accept` row's arbiter accept (`lym` at `halts`, `internal/stopclass/actions.go:234-237`) still pass a round over BLOCKING that the operator's override marked held. Only `circling accept` refuses.
3. **BLOCKING · design · D8.** A two-level key under an empty per-name map cannot be written or judged by configengine as it stands.
   - `yamlengine` knows `P.<name>.<rest>` only when a template entry is a mapping that holds `<rest>` (`internal/yamlengine/set.go:584-626`, `internal/yamlengine/layers.go:181-189`).
   - `templateValueAt` returns nil for `P.<name>.<rest>` under an empty map (`internal/configengine/layers.go:530-555`).
   - So `lym config beam --set autonomy_cells.accept-held.full=held` is an unknown key under D8's "empty map" template.
   - A template entry with `off`, `halts` and `full` keys would itself be read as a real entry.
   - The record states the premise with no evidence and no working shape.
4. **BLOCKING · design · D8 bound.** "A run's agents cannot set one" fails through a path that already runs.
   - A worktree-layer `lym config beam --set`, run in a beam worktree (for example with `env -C <beam>`), has no strand guard.
   - `refuseHubWrite` guards only the default and machine layers (`internal/configcli/configcli.go:270-290`, `internal/configcli/hubwide.go:67-79`).
   - So a task session can write an override into a beam's tracked beam.yaml, which D8's lookup reads.
   - The prime's file is safe, since its write is a default-layer write that the guard refuses from a task session.
5. **MEDIUM · design · D8 and D9.** A narrowing override in a beam is skipped on a machine where that beam's worktree is absent, and the record is silent.
   - The per-task chain passes an absent beam over for every key but the account keys (`internal/dobbyengine/tasksetting.go:54-56`).
   - D8 reads only beams "whose worktree is on this machine", so the lookup falls through to the prime's cell or the shipped one.
   - An `accept-held: held` or `release-draft: operator` override set in that beam is then lost with no warning.
   - D9's bound covers only a broken file or a level that did not read.
6. **BLOCKING · design · D4 and D5.** The dobby's wait reminders open with none of the four openers, so D4 and D5 contradict each other.
   - The reminder lines are `<slug>: waiting at <row> for N minutes` and `<slug>: knock-off <key> open for N minutes`, posted to the relay's program (`internal/dobbyengine/waitreminder.go:222,247`, `internal/beamcli/dobbydeps.go:933-950`).
   - The relay posts every routed mail, with no filter by opener (`internal/slackengine/outbound.go:184-232`).
   - If D5 is enforced in the relay, the reminders D4 relies on are dropped. If it is not, any non-opener post reaches Slack and D5's two-kinds rule has no enforcement point.
   - D5 names only the turn-end hook change.
7. **MEDIUM · design · D6.** The inbound path today throws away the parent text that D6 must quote, and the posted text carries a mention prefix, not an envelope.
   - `Replies` returns the thread's first message, but `readThread` skips it (`internal/slackengine/inbound.go:89-91,632`).
   - `handle` drops every bot message, and the lym-posted parent is one (`internal/slackengine/inbound.go:682`).
   - The posted text is escaped and may open `<@operator> ` (`internal/slackengine/outbound.go:211-216`, `internal/slackengine/knockoffmention.go:117`). The sender envelope that D6 has the parser strip is the Slack username field, never text in the post.
   - A `thread_broadcast` reply is skipped in the thread read (`internal/slackengine/inbound.go:635`) and reaches the orch through the top-level read, without the header.
   - None of these facts is pinned in the record.
8. **MEDIUM · design · D8.** Finalize's config notice would ask the orch to carry a task branch's `autonomy_cells` edit up into a file the lookup reads, and D8 defers this to Plan.
   - `configChangeNotice` names every changed beam key outside `unnamedBeamKeys`, and the new key is not in that list.
   - The notice tells the orch to "re-apply each change meant for the parent on the parent's copy" (`internal/landingshed/finalize.go:927-964`).
   - So an override a run wrote in its own worktree, which the lookup ignores, is surfaced as something to copy into the beam's or prime's file, which the lookup reads.
   - The record hands this to Plan ("check where the new key belongs there") instead of deciding it.
9. **LOW · consistency · D6 and Constraints.** The `[operator] <kind> <slug>` header already has more than one reader, so "keeps one parser" is a false premise.
   - `creelengine.openingSlug` reads all five phrases (`internal/creelengine/slackpost.go:36-38,110-122`).
   - `reportengine` reads the four phrases at `internal/reportengine/digest.go:21,307-312`.
   - Widening `knockOffHeader` to all four openers would add another reader of the same form.

Tool calls: 1 — read `internal/arbiterstop/arbiterstop.go:120-145,222-236` and `internal/sheddriver/driverules.go:296-310`, to see how the arbiter and the driver consume the Bouncer's operator-alone mark; the manifest held only where they are declared. No throwaway repository was created.
