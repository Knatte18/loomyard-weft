---
round: 1
entries:
  - key: reexec-missing-reap-inherited-children
    status: closed
    finding: F1
    reason: "ec71706f5: serveHeld calls reapReplacedImageChildren (proc.ReapInheritedChildren, Info on pids, Warn on error without failing) when opts.Swapped, before opts.Probe; Swapped doc updated; farmserve builds and vets clean."
---
