```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I re-ran the searches behind each finding whose premise is a set, and found no member the fix missed.

- **F1, boards opened with the caller's strand name.** `boardengine.New(` is called from `ideengine/menu.go`, `loomcli/pusher.go`, `battencli/wire.go`, `retrocli/cli.go`, `boardcli/serveopen.go` and `boardcli/cli.go`.
  - Only `retrocli/cli.go:255` and `boardcli/cli.go:204` set `StrandName` from the environment, and both now fill `IntakeListing` for an intake strand.
  - `boardcli/serveopen.go:105` sets it to `""`, which deliberately skips the guard.
  - The other three set no `StrandName`, so they have no run-agent or intake check to fill.
  - The `slackcli` and `creelcli` hits are unrelated `StrandName` fields.
  - Only `intakeagent/guard.go`, `boardcli/cli.go`, `retrocli/cli.go` and `boardcli/doc.go` use `IntakeListing`. The `boardcli/doc.go` comment still holds.
- **F2, stand-ins above shuttleengine.** No code or markdown outside `_lym`, `.lym` and `.scratch` mentions `isIntakeStrand(`, `readIntakeListing`, `intakeShuttle`, `recordShuttle`, `shuttleFake` (the case-insensitive pattern only matched unrelated `shuttlefake` lines) or `intakeagent.Shuttle` as an interface.
  - The `Shuttle` interface and its two hand-written fakes are gone, and the only other `intakeagent` tests are the two rewritten ones.
- **F11 and F12, stale intake references.** Only `docs/research/**` reports mention an "intake fork", and those are historical records.
  - `contracts/orchrole/role-intake.md` and `docs/overview.md` need no change: they name `lym board intake` and its verbs without any fork wording.

Findings: no findings.

Tool calls:
1. Bash grep for `StrandName` assignment sites, `boardengine.New(` callers and `IntakeListing` users: F1's own search, which my context lacked.
2. Bash `sed` of `slackcli/wiring.go` plus a grep for "intake fork" wording: to see whether the `slackcli` hit is a board and to find stale fork references.
3. Bash grep for `board intake` mentions in contracts, plugins and `docs/overview.md`: F11 and F12's set of cross-references.

Throwaway repositories created: none.
