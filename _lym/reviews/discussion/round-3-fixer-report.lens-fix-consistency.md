```yaml
lens: fix-consistency
outcome: reported
```

Task: check, through the fix-consistency lens, that the round-3 fix agrees with the text around it and that no changed passage left its twin stale.

1. **MEDIUM**: Constraints, the new stand-ins bullet: "A held-lock answer needs a recording made as root, which no unprivileged contract test drives; the D21 trial checks it."
   D21 was not updated to match. Its list of trial checks (decision-record D21, "the trial on Septim of the pairing from a fresh base distro, the start probes on a Septim set up as D19 says, two concurrent runs…") has no apt-get held-lock check. The Constraints sentence therefore names a step that the board note D21 files does not contain.

2. **MEDIUM**: Constraints, the new stand-ins bullet, which names the tier1 `apt-get -s install` contract test, the tier0 test that runs the reader over every recording, and the tier1 contract test that reads the real `/proc/swaps` and `/proc/mounts`.
   None of these three tests appears under Acceptance criteria. F46's fix says "In Constraints and Acceptance criteria, name for each stand-in its recording and contract test". The D8 criterion still says only "the installer seam's recorded stand-in". The D9 criterion gained only "every probe content is a recording", with no contract test.

3. **LOW**: the D11 tier1 criterion: "such as a bind mount of a test directory the non-root mode makes through the probes' injected set before the runner's mount steps".
   The Constraints bullet that defines the non-root mode does not describe this behaviour. It lists only what the mode skips and where it keeps its directories ("skips the run-user creation, the RAM root's tmpfs mount and the uid drop … keeps its RAM root, install directory and probe paths in directories the test names"). The criterion depends on a step the mode's definition never states.

4. **LOW**: the D9 criterion: "while a `9p` mount of a source with no drive letter and a `wsl.conf` that sets it pass; every probe content is a recording."
   The Constraints bullet names only the Windows-drive `drvfs` line and `wsl.conf` as recordings taken on Septim. No source is named for a recorded `9p` line with no drive letter. Neve has no `9p` mount: the parent's `findmnt` output in context lists only `/`, `/boot/efi` and a `fuse.portal` mount besides the memory types. So no recorded line exists to satisfy "every probe content is a recording" for that row.

Further tool calls: none.
