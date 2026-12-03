The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/gatecli/doc.go:410: wrapped break: // It refuses while `gate.farm.ssh` is empty, when `ssh -G` resolves it to a user other than root,
internal/gatecli/doc.go:422: wrapped break: // It gives this machine's public key SSH access as root to the WSL distribution on the destination's port,
internal/gatecli/doc.go:424: line length: // pair then starts the farm over SSH as `lym gate farm start` does, handing a farm server already connected the pairing again.
internal/gatecli/doc.go:426: line length: // The start writes the hub's start script on the farm machine and starts it in a session of its own, its output in a log beside it.
internal/gatecli/doc.go:439: line length: // It starts the hub's listener first when none runs, and holds the farm directory's start lock, registered as the hub's farm starter.
internal/gatecli/farmssh.go:118: wrapped break: // sshPublicKey returns the public key of the first identity file that has a public key file beside it,
internal/gatecli/farmssh.go:140: line length: // farmSetupTitle names what the setup script creates on the farm machine: its keeper window, logon task and firewall rule.
internal/gatecli/farmssh.go:143: line length: // farmSetupScript is the Windows batch script that gives this machine SSH access as root to the farm machine's WSL distribution.
internal/gatecli/farmssh.go:147: line length: // It runs sshd on the port, keeps the distribution running in a minimized window and points the port at WSL's current address.
internal/gatecli/farmssh.go:149: line length: // A setting already present in .wslconfig or wsl.conf is left as it is, and the farm's start probe names one that is wrong.
internal/gatecli/farmssh.go:352: line length: // The listener that wrote record must be live and hold no farm, and must neither drain nor expect a lost farm to dial again.
internal/gatecli/pair.go:2: wrapped break: // It keeps the hub's token and farm server binary, starts the listener, writes the farm machine's setup script
internal/gatecli/pair.go:111: line length: // runFarmPair pairs the hub that contains the seam directory, writes the setup script, starts the farm and returns the verb's exit code.
internal/gatecli/pair_integration_linux_test.go:352: wrapped break: // sshHome returns a home directory that holds a public key file beside each identity file under `~`
internal/gateslot/config.go:284: line length: // `gate.slots`, `gate.tier_parallel`, `gate.farm.listen`, `gate.farm.ssh` and `gate.farm.tier_parallel` take a machine override,
internal/gateslot/doc.go:104: line length: // `gate.slots`, `gate.tier_parallel`, `gate.farm.listen`, `gate.farm.ssh` and `gate.farm.tier_parallel` take a machine-local override.
internal/lymdirs/dirs.go:244: wrapped break: // FarmStartStampName is the file under the farm directory whose modification time is when a gate call last started
internal/lymdirs/dirs.go:249: wrapped break: // FarmStartLogName is the file under the farm directory, on the calling machine, that holds the log of the starts
internal/lymdirs/dirs.go:253: wrapped break: // FarmSetupScriptName is the file under the farm directory, on the calling machine, that holds the farm machine's
internal/lymdirs/dirs.go:303: wrapped break: // FarmStartLogSuffix closes the name of the file beside a hub's start script that holds the output of its starts
internal/runproc/doc.go:9: line length: // Their roles are `RoleSync`, `RoleSlackRelay`, `RoleBoardServer`, `RoleFarmListener`, `RoleFarmStarter` and `RoleWindowWatch`.
