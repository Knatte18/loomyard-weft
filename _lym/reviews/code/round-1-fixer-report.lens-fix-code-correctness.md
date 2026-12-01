```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's code changes (lens fix-code-correctness).

**LOW — `sandbox_linux_other.go` / `runFilter`:** the F7 claim that the package builds on every Linux architecture other than amd64 and arm64 is false for loong64.
- `GOOS=linux GOARCH=loong64 go build ./internal/farmserve` fails with `sandbox_linux.go:93:21: undefined: unix.SYS_SETRLIMIT`.
- `GOARCH=riscv64`, `s390x`, `mips64`, `ppc64le`, `mipsle`, plus the fixer's own 386, arm, arm64 and windows builds, all compile.
- Cause: `runFilter` still compiles on every architecture and references `unix.SYS_SETRLIMIT`, which loong64 lacks.
- The fixer picked the "keep `runFilter` where it is and add placeholder constants" variant. That variant leaves `runFilter` compiling everywhere, so it only holds where every `unix.SYS_*` it names exists.
- Fix options: put `runFilter` and the filter code under `linux && (amd64 || arm64)`, or narrow the claim in the doc and the summary.

I found nothing else wrong in the code the fix changed.

Traced steps:
- **`farmEnv` / `gateSetEnvNames`:** the session `X=a`, hub `X=b`, tier `X=a` case sends only the last entry, `X=a`. Dropped variables are skipped before the name check. A set name with a case variant of `GOFLAGS` is handled, because `TierEnv` has already collapsed it.
- **`LimitCoreDumps`:** when `Getrlimit` fails or the hard limit is at least 1, the original EPERM is kept. When the hard limit is below 1, the `Setrlimit` fallback's result is what returns.
- **Probe rows:**
  - `prlimit64-with-old` with `{0,0}` is refused by the filter and allowed without it. The fixer's break run confirmed this: it showed `allowed`.
  - `prlimit64-skip` and `prlimit64-read` return errno 0, so they print `allowed`.
  - `core-limit-kept` compares the read-back with the starting limit. `ulimit -c 0` goes through the filter's `setrlimit` skip, so the limit stays at 1.
- **`withLog`:** both kept-root paths still open the log after the sweep. A path that returns nil never redirects the log.
- **`TestServerLogsToItsRAMRoot`:** the log is read through `/proc/<pid>/root` before the kill. The captured stderr is read only after `Wait`, so there is no race.
- **Red-checks:** the fixer's break run showed the PATH, log, prebuild and probe rows failing, and the tier0 `TestFarmRunRequest` break failed too.

Not exercised under the gate (its hard core limit is 0): the F2 core subtest and the F10 `/proc/<pid>/limits` subtest both skip. Their field parsing is correct by inspection: `$5`/`$6` and `fields[4]`/`fields[5]` are the soft and hard values. Neither could be run red.

Tool calls made:
1. Cross-built `internal/farmserve` for riscv64, s390x, mips64, ppc64le, loong64 and mipsle. My context held only the fixer's 386, arm, arm64 and windows builds.
