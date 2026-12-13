```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1–F5 change set.

Finding sets left unchecked: none.

**LOW**: `internal/tenting/agentpolicy_credential_test.go` doc comment (F4), and its twins.
The doc comment now says the test judges only grants written under `~/`. The same unqualified claim remains in two places the fix did not change:
- `docs/overview.md:800`: "and a test holds that no grant reaches that directory."
- The same test file's header, line 1: "checks that no grant of lym's agent policy reaches lym's credential directory."

Absolute and `${...}` grants are not judged, so both claim more than the test holds. This is marginal: the shipped policy passes and the launch guard still refuses such a start.

The other sets agree:
- **F1:** outside tests and research notes, the searches for the writable-root default turned up no other statement of it that is stale.
- **F2:** the other search hits for `GOCACHE` and `GOMODCACHE` in `.md` and `.yaml` files carry no second env `keep` block.
- **F3:** the remaining autorun mentions do not claim that the policy covers nested files.
- **Test names:** nothing still references the old F3 test name.

Outside my lens, for whoever checks correctness: `prepareLaunch` calls `engine.Prepare`, where Codex's `readyHome` drops writable roots that don't exist, before `launchWithTenter` reaches `ForAgent`, which creates the caches. So on a machine with no agent caches yet, the first tented Codex launch leaves both new roots out.

Extra tool calls (4 of 6), none of which created a throwaway repository:
- `git grep` for the writable-root strings: the parent's grep covered only `internal/` and `docs/`.
- `git grep` for `GOCACHE|GOMODCACHE` in `.md` and `.yaml`: my context had no repo-wide search.
- `git grep` for autorun coverage wording: my context did not have it.
- `git grep` for the test names, plus a read of `internal/tenting/doc.go`, which does not exist: my context did not show references across the repo.
