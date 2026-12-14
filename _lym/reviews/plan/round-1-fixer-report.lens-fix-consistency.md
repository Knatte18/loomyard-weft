```yaml
lens: fix-consistency
outcome: reported
```

**Task:** fix-consistency check of this round's plan edits against their surroundings.

**Findings**

1. **MEDIUM.** Changed text: card 3, `take` now returns `(string, error)`, "which the connection keeps for card 4's refusal".
   Keeping the error needs a new field on the `connection` struct, but card 3's **Edit:** list names `connection.control` and not `internal/farmserve#connection`. Only card 4 lists the struct.

2. **MEDIUM.** Changed text: card 4's rewritten `ACallerOfAnotherBuildUpdatesTheFarm...` bullet, which replaces only the `checkInstalled` call. This gap predates the fix, but it sits in the subtest the fix rewrote.
   - The subtest also waits for `farmOf(built, "takes this hub's build once its active runs end")` (`update_integration_linux_test.go:291`).
   - Under card 4 the second listener pushes, and card 2's step 3 sets a different down text: "taking this machine's release of that serial once its active runs end".
   - Card 4's gate would fail on that wait, and the bullet does not say to change it.

3. **LOW.** Changed text: card 6, the new "a probe that exits 0 but prints another version records nothing and runs nothing; the script stops" bullet.
   Card 8's `docs/gate-farm.md` sentence still reads "An installed release whose probe fails falls back to the previous release after the failed one is recorded as refused", with no handshake-version exception. A version mismatch is a failed probe to today's `probe` function, so the doc sentence would be wrong for that case.

4. **LOW.** Changed text: card 6, the "record already names the installed server's SHA-256" bullet.
   - It says "without one the script stops with the remove-the-stored-release way forward".
   - "Without one" includes a previous server whose probe fails on the machine.
   - The sibling bullets and today's `probe_or_stop` stop such a case with the machine way forward. As written, the operator would be told to delete a healthy release.

5. **LOW.** Changed text: card 4, `releaseStore.store` "renames that into the release directory's place".
   A rename onto a non-empty directory fails. Card 3's promotion says the release directory moves aside first, and this text omits that step.

**Tool calls:** one. I read cards 7 and 8, which my context did not hold, to check for stale twins. No throwaway repositories were created.
