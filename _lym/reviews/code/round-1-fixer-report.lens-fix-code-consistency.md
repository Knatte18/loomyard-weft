```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its surroundings and covers each finding's set.

**Sets left unchecked:** none. I reran the searches for F1 (temp directory lifetime), F2 (`lym claude run` sites), F3 (account-reach claims), F4 (standing approval) and F6 (before-each-start and `rm-guard` text). F5 has no set beyond its own function. F3, F4 and F6 show no missed member.

**Findings**

1. **MEDIUM**, F1 twin not updated, `internal/shuttleengine/doc.go:68`.
   It still says "Code lym runs in a worktree gets one that lasts as long as the starting process's own run directory."
   Inside a tent the code now takes the session's own `TMPDIR`, which lasts as long as the session. The fix says so in `tenter.go:59-60` but not in this package doc.

2. **LOW**, F1 twin not updated, `internal/shuttleengine/tentaccount.go:226` (`tentConfinement`).
   "Its temp directory lasts as long as sessionOwner." is false for a start inside a tent. The fix added that exception to the same sentence on `codeRunConfinement` (`tenter.go:142`), which calls this function.

3. **LOW**, F2 twin not updated, `internal/claudecli/doc.go:42-50`.
   The package doc lists how `run` behaves with tenting on: it runs under tenter, warns when there is no tenter, and refuses on an unreadable policy or config. It omits the new refusal of a start from inside a tent, which `machine.go`, its help text and `docs/overview.md:859` now state.

4. **LOW**, `internal/tenting/tenting.go`, `ForAgent` doc.
   "It fails when the session directory is declared and sessionOwner does not exist" no longer holds inside a tent. There `startTempDir` returns the caller's `TMPDIR` without looking at `sessionOwner`.

Tool calls (4 of 6):
- grep for account-reach claims across `docs`, `internal` and `_lym/landing`: my context held only the sites already edited.
- grep for temp-directory lifetime and standing-approval text: the sibling sites were not in context.
- grep for `lym claude run` and `rm-guard` / before-each-start text: the sibling docs were not in context.
- `sed -n` of `claudecli/doc.go`, `tentaccount.go` and `shuttleengine/doc.go`: I needed the text around the grep hits.

I created no throwaway repositories.
