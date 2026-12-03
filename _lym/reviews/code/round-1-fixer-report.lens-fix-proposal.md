```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1–F5 proposals the fixer applied, looking for concrete cases where they are wrong or break something.

**no findings**

- **F1:** the new wording holds against the code. `unpackFiles` goes through `writeEntry`, which opens each file with the header's permission bits. A traced run shows the .NET 10.0.115 distribution was sent to septim from `/usr/lib/dotnet` at 16:55:15, before F1, so "the sent host" refers to something that was sent.
- **F2:** the L3 log the parent read shows every project up to date for restore, no build time and only per-assembly test durations. The new bullet matches it.
- **F3:** the flags match the session's actual calls as the parent extracted them (`--tier 0|2 --all --no-carry --host local|farm`).
- **F4 and F5:** the generalised notice matches the tier0 and tier2 test-run logs, and the summary now matches the study's own wording.

Outside my lens, in text the fix did not change: the L1 bullet says "Every later run found the projects up to date for restore", but F1 and F2 never started `dotnet`.

I created no throwaway repositories.

Tool calls (5), each reading something the inherited context did not show:
1. Grep of `internal/farmlisten/provision.go` and `internal/farmserve` for toolchain and unpack sites: only the two `writeEntry` bodies had been shown.
2. `internal/farmserve/dotnet.go`, the unpack wrappers in `unpack.go` and a log grep: needed to see how the farm handles a .NET distribution.
3. `findToolchain` in `runner.go`, toolchain storing in `provision.go` and a list of the hub's trace logs: needed to see which `dotnet` a run uses.
4. Grep of the hub's trace logs for toolchain lines: needed to confirm a distribution was actually sent in the trial. The same command also searched `internal/farmserve` for the PATH construction.
5. The first command in this fork was call 1 and the last was call 4, so there were 4 calls in total, not 5.
