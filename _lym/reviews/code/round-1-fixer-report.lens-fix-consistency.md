```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-consistency lens over the change set, looking for stale twins and cross-references.

**Finding 1: LOW.** `docs/reference/claude-accounts.md:109` ("At a usage limit") and `docs/reference/claude-accounts.md:105` (the migration section).
- Line 109 reads "The limit is recorded against the account the run launched under."
- The fix to `SwitchAccount` (`accountswitch.go`) now records no block for a run launched on `default`.
- The doc's statement is therefore broader than the code, and a reader would take it to cover `default`.
- The updated `SwitchAccount` doc comment says the opposite, so the two now disagree.
- Suggested rewording: "…against the account the run launched under, unless that account is `default`, which records none."

**Finding 2: LOW.** The migration section of `docs/reference/claude-accounts.md` (near line 101, the section that says the retired list registers each `~/.claude-account<n>`) and `claudeengine/doc.go:64`.
- Both describe the migration as registering "each `~/.claude-account<n>` of positive weight".
- The fix to `numberedRetiredAccounts` skips an entry whose directory resolves to `~/.claude`.
- The new `numberedRetiredAccounts` doc comment states that skip. The prose twins in the doc and in `doc.go` do not.
- The twin sentences for the seed (`doc.go:49`, `claude-accounts.md:30`) do carry "skipping one that resolves to `~/.claude`", so the migration text is the odd one out.
- I did not read line 101 of the doc directly, only the grep line for it.

**No finding on the other twins.**
- The register text in the CLI `Long`, `docs/reference/claude-accounts.md` (bullet and step 1) and `doc.go:51-55` agree with each other and with `RegisterAccount`.
- The `_lym/landing/summary.md` bullet agrees too.
- The four "hub registers" comments are reworded.
- A grep for the old "created only when it creates the directory" wording found no leftover twin.

Calls made (1 Bash, 1 Read; 2 of 6; no throwaway repository created):
- Bash: grepped the repository for stale register wording, usage-block wording and exit-code wording in the docs. My context lacked a repo-wide search.
- Read: `docs/reference/claude-accounts.md` lines 105-116, to see the usage-limit section, which my context lacked.
