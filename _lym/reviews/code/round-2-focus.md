---
round: 2
focus:
  - "lymnet/peerengine/windowssetup.go renderWindowsSetupScript, steps 1 and 3, with the sizing functions in lymnet/peerengine/ramroot.go: does a WSL machine with more memory than the least root needs end up with a larger RAM root, both for a farm-user machine that gets the Windows script and for an own-user WSL machine that gets none? Work the numbers for a 64 GB host, and check that docs/gate-farm.md and the ram-root help text in internal/peercli/cli.go say what the code does."
  - "Step 1's PowerShell handling of the memory line in .wslconfig in lymnet/peerengine/windowssetup.go: for a missing key, a value in a unit or form the pattern does not read, and a value above the target, can the script leave WSL with less memory than it had? Also check the variable names and arithmetic against PowerShell's rules."
  - "internal/peercli/ramroot.go runRAMRoot: is there an upper bound on the set size against the machine's memory, does it hold for each machine mode (own-user Linux, own-user WSL, farm-user WSL with the Windows script), and does the refusal name a way forward?"
  - "Every value the Windows script template in lymnet/peerengine/windowssetup.go spells out that Go also declares as a constant, the meminfo path among them: is each rendered from the declaration, and do the script assertions in lymnet/peerengine/peerengine_test.go cover the placeholders?"
---

The focus follows the WSL sizing path and the size bound, where new text is most likely to need a fresh reading.
