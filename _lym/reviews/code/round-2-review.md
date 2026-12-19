---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: lymnet/testkit/farmkit/probes/septim-osrelease:1
    summary: "The arbiter's ruling on F1 was not carried out. The recording stays as ruled, but its entry in lymnet/testkit/farmkit/probes/sources.yaml (the septim-osrelease block, its last six lines) still reads command: cat /proc/sys/kernel/osrelease and date: 2026-11-29. That claims a run that never happened, which PATTERN-test-stand-ins forbids for a recording's source line, and it contradicts the entry's own note."
    fix: "Edit only the septim-osrelease entry at the end of lymnet/testkit/farmkit/probes/sources.yaml, and leave lymnet/testkit/farmkit/probes/septim-osrelease byte for byte as it is. The ruling quoted here governs: \"Accept the rebuilt lymnet/testkit/farmkit/probes/septim-osrelease byte for byte as it stands (one line, 6.6.87.2-microsoft-standard-WSL2), marked as rebuilt. The fixer corrects only its entry in lymnet/testkit/farmkit/probes/sources.yaml. Set date to 2026-12-19. Replace command with a statement that no command ran and that the file was rebuilt by hand from the kernel release in the version lines of the septim-mounts and septim-wsl.conf entries. Keep machine and version. Keep a note saying it is rebuilt, not recorded, and that the operator recorded that version on Septim on 2026-11-29. No other file changes for F1.\" Its premise holds: the file is the one line 6.6.87.2-microsoft-standard-WSL2. Concretely: set `date: 2026-12-19`. Set `command: No command ran; the file was rebuilt by hand from the kernel release in the version lines of the septim-mounts and septim-wsl.conf entries.` Keep the `machine:` and `version:` lines unchanged. Set `note: Rebuilt, not recorded; the operator recorded this kernel version on Septim on 2026-11-29.` A value that holds a colon followed by a space must be quoted as one YAML string. Neither proposed value holds one, but recheck after editing."
prior:
  - id: F1
    status: open
    answer: The ruling narrows F1 to the sources.yaml entry, and that entry is unchanged at HEAD, so this round carries it as F1.
  - id: F2
    status: resolved
    answer: "TestProbeReadersMatchThisHostsTables has a KernelRelease subtest. It reads peerservice.KernelReleaseFile through hostTable and requires one line with the Neve recording's field count. It also requires farmserve.ReadKernelRelease to return that line, so it fails if the file's shape or the reader's trimming diverges."
  - id: F3
    status: resolved
    answer: Under When the server refuses to start, the doc now marks the drive and interop refusals as WSL-only, names both WSL signs, and gives the swapoff, fstab, systemd swap and zram way forward outside WSL.
  - id: F4
    status: resolved
    answer: probeInWSL returns true when Probes.WSLInterop exists before it reads the release. The flag, the default and the farmkit flag are in place, and the TestProbeMachine row AMachineWithTheWSLInteropFileIsWSLWhateverItsKernelsReleaseNames pins it.
  - id: F5
    status: resolved
    answer: The native way forward now names the fstab line and the systemd swap or zram unit. The native row pins the prefix up to remove what turns each swap on at boot.
  - id: F6
    status: resolved
    answer: modes.go now reads These flags replace the files the start probes read, with no count.
  - id: F7
    status: resolved
    answer: An unreadable release now returns the read error with a way forward naming the file and how to make it readable.
---

### [BLOCKING] The septim-osrelease source entry still claims a command run that never happened

**Location:** `lymnet/testkit/farmkit/probes/septim-osrelease:1`. The fix site is that recording's entry in `lymnet/testkit/farmkit/probes/sources.yaml`.

**Issue:** The arbiter accepted the rebuilt recording on one condition: its `sources.yaml` entry has to stop claiming a recording run.
At HEAD the entry still holds `command: cat /proc/sys/kernel/osrelease` and `date: 2026-11-29`.
Its note keeps the earlier wording and does not say the operator recorded the version on Septim on 2026-11-29.
None of the round's commits (`346c86deb`, `a70c4e6f3`, `d070d56c8`, `af7091bbf`) touches `sources.yaml`.
The fixer report gives F1 no disposition.
PATTERN-test-stand-ins requires a recording to name its source beside it.
A rebuilt recording stays marked as rebuilt, so a `command` line that names a run that never happened breaks that rule.

## Focus verdicts

- `septim-osrelease` and its `sources.yaml` entry: the bytes are covered by the arbiter's ruling.
  The entry's `command`, `date` and `note` still do not describe what happened (F1).
- `TestProbeReadersMatchThisHostsTables`: the `KernelRelease` subtest compares the host's `/proc/sys/kernel/osrelease` with the Neve recording's one-line, one-field shape and with `farmserve.ReadKernelRelease`.
  A multi-line or multi-field file fails it, and so does a reader that stops trimming.
  Not a defect.
- `docs/gate-farm.md` under `## When the server refuses to start`: the WSL-only marks, the two WSL signs and the native swap way forward match `ProbeMachine`.
  The list does not name the refusal for an unreadable kernel release.
  That is below this incremental round's BLOCKING bar, and it is noted under Rejected.
- `probeInWSL` against `peerservice.InWSL`: both now count the WSLInterop file and a release naming `microsoft`, through the shared `WSLKernelRelease` and `WSLInteropFile`.
  Only `InWSL`'s `WSL_DISTRO_NAME` check differs.
  The two can disagree only on a WSL distribution on a custom kernel that has neither the interop file nor a release naming Microsoft but has the variable set.
  The summary's detection decision states this choice truly.
  Each line `probeInWSL` can emit, the unreadable-release error, names the file and a way forward.
- `probeSwaps`: the native way forward covers an fstab line, a systemd swap unit and a zram unit.
  The native row of `TestProbeMachine` pins the text up to `remove what turns each swap on at boot`.
  The WSL row pins the `.wslconfig` text and rules out `swapoff`.
  Not a defect.
- Comments, flags and test setups in the changed packages agree with one another.
  The `modes.go` count is gone (F6).
  The enumerations that remain, such as `ProbeFlags`' list of recordings and the doc of `TestProbeReadersMatchThisHostsTables`, describe what that symbol does and are no tally.
  `go vet` over `farmserve`, `peerservice` and `testkit/farmkit` in the `lymnet` module is clean.

## Rejected

- `docs/gate-farm.md`'s refusal list leaves out the unreadable-kernel-release refusal that `probeInWSL` adds. This is a LOW consistency gap, and an incremental round raises only BLOCKING findings.
- The comment on `probeInWSL` says that with interop off only the kernel's release tells WSL, while `doc.go` says the binfmt entry may stay registered for the whole VM. The two are loosely worded against each other, but neither is wrong about what the code does. Below the bar.
- Generated swap units, from zram-generator or systemd-gpt-auto-generator, are masked rather than removed. The native way forward's word remove fits them loosely. Below the bar.
