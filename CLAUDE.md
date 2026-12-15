# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Paste-once scripts that give a helper remote access to someone's Mac or Windows PC over Tailscale. Two independent pairs: SSH support (`setup-mac.sh`, `setup-windows.ps1`) and RustDesk support (`rustdesk-mac.sh`, `rustdesk-windows.ps1`). `make-oneliners.sh` runs on the helper's machine and prints the command the remote person pastes. There is no build and no test suite.

## Commands

```bash
./make-oneliners.sh ssh [max-hours]   # print SSH-support commands (default 12 h)
./make-oneliners.sh rustdesk          # print RustDesk-support commands
bash -n setup-mac.sh                  # syntax check; the only check available for the shell scripts
```

`make-oneliners.sh` needs `~/.config/remote-ssh/oauth` (`CLIENT_ID=`, `CLIENT_SECRET=`, a Tailscale OAuth client that can create `tag:remote-support` keys) and, for `rustdesk`, `~/.config/remote-ssh/rustdesk` (`RD_HOST=`, `RD_KEY=`). Each run mints a real one-off Tailscale key valid for a day.

## How delivery works

- `make-oneliners.sh` pins every script URL to `git rev-parse @{u}`, the last pushed commit on raw.githubusercontent.com. Changes reach users only after a push, and commands already sent keep running the old commit.
- Secrets are never in the repo; they arrive as positional arguments. Mac: `bash -c "$(curl …)" <$0> args…`. Windows: `& ([scriptblock]::Create((irm …))) args…` inside a child `powershell`, so the scripts are written to run from a string, not a file: no reliance on `$0`, `$PSScriptRoot` or sibling files.
- Every script runs `tailscale up --advertise-tags=tag:remote-support`. The tailnet policy (README, "Tailnet policy") is what stops tagged machines from reaching the helper's other devices, and `tailscale up` fails until that tag is defined, so the scripts fail closed.

## SSH-support architecture

The two `setup-*` scripts mirror each other step for step; change both together.

- **Record, then undo only what changed.** Before touching anything they record prior state (SSH already on, Tailscale already installed, firewall rule and `DefaultShell` present on Windows). Cleanup reverts only what the script itself turned on.
- **Cleanup runs outside the session.** Mac: a root LaunchDaemon (`com.remote-ssh.cleanup`) runs `cleanup.sh` every 15 minutes and acts once `EXPIRES` passes or a `now` file exists. Windows: a SYSTEM scheduled task (`remote-ssh-cleanup`) with a one-time trigger, or none for "never". The generated cleanup scripts and their state live in `/Library/Application Support/remote-ssh` and `C:\ProgramData\remote-ssh`, and delete themselves at the end.
- **"End when the window closes"** (mode 1) starts a detached watcher that waits for the setup process to exit, then triggers cleanup (Mac: touch `now` and `launchctl kickstart`; Windows: `Start-ScheduledTask`). The timer remains as a fallback for reboots.
- **Command log.** The helper's key is installed with a forced `command=` wrapper (`log-cmd.sh` / `log-cmd.ps1`) that appends each command to `~/remote-ssh-commands.log`, then runs it, passing sftp through. Cleanup removes the exact key line, so the line format must stay identical between setup and the stored state.
- A rerun keeps the first run's state and expiry (`state` / `cleanup.ps1` are written only if missing).
- Mac adds passwordless sudo via `/etc/sudoers.d/remote-ssh` (checked with `visudo -cf`). Windows uses `administrators_authorized_keys`, so the key only works for admin accounts, whose SSH sessions run elevated.

## RustDesk-support architecture

Installs the official RustDesk from the latest GitHub release and points it at the helper's server; it has no cleanup. Windows sets the server with `rustdesk.exe --option <name> <value>`, which needs an installed RustDesk and admin. Mac edits the `[options]` table of `~/Library/Preferences/com.carriez.RustDesk/RustDesk2.toml` for both the user and root (`/var/root/…`), replacing `custom-rendezvous-server`, `relay-server`, `api-server` and `key` only inside `[options]`. macOS still needs the person to grant Screen Recording and Accessibility.

## Outside the repo

- **Tailscale policy** (tailnet of chuong777): `autogroup:member` and `autogroup:shared` may start connections to anything; `tag:remote-support` devices may start connections only to `tag:rustdesk-server` on TCP 21115–21117 and UDP 21116; `tag:rustdesk-server` starts none.
- **RustDesk server**: `hbbs`/`hbbr` 1.1.16 from the official .deb packages on md-iot-proxy (GreenNode VM, `ssh md-iot-proxy`), tailnet IP 100.98.123.67, tagged `tag:rustdesk-server`. Both run with `-k _` through systemd drop-ins at `/etc/systemd/system/rustdesk-{hbbs,hbbr}.service.d/key.conf`; the key is `/var/lib/rustdesk-server/id_ed25519.pub`. Its RustDesk ports aren't public; clients reach it only over Tailscale. The VM also runs tinyproxy on 3128 for other uses, so leave its DNS and routing alone (Tailscale there runs with `--accept-dns=false`).
- **Untested:** none of the four scripts has run end to end on a real remote machine, and the PowerShell scripts have never been syntax-checked (no `pwsh` on the helper's Mac). Say so when reporting changes. After testing `make-oneliners.sh`, delete the key it minted (`DELETE /api/v2/tailnet/-/keys/<id>`; the id is the key's third `-`-separated field).

## Naming

The repo was renamed from `remote-ssh`. The old name stays in installed paths, the LaunchDaemon label, the scheduled-task name and `~/.config/remote-ssh`; renaming them would strand machines set up by earlier versions.
