```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its surroundings and covers each finding's full set.

Sets left unchecked: none.

1. **LOW**: `TriageState.SweptAt`'s doc comment, left unchanged at `internal/dobbyengine/triage.go:158`, is stale after the F3 fix.
   - It says the map holds "each note a sweep line listed to when its agent started".
   - `sweepStep` now also records every note of a failed or refused start, where no agent started.
   - The fix's own `sweepStep` comment and the new bullet in `internal/dobbyengine/doc.go:965` say so.

2. **LOW**: `internal/boardcli/doc.go:124-125` lists the refusals of `triage start` without the new repeated-slug one (F8).
   - It reads: "It refuses while any triage record stands, a run agent's session, any machine but the worktree's owner, and a worktree whose own level gives the autonomy module no note-to-task step."
   - The verb's help text and `_lym/landing/summary.md` got the repeated-slug refusal; this package doc did not.

3. **LOW**: the header comment of `TestTriageStart` in `internal/boardcli/triagestart_integration_test.go` omits the new case.
   - It lists the refusals the test drives, starting "It refuses a run agent's session, and a prime whose own level…".
   - The added `APayloadListingANoteTwiceIsRefused` subtest is not mentioned.

The reruns of the F9 and F14 searches (`TriageAgentPrompt`, `triageReleases`) found no remaining hit. For F10, the only "fingerprint" left in `internal/autonomyengine` is the JSON tag at `release.go:33`, which is a wire or record name rather than a comment.

Tool calls:
- grep for `fingerprint`, `triageReleases` and `TriageAgentPrompt`: rerun of the F10, F9 and F14 searches, which my context had only partly or from before the edits.
- grep for refusal and sweep wording across `internal`, `docs` and `contracts`: my context did not show every doc that describes them.
- read `internal/boardcli/doc.go:105-137`: the file was not in my context.
