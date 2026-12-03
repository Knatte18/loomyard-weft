The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/farmlisten/doc.go:90: line length: // `Options.DrainWait` replaces those waits, and `TestWait` reads a replacement from the environment value `TestWaitEnv` names.
internal/farmlisten/drain.go:23: wrapped break: // TestWaitEnv names the environment value that, holding a Go duration such as 100ms,
internal/farmserve/doc.go:46: wrapped break: // A probe refused at its start because the binary is open for writing is started again until it starts,
internal/farmserve/update.go:453: wrapped break: // It passes once every writer lets go, and a child forked while the binary was written lets go only when it execs,
internal/farmserve/update_integration_linux_test.go:190: wrapped break: // The received binary is held open for writing through the probe's first five starts,
internal/gatecli/doc.go:420: line length: // That wait, and the drain wait of the listener it starts, take the listener's test wait from the environment when it is set.
internal/gatecli/farmrun_integration_linux_test.go:56: wrapped break: // farmTestWait is the wait the flows give a listener's drain, a pair's wait for that drain and a farm server's redial,
internal/gatecli/farmrun_integration_linux_test.go:263: wrapped break: // It also clears every lym variable the test process inherited, so the session that runs the tests steers no call,
