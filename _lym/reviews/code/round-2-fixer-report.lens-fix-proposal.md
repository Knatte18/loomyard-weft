```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out for F1 and F2, as an outsider.

**Finding 1, LOW. `runNeed` in `internal/fabricengine/cleanuporiginonly.go`: dropping the `!held` guard widens the omission to branches the reviewer never named.**
- The suffix loop now runs for every branch, so a branch is left unlisted whenever its name ends in the slug of *any* other entry that stands or is owned elsewhere. The name need not be a prefixed one.
- Concrete case, with the default empty prefix and every run on this machine:
  - The ledger holds an ended run `my-api` and a standing run `api`.
  - The orphan `my-api-weft` exists on origin alone.
  - `warpBranch` is `my-api`, and `HasSuffix("my-api", "api")` is true. `api` stands, so `stands` becomes true.
  - The branch is left out with no entry and no reason, for as long as `api` stands.
  - Before the change, `held` protected it: it was listed and swept normally.
- A second effect: a run that stands at its own entry, `running` true for `my-api`, now gets `here` false. It is silently omitted instead of listed as skipped with the "kept: a run still stands…" reason.
- The direction is safe, since the branch is kept. But the loop matches any suffix of a plain `HasSuffix`, with no `-` boundary. So ordinary slug pairs such as `my-api` and `api`, or `box` and `x`, collide without any foreign prefix.
- The `done-adopted` test row pins only the intended collision. Nothing pins this over-broad one.
- A tighter proposal would require a `-` boundary before the suffix, or would hold the suffix rule to names where the stripped-prefix slug differs from the entry slug.
- Evidence: the loop at `cleanuporiginonly.go` (`if run == slug || !strings.HasSuffix(warpBranch, run)`). The `swept`/`unlisted` rows in `cleanupremove_integration_test.go`.

**F1 proposal, no finding.**
- The set-aside tag prefix pattern `set-aside/<slug>/` is slash-terminated, so it cannot match another slug.
- Snapshot tags sit on parentless commits with no origin record, so they keep nothing.
- `treeAnchor` falls back to the location's anchor and does not error on such a commit.
- A single unreadable tag keeps every origin-only branch. That matches the ruling's "a tag or record that cannot be read keeps the branch".

Tool calls: none; my context already held every file I used.
