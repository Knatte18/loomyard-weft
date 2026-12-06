```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-consistency lens over the F3–F6 change set.

no findings

- F4: `hostGeometryOf`'s doc at `internal/areacli/geometry.go:217-218` already names the account directory. The new `RestrictionToMeasure` doc agrees with it, and also names the area temp root, which `RestrictionToMeasure` creates itself.
- F5: the new `doc.go` line agrees with `README.md:99` and `docs/overview.md:1083` on how `lym s` runs over an area hub. No twin text elsewhere still says the exemption covers only the named verbs.
- F6 and F3: nothing else in the change set refers to the deleted subtest or to the old `env_test.go` imports.

Tool calls (2, both `Bash`, no throwaway repository created):
1. Grep of `geometry.go` around `hostGeometryOf`, and of the repository for "writes nothing else" and "exempt from the hub refusal". My context lacked the sibling doc and any other twin of the changed sentences.
2. Grep for "shortcut" and "lym s" in `docs/area-contract.md`, `README.md` and `docs/overview.md`. My context lacked those docs.
