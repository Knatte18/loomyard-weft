```yaml
lens: fix-code-consistency
outcome: reported
```

**Task:** check that the fix's change set (the F2 comment edits and the F3 change description) agrees with its surroundings.

**Sets left unchecked:** none. F2's two comment sites are both in the one test file. F3's set is `_lym/landing/summary.md`. The repo search found no other doc or caller stating a memory bound for this compile.

**Findings**

1. **MEDIUM**: `_lym/landing/summary.md`, `## Design decisions`, first bullet: "The two settings bound what the compile may take".
   - No memory bound is shown. The same file says the build peaks at 292–296 MB with or without both settings, and starts no worker node either way.
   - `-maxcpucount:1` caps only the MSBuild node count, and `DOTNET_gcServer=0` only selects a collector.
   - F2 removed this kind of claim from the code comment, but the description still makes it.
2. **LOW**: `_lym/landing/summary.md`, `## Design decisions`, second bullet: "no measured run shows the settings changing the compile's memory".
   - This contradicts `## Change` in the same file: "The variable moves `csc` off the server collector, which saved about 3 MB on the 12-processor host."
   - It needs a qualifier, such as that the saving is too small for a test to assert.

**Outside this lens's findings:** the body of `cf9a7794` still says the settings "keep the compile's memory the same on every host", and its `Root-Cause` trailer is unchanged. It cannot be amended, and the correcting commit belongs to F1, which the parent holds.

**Tool calls**
- One `git grep` for `gcServer`, `maxcpucount`, `runDotnet`, `C# fixture`, `CSharpFixtures` and `memory_quit` outside the changed test file: my context did not show which other files mention the compile.

No throwaway repository was created.
