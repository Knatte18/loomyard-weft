```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims the fix added or rewrote against the code at HEAD (lens fix-claims).

No findings above LOW.

Claims checked and holding:
- **Card 5, `writeHubWide` rollback.** `hubwide.go:463-468` assigns a second check's error to `err` and passes it to `rollBack`, so a `CheckResult` refusal takes the same path as `newLoadFailure`'s.
- **Card 5, default-layer dispatch.** `configcli.go:270-275` sends every default-layer write to `setHubWide` and then `writeHubWide`, whatever `HubWide` says. The beam module's Bolt-file test row therefore reaches the new hook.
- **Card 5, other write paths.** `setChecked` also serves the worktree, local and machine layers (`configcli.go:290, 425, 444`), so the hook covers them.
- **Card 5, load check unchanged.** `CheckLoad` is still `LoadConfig`, so with no `CheckWrite` set, `checkModuleWrite` (`configcli.go:405-409`) falls through to it.
- **Card 7, ratchet files.** `Deps` sits in `sheddriver/drive.go:107`, a ratchet-listed file.
- **Ratchet files named in cards 3, 5, 7 and 8.** All five (`bouncer.go`, `wiring.go`, `drive.go`, `finalize.go`, `render.go`) appear in `fileLengthRatchet`.
- **Card 8, doc quotes.** The two quoted doc sentences match `loomcli/doc.go:167-168` and `sheddriver/doc.go:42` as the fixer read them earlier.
- **Card 8, `held_test.go`.** The `RoundHeld` call in the `HeldRound` closure matches `held_test.go:64-66`.

LOW: card 5, "An `--unset` of that entry passes, since the stack after it holds none."
- **What fails.** The claim holds only when no other layer of the stack holds a disallowed entry. `setChecked` runs `CheckResult` over the whole stack (`engineDirs()`), so a worktree-layer `--unset` is still refused while the Bolt file holds a bad entry.
- **Why it matters.** The refusal's way forward names `--layer default` from the prime, so the operator can still get out. The claim reads as unconditional.

Throwaway repositories created: none.

Tool calls made:
1. `grep` of `setHubWide`, `writeHubWide`, `setChecked(` and `Deps`/`Autonomy` in `configcli` and `sheddriver`. My context lacked the call sites and where `Deps` lives.
2. `Read` of `configcli.go:255-305`. My context lacked `setModule`'s layer dispatch.
