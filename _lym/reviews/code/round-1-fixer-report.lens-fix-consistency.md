```yaml
lens: fix-consistency
outcome: reported
```

No findings.

The F1 and F2 changes agree with their surroundings:
- **`lymbin.go:6-7` and `pattern/PATTERN-test-isolation.md:193`:** both now name the same two starts, in the same words.
- **`farm_linux.go:1-2`:** the file header already names both starts, so it matches.
- **Failure messages:** the grep found no other file that matches on the old failure text. `StartFarm`'s message is unchanged, and the new branch is guarded on `CLONE_NEWUSER`, which only `StartFarm` sets.

Tool calls made:
1. `grep -rn` over `*.go` and `*.md` for the failure text and the exemption wording. I ran it to find twins of the changed text, which my context lacked.

No throwaway repositories created.
