```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (F2, F4–F7, and F3 as far as it followed the proposal).

**MEDIUM: carrying out F4 and F5 left the `lymnet/farmserve` package doc stale**
- Changed behaviour: `probeInWSL` and the native `wayForward` in `lymnet/farmserve/probe.go`.
- `lymnet/farmserve/doc.go:43` still says the way forward turns swap off "in /etc/fstab on another machine". The code now also names a systemd swap or zram unit.
- `lymnet/farmserve/doc.go:44` still says "A WSL distribution is told by its kernel's release naming Microsoft". The WSLInterop file now counts too.
- Neither proposal named `doc.go`. The fix updated `modes.go`, `probe.go`, `docs/gate-farm.md` and the change description, but not this file.

I built no other case against F2 or F4–F7.

Calls made:
- One grep of the package docs, `sources.yaml`, `netdirs` and `docs/` for the detection and swap statements, because my context held no text of `farmserve/doc.go`.

I created no throwaway repositories.
