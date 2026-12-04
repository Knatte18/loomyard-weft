```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F1 and F2 fixes cover every member of the sets those findings depend on.

**Findings left unchecked:** none. F3 is `decision`-class and was not fixed, so I did not search it.

**F1 (sites that name packages from assets-file dependencies):** The `assets.Targets` loop in `internal/farmlisten/dependencies.go` is the only site. The search found no other reader outside that file. Lock files already skip `Project` entries, and the library loop adds only `package` entries.

**F2 (sites that read lower bounds or describe that read):** The code gate, both doc comments, `doc.go` and the change description all carry the lock-file condition. `docs/gate-farm.md:135`, `internal/gatecli/doc.go:533`, `internal/farmwire/runmessages.go:28` and `internal/farmlisten/language.go:86` describe the read generically and stay true.

**Findings:**

1. **LOW**: the `WorktreeDependencies` doc comment, `internal/farmlisten/dependencies.go:65`.
   - Changed text: "also names the lowest version each of its dependencies admits".
   - The rewrite dropped "package" from the old "each package dependency it records". The code now skips dependencies on referenced projects (`if referenced[strings.ToLower(name)] { continue }`), so "each of its dependencies" claims more than the code does.
   - `doc.go:61` and the `worktreePackages` comment still say "package".

2. **LOW**: the `projectAssets.Targets` field comment, `internal/farmlisten/dependencies.go`, just above the `Targets` field. The fix did not edit it, but the F1 change reaches it.
   - Text: "with the version range of each package it depends on".
   - The map also holds dependencies on projects, written as bare versions, which is F1's premise and what the new `referenced` filter handles. A reader of the type would not expect project names in that map.

**Tool calls:**
- `grep` for `assetsFileName`, `projectAssets`, `minimumVersion` and `library.Type` in Go files outside `dependencies.go`: my context did not show whether other readers exist.
- `grep` for assets-file, lock-file and `WorktreeDependencies` mentions across Go and Markdown: my context showed only some of the sites that describe the read.

I created no throwaway repositories.
