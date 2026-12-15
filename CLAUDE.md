# remote-support

Paste-once scripts that let a helper troubleshoot someone's Mac or Windows PC over Tailscale. See README.md for what each script does from the user's side.

## Layout

- `setup-mac.sh`, `setup-windows.ps1`: SSH support. Admin SSH for the helper, a command log, and a self-cleanup the remote person controls (window close, timer, or never).
- `rustdesk-mac.sh`, `rustdesk-windows.ps1`: RustDesk support. Joins Tailscale, installs the official RustDesk, points it at the helper's server. No cleanup.
- `make-oneliners.sh [ssh|rustdesk] [hours]`: runs on the helper's Mac and prints the commands to send.

## How the commands reach the remote machine

`make-oneliners.sh` builds URLs pinned to the last **pushed** commit (`git rev-parse @{u}`), so a change does nothing for users until it's pushed. Commit, push, then regenerate.

Secrets never go in the repo (it's public; a gitleaks pre-commit hook runs). They're passed as arguments at run time:
- Tailscale key: minted per run, one-off, 1 day, tagged `tag:remote-support`, via the OAuth client in `~/.config/remote-ssh/oauth` (`CLIENT_ID=`, `CLIENT_SECRET=`). That client can only create `tag:remote-support` keys.
- RustDesk server: `~/.config/remote-ssh/rustdesk` (`RD_HOST=`, `RD_KEY=`).

The `remote-ssh` name (the repo's old name) is kept on purpose in installed paths (`/Library/Application Support/remote-ssh`, `com.remote-ssh.cleanup`, `C:\ProgramData\remote-ssh`, the `remote-ssh-cleanup` task) and in `~/.config/remote-ssh`. Renaming them would strand machines set up by older versions.

## Infrastructure the scripts depend on

- Tailscale policy (tailnet of chuong777): `autogroup:member` and `autogroup:shared` may start connections; `tag:remote-support` devices may only reach `tag:rustdesk-server` on TCP 21115–21117 and UDP 21116. The scripts advertise `tag:remote-support`, so `tailscale up` fails if the tag isn't defined: that's the intended fail-closed behaviour.
- RustDesk server: `hbbs`/`hbbr` 1.1.16 on md-iot-proxy (GreenNode VM, `ssh md-iot-proxy`), tailnet IP 100.98.123.67, tag `tag:rustdesk-server`. Both run with `-k _` through systemd drop-ins in `/etc/systemd/system/rustdesk-{hbbs,hbbr}.service.d/key.conf`. No public RustDesk ports; the box also runs tinyproxy on 3128, so leave its DNS and routing alone (Tailscale there uses `--accept-dns=false`).

## Testing

- `bash -n` for the shell scripts. There's no `pwsh` on the helper's Mac, so the PowerShell scripts are unchecked until run on Windows.
- None of the four scripts has run end to end on a real remote machine yet. Say so when reporting changes.
- When testing `make-oneliners.sh`, delete the Tailscale key it mints afterwards (`DELETE /api/v2/tailnet/-/keys/<id>`, where the id is the key's third `-` field).
