---
round: 2
focus:
  - "internal/farmwire/route_enforcement_test.go TestFarmRunRoute: does it assert that farmserve.DefaultMountSteps().OwnedCopies holds /etc/ssh/ssh_config.d, and would that assertion fail if the entry were removed from DefaultMountSteps in internal/farmserve/launch.go?"
  - "internal/farmserve/namespace_linux.go coverWithOwnedCopy: does every entry it leaves out of the copy (not stated, not a regular file, unreadable) leave a logger line naming the path, while the entry is still skipped and no error is returned?"
  - "internal/farmserve/namespace_linux.go maskSize doc comment: does it cover both uses, the tmpfs over a masked path and the tmpfs of an owned copy?"
---
