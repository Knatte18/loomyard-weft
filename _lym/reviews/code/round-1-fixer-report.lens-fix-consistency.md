No findings.

- The run-again wording changed in `docs/gate-farm.md:33-35` and in the long help at `internal/gatecli/pair.go:87`. The grep for other "run once" phrasings under `internal/` and `docs/` found no matching setup-script instruction.
- `pair.go:90` already says a reboot leaves the farm down, so the new help wording agrees with it. `docs/gate-farm.md:59-61` says the same.
- The `farmSetupTitle` comment now says the script removes the logon task, in agreement with `docs/gate-farm.md:54-55` and `_lym/landing/summary.md`.
- The new `summary.md` paragraph names `isolatedSSH` and matches the review's F2 text. `lym loom validate-description` passed.
- Not checked: the printed pair instructions.

Tool calls:
1. `grep -rniE` for "run once"-style phrasings under `internal/` and `docs/`: my context did not hold the other places that might repeat the instruction.

Throwaway repositories created: none.
