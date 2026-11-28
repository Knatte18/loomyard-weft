```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced the diff's changes to the board entry's goal points; the record has no `Added after Discussion` entries.

**Per decision: the changes that build it**
- G1, `weaver.yaml` and `webster.yaml` each gain a key naming a `batcher.yaml` profile: built by C1 and C2.
- G2, `batcher.yaml` keeps only profiles, and `active` is retired with the usual refusal and reconcile: built by C3 and C4.
- G3, Webster's template names `wide` and Weaver's names `identity`: built by C1.
- G4, the Idea: `weaver.ladder` led by Haiku, with Sonnet and Opus above: built by C6.

**Per change: the decision it traces to**
- C1 `BatchProfile` field, `batcher.ChoiceKey` classified `CategoryNone`, `BatchProfileKeyName`, and the template lines `batch_profile: wide` and `batch_profile: identity` (`internal/websterengine/config.go`, `template.yaml`; `internal/weaverengine/config.go`, `template.yaml`): G1 and G3.
- C2 `batcher.Active` replaced by `Named(dirs, name, chooser)`, plus the `ChoiceKey` constant (`internal/batcher/config.go`, `keynames.go`): G1.
- C3 refusal of `active` in any layer (`retiredActiveError`, `layerOrigins`, `RetiredKeys` and `RetiredWayForward` on the spec), the `active` line removed from `internal/batcher/template.yaml`, and the refusal helper split into `retiredProfileKeyError`: G2.
- C4 `RetireActive` reinterpretation registered in `configreg` (`internal/batcher/reinterpret.go`, `internal/configreg/configreg.go:149`): G2, for the hub base file.
- C5 `LoadProfiles` as the batcher module's `CheckLoad`: forced by C2, since the check needs a loader that takes no profile name. Building every profile is the writer's own choice; see finding 1.
- C6 Weaver ladder becomes `haiku[medium]`, `sonnet[medium]`, `opus[high]` (`internal/weaverengine/template.yaml`): G4. Dropping the `opus[medium]` rung fits "Sonnet and Opus as the rungs".
- C7 call sites in `loomcli` (wiring and the Preflight closure), the `loomshed` producers (`resolveBatchifier`), `webstercli` hub and standalone wiring, and the `preflightshed` way-forward text: forced by C2 and G1.
- C8 Stuck prefix "active batchifier did not resolve" reworded to "batchifier did not resolve", with the way-forward texts updated: forced by C3.
- C9 docs, specs and stencil (`docs/overview.md`, `implementer-spec.md`, `webster-spec.md`, `webster-template-master.md`) and the package docs (`batcher/doc.go`, `weaverengine/doc.go`, `websterengine/doc.go`, `runlevel.go`): forced.
- C10 tests (`batcher`, `loomshed`, `loomrecipe`, `webstercli`, `configsync`, both engine config tests) and the haiku entry in the `shedrecipe` fixture registry: forced by C1–C6.
- C11 commit fee10f5, the Webster producer's `Call` doc rewritten as whole sentences (`internal/loomshed/webster.go`): forced. The doc named `batcher.Active` and had to change anyway; the sentence split is incidental.

Every change traces to a goal point or is forced by one. Every goal point is built.

**Findings**

1. LOW · scope · `internal/batcher/config.go:162` and `internal/configreg/configreg.go:149`
   - Summary: `LoadProfiles` makes the batcher config check build every profile, so a broken profile that no implementer names is now refused. The board entry does not ask for this stricter check, and C2 does not force it: a check that only loads the file, or resolves the profiles the implementers name, would also replace `Active`.
   - Evidence: `config.go:162-179` (`LoadProfiles` loops `buildProfile` over every profile) and `configreg.go:149` (`CheckLoad: checkLoad(batcher.LoadProfiles)`). `newLoadFailure` (`internal/configcli/configcli.go:306-311`) limits the effect: a set is refused only when it causes a new load error. The change description states the choice, but no decision asks for it.

No tool calls made.
