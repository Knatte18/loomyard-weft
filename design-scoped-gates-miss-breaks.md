# Gates scoped to changed packages pass while the change breaks other packages' tests

`scoped-gates-miss-breaks` · Note · bug, gate, webster

Imported from [issue #454](https://github.com/Knatte18/loomyard/issues/454).

**What happened.** Two runs had a gate pass on the packages they changed while the change broke tests in other packages.

- A branch's tmux recordings were stale from the commit that added a status bar field, and `lym gate test --guards ./internal/gatecli` passed over it. "It showed only when a docs-only fix ran `--guards` with no target, which took its scope from the whole branch diff and failed in `internal/landingshed` and `internal/testkit/tmuxrec`." "Earlier fix commits gated on the packages they changed never reach those tests."
- A card added a package import that closed an import cycle through another package's test files. That card's gate passed, since it built none of the other package's tests; the cycle showed only at a later card's gate.

**Why it is abnormal.** A green card or fix gate is read as the commit being sound, and the breakage surfaces at a later, unrelated commit.

**What to do.** Widen targeted gates to what the change can break: compile the test packages of the changed packages' importers (test imports included), and let `--guards` with a target still run the guards whose inputs the branch diff touches, the tmux recordings among them.

Provenance: farm-throttle-switch/burler-code-r2.md, tent-git-host-runs/weaver-13-broker-run-host-kinds-a1.md
