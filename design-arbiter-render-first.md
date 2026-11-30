# Arbiter and tackler calls render their prompt before recording the attempt, and a newer stencil board copy hands the run over

`arbiter-render-first` · Task · bug, arbiter, shed · running · Code-Burler-Review

Decision record: [Sketch](decision-arbiter-render-first.md)

Filed from the Sketch `full-autonomy-dobby-check`.

Takes: Main as it stands; no other part and no running task changes internal/shedarbiter or internal/sheddriver.
Delivers: D2 whole: shedarbiter.Call's settleFresh (internal/shedarbiter/call.go) and sheddriver.TacklerCall's settleFresh (internal/sheddriver/tackler.go) render the prompt before the attempt record, then attempt record, prompt file, spawn and strand as today, so a render failure writes no attempt and spends no spawn. D3 whole: the drive's arbiter and tackler judge errors (internal/sheddriver/drive.go) that wrap stencilstore.NewerBoardCopyError retrack the stop with stopclass.ClassStaleBuild and hand over through the existing handOver; the drive hands back as today when the HandOver seam is unwired (batten's driver), the on-disk build is unreadable or is the running build, or handedOver finds a hand-over at the same stop key under the on-disk build's label; every other judge error hands back. The tier0 tests the D2 and D3 criteria name.
Exports: No new symbol: the render-first call order and the driver's hand-over on a newer stencil board copy, whose hand-backs and stamped hand-overs chase-arbiter-unsettled-halt reads.

The part changes these packages:

- internal/shedarbiter (about 50 changed lines)
- internal/sheddriver (about 250 changed lines)
