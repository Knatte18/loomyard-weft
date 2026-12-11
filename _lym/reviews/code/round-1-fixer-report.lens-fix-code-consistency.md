```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the change set for agreement with its surroundings, and rerun each finding's own set search.

**F1 (grants file name literal).** The other `"grants.yaml"` literals in `internal/` all sit in other tests, none in the changed code: `internal/claudecli/machine_test.go:43`, `internal/shuttleengine/tenter_test.go:84,168,779`, and `internal/tenting/tenting_test.go:53,60-63,310,466`. They are outside the review's named site, which is the agent-policy test. They are also a pre-existing set that the review did not raise. The fix covers its named site, so I raise nothing.

**F3 (network doc).** `internal/tenternetdoc/tenternetdoc_test.go:42` says it parses the doc's one yaml block and marks it filled. That depends on the yaml block, not on the edited intro sentence, so the sentence change does not break it. `docs/overview.md:772` already describes the shipped policy. I found no other "Copy the block" or "beside the filesystem grants" wording outside `_lym` and `.lym`. One thing I did not check: whether `tenternetdoc_test.go` anywhere compares the intro prose.

**Findings**
- LOW, `docs/tenter-network.md:5-6`. The new sentence says to merge the block's `env` and `network` entries into the shipped policy. The block also carries a `placeholders:` key (`account_dir`), and the shipped policy presumably already declares it. Line 16 still says "`account_dir` is the one placeholder lym fills". The sentence names only `env` and `network` and does not mention `placeholders`. A reader could add a duplicate `placeholders` key. Evidence: the doc's yaml block starts with `placeholders:\n  account_dir: {kind: dir}`. I did not verify that the shipped `grants.yaml` already declares `account_dir`.

No other findings.

Tool calls made:
1. Grep for `"grants.yaml"` literals under `internal` Go files, to check F1's set.
2. Grep for copy-the-block wording across md, go and yaml files, to check F3's set.
3. Grep in `tenternetdoc`, `docs/overview.md` and the `PATTERN` file for prose that depends on the changed sentence. My context lacked those files.

No throwaway repositories created.
