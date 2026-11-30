# Research: which kernel brings Landlock ABI 9 and how Neve gets it

The closed area is to be built on Landlock ABI 9 instead of a seccomp connect filter.
This adds the study of what that takes, as `docs/research/platform/landlock-abi9-kernel-2026-11-30.md`,
a probe in `docs/research/platform/landlock-resolve-unix-probe/main.go`, and an index line in `docs/research/README.md`.
No product code changes, and no kernel was installed or machine setting changed.

## Findings

- Linux 7.1 is the first mainline release with `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` and ABI 9
  (commit `ae97330d1bd6`; v7.0 is ABI 8 without the right).
- Neve, on Ubuntu 26.04, can take Canonical-signed 7.3 from the archive now as the OEM kernel `linux-oem-26.04b`.
  The generic HWE 7.3 is still in `resolute-proposed`.
- Ubuntu 24.04 publishes nothing above 7.0, so OSL-1046 needs an upgrade to 26.04 or an unsupported mainline build.
- Cortex XDR's Ubuntu 26.04 kernel table lists 7.0.0 only, which the request to IT has to cover.
- Neve's GRUB default is pinned to 7.0.0-31, for a reason the file does not record.
  The install and rollback steps keep that entry, and warn against hibernating during the one-time boot of 7.3.
  The steps are written out and have not been run.
- With ABI 9, the supervisor's per-connect decision and creel's move to `SCM_CREDENTIALS` fall away,
  and the AppArmor fallback with them.
  Two things need new design: grants are fixed when the area starts, which other hubs' creel sockets do not fit,
  and the test for being inside an area loses its seccomp half and rests partly on the filter's `clone3` refusal.

## Probe

The probe was run once, on Neve:

```text
kernel: 7.0.0-31-generic
Landlock ABI: 8
the check cannot run: LANDLOCK_ACCESS_FS_RESOLVE_UNIX needs Landlock ABI 9
```

Its ABI 9 path passes `go vet` and has never run; that measurement waits for the kernel upgrade.
It restricts a single locked thread rather than using `TSYNC`, so it needs no cgo-off build.

## Limits

OSL-1046's Secure Boot state, drivers and DKMS modules were not checked.
The run-time ABI of the OEM kernel is unmeasured: its header package defines the right.
The comparison with the closed-area design is judged from its records and the kernel source, not measured.

## Merge danger

**Door:** two-way
**Blast radius:** docs
