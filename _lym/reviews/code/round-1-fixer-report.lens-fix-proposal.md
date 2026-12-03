```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review proposals the fixer carried out.

1. **LOW**: `sshRefusal` in `farmssh.go`, the `Permission denied` branch (F4's proposal).
   - **Problem:** the way forward, running the setup script again, does not cure every refused authentication.
   - **Case:** the hub's key has a passphrase. `sshPublicKey` only needs the `.pub` file, so pair writes the script, which authorizes the key. The start runs with `BatchMode=yes`, and a background start or a shell with no agent holding the key gets `Permission denied (publickey…)`. The message then says to run the setup script "once more … which authorizes the key". The key is already authorized, so the refusal repeats.
   - **Evidence:** `startFarmOverSSH` passes `-o BatchMode=yes`, and `sshPublicKey` reads `file + ".pub"` and never the private key. The refusal's way forward should also name loading the key into an ssh agent.

2. **LOW**: step 3 of `farmSetupScript`, where `PasswordAuthentication no` was dropped (F17's proposal).
   - **Consequence:** step 5 forwards the port on `0.0.0.0` and allows it inbound in the Windows firewall. Without the line, any non-root user of the distribution who has a password can now be logged into by password from the network, wherever the distribution's sshd default allows password login (the upstream default; I did not read the WSL image's config).
   - **Gap:** `docs/gate-farm.md` says only "root login by key alone" and does not tell the operator that other users' password logins are reachable through the opened port. One sentence there would cover it. Restoring the line would undo F17.

I found no concrete breakage in the other proposals carried out (F2, F3, F6–F16, F18–F21).

Tool calls made: none.
