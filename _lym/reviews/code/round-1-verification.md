---
round: 1
entries:
  - key: configreg-desktop-machine-keys-keep-retired-tiling
    status: closed
    finding: F1
    reason: "8378bc1d5 sets wantMachineKeys in the desktop branch of TestModules_EveryTemplateKeyClassified to buttons, window_command, window_placement, window_wait_ms, which matches desktophook.ConfigSpec Categories; the retired tiling key sits only in RetiredKeys."
---
