```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the decision record or to its added entry.

**Decisions** (the `## Goal` points and the one `Added after Discussion` entry)
- **G1**: a `lymbin` farm start that maps the user's subuid range, with the server as namespace root and the run user as a second mapped uid. Built by C2.
- **G2**: a start script that puts tmpfs over `/srv` and the farm's `/var/lib` directories and binds an `/etc/passwd` holding `lymfarm-run`. Built by C2, and C1 is forced by it.
- **G3**: a tier2, upkeep-only test that runs the dotnet fixture under umask 077 through that server and skips with a stated reason on a host with no subuid range. Built by C5, with C2's `subordinateRanges` skip; C6 is forced by it.
- **G4**: widen `lymbin`'s os/exec exemption in `PATTERN-test-isolation` to cover `newuidmap` and `newgidmap`. Built by C4 and C3.
- **G5**: a root-mode step that fails inside a user namespace is reported in the change description, not worked around. Built by `_lym/landing/summary.md` under "Design decisions": the core-limit EPERM is reported, and no code works around it.
- **A1** (parent, 2026-12-04): the root-mode test skips when the hard core limit is below 1; the non-root umask test stays; `LimitCoreDumps` and the gate prelude stay untouched. Built by C5's `skipUnderHardCoreLimitBelowOne`. The diff stat touches neither `internal/farmserve/sandbox_linux.go` nor `cmd/lymfarm/main.go`. The umask test's body is unchanged (C7).

**Changes**
- **C1**: the run-user and dpkg-status constants move into `lymdirs` (`internal/lymdirs/dirs.go`, `doc.go`), and farmserve's references follow (`launch_linux.go`, `provision.go`, `serve.go`, `provision_integration_linux_test.go`). Forced by C2 (G2): the kit has to name the run user and the dpkg path, and it cannot import `farmserve`, whose tests import the kit (per the change description).
- **C2**: `StartRootFarm`, the two start scripts, `subordinateRanges`, `readSubordinateRange`, `writeRunUserPasswd` and `writeIDMap`, plus `endFarmOnCleanup`, which `StartFarm` now shares (`internal/testkit/lymbin/farm_linux.go`). Traces to G1 and G2, and the skip traces to G3. Extracting `endFarmOnCleanup` is forced, because the two callers share it.
- **C3**: the `lymbin.go` package doc gains the exemption lines for `newuidmap` and `newgidmap` (G4). Its "Tier1 … alone" becomes "tier 1 and above", which the tier-2 caller C5 forces.
- **C4**: the `PATTERN.md` entry and `pattern/PATTERN-test-isolation.md`. The exemption widening traces to G4. Adding `StartRootFarm` as a permitted way to start a farm is forced, because without it C5 would break the rule.
- **C5**: the new `farmdotnetrootmode_integration_linux_test.go`, holding `startRootFarm`, the core-limit skip and the test. Traces to G3 and A1.
- **C6**: `serverInput` is split out of `startServer` in `farmrun_integration_linux_test.go`. Forced by C5, which reuses it.
- **C7**: the umask test's doc comment loses the sentences saying no tier can start a root-mode farm. Forced by C2 and C5, which make those sentences false; the body is untouched, as A1 requires.
- **C8**: the gofmt commit `806159667` and the comment line-break commit `f82094634` reformat lines that C1 to C5 changed, so both are forced.

**Findings:** none. Every change traces to a decision or is forced by one, and every decision is built.

G2 asks for tmpfs over "the farm's `/var/lib` directories", and the diff lays a single tmpfs over the whole of `/var/lib` while carrying `/var/lib/dpkg` through. The change description gives the reason: namespace root cannot create the `lymfarm-&lt;language&gt;` directories in the host's `/var/lib`. I read this as the goal point's mechanism being met, not as a scope deviation, so it is not a finding.

**Tool calls:** none. I made none.

**Throwaway repositories:** none created.
