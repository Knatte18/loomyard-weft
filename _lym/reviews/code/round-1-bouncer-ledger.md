---
round: 1
ledger:
  - key: share-pairs-old-manifest-with-new-lym
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: failed-shared-release-restaged-every-read
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unbounded-wait-list-lacks-share-read
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gate-farm-doc-overclaims-deploy-share
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four LOW findings on the release share and the farm user's follow of it.

- F1, `share-pairs-old-manifest-with-new-lym`: `Share` checks the installed lym's hash and then copies it by path, so a deploy in between leaves a mismatched share.
- F2, `failed-shared-release-restaged-every-read`: a shared release that fails staging is copied, unpacked and warned about again at each read.
- F3, `unbounded-wait-list-lacks-share-read`: the daemon-wakeups list of unbounded waits omits the farm user's read of the share.
- F4, `gate-farm-doc-overclaims-deploy-share`: `docs/gate-farm.md` does not say that only a deploy on a machine with a release key shares anything.

No earlier ledger exists, so nothing is carried forward.
