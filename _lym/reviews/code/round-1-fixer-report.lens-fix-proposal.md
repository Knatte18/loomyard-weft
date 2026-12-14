```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F2 and F3 as the fixer carried them out.

1. **MEDIUM**: `_lym/landing/summary.md`, the title "Bound the C# fixture compile…" and the Design decisions line "The two settings bound what the compile may take".
   - The same file says the switch changes no process count, the variable saves about 3 MB, and no measured run shows the settings changing the compile's memory.
   - `-maxcpucount:1` caps the node count and `DOTNET_gcServer=0` selects a collector. Neither is a memory bound.
   - F3's proposal asked to rewrite Cause and drop two claims, so the bound claim survived outside its list.
2. **LOW**: `cmd/lym/csharpfixtures_integration_test.go`, the comment at line 76 and the two new `runDotnet` doc lines, carried out as F2 proposed.
   - "-maxcpucount:1 caps the build at one MSBuild node" only restates the flag, which the code-quality rule forbids. Deleting it loses nothing that holds.
   - The doc lines say what `DOTNET_gcServer=0` does but no longer say why it is set, because the proposal removed the only reason given. A reader cannot tell whether the variable is safe to delete. A true reason would be that it keeps the compiler off per-processor server GC heaps.
3. **LOW**: `_lym/landing/summary.md`, "The change does not bring the farm's tree under the limit."
   - This is stated as fact, but no farm run with the change was measured. The figures are from the 12-processor host, including one with `DOTNET_PROCESSOR_COUNT=128`.
   - The kill-line figures are from the moment of the kill, 72–113 MB over the limit, not from a run with the settings.
   - The text that holds is that nothing measured shows the change bringing the tree under the limit.

Tool calls:
- One Bash call: the commit time of `cf9a7794d` and the farm gate logs for a `cmd/lym` kill or pass after it. My context had no run made after the change. The `ok` lines do not name their host, so they settle nothing.
