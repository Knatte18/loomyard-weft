# A drift config left holding {skip_file} halts Preflight after a reinterpretation

`drift-config-stale-reinterpret` · Note · bug

Found in docs/research/area-trial-sandboxes-round-3.md. The drift capture and compare commands of the C# hub still held --skip-file {skip_file}, which drift no longer renders, so Preflight halted.