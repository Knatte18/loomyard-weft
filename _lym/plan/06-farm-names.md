# Card 6 — farm-names

**Create:**
- `lymnet/netdirs/farmnames.go`

**Edit:**
- `internal/lymdirs/dirs.go`
- `internal/lymdirs/doc.go`

**Uses:**
- `lymnet/netdirs/netdirs.go`
- `pattern/PATTERN-lym-files.md`

**Intent:** Declare in `lymnet/netdirs` every farm name the farm's packages use, since the module cannot import `internal/lymdirs`.
`grep -rhoE '\blymdirs\.[A-Z]\w*' internal/farmserve internal/farmlisten internal/testkit/farmkit` lists them.

`farmnames.go` declares, with today's values and doc comments:

- the calling machine's names: `FarmDirName`, `FarmListenerStateName`, `FarmListenerLockName`, `FarmListenerLogName`, `FarmListenerSocketName`, `FarmRepinMarkName`;
- the farm machine's paths and names: `FarmToolchainParent`, `FarmDpkgStatusFile`, `FarmRAMRootDir`, `FarmRAMRootSize`, `FarmStatusRecordName`, `FarmHandoffSocketName`,
  `FarmPreviousServerName`, `FarmPreviousReleaseDirName`, `FarmUpdatePrefix`, `FarmUpdateRecordName`, `FarmPairingsDirName`, `FarmStartScriptPrefix`, `FarmStartLogSuffix`;
- the toolchain names: the function `FarmToolchainDirName` with its prefix, `FarmToolchainIncomingPattern`, `FarmToolchainLiveLockName`, `FarmToolchainStoreLockName`;
- the run, cache and store names: `FarmRunTreeName`, `FarmRunPoolName`, `FarmRunHomeName`, `FarmRunTmpName`, `FarmRunBuildName`, `FarmRunBuildIncomingName`,
  `FarmPeersDirName`, `FarmPrebuiltDirName`, `FarmPrebuiltStoreName`, `FarmGoCacheDirName`, `FarmGoModCacheDirName`, `FarmNuGetPackagesDirName`,
  `FarmDependencyRootName`, `FarmLogName`, `FarmTreeStoreDirName`, `FarmBuildStoreDirName`, `FarmTreeListName`;
- own-user mode's names: `OwnFarmStatusDirName`, `OwnFarmInstallDirName`, `OwnFarmToolchainDirName`, `OwnFarmStoresDirName`, `OwnFarmMountParent`,
  `OwnFarmInstallMount`, `OwnFarmToolchainMount`, `OwnFarmBinaryMount`.

`internal/lymdirs/dirs.go` turns each of those declarations into an alias, `const X = netdirs.X`, as `FarmInstallDir` is today.
`FarmToolchainDirName` there calls the module's function, and its prefix constant goes.
So each name has one declaration, and every user in either module compiles unchanged.
The names only the hub side uses, such as `FarmTokenFileName` and `FarmSetupScriptName`, stay declared in `lymdirs`.
`internal/lymdirs/doc.go`'s line on `netdirs` says that it also names the farm's directories and files.

A pure move of constants; the packages' own tests cover it.

**ImpactSummary:** Every value stays the same; `lymdirs`' users see no change.
