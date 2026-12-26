```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out as proposed. I found three cases.

**1. MEDIUM: F1, `tierNumbersFor` in `internal/configcli/presetadd.go` — running a preset again adds a second tier once the operator has made the first one manual.**
- Case: a Go hub runs `lym config preset python` and gets `tier1`. The operator then sets `tiers.tier1.manual=true`, for instance to keep a slow suite out of ranges, and runs the preset again.
- `tierNumbersFor` skips `tier.Manual`, so `count` is unmet and it takes `tier2`. That goes into `added`, and `gateKeysWith` puts it under every gate key that runs the lowest tier.
- The hub now has two Python tiers, and the gates run the suite the operator had marked manual.
- This contradicts the `preset` Long text ("Running it again adds no second tier"), F1's own requirement ("A preset written twice must still add no second tier") and `docs/languages.md` ("A preset run again writes the same tier anew").
- The new `checkPresetBesideHandSetTiers` misses it, because its manual tier sits beside a reusable `tier4`.

**2. LOW: F8, `ensurePackages` in `internal/gatecli/redfirstcheckout.go` — the hub language's own build is also redirected to a tier build.**
- Case: `gate.scoper: python` with a Go tier. The Python tiers have no build of their own, so `gate.build` runs; it passes but makes no `.venv`.
- `len(HubLanguages()) > 1` and `build.Tier == ""`, so the way forward says to declare `tiers.tierN.build`.
- Here `gate.build` is Python's own build and is the thing to fix. The F8 premise ("which is the other language's") does not hold for this case.
- Following the advice works, but it leaves the broken `gate.build` in place.

**3. LOW: F13, `internal/loomshed/redfirstgate.go:321` — a sibling comment is stale.**
- The `redFirstNoMend` docstring still says it "closes the findings of a red-first run that judged none of the diff's tests".
- The default branch of `redFirstFailure` also appends it, and that branch now says "did not judge every test of the diff".

I built no breaking case for F2, F3, F4, F6, F7, F9, F10, F11, F12 or F14. I created no throwaway repository.

Tool calls:
1. One grep of `goModuleOf` in `internal/gatecli` and `redFirstNoMend` in `redfirstgate.go`: my context held neither function body nor the constant's comment, only single matching lines.
