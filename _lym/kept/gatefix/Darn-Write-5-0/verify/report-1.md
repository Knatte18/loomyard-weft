The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/tenter-config-dir-in-bolt/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/reedengine.TestAttachArgv_PreflightOnAKnownGoodSession:
internal/reedengine/attach_test.go:221: AttachArgv() issued 23 set-option calls, want 22: [[set-option -w -t @0 @lym_strands 1] [set-option -p -t %2 @strand ] [set-option -p -u -t %2 @lym_strand_name] [set-option -p -u -t %2 @lym_warn] [set-option -p -u -t %2 @strand_color] [set-option -p -t %1 ...
range=window|#{window_index} #{?window_active,list=focus bg=white fg=black bold,bg=colour236 fg=white}] #{window_name} #[norange list=on default] ,}}}}] [set-option -g status-format[1] #[list=on align=left]#[list=left-marker]<#[list=right-marker]>#[list=on]#{S:#{?#{&&:#{||:#{!=:#{@lym_tmux_conf_...
nc_status},#{@lym_sync_status} ,}#{?#{@lym_check},#[#{?#{==:#{@lym_check_state},green},bg=green fg=black bold,#{?#{==:#{@lym_check_state},failed},bg=red fg=white bold,bg=colour236 fg=yellow}}] #{@lym_check}#{?#{@lym_check_start}, #{e|-:%s,#{@lym_check_start}}s,} #[default] ,}%H:%M ] [set-option ...
ite}] away #[norange list=on default] #{?#{||:#{m:*autonomy-off*,#{@lym_autonomy_state}},#{||:#{m:*autonomy-halts*,#{@lym_autonomy_state}},#{m:*autonomy-full*,#{@lym_autonomy_state}}}},#[range=user|autonomy #{?#{m:*autonomy-full*,#{@lym_autonomy_state}},bg=red fg=white bold,#{?#{m:*autonomy-halt...
default-command /usr/bin/sh] [set-option -gu @lym_follow_command] [set-option -gu @lym_button_command] [set-option -gu @lym_slack_toggle_command] [set-option -gu @lym_rc_click_command] [set-option -gu @lym_autonomy_click_command] [set-option -gu @lym_bindings_build]]

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
