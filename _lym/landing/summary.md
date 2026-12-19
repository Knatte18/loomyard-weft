# Record Septim's kernel release from the real machine

The `septim-osrelease` probe in `lymnet/testkit/farmkit/probes` was rebuilt by hand
from the kernel release named in other Septim recordings.
It is now backed by a recording of the operating system on Septim.

On 2026-12-19, `wsl -u henri -- cat /proc/sys/kernel/osrelease` on Septim printed
`6.6.87.2-microsoft-standard-WSL2` and a newline, 33 bytes, the same bytes as the rebuilt file.
The probe file is therefore unchanged.

Its `sources.yaml` entry now gives the command `cat /proc/sys/kernel/osrelease`, names the recording user `henri`,
and drops the note that said the file was rebuilt.

## Merge danger

**Door:** two-way
**Blast radius:** farmkit
