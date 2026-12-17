---
round: 1
entries:
  - key: code-runs-inherit-git-shim
    status: closed
    finding: F1
    reason: "7fea138cf adds tenting.StripGitShimEnv and applies it in gateEnv (tiers and builds), drift steps, deployDevBin, verifytree, cardverify, sourceformat and rename checks, with a gateEnv assertion; a lone lym gate test --wait line keeps the env and strips its own children through gateEnv; 320beb478 strips the farm's sessionEnv."
---
