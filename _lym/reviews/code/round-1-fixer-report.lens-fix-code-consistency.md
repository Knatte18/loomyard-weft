```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix set agrees with its sibling docs and covers each set-based finding (fix-code-consistency).

**Findings whose set I left unchecked:** none. F2 is a parent decision and F3 is deferred, so neither has a fix to check. I reran the searches for the F4, F5/F7 and F8 sets.

1. **MEDIUM** — `internal/shuttleengine/claudeengine/doc.go:241` is stale after F4. It still says "RenewDueLogins runs that command, outside every tent, on each of the hub's accounts whose access token expires soon."
   - The code now picks only the account whose token expires first, once per call, and skips an account under back-off. The package doc also never mentions the renewal lock.
   - The fix changed the matching text at `accountkeeper.go:103` and in the `RenewDueLogins` doc, but not this line.

2. **MEDIUM** — `internal/dobbyengine/doc.go:629-630` is stale after F4 and F10.
   - It still says "Deps.Logins.Renew renews … each of the hub's logins whose access token expires within fifteen minutes". The F4 fix changed the matching `LoginDeps.Renew` comment in `logins.go` to "one account per call".
   - Line 636 still says only "An account whose login end is not known posts nothing". It does not say that such an account keeps its earlier notice, which F10 added to `keepLogins` and `LoginsState`.

3. **LOW** — the header and function comment in `internal/dobbyengine/logins.go` are stale.
   - Line 2 says "It renews each login whose access token runs out soon".
   - Line 45 says "keepLogins renews the hub's logins that run out soon".
   - The fix reworded the `Renew` sentence inside the same doc to "the login whose access token expires first", but not these two lines.

4. **LOW** — `internal/beamcli/doc.go:318` is loose against F4. It still says "it renews those that run out soon while the tenting switch is on"; the keep now renews one account a minute, with a back-off.

5. **LOW** — `_lym/landing/summary.md`, in the "The dobby renews for tented waiters" bullet, contradicts itself.
   - It still says `RenewDueLogins(due)` "runs `claude auth status` on each of the hub's accounts whose access token expires before `due`".
   - A few lines below, the fixer added "Each call renews only the account whose token expires first".

6. **LOW** — `internal/shuttleengine/claudeengine/doc.go:167` is the twin of the line F8 narrowed. It still says "A token past its expiry is never renewed, since a renewal would rotate the login under the sessions that hold it."
   - It sits in the usage-reading paragraph, but read alone it contradicts the renewals the engine now makes.
   - F8's fix narrowed only `claude-accounts.md:369` to the usage reader.

Further tool calls:
- grep for `RenewDueLogins`, "renews each" and "login keep" across `internal` and `docs`: to rerun F4's set of sibling docs, which my context did not have.
- grep for "no account usage", "public remote" and "never renewed": to rerun the F5/F7 and F8 sets beyond the files the review named.
- sed of `claudeengine/doc.go:230-250` and `:160-170`, `dobbyengine/doc.go:618-640`, and a grep of `beamcli/doc.go`: to read the package docs the searches hit, which my context did not have.

I created no throwaway repositories.
