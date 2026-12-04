# Prove the closed area on a Landlock ABI 9 kernel

`area-abi9-proof` · Task · feature, reed, process, cli, pattern · draft

Depends on: [`area-seccomp-core`](design-area-seccomp-core.md)

## Why

`area-seccomp-core` lands without proof that the area holds: Neve ran kernel 7.0 without Landlock ABI 9,
so `TestArea` and every other test that boots an area skipped, and `lym area start` refuses on such a kernel.

## What

Once the operator has booted a kernel with Landlock ABI 9 on Neve:

- Run the probe `docs/research/platform/landlock-resolve-unix-probe/main.go` and record its result.
- Run every area test that skips below ABI 9, `TestArea` included, through the gate's tiers on Neve, and see none skip for the kernel.
- Boot an area with `lym area start` on this hub and check by hand that its connect barrier and socket grants hold as the decision record says.
- Fix every fault the runs show, each with a test that failed before the fix.

Where the probe shows ABI 9 behaving other than the decision record assumes, stop and put the difference to the operator before changing the design.
