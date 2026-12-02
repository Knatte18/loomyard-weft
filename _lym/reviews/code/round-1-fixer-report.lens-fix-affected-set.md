```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens. I reran the search behind each set-premised finding (F1 and F8, plus the F5 and F7 sites) and found one stale site.

**Findings**

- **LOW** — `internal/boardcli/cli.go:90`, a site the F8 fix missed. The comment still reads "the hub's registered account numbers on this machine". F8 fixed the same wording in `accountkeeper.go`, `claudeengine/doc.go`, `battencli/accountpick.go` and `boardcli/doc.go`. Registration is machine-wide now, so this comment contradicts those four rewrites. The review's F8 list did not name this file, but the finding's premise is every doc comment that still says the hub registers accounts. Suggested wording: "the account numbers registered on this machine".

**Sets I checked and found covered**
- **F1:** no other file states that register links only when it creates the directory.
  - A search for "when it creates", "is created, and each of" and "left as it is" outside review and run records found only an unrelated `fabricengine/hook.go` comment.
  - The four sites the review named are rewritten (`claude-accounts.md` twice, `machine.go`, `claudeengine/doc.go`), and so is `_lym/landing/summary.md`.
- **F5:** it adds an `IsDir` check in `RegisterAccount` and in the seed, so no other register path remains.
- **F7:** `numberedRetiredAccounts` has one caller, `accountmigrate.go:66`, so its extra skip reaches every user.
- **F6:** `accountswitch.go:23` and `accountverbs.go:223` agree that `default` records no usage, and so does `claude-accounts.md:72`.

**Not checked:** F2, F3, F4, F9 and F11 each rest on one site, not a set.

**Tool calls**
1. A grep across the repo for stale register wording, "hub registers" wording and the F5/F7 symbols, because my context holds no repo-wide search results.
2. A read of `boardcli/cli.go` lines 88–92, plus greps for register link wording in the docs and for `default` usage-record mentions, to confirm the F8 hit and check F6's wording elsewhere.

No throwaway repositories created.
