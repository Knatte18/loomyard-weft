verdict: fixed

## Parent changes

## Fixes

- ccfc7ba98 tenting: a write probe drops only a new entry a private place takes — fixes the fix review's finding on 4acfb3bf6. The write probe now gives an identity only for a write that makes a new entry in a directory, at a missing path's nearest directory or in the directory of a link on the way; a write of an existing path's target, or of what lies beneath it, prints `-` and always counts, so a guarded scaffold of the private home with a write grant beneath it counts again. A link in a writable directory no longer ends the judging of its path, so a link in a private place still has its target judged. `TestAgentPolicy_ATaskSessionReadsTheHubAndWritesNoOtherWorktree` now guards lym's state directory, which holds the account directory's write grant, and wants it counted; it fails against 4acfb3bf6's probe and passes at ccfc7ba98. Tiers 0–1 of `internal/tenting` and `internal/shuttleengine` pass, with nothing skipped. 316335d6f stays as it was, since the review found it sound.
