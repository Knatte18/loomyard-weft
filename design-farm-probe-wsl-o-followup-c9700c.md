# Record Septim's kernel release from the real machine

`farm-probe-wsl-o-followup-c9700c` · Task · enhancement, farm · starting · Worktree-Create

Depends on: [`farm-probe-wsl-only-on-wsl`](design-farm-probe-wsl-only-on-wsl.md)

`lymnet/testkit/farmkit/probes/septim-osrelease` was rebuilt by hand in run farm-probe-wsl-only-on-wsl,
from the kernel release named in the version lines of the other Septim recordings.

## Recorded on Septim

On 2026-12-19 the orch ran, on Septim, `wsl -u henri -- cat /proc/sys/kernel/osrelease`.
Its output, byte for byte, is the one line `6.6.87.2-microsoft-standard-WSL2` followed by a newline (33 bytes),
the same bytes as the rebuilt file.

## Change

- Keep `septim-osrelease` as it stands, since the recording matches it.
- In its `lymnet/testkit/farmkit/probes/sources.yaml` entry, set `command` to `cat /proc/sys/kernel/osrelease`, `date` to 2026-12-19,
  and drop the note that says the file was rebuilt, as PATTERN-test-stand-ins asks of a recording of the operating system.
