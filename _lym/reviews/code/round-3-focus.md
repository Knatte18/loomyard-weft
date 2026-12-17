---
round: 3
focus:
  - "internal/shellguard: do the non-test imports of the package (see straylymdirs.go, and allowedImports in rows_test.go, and the import sentence in doc.go) match the set PATTERN-leaf-packages and its background file under pattern/ admit? If the directory names now come from a caller, does the caller in internal/shuttleengine/config.go (withStrayLymDirs) supply them so the lym-dir-outside-anchor row still matches both _lym and .lym, and do the tests pin that?"
  - "_lym/landing/summary.md: do its Landing check and Tests sections agree with strayLymStop in internal/landingshed/straylymdirs.go (commits 6b2ade29 and ce57b90f changed it to compare the task head's tree with the branch point's tree through PathsAt) and with TestFinalize_LymDirsOutsideTheAnchor?"
---
