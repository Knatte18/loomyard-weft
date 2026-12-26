```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the board entry's goal points and the one added decision (lens code-scope).

**Changes, and the decision each traces to**

Goal points:
- G1: no tracked hub-wide write outside a sandbox
- G2: what a sandbox is
- G3: the four refusing verbs
- G4: every other verb goes on with one warning
- G5: nothing changes in a sandbox
- G6: installed and unchannelled builds behave as today
- G7: one place decides
- G8: launchers left out
- G9: tests
- G10: docs
- A1: harden hubs count as sandboxes

| Change | Traces to |
|---|---|
| `sandboxhub/devbuild.go`; `recordedAt` and `sandboxesOfHub` split out | G2, G7, A1 |
| `buildinfo.Checkout`, the `tools/deploy` stamp, the leaf-packages table row | forced by G2 |
| Gate in `hubreconcile.ensure`, its import allowlist | G1, G4 |
| Gate in `seedStencilsAt` | G1, G4 |
| `lym stencil sync` refuses | G1, but conflicts with G4 (finding 3) |
| `lym config reconcile --layer default --apply` refuses | G1, but conflicts with G4 (finding 3) |
| `fabric reconcile` skips its heal and says why; `healHubWideConfig` extracted | G1, G4; the extraction is forced by the gate |
| Clone leaves the config on a join; `BoardHoldsConfig` | G1 |
| Clone writes first config and markers of a new non-sandbox hub | none (finding 1) |
| `ReconcileCellNames` names the dev-build cause | forced by G1; that path already failed when the reconcile was skipped |
| `beam start`, `beam start-goal`, `machine start`, `adopt` refuse | G3 |
| `adopt check` refuses | G3: a subverb of `lym adopt` that brings beams up |
| `adopt --archives` not refused | G4: it only reads |
| Trimmed `machine start` and `adopt` help | forced by the 2000-byte help cap; the `machine start` facts still stand in `machinecli/doc.go` |
| Line dropped from PATTERN-config-layers | forced by the 10 KiB background cap; `hubreconcile/doc.go` still says it |
| New rule in PATTERN-config-layers | G7 |
| Test rows and assertions | G9; no new test file or top-level test |
| `doc.go`, help and docs edits | G10 |

**Decisions, and what builds them**

| Decision | Built by |
|---|---|
| G1 | Config, marker, stamp, stencil and spec gates. Rendered pages only inside the walk (finding 2); new-hub clone excepted (finding 1) |
| G2 | `devBuildMayWrite` |
| G3 | The four verb checks; `machine start` checks all targets before the first hub |
| G4 | `DevBuildLeaves`' one warning per hub and process; two verbs refuse instead (finding 3) |
| G5, G6 | The nil returns of `RefuseDevBuild` |
| G7 | `RefuseDevBuild` and `DevBuildLeaves` |
| G8 | No launcher code changed |
| G9 | Listed, unlisted, built-in and unreadable-list rows; no-file and no-commit checks in the hubreconcile, seeding, adopt and fabric tests |
| G10 | Docs edits |
| A1 | `liesUnder(hardenshed.SandboxRoot(...))` and its test row |

**Findings**

1. **MEDIUM, scope**, `internal/fabriccli/clone.go:75`
   - Summary: a dev build cloning a new hub that is not its sandbox still writes, commits and pushes that hub's config and reinterpretation markers. G1 says "no config reconcile, no marker" for any non-sandbox hub, and the only added exception is A1's harden hubs, which `devBuildMayWrite` already admits.
   - Evidence: `clone.go:75` sets `leaveConfig` only when `BoardHoldsConfig` is true, so `writeCloneHubConfig` (`clone.go:161-183`) runs otherwise. The exception is stated in `internal/fabriccli/doc.go:33-34` and the change description, but in no added decision or commit trailer.
   - Fix: either gate the new-hub case too, or defer to the run's parent for a ruling. The code comment's reason, that no verb runs without the first config, is plausible.

2. **MEDIUM, scope**, `internal/heddlecli/verbs.go:626`
   - Summary: G1's "no rendered page" is built only for the hub walk. A dev build's `lym heddle set` or `remove` in a non-sandbox hub still renders the tracked `BoltFiles()` pages from its own shipped entries and embedded orch role.
   - Evidence: `saveLocked` (`internal/heddlecli/verbs.go:626-630`) and `Replayer.Apply` (`internal/heddleengine/replayer.go:113`) render every Bolt file, and neither package references `sandboxhub`. `internal/hubreconcile/walk.go:378-379` says those pages change with the lym build while `heddle.json` stays the same.
   - Fix: skip these renders when `sandboxhub.DevBuildLeaves` is true, or get a ruling that pages rendered after an operator's own edit are allowed.

3. **LOW, scope**, `internal/stencilcli/cli.go:148` and `internal/configcli/reconcile.go:51`
   - Summary: `lym stencil sync` and `lym config reconcile --layer default --apply` exit with an error in a non-sandbox hub. G4 says every verb but the four "goes on there with the config as it stands, and says in one warning that it reconciled nothing".
   - Evidence: both sites return `RefuseDevBuild`'s error through `output.Err`. The change description gives the reason, that all they would write is the dev build's own content, but no added decision records it.
   - Fix: have them write nothing, warn and exit 0, or defer the deviation to the parent for a ruling.

**Tool calls**
1. `internal/heddlecli/verbs.go`, `internal/heddleengine/orchprompt.go` and `replayer.go`: my context held only the caller list of `BoltFiles()`, not whether those renders are gated.
2. A search for a help-text cap, and for the trimmed help statements in the `machinecli` and `adoptcli` package docs: my context did not show whether the trims were forced.

No throwaway repository was created.
