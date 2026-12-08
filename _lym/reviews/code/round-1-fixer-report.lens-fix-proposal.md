```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer applied as written (F1–F5) through the fix-proposal lens.

no findings

- **F2:** `RemoteURL` wraps `ErrRemoteNotConfigured` with `%w` both for a missing remote and for one with no URL, so `errors.Is` still sends a hub without origin down the local-only branch. Any other error now fails the report. A repository go-git cannot open would already have failed at `TagRefs` before this branch, so no case that used to succeed now fails.
- **F3:** `SHAExists` resolves the hash to a commit, and every origin archive-tag commit `remoteTagsUnder` returns is already peeled to its commit. When the check itself errors it returns false, which only means the commit gets fetched anyway, so it is harmless. `readGoGit` re-syncs packs on every read, so `Log` still sees commits fetched in the same call, and when every commit is already held, `Log` reads them with no fetch.
- **F4:** Naming the group ("the run reports and the gate report's fixer tally") covers `lym retro` and dobby's timing medians, since both read through `reportengine.Open`. Nothing else in the PATTERN entry depends on the two verbs being named.
- **F5:** The merged sentence still holds: the remote-refs lock is taken inside fabricengine, so "takes no lock of its own" is true.
- **F1:** The new texts drop only the write-nothing claims. landed's "writes files only under &lt;dir&gt;" is untouched, and "changes no branch or tag" holds because the fetch passes `--no-tags` and fetches by SHA.

Tool calls:
- Read `SHAExists` and `readGoGit` in `internal/gitrepo`, because my context did not show how `SHAExists` resolves a hash or whether packs re-sync before the post-fetch `Log`.

No throwaway repositories created.
