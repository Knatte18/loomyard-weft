# Judge a creel sender tented by its process, not its hub

`creel-sender-tented-by-process` · Task · bug, creel · running · Code-Burler-Review

`senderTented` in `internal/creelengine/tenting.go` judges a strand sender by its hub's tenting switch alone, so every strand of a tenting hub counts as tented, the unconfined orch included. Mail from lyt's orch to a loomyard writer was dropped as sent from a tent while the orch had no seccomp filter and no `LYM_TENTED`. The refusal's way forward asks to relaunch the receiving orch under tenter, which a prime start refuses.

Idea: judge the sender by what the sending session records about its own launch, and name a way forward that works.

Found in the lyt trial, docs/research/area-trial-lyt-steps-4-7.md.