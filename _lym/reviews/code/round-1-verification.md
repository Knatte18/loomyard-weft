---
round: 1
entries:
  - key: receive-modules-follows-symlinks-as-root
    status: closed
    finding: F1
    reason: "Commits 155fabb14 and 23444e52b: receiveModules in internal/farmserve/modules.go acts only through an os.OpenRoot handle, makeOwnedDirs refuses a non-directory component by root.Lstat, files are copied by root.OpenFile and root.Rename and owned by root.Lchown, and a symlink test row in modules_test.go checks the target stays empty."
---
