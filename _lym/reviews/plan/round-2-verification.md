---
round: 2
entries:
  - key: fetched-parts-not-checked-against-manifest
    status: closed
    finding: F15
    reason: "No fix commit; uncommitted edit in _lym: card 8 checks lym (the probed copy), lymfarm and plugin tree hash before any step, card 4 confines ExtractPluginTar to an os.Root, and TestInstall gains both kinds of row."
  - key: probe-seeds-hub-board
    status: closed
    finding: F16
    reason: "No fix commit; uncommitted edit in _lym: card 6 gives newProbeCmd SkipStencilSeedAnnotation (cmd/lym/stencilseed.go returns before resolving a hub) and card 8's RunProbe bullet says probing changes no board file."
  - key: listener-test-fakes-release-probe
    status: closed
    finding: F17
    reason: "No fix commit; uncommitted edit in _lym: card 9 moves the probe rows to tier1 TestAProbedReleaseIsInstalled with the real RunProbe (envelope read by lymbin.RunWithEnvSplit, stdout only), tier0 rows keep Probe nil, Uses and budget updated."
  - key: commit-body-never-reaches-change-description
    status: closed
    finding: F18
    reason: "No fix commit; uncommitted edit in _lym: card 11 drops the commit-body sentence and puts the image and docker command in the doc comment of TestBuildCommand_ProductionLymLinksStatically, so the diff holds them."
---
