# Drop the unused remote forwarding setting and boot id from the peer setup script

`peer-carried-far-followup-cff50d` · Note · enhancement, farm

In lymnet/peerengine/setup.go, set `AllowTcpForwarding no` in the sshd drop-in, and drop the `boot=` line and the `boot` value of the setup record.
Drop `netdirs.BootIDFile`, update the record lymnet/peerengine/start_test.go writes, and raise `PeerSetupRevision`.
The operator then runs the root script again on each farm machine, so it is best done with another change of that script.
The setting stands above the `Match` block, so it also stops the operator's own `ssh -R` through that sshd.
The ruling leaves it because it needs that root step and lies outside the packages the task lists.

The arbiter of run peer-carried-farm-runs left this work outside the run when it ruled finding F10 of round 1 at Code-Bouncer: Keep `AllowTcpForwarding remote` and the recorded boot id in the root setup script; `restrict` on each peer's key line already refuses a forward.
