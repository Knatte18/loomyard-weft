# Card 10 — selfexec-farm-binary

**Create:**
- `internal/selfexec#FarmBinaryName`
- `internal/selfexec#FarmBinary`
- `internal/selfexec#ResolveFarmBinary`
- `internal/selfexec_test#TestResolveFarmBinary`

**Extends:**
- `internal/selfexec/doc.go`

**Uses:**
- `internal/selfexec#ResolveLymBinary`

**Intent:** Name the farm server's binary once, and find it beside `lym` (`PATTERN-child-processes`: the caller finds `lymfarm` beside the `lym` that `selfexec.LymBinary` names).
`FarmBinaryName` is the program's file name, with `.exe` added on Windows by `ResolveFarmBinary` as `lym`'s is.
`ResolveFarmBinary` resolves the lym binary through `ResolveLymBinary` over executable, so it refuses the running test binary as that does, and returns the path of `FarmBinaryName` in the same directory.
It does not stat the file; its callers report a missing one with their own way forward.
`FarmBinary` is `ResolveFarmBinary(os.Executable)`.
`tools/deploy` and `lym gate farm pair` take the name from `FarmBinaryName`.
The package stays inside its leaf allowlist.

Tests: `TestResolveFarmBinary`, tier0, pins the path beside a given lym path, `.exe` included on Windows; the refusal of the running test binary is `ResolveLymBinary`'s, which its own tests cover.
It adds under 0.1 s to one tier0 run.

**ImpactSummary:** Adds one constant and two functions to a leaf package; no existing caller changes.
