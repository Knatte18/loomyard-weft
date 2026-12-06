Fixed `TestFarmPair` (`internal/gatecli/pair_integration_linux_test.go`).
Its root-destination refusal ran `lym gate farm pair --ssh ssh://root@...` against the host's own ssh config.
On this machine `ssh -G` failed on `/etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf` ("Bad owner or permissions"), so the refusal text differed.
The call now runs under the isolated ssh program (`isolatedSSH`) that the test's other pair calls already use.
The assertion is unchanged.

`lym gate test --gate darn-write` then passed for tier1 and tier0.
No failure was left.
