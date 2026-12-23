```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F4 change set agrees with its surroundings (fix-consistency).

No findings.

What I compared, all from context:
- **D3, first bullet:** "except one that carries signed releases alone (D15)" agrees with D3's Bound ("leaves a link that carries signed releases alone (D15)") and with D15 ("A link to a machine whose build knows no key proof carries releases alone").
- **D6, opening:** "except D15's release-only link" agrees with D15. It also agrees with D6's Rationale and the first Constraint, which both speak only of "a proven connection". D6 says a farm connection always opens with the proof. That matches the D15 acceptance bullet, "whose link takes a release and no farm connection".
- **`PATTERN-peer-join`:**
  - "on every connection but a release-only one" agrees with D3 and D6.
  - "untagged tailnet nodes, SSH or an old approval" matches the three key sources in D3's "counts as recorded" bullet.
  - "Release key pinned only in a join" still agrees with D11.
- **Other `PATTERN` entries:** neither `PATTERN-gate-farm` nor `PATTERN-agent-addressing` says anything about a proof on every connection, so neither needs the exception.
- **Leftover twins:** the earlier grep of `_lym/discussion/` shows no other absolute "every connection" claim in the decision record. The remaining hits are in the lens reports, which record an earlier state.

Further tool calls: none. Throwaway repositories created: none.
