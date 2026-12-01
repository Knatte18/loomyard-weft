# Record root apt-get answers on Septim for the farm tests

`farm-apt-get-recordings` · Note · enhancement, gate

Depends on: [`farm-provisioning`](design-farm-provisioning.md)

## Seen (2026-12-01)

`farm-provisioning` runs without root apt-get recordings from Septim, so `internal/farmserve/testdata/apt-get/` does not exist,
and its D8 tests do not cover apt-get's update, held-lock and install answers; the D21 trial alone exercises them.

## Idea

Record as root in WSL2 on Septim (Ubuntu 26.04, without jq), each as `<command> >stdout 2>stderr; echo $? >exit` in its own directory:

1. `apt-get update`
2. Held-lock answers: `apt-get update` and `DEBIAN_FRONTEND=noninteractive apt-get -o DPkg::Lock::Timeout=0 install -y --no-install-recommends jq`,
   while a second root shell holds the locks with `apt-get -o 'APT::Update::Pre-Invoke::=sleep 120' update`
   and then `apt-get -o 'DPkg::Pre-Invoke::=sleep 120' install --reinstall -y base-files`.
3. The same install with `DPkg::Lock::Timeout=300`.

Beside them: `apt-get --version | head -1`, `grep VERSION= /etc/os-release`, `uname -r`, `date -u`, `cat /etc/wsl.conf`.
Commit them under `internal/farmserve/testdata/apt-get/` and write the D8 tests that read them, the held-lock retry included.
