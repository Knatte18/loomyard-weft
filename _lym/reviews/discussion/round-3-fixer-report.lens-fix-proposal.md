```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposal for F4 as the fix carried it out.

No findings.

Cases I tried against the proposal, none of which held:

- **Exception too wide in D3 or D6.** A relay that strips the proof reaches only a link carrying signed releases. D3's Bound and D15 already accept that, and a farm connection still needs the proof.
- **Another proofless connection left out.** The first-contact answers in D4 and the join's round in D11 come before any recorded key. D3's sentence covers "later" connections and D6's covers "two linked machines", so neither forbids them. The PATTERN text said "every connection" before the fix too, so it is no worse on this.
- **"Old approval" as a way in for new keys.** D14 removes `lym peer approve`, and D15 keeps only keys already recorded, so the words admit no new approval.
- **Role limits lost from the PATTERN text.** Its operator, terminal, role, release-key and `AuthorizedKeysCommand` clauses are unchanged. The proposed rule text measures 278 characters, under the cap of 280.

Further tool calls: none. Throwaway repositories created: none.
