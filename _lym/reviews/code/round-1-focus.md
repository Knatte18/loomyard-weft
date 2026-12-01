---
round: 1
focus:
  - "internal/farmserve/namespace_linux.go: does the mount sequence follow D11 in order (fresh /proc, masks from one named list with the injected set replacing it, bind remount of / read-only, /proc/mounts walk), and does the walk keep each mount's other flags, skip memory and kernel types, remount injected paths whatever their type, and skip entries at or below /proc, below a masked path, or covered by a later entry?"
  - "internal/farmserve/launch.go and launch_linux.go: are CLONE_NEWNET and CLONE_NEWPID clone flags and CLONE_NEWNS passed through Unshareflags, so / is private before the runner mounts /proc, and is the uid and gid drop made with no supplementary groups behind the privilege seam before any command starts?"
  - "internal/farmserve/runsession.go and serve.go: does a run end by killing its PID namespace's init, and is the slot freed only once the namespace is empty, for cancelled and lost runs alike, including a process that left the runner's group?"
  - "Non-root mode in launch.go, serve.go and cmd/lymfarm/main.go: nested user namespace, fallback to the server's user namespace, the -test-shared-userns flag, and the bind-mounted stand-in for a second disk mount; do they match the Constraints, and is the fallback reported as the record asks?"
  - "Run user creation and directory modes in ramroot.go, serve.go and internal/lymdirs/dirs.go: root-only install directory, world-readable Go directory named only in lymdirs, run directories mode 0700 owned by the run user."
  - "Tests against the D14 acceptance criterion: a tier1 test killing a gate client mid-run that shows the runner ended and a process outside its group gone before the slot is granted again; check that the changed integration tests did not loosen an assertion, tolerance or limit that existed at the review base, and that the Loosened-Check trailer rule is met where one was widened."
  - "Commit messages of the range: any Root-Cause or Loosened-Check trailer matches what the diff changes, and the 4ef3ef5f0 fix names a defect the diff touches."
---

Focus follows the decision record's D11 and D14 scope: the namespace and mount steps, the launch path, the end-of-run guarantee, and the non-root test mode.
