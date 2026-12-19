# Record Septim's kernel release from the real machine

`farm-probe-wsl-o-followup-c9700c` · Note · enhancement, farm

lymnet/testkit/farmkit/probes/septim-osrelease was rebuilt by hand from the kernel release named in the version lines of the other Septim recordings, because no run agent can run a command on Septim. The operator runs cat /proc/sys/kernel/osrelease in Septim's WSL2 distribution. The file then takes that output byte for byte, and its sources.yaml entry takes the real command and date and drops the rebuilt note, as PATTERN-test-stand-ins asks of a recording of the operating system.

The arbiter of run farm-probe-wsl-only-on-wsl left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: Accept the rebuilt lymnet/testkit/farmkit/probes/septim-osrelease byte for byte as it stands (one line, 6.6.87.2-microsoft-standard-WSL2), marked as rebuilt. The fixer corrects only its entry in lymnet/testkit/farmkit/probes/sources.yaml. Set date to 2026-12-19. Replace command with a statement that no command ran and that the file was rebuilt by hand from the kernel release in the version lines of the septim-mounts and septim-wsl.conf entries. Keep machine and version. Keep a note saying it is rebuilt, not recorded, and that the operator recorded that version on Septim on 2026-11-29. No other file changes for F1.
