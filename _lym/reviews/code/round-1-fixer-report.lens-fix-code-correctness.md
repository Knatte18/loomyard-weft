```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (the decoy gate in the `childTests` loop and the file header).

no findings

Traced through:
- **Row with `wantCovered == false`:** the decoy record holds `hubEntry`. The decoy gate has an empty slug and no exemption, and `Entry.covers` accepts a hub scope for an empty slug, so a no-op install reads `true` and the row fails.
- **Row with `wantCovered == true`:** the decoy has no live entry, so a no-op install reads `false` and the row fails.
- **`pauserecord.Update` failure:** the row stops at `t.Fatal`.
- **Cleanup:** each row's cleanup restores the gate that was installed before its decoy, which also removes the row's own install. The parent's sentinel cleanup is unaffected.
- **Red run:** with the install removed, all the process-kind rows failed, including both rows F1 named. `gate.go` was then restored and the diff against HEAD was empty.
- **Header:** the new sentence holds for both the steps that set live entries and those that build on earlier ones.

No tool calls made.
