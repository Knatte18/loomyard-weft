# Close inherited descriptors before the area's restriction

A descriptor opened for write before `landlock_restrict_self` keeps its write and truncate rights after it;
only a new open is refused.
The Landlock trials showed this in trial 7 of `docs/research/platform/landlock-trials-2026-12.md`.
Go's `os/exec` closes only descriptors marked close-on-exec in a child,
so a writable descriptor without the flag held by the shell that ran `lym area start` passed to the supervisor,
then to the launcher, and on to every process the launcher started inside the area.

## What changes

- `areaengine.Restrict` first closes every open descriptor above standard error that is not close-on-exec.
  It lists them from `/proc/self/fd` and checks each one's `FD_CLOEXEC` flag.
  Go opens every descriptor of its own close-on-exec, so a descriptor without the flag came in through an exec;
  every descriptor left is close-on-exec and reaches no program the process starts or becomes.
  The step covers both callers of `Restrict`: the launcher and the attach client.
  Standard input, output and error still pass in: `/dev/null` for the launcher, the operator's terminal for the attach client.
- The `areaengine` package doc and the area entry of `docs/overview.md` state the rule.
- `TestArea` starts the area with a descriptor open for write on a file in the user's home, outside the area's grants.
  The descriptor is handed to `lym area start` at a number above the one the start hands its supervisor.
  The test then checks that no process inside the area holds that file open.
  Before the change, the launcher held it.
- `TestRestrictLeavesNoInheritedDescriptorWritable` covers `Restrict` alone in a child of the test binary.
  The child is handed a descriptor open for write without close-on-exec, restricts itself and writes through it.
  The write must answer `EBADF`; before the change it succeeded.
- The trials report's preamble and its index entry record what was done about trial 7, and the decision on trial 4.

## Design decisions

- The step closes the inherited descriptors rather than only marking them close-on-exec.
  A close-on-exec mark keeps the descriptor out of children, but the launcher runs inside the area itself and would still hold it.
- Go telemetry is left alone.
  Trial 4 found `openat ~/.config/go/telemetry/local/weekends` denied inside the area.
  The plan was to set `GOTELEMETRY=off` in the area's environment, but Go 1.26 reads `GOTELEMETRY` from no environment variable.
  `go env` only reports it, and the go command reads the telemetry mode from `<user config dir>/go/telemetry/mode` alone.
  The other ways to turn telemetry off were rejected:
  `TEST_TELEMETRY_DIR` relies on a test hook of the go command,
  and running `go telemetry off` would rewrite the operator's own host mode file.
  The denied open is harmless, since Go goes on without the file,
  and the trials report's preamble and index entry now say so.
- The body of trial 4 in the trials report is unchanged:
  the rule for research reports leaves a report's text as it was and records what became of it in its preamble and index entry.

## Merge danger

**Door:** two-way
**Blast radius:** area
