---
round: 2
focus:
  - "lymnet/peerengine/windowshost.go, localNetworkFunctions (Update-LocalNetwork) and every other wsl.exe call in the rendered host scripts: can any path reach wsl.exe after the distribution has stopped, and does checkHostStartsNoWSLUnasked in lymnet/peerengine/peerengine_test.go pin the check that guards each call?"
  - "lymnet/peerengine/windowshost.go and lymnet/peerservice/hostnetwork.go (lastExchange, Listen): when the host script fails, has no private IPv4 address, or the distribution's clock is set back, what does lym peer list show, and does it lead the operator to the cause?"
  - "lymnet/peerengine/windowshost.go, feedInstallCommand: is the PowerShell that registers the feed task well formed, given that no test runs it?"
---
