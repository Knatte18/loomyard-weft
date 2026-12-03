---
round: 2
focus:
  - "internal/gatecli/farmssh.go, farmSetupScript: after a first run and a re-run, does sshd listen on the destination's port on both a socket-activated and a non-socket-activated Ubuntu, including when the script has just turned systemd on and restarted WSL?"
  - "internal/gatecli/farmssh.go, farmSetupScript: can any step fail (apt-get, systemctl, a wsl or powershell call, an empty hostname -I, an empty existing .wslconfig) while the script still reports success, and what state do a re-run and a re-run with another port leave behind in sshd, the portproxy and the firewall rules?"
  - "internal/gatecli/pair.go runFarmPair and internal/gatecli/farmssh.go startFarmOverSSH: for each way the SSH start can fail (unreachable machine, refused key, changed host key, failed install, resolve or token error), what exit code, message and way forward do pair, lym gate farm start and the background start give, and does each way forward cure its cause?"
  - "internal/gatecli/pair.go runFarmPair: what stays written to the machine layer when pair is refused, and can pair's SSH start overlap a background start of the same farm directory?"
  - "internal/gatecli/farmssh.go: does every path that starts or waits on an ssh child, or detaches the background start, meet PATTERN-child-processes for spawn log, teardown log and reaping?"
  - "internal/gatecli/pair_integration_linux_test.go: does every test that starts a farm server or its start script go through lymbin.StartFarm, and can any test's outcome or network reach depend on the running user's own ssh config or agent?"
---

The entries cover the areas where the diff's behavior changes most: the setup script, the SSH start's failure paths,
and the tests that drive them.
