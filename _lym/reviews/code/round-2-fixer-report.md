---
dispositions:
  - id: F13
    disposition: fixed
---

## What changed

**F13, fixed as proposed.**
Commits `301971fc6` and `affc46aa3`.

- `narrowDiffOnlyTiers` in `internal/gatecli/scope.go` narrows once with the hub's own config, and `narrowOwnDiffOnlyTiers` is folded into it.
- `tier0BaseScope` no longer takes the view of tier0's language.
- `scopeAllPathRules` in `internal/gatecli/tierlanguage.go` passes over inert files alone,
  and both landing narrowings use it with `allInertSince`.
- The `diffShare` field, `dotnetDiffShare`, `importDiffShare` and `rustDiffShare` take the path rules as a parameter.
- The comments, `internal/gatecli/doc.go`, `internal/gateslot/doc.go`, `internal/gateslot/template.yaml`,
  `docs/languages.md`, the hub docs of each language and `docs/overview.md` state the behaviour.
- A step in `TestGateTest_ScopeFlows` covers a go hub with a dotnet tier at a key of scope `all`, with and without `--tier0-base`.

The review's two unverified points:
in that case the tier0 guard invocation alone follows the narrowed tier0 and the whole tier1,
and the new step fails on the old code, as the red checks below show.

Red checks, all on `TestGateTest_ScopeFlows` at tier1, each break restored and the tree left clean:

- `scopeAllPathRules` returning `pathRules(cfg)`: the step failed, `tier0` ran nothing on the `.cs` edit.
- `narrowDiffOnlyTiers` narrowing `keptTiers` instead of `hubKeptTiers`: the step failed, `tier1` ran `./lib ./user` instead of `./...`.
- `tier0BaseScope` with the old inert test and `pathRules(cfg)`: the step failed at the `--tier0-base` call, `tier0` ran nothing.

No check was loosened.

## Self-check

- fix-code-correctness, LOW, no test fails if the `--tier0-base` half breaks: fixed, by the added `--tier0-base` call in the new step.
- fix-code-consistency, LOW, `docs/overview.md` still says a low-risk change narrows every tier: fixed.
- fix-code-consistency, LOW, the skip rule in `internal/gateslot/template.yaml` names no exception: fixed.
- fix-code-consistency, LOW, the dotnet, python and typescript hub docs name no exception: fixed.
- fix-proposal, LOW, `docs/overview.md` low-risk sentence: fixed, the same finding as the first of fix-code-consistency.
- fix-proposal, LOW, `docs/rust-hub.md` low-risk sentence says "every tier": fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
