---
round: 1
entries:
  - key: login-installs-unverified-plugin-tar
    status: closed
    finding: F1
    reason: "Commits 8fe22a361 and a0476ab83 add releaseStore.checkStoredPlugin (lymnet/farmserve/release.go), called at farm-user server start in serve.go, which unpacks the stored plugin.tar and compares its tree hash with manifest.PluginTreeHash under any pin; running() then reports no release for a mismatch, so Hello.ReleaseRunning, offers and push see none and the caller swaps back. Docs and comments are reworded, and TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn gained a release 50 with a mismatched tar."
---
