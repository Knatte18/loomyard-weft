```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals behind F1 and F2, both fixed as proposed.

Proposals challenged:
- **F1:** one case found, below.
- **F2:** no case built. A project with a lock file beside it that references an unlocked project is still covered by the unlocked project's own assets file. An unlocked project that references a locked one reads the ranges in its own assets file.

Findings:

**LOW**: `internal/farmlisten/dependencies.go`, the `referenced` set built from `assets.Libraries` and the `if referenced[strings.ToLower(name)] { continue }` skip.
- **Summary:** the set covers the whole assets file, so an id that is a project in one target and a package in another has its package ranges skipped in every target.
- **Case:** a multi-targeted project has `<ProjectReference Include="..\Foo\Foo.csproj">` under one target framework and a `PackageReference` that brings in package `Foo` under another. `libraries` then holds `Foo/1.0.0` with type `project` and `Foo/2.x` with type `package`. In the package target, a library that depends on `Foo: "1.5.0"`, eclipsed by 2.x, names nothing, so the farm's offline restore asks the feed for `Foo` 1.5.0.
- **Evidence:** the set is filled from every `Libraries` key whatever target uses it, and consulted for every `target` in `targets`. Each `targets` entry holds its own libraries keyed `<id>/<version>`, so a set built per target would not have this overlap. `projectAssets.Targets` does not decode the entry's `type` today, but `assets.Libraries[key].Type` gives it.
- **Reach:** this is narrow. The selected 2.x version is still sent as a package library; only an eclipsed lower bound of that id is lost. I built the case from the assets format and did not observe it in a real file.

Note on F2, not a finding: its premise, that a restore from a valid lock file reads no eclipsed lower bound, is still not shown by anything in this session. The NuGet source fetch came back unclear, and the farm fixture test failed here at farm provisioning (the `apt-get` lock) before any farm restore. If the premise is false, lock-file projects behave as they did at the merge base. The fixer-report should say the claim is unverified. The sentence in `_lym/landing/summary.md` that the fixture test "passed" rests on no run seen in this session.

Tool calls made: none. No throwaway repository created.
