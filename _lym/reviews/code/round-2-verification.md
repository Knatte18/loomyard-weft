---
round: 2
entries:
  - key: lym-set-env-lost-at-tenter-boundary
    status: closed
    finding: F9
    reason: "236bd3c0d: NewShellChild uses LineWithEnv; the tier command (tierrun.go:805), build step (build.go:131) and red-first build (redfirstcheckout.go:348) pass confinedEnv, and the shuttleengine and gatecli docs say so"
---
