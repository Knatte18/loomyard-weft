```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals carried out for review finding F1 (the no-network duty of the gate policy), through the fix-proposal lens.

**LOW: the template comment gives a form the reader cannot copy**
- **Where:** `internal/shuttleengine/template.yaml`, the `tenting` comment, the inserted words "whose grants.yaml must allow no network access (network access none), which lym does not check".
- **Problem:** the comment writes the setting as "network access none". The doc.go and overview.md edits write it as the key form `network.access: none`. An operator who works from the template comment alone gets a form that is not the grants-file key.
- **Evidence:**
  - The tenter v0.2.0 README spells the setting as the YAML `network:` / `access: none`. Its Refusals section says tenter refuses a file "without `network.access` or `network.local_tcp`, naming the key".
  - YAML comments in this template already hold colon-space text. `grep -c '#.*[a-z]: '` counts 2 such lines. So the key form `network.access: none` fits in the comment.
  - Nothing in the shuttleengine tests forbids it. The only template text substitution, `config_test.go:463`, replaces `key: default` pairs of shuttle keys, and `access` is not one of them.

I checked the rest of the proposal and it holds. The key and value are right: the README's `network` section says `access` takes `none` or `proxy`, and `none` gives the program only its own `lo`. Nothing in the proposed text forbids `local_tcp: allow` either, which tests that need a loopback server depend on. I found nothing that the three edits break elsewhere.

No throwaway repositories were created.

Tool calls beyond my context:
1. I listed the tenter module directories and grepped README.md for "network", to confirm where the key form comes from. My context only had the reviewer's claim.
2. I read README.md lines 205–240, 360–385 and 600–615, the grants-file example, the `network` section and the refusals, to check the `network.access: none` semantics. My context lacked them.
3. I grepped the shuttleengine Go files and template.yaml for colon-space handling in comments, to see whether "network access none" was needed to avoid a parser constraint. My context lacked that.
