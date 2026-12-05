```yaml
lens: code-affected-set
outcome: reported
```

I covered the code-affected-set lens: everything outside the changed lines that reads, asserts or describes what the diff changes.

**Affected set, per change**

- **The line prefix `[operator] knock-off &lt;slug&gt; &lt;key&gt;:`.** Every place that writes or reads it uses the new prefix:
  - the producer `knockOffPrefix` (`internal/dobbyengine/knockoff.go:35`, built from slackengine's constants);
  - the relay's `KnockOffPrefix` and `knockOffHeader`, and the `outbound.go` comment;
  - the digest's `operatorWaits`, through `slackengine.KnockOffPhrase`;
  - creelengine's `slackKindPhrases`;
  - the slackcli hook, which checks only `OperatorMarker` (`internal/slackcli/hook.go:175`);
  - `orch-role.md` and `role-autonomy.md`;
  - the tests in slackengine, creelengine, slackcli, reportengine and dobbyengine.

  Gap: creelengine writes the phrase as its own literal (F1). Gap: a sender still writing the old prefix after the upgrade gets no operator mention (F2).
- **Hub event kind `severe-post` → `knock-off`.** Every reader of the kind decodes through `Event.UnmarshalJSON`, and `parseLines` keeps the raw line. That covers importance, the digest's `Halted` grouping, replay and the dobbyengine events test. No reader matches the raw kind text. Covered.
- **Settlement action `severe-post` → `knock-off`.** No `json:"action"` field and no string-to-`stopclass.Action` conversion stores or parses it. It is only an in-process name. Covered.
- **State key `severe` → `knock_off`.** Every writer goes through `UpdateState`, which runs the migration first. Every reader goes through `ReadState`: `knockOffs`, `gateHolds`, `openKnockOffs` and `handOnPiecerStop`. Covered.
- **Renamed Go identifiers** (`KnockOffDeps`, `Deps.KnockOff`, `KindKnockOff`, `ActionKnockOff`, `KnockOffPrefix` and `KnockOffPhrase`). Callers are updated in beamcli, reportengine and the tests. No reference to an old name is left anywhere in the repository outside `docs/research`. Covered.
- **`profile-or-project` row text.** The rendered table in `docs/overview.md` is updated, and `TestOverviewAutonomyTable_MatchesTheRenderer` holds it equal to the renderer. `role-autonomy.md` fills its marker when it is rendered. Covered.
- **D7 wording.** It appears in `role-autonomy.md` (the `orch` cell and Releasing notes) and in `docs/overview.md`. No other stencil states that the orch proposes at `full`. Covered.
- **Glossary, docs and stencils.** The glossary's knock-off line is updated. The remaining "severe" hits are unrelated wording ("most severe first", "silent and severe"). Covered.
- **PATTERN entries.** No `PATTERN.md` entry or `pattern/` background names a renamed symbol. This round declares no PATTERN changes. Covered.
- **Commit trailers.** The range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. The two test-fix commits only restore the space the rename dropped. Against the review base, every assertion is the old text with the phrase renamed, so nothing is loosened. Covered.

**Findings**

- **F1 — BLOCKING, consistency.**
  - Location: `internal/creelengine/slackpost.go:23`.
  - Summary: the diff writes the phrase `"knock-off"` as a literal in `slackKindPhrases`. The same name is already the constant `slackengine.KnockOffPhrase` (`internal/slackengine/knockoffmention.go:22`). That breaks PATTERN-code-conventions' Named constants rule: one constant, never a repeated literal.
  - Evidence: `go list -deps ./internal/slackengine` includes `internal/creelengine`, so creelengine cannot import slackengine.
  - Fix: declare the operator phrases once in creelengine, which slackengine already depends on, and have slackengine's `KnockOffPhrase`, `HeldPhrase` and the others refer to them. The duplication itself predates the diff (`{"severe","halt"}` at the base), which the handler may weigh.
- **F2 — LOW, design.**
  - Location: `internal/slackengine/knockoffmention.go:33` (`KnockOffPrefix`) and `knockOffHeader`.
  - Summary: after the upgrade, the relay's mention check accepts only the new prefix. An orch session launched before the upgrade still has the old role text in context and writes `[operator] severe halt &lt;slug&gt;:`. So does a dobby process still running the old binary. Either kind of post reaches Slack without notifying the operator. The board entry asks only that the persisted state key and event kind keep reading under their old names, so this is a transition gap, not a scope miss.
  - Evidence: `orch-role.md:111` (old text at base); `outbound.go:209-212`.
  - Fix: either accept a legacy `[operator] severe halt ` prefix in `knockOffHeader` for one release, or name the restart in the change description's merge danger.

**Tool calls**

1. Searched orchengine for where `role-autonomy.md` is rendered, and production code for uses of the slackengine phrase constants. The manifest had neither the render site nor the hook's use of `OperatorMarker`.

I created no throwaway repositories.
