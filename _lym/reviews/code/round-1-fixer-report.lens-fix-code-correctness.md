Task: check the correctness of the F1 change to `readHubBaseFile` and its caller.

No findings.

- **Early-return condition:** `!m.HubWide && absent && !seedDefaults` in `readHubBaseFile` equals `decideHubBaseFile`'s first `if` at `hubbase.go:49`. Here `absent` is `!in.present`.
- **Return value:** the early return gives `hubBaseFile{existing, present:false}`. `decideHubBaseFile` ignores `prime` and `templateBase` on that path and returns the zero result, so a nil `prime` and `templateBase` are harmless.
- **Hub-wide module (`profiles`):** unchanged. It still reads the template base and keeps failing on an unreadable base, as the review says the shell test expects.
- **Seed-only, not hub-wide, absent file, no `SeedDefaults` (`models`):** the base is now not read. An unreadable `models.template-base` no longer fails the run, which matches the old `continue` before `readTemplateBase`.
- **With `SeedDefaults`:** the prime and template base are read as before the fix.
- **Non-seed-only, not hub-wide, absent file, no `SeedDefaults`:** skips `primeConfig`, which cannot fail, so there is no behaviour change.
- **Callers:** `readHubBaseFile` has one caller, `configsync.go:546`, and it passes `opts.SeedDefaults`. `go vet` and the tier0 gate (117 passed, 0 failed) back this up.
- **Tests:** the fix added no tests, so no red-check applies.

No throwaway repositories created.

Tool calls:
1. Read `hubbase.go` lines 40–80, to confirm the early-return condition and result that `readHubBaseFile` has to mirror. My context held only a grep line of it.
