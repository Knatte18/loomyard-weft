```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (F1 to F5).

- **LOW** — F3's exception (`internal/sandboxhub` package doc and `docs/overview.md:436`, both left unchanged): both still say a run session of a listing hub may pause, resume and revive runs, with no piecer exception.
  - Evidence: the package doc says "its run sessions make those writes on the hubs listed there", and the writes it names include pausing, resuming and reviving runs. A beam dobby's piecer carries a slug, so by that definition it is a run session, yet `refuseCaller` now refuses it before the sandbox check is asked.
  - `Permits` itself is unchanged and still right for config and board writes, so the fix would be one clause in each place saying tender refuses a piecer.

I built no case where the proposals for F1, F2, F4 or F5 are wrong.
- **F1:** the one window I found is a new piecer not yet recorded while a stale entry carries its reused name. It resolves to the stale run, which the old single-match code also did.

Tool calls:
- One `grep` over `internal`, `docs`, `contracts` and `cmd` for other statements of the pause and sandbox reach, plus the loom-final-summary spec's door rule. My context held neither.

I created no throwaway repositories.
