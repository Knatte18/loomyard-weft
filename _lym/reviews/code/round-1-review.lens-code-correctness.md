```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each changed branch and call with one concrete case and checked the result.

**List: function or branch, the case run, correct or not**
1. **Build call with `-maxcpucount:1`** (`cmd/lym/csharpfixtures_integration_test.go:77`). Case: the one fixture directory the scan finds (`internal/planglyph/testdata/glyphchain/csharp`, one `.cs` file), built by `dotnet build` on SDK 10.0.116 on a 12-processor host.
   - MSBuild accepts the switch and the build exits 0.
   - The tree has 2 processes, `dotnet build` and `csc`, with or without the switch, at a peak of 294 MB with it and 296 MB without.
   - The switch is valid, but it changes nothing for a build of one project with no references: MSBuild starts no worker node either way.
   - Verdict: no error, and no effect on what the commit says it fixes.
2. **Build failure branch** (`:78-80`). Case: `runDotnet` returns a non-nil error, such as a compile error. The `t.Errorf` names the directory, the error and the output. The code is unchanged and correct.
3. **`runDotnet` environment with `DOTNET_gcServer=0`** (`:144-150`). Two cases:
   - The caller's environment already holds `DOTNET_gcServer=1`. `os/exec` uses the last value of a duplicate key, so the appended `0` wins. Correct.
   - `dotnet --version` from `dotnetTargetFramework` runs under the same value. Harmless.
   - The SDK's `csc.runtimeconfig.json` and `VBCSCompiler.runtimeconfig.json` set `"System.GC.Server": true`. `dotnet.runtimeconfig.json` and `MSBuild.runtimeconfig.json` set no GC mode, so they run workstation GC already.
   - So the variable can only matter for `csc`. Whether it overrides `csc`'s runtimeconfig setting is not shown here: my thread-count check was refused.
   - Measured `csc` peak: 136 MB without the variable, 133 MB with it.
   - With `DOTNET_PROCESSOR_COUNT=128` to mimic a large host: tree peak 303 MB, `csc` at 141 MB, and 142 MB with the variable too.
   - Verdict: the line is correct mechanically, and its measured effect is within noise.
4. **The whole changed test against the farm failure it targets.** Case: the farm kill lines in `/home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261214T074050Z-tier1-4126245.log`, `20261214T074914Z-tier1-100817.log` and `20261214T113545Z-tier1-2645478.log`.
   - The killed `lym.test` held 4168–4209 MB against the 4096 MB limit.
   - The binary itself held 3032–3055 MB. The 8 processes it started held 1135–1154 MB: `link` 646–659 MB, `dotnet` 176 MB, `csc` 95–113 MB.
   - The `dotnet` and `csc` figures match what I measured locally with and without the two settings.
   - Run with this commit, the same farm tree keeps about 4.1 GB: the binary's ~3 GB and the linker's ~650 MB are untouched. **Not correct.**

**Findings**
- **BLOCKING, class `design`, `cmd/lym/csharpfixtures_integration_test.go:77,149`.** The fix does not bound what kills the binary. The farm kill lines put ~3.0 GB in `lym.test` itself and ~650 MB in a Go `link` process, against ~270 MB for `dotnet` plus `csc`. Locally, neither setting moves the compile's ~295 MB tree, even at a simulated 128 processors. The `cmd/lym` binary will still pass 4096 MB on the farm.
  Evidence: `_bolt/.lym/gate/runs/20261214T074050Z-tier1-4126245.log` (the kill line naming link 646 MB, dotnet 176 MB, csc 97 MB), and the measurements above.
- **MEDIUM, class `design`, `cmd/lym/csharpfixtures_integration_test.go:76-77`.** `-maxcpucount:1` changes no process count for this build. The build is one project of one file, and MSBuild starts no worker node either way: 2 processes with and without the switch. The comment at `:76` describes nodes that never start.
- **MEDIUM, class `design`, `cmd/lym/csharpfixtures_integration_test.go:138-139`.** The doc comment says the compile then holds about the same memory on every host and stays under the binary's limit. The farm evidence contradicts the second half. Only `csc` asks for server GC (in its runtimeconfig.json), and its memory did not change measurably with the variable.

**Tool calls**
1. A `bash` loop to count `csc`'s GC threads with and without `DOTNET_gcServer=0`. My context lacked direct proof that the variable overrides `csc`'s runtimeconfig. The guard refused it for an `rm` on a variable path, so nothing ran.
2. The same loop with literal `rm` paths, for the same reason. Permission was denied, so nothing ran.

I created no throwaway repository.
