---
round: 1
entries:
  - key: heldtickets-samefile-misses-reused-inode
    status: closed
    finding: F1
    reason: "Commit 2a8881385 makes `recreated` in `heldTickets` (internal/gateslot/priority.go:229) also true when the locked file's ModTime differs from the listed one, so a recreated ticket with a reused inode is caught, and the comment above it is updated."
---
