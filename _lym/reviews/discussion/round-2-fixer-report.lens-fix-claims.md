```yaml
lens: fix-claims
outcome: reported
```

Task: check that every claim the fix added holds against the code at HEAD (fix-claims lens).

**[MEDIUM] Two of the new gate-extras attributions do not match what the code gates them on.**
Changed text: D3's gate extras bullet, "its `go` kind also covers … the Go module reads (`internal/gatecli/gomodule.go` and `modulePathOf` in `internal/gatecli/tierrun.go`) and the card tiers' Go build-tag reads (`internal/gatecli/cardtiers.go`)".
- `goModuleOf` (`internal/gatecli/gomodule.go:135`) is reached from red-first under `mode == gateslot.RedFirstOverlay` (`internal/gatecli/redfirst.go:175-176`). That is the `go-overlay` red-first kind, not gate extras.
- `tagTiers` is called in the scope's card-package branch (`internal/gatecli/scope.go:301`). `withEditedTiers` is called at `internal/gatecli/scope.go:330`. Neither checks `ScoperRow().GoExtras`.
- `modulePathOf` runs with no `GoExtras` check at `internal/gatecli/budget.go:338` and `internal/gatecli/failurereport.go:104`.
- The code gates on `GoExtras` only at `internal/gatecli/only.go:36,94`, `internal/gatecli/run.go:148,400`, `internal/gatecli/tiers.go:224` and `internal/gatecli/green.go:368`.

The fix's new sentence "the kind names which code is that language's, not when the code runs" stops this from changing behaviour. But it files the module reads and card tiers under a concern whose registry never reaches them. That conflicts with D3's "one registry per concern, keyed by kind". The fit with the code would be: `gomodule.go` under red-first `go-overlay`, and `cardtiers.go` under scope `go-packages`.

**Checked and held:**
- The D6 sentence "Every non-test file that holds such a literal is a kind implementation D3 names, a site D5 gives a reading, or the exempt Go tooling" holds for every file the grep turned up. The grep covered `.go`, `go.mod`, `.cs`, `.py`, `.csproj`, `.sln`, `.props`, `.targets`, `go.sum`, `.mod`, `.sum` and `go.work`. Files outside the lists the fix added fall under named kinds or Scope sites:
  - `only.go`: gate-extras markers.
  - `redfirst.go`, `redfirstdotnet.go`: red-first kinds.
  - `dotnetscope.go`: scope kind.
  - `farmwire/dependency.go`, `farmlisten/dependencies.go`: dependency kind.
  - `planparser/reviewclass.go`, `validate.go`, `planglyph/languagemismatch.go`: the Scope plan language tables.
  - `testkit/scankit`: exempt.
- The D3 claim that gateslot is admitted "for environment-variable names alone" matches `pattern/PATTERN-leaf-packages.md:73`.
- The shellguard import set matches what `go list` showed earlier: the standard library, `agentname` and `gateslot`.

No throwaway repositories created.

Tool calls:
- A grep for the callers of `owningPackageDir`, `tagTiers`, `withEditedTiers`, `goModuleOf` and `modulePathOf`, and for every `GoExtras` check. My context had the function bodies but not their call sites or gating.
- A read of the call contexts in `scope.go`, `redfirst.go`, `cardtiers.go` and `budget.go`, to see what gates each call. My context lacked those spans.
