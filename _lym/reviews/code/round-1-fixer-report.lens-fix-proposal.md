```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out (fix-proposal lens).

no findings

What I tried:
- **F1, unsetting `GIT_CONFIG_PARAMETERS` wholesale:** this would hurt a test-binary helper that git runs under `git -c protocol.…`, if its `TestMain` stripped the opt-in. I found no such helper. The `ext::` tests I saw name their remotes `touch`, `hang`, `script` and `printEnv`, which the file header calls shell scripts, and my grep matched no test that has git run `os.Args[0]`.
- **F1, dropping every `protocol.*` entry:** this also drops `protocol.version`, which has no effect on what a test may reach. The `trace2.maxFiles` entry is kept.
- **F2, the re-exec:** each of the three overrides would widen `http` by itself if left in place. The pass-line check rules out a filter that matches nothing, and the filter stops recursion.
- **F3 and F4:** the reworded text matches the code.

Not a finding under the rubric: an inherited `include.path` entry in a `GIT_CONFIG_COUNT` list could still bring in protocol keys. It is contrived, the review did not ask for it, and the fix did not make it worse.

Tool calls:
1. Grep of test files for git-run helpers that re-execute a test binary. My context had no search for this.
