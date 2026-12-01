LOW — `shrinkRAMRoot` in `internal/gatecli/farmattempt_integration_linux_test.go` builds the shrink program with `exec.Command("go", ...)`, while the rig's requests use `goBinary: defaultGoBinary`, so a rig could configure another Go binary.
Evidence: `farmattempt_integration_linux_test.go:343`; the gate run built it fine.

No other case was found where either proposal is wrong.

Tool calls: none beyond context.
