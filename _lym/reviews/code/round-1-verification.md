---
round: 1
entries:
  - key: setup-script-sshd-socket-activation-port
    status: closed
    finding: F1
    reason: "aafe325a1: step 3 in farmssh.go:176 now runs daemon-reload, then stops ssh and restarts ssh.socket when the socket is enabled, before enabling and restarting ssh, and checks the port listens (read only, not run in WSL)"
  - key: start-program-test-bypasses-startfarm
    status: closed
    finding: F2
    reason: "062fd8c34: the SSH start subtest (pair_integration_linux_test.go:319) runs the program through lymbin.StartFarm and waits with waitExit before the unchanged log poll"
  - key: ssh-waits-log-no-teardown
    status: closed
    finding: F7
    reason: "aafe325a1: farmssh.go:103 logs 'gate farm: ssh -G ended' at Debug and farmssh.go:316 logs 'gate farm: the SSH start ended' at Info with destination, exit code and err"
---
