# Name Septim's kernel release file as recorded on the machine

`lymnet/testkit/farmkit/probes/septim-osrelease` was rebuilt by hand from the kernel release in the version lines of the other Septim recordings,
and its `sources.yaml` entry said so.
On 2026-12-19, `cat /proc/sys/kernel/osrelease` run on Septim as user `henri` printed the one line `6.6.87.2-microsoft-standard-WSL2` and a newline, 33 bytes,
the same bytes as the file.

The file stays unchanged.
Its `sources.yaml` entry now names that command as its source, dated 2026-12-19, with the user in its machine line as the other Septim entries have it,
and drops the note that called it rebuilt.
A recording of the operating system names the command that produced it, so the entry no longer marks the file as a stand-in rebuilt without one.

No code or test changes: the file's bytes, which the tests read, are as before.

## Merge danger

**Door:** two-way
**Blast radius:** testkit
