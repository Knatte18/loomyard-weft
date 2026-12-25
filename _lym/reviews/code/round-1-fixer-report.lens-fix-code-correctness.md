```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fixer changed (lens fix-code-correctness).

no findings

What I traced:
- `InheritAutonomy` for a beam with no level of its own and an invalid level above: `refusal` is returned and nothing is written.
- The same case with a read failure that isn't `ErrInvalid`: it returns the new error.
- An invalid level in the beam's own file: `OwnSettingFile` returns its path, so the unset still runs.
- A failing `OwnSettingFile`: it returns before the new branch.
- The signature is unchanged, and the one production caller, `switchAutonomy`, only forwards the error.

The fix added no tests. I did not review F1, F3 or F4 beyond their text, since none changes a function or a branch.

Tool calls:
- grep for `InheritAutonomy(` callers and `fileTaskSetting`: neither was in my context.
- Read `internal/beamcli/autonomytoggle.go`: needed to see how the caller handles the error.
- grep for `TaskSettingChainFromBoard` and `lookupWithPlace`: needed to check whether a beam could have `From` equal to itself with no own file.
