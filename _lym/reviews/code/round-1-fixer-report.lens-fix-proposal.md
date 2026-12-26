```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (lens `fix-proposal`).

1. **LOW**: `docs/security.md`, Secrets by name only ("the orch's session is exempt from the guard that refuses it"), and item 3 of the note `accept-open-security-risks`.
   - **Problem:** The proposed wording names only one of the two exempt sessions, so the operator accepts or refuses a narrower gap than the real one.
   - **Evidence:** `pattern/PATTERN-fabric-boundary.md`, Weft commits: "bar one whose launch spec sets `AllowPush`: the orch's, and a `lym shuttle run`'s when the operator's own shell or an orch starts it." A session an orch starts with `lym shuttle run` can therefore also push with no secret check, and the page does not say so.

I found no other case where a proposal carried out as written is wrong or breaks another part of the artifact.

Tool calls (no throwaway repository created):
- grep of `internal/configengine/layers.go`, `internal/creelconfig` and `internal/configreg`, to see whether a local-layer write gets around the hub-wide refusal; my context did not hold the local-layer rules.
- grep of the local-layer rules in `internal/configengine` and `internal/creelconfig/config.go`, for the same question; guard keys such as the `creel` ones are refused there, so no finding.
