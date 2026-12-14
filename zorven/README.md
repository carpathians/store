# Zorven for Home Assistant

Privacy-hardened tunnel client for [zorven.app](https://zorven.app). Runs on an isolated bridge network inside a stripped `chroot` + `seccomp` jail (no `/proc`, `/sys`, or shell — hiding host CPU, RAM, disk, hostname, and LAN/VPN interfaces) with an in-container `iptables`/`ip6tables` firewall restricting access strictly to the configured `ports`.

## Install

1. In Home Assistant, open **Settings → Apps → Install app → ⋮ → Repositories**.
2. Add `https://github.com/carpathians/store`.
3. Install **Zorven** from the Carpathians section.
4. Open the add-on **Configuration** tab, set `ports` and your client `token` (`zrv_live_...` from `panel.zorven.app`), save, and start:

```yaml
ports: "3333"
token: "zrv_live_..."
```

`ports` is the only port range the tunnel client may reach on this machine. Use quotes. Several ports look like `"3333,8755"`. All other local ports and private LAN networks are blocked.

After the client comes online in `panel.zorven.app`, add a **Raw TCP (reserved-port)** tunnel pointing to `tcp://localhost:3333`.
