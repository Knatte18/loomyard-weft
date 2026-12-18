```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out as proposed (F1, F3, F4; F2 was the fixer's own change, so it is out of this lens).

**LOW: `docs/gate-farm.md`, "A deploy on a machine without the key shares nothing, since its `lym` matches no release the machine holds."**

The proposal states this as absolute, but the code does not guarantee it.

- `Share` decides only by the installed `lym`'s hash against the held manifest (`lymnet/lymrelease/share.go`, the `fileHashesTo(machine.Lym, …)` check).
- Outside macOS, `tools/deploy` builds `lym` statically with `-trimpath`, and its link flags carry no per-machine value (`tools/deploy/main.go`, `lymProgram` and `buildCommand`).
- So a keyless machine that deploys the same commit as a release it holds, for example one its peer service installed, can produce an identical binary. That release is then shared.

I did not build anything to confirm the two binaries come out byte-identical. A wording that holds either way: a deploy on a machine without the key signs no release, so a new `lym` it installs is not shared unless it matches a release the machine already holds.

**F1 and F3:** no findings. For F1, the refused copy leaves the share without a signature, and a later sync rewrites it once the machine holds a release of the installed `lym`. For F3, the new `PATTERN` entry agrees with `followShared` and `followRelease`.

Tool calls, all for `tools/deploy`, which was not in my context:

1. Grepped `tools/deploy/doc.go` for key and release statements.
2. Read `tools/deploy/doc.go` and grepped `tools/deploy/*.go` for build flags and release writes.
3. Read `tools/deploy/main.go` (lines 120-175) and `tools/deploy/release.go` (lines 195-215) for the build settings and signing path.

I created no throwaway repository.
