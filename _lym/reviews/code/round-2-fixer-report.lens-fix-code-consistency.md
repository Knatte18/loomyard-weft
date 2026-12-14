```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 change (commit `9ffc05c80`) agrees with its sibling code, docs and cross-references.

Findings whose set I left unchecked: none. F1 is the only finding, and both places the rulings named (the `holdThrottleSlot` doc comment and the throttle section of `docs/gate-farm.md`) now state the ordering and weighing behaviour.

No findings.

- **Other texts about the throttle:** the `docs/overview.md` summary, the `throttle on` help, the file header, the comments in `farmchoice.go` and `pattern/PATTERN-daemon-wakeups.md` say nothing about order or weighing that the new sentences contradict.
- **The "this machine's runs" claim:** outside `requestFarmLease` itself, my search of `internal/gatecli` found one caller of it (`startWait`) and no direct `leaser.Request` call. No farm request found there skips the slot under a throttle.

Tool calls:
- A `grep` for throttle statements about slot, order, wait, priority or weighing across `.go` and `.md` files, because my context showed only the files the finding named.
- A `grep` for lease request sites and the `docs/overview.md` throttle text, because my context held neither.

I created no throwaway repository.
