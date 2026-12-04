```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1–F4 changes.

**Findings left unchecked:** none.

**Result:** no findings.

- **F1:** my search for text about tool-skip lines found the stencil's two bullets, both in their changed form. `docs/gate-farm.md` and `internal/gatecli/farmdoc.go` already state the exception for programs the farm run carries.
- **F2:** in the farm, gate CLI and gate slot packages, the remaining non-test `"go"` and `"dotnet"` literals are farmwire's `Language` constants and `programs` table, and gateslot's scoper names. The one other is `defaultGoBinary = "go"` (`internal/gatecli/cli.go:32`). Judging by its name, it is the gate's default go binary rather than a farm toolchain row, and F2 did not name it, so I note it without raising a finding. `dotnetProgram` has no remaining use.
- **F3:** the hub language and the listed toolchains now go through the one guarded loop in `farmPrograms`, which covers both sources of the list.
- **F4:** the premise is a single test row, so there was no set to rerun.

**Tool calls:**

1. Grep of farm and gate code for program-name literals in command, lookup and assignment forms: my context had no search of this kind beyond `"dotnet"`. It returned nothing, and call 3 supersedes it.
2. Grep of markdown and Go text about tool-skip lines: my context had no search for other copies of the F1 rule.
3. Grep for every non-test `"go"` and `"dotnet"` literal in the farm and gate packages: my context had no `"go"` search across all of them.
4. Grep for `.Program()` and `dotnetProgram` uses, and the skip text in `docs/gate-farm.md` and `farmdoc.go`: my context lacked the post-edit use list and those doc lines.
