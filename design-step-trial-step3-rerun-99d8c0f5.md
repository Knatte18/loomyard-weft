# Operator step for trial-step3-rerun-cs-sbone, asked in question #9595

`step-trial-step3-rerun-99d8c0f5` · Note · user · done

Agent `ly:trial-step3-rerun-cs-sbone:darn` of run `trial-step3-rerun-cs-sbone` asked, in its question #9595, for a step only the operator can take.

The step: `TENTER_CONFIG_DIR=/home/knatte/Code/lym-csharp-LYMHUB/_bolt/_tenter lym tenter approve
TENTER_CONFIG_DIR=/home/knatte/Code/lym-sandbox-onerepo-LYMHUB/_bolt/_tenter lym tenter approve
TENTER_CONFIG_DIR=/home/knatte/Code/lym-test-LYMHUB/_bolt/_tenter lym tenter approve`

The question waits on the orch, which answers it once the step is taken.
lym closes this note once the run has moved on; close it sooner with `lym board set-status '{"slug":"step-trial-step3-rerun-99d8c0f5","status":"done"}'`.
