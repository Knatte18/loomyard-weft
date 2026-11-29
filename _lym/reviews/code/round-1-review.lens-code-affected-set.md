```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I list what reads or describes it and whether the diff leaves that correct.

**Per-change set**
- `shuttleengine.Spec.DeadlineNotice` and the `DeadlineNotice` type:
  - Its one setter is `seatengine.seatSpec`, covered.
  - `normalizeAttachSpec` copies the whole Spec, so an attach keeps the notice, covered.
  - `accountrelaunch.go` rebuilds no Spec field by field, covered.
  - `shuttleengine/doc.go` Notices paragraph, updated and covered.
  - `docs/overview.md`'s list of a run's parent notices (L684–687) is not updated: finding 1.
- `watchDeadline` in the Wait tick, with its parent notice and typed `[lym]` line:
  - Nothing outside shuttleengine reads the new line or matches its text, so no consumer needs a change.
  - `deadline_test.go` holds the only assertions on it.
  - `typeVerified` records the line in the sent-texts file, so the turn it starts is not read as an operator instruction. Covered.
- `seatengine.Table.DeadlineNotice` and the chair-only rule:
  - Read by `seatSpec`, covered.
  - Every other Table literal leaves the zero value, which is off.
  - `seatengine/doc.go` updated, covered.
  - `prompt_test.go` asserts the chair-only rule, covered.
- `darnengine.Config.WriterTimeoutNoticeMin` and the `darn.yaml` key `writer_timeout_notice_min`:
  - `template.yaml` gains the line; `ConfigSpec` classifies it `CategoryNone`, which `PATTERN-config-layers`' Guard test allows for a notice-only key.
  - `configreg_test` `wantLocalKeys` updated; `templateConfig` fixture updated.
  - `DarnTable` reads it; the darnwiring and shuttleparity callers pass `cfg` through unchanged.
  - The `contracts/recipes/darn-recipe.yaml` row config names only gate settings, so it needs nothing.
  - `docs/overview.md` L1150 describes `darn.yaml` without listing its keys, so nothing goes stale.
  - All covered.
- `keyName(writerTimeoutMinKey)` and `keyName(writerTimeoutNoticeMinKey)`:
  - The message and the `LimitKey` use the key-name helper from named constants, as `PATTERN-config-key-names` asks, covered.
  - The template's own comment names `writer_timeout_min` without its module, like the other lines of the same file; that is file-local convention, not flagged.
- `LoadConfig`'s negative-value refusal:
  - Its way forward names `lym config darn`, a real verb (`internal/configcli/doc.go:41`).
  - `wireDarn` adds `hubConfigWayForward` to it.
  - `PATTERN-refusal-way-forward` covers webster, shed and loom refusals; this is a config load error with a way forward, covered.
- Declared PATTERN changes: the directive declares none, so there is nothing to check.
- Commit messages and departures: the range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed.
- Stencil wording: the diff changes no stencil. The darn stencils say nothing about a time limit, so none goes stale.

**Findings**

1. **LOW, consistency**, `docs/overview.md:684-687`.
   The overview's shuttle section lists each notice an autonomous run sends its parent: per held turn end, per dialog past 60 s, and per edit loop. It now omits the new deadline notice and the line typed into the session once the run deadline is `Spec.DeadlineNotice.Lead` away.
   Evidence: `docs/overview.md` L684–687, against `internal/shuttleengine/deadline.go` `watchDeadline` and the updated `internal/shuttleengine/doc.go` L79–81.

Tool calls:
1. Grepped repo docs, yaml and Go for `writer_timeout_min`/`verify_budget_min`, consumers of the other `[lym]` lines, and files holding `Shuttle notice:`, to find what describes the changed key and lines; the manifest had no doc search.
2. Read `contracts/recipes/darn-recipe.yaml` L105–130 and grepped contracts, docs and the darn stencils, for the darn recipe's notice wording and any stencil naming the time limit; not in the manifest.
3. Grepped `docs/overview.md` for notice, timeout and deadline wording, to find the overview's shuttle and darn descriptions; not in the manifest.
4. Grepped the overview's shuttle span and its darn config lines, to locate the parent-notice list.
5. Read `docs/overview.md` L682–692 and L1148–1153, to judge the notice list and the `darn.yaml` description.
6. Grepped for `PATTERN-config-key-names` test sites and shuttleengine `Spec{` rebuild sites, to check whether template comments are in that rule's scope and whether any path rebuilds a Spec and drops the new field.
