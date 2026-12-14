# Carpathians App Store

Third-party app store for **ZimaOS** and **CasaOS**.

## Add the store

### ZimaOS

**Settings → App Store sources → Add**

```text
https://carpathians.github.io/store/store.json
```

### CasaOS

**App Store → Add source** (paste the ZIP URL)

```text
https://github.com/carpathians/store/archive/refs/heads/main.zip
```

Then open **Carpathians** and install an app below.

### Home Assistant

The same repository is a Home Assistant add-on store.

**Settings → Apps → Install app → ⋮ → Repositories**

```text
https://github.com/carpathians/store
```

Install **SplitMiner**, then set **Maximum virtual miners** on the add-on Configuration tab (1–16). The dashboard is `http://<home-assistant-ip>:3002`. Point ASICs at `stratum+tcp://<home-assistant-ip>:3333`.

Install **Portmap**, open its Configuration tab, set `ports` (default `"3333"`), and paste your portmap.io OpenVPN profile under `ovpn: |`. The profile is not included.

Install **Zorven**, open its Configuration tab, set `ports` (default `"3333"`), and set `token` to your `zrv_live_...` client token from `panel.zorven.app`.

## Apps

| App | Folder | Image | UI port |
| --- | --- | --- | --- |
| LLM Proxy | `Apps/LLM-Proxy` | `ghcr.io/carpathians/llm-proxy:0.9.30` | 8788 |
| SplitMiner | `Apps/SplitMiner` | `ghcr.io/carpathians/miner-spliter:1.4.14` | 8755 |
| Portmap | `Apps/Portmap` | `ghcr.io/carpathians/portmap-openvpn:0.1.1` | — |
| Zorven | `Apps/Zorven` | `ghcr.io/carpathians/zorven-client:0.2.0` | — |

App identity is the reverse-domain `x-casaos.id` (`com.carpathians.*`). Persistent data lives under `/DATA/AppData/$AppID/data`.

## Layout

```text
repository.yaml
store-config.json
supported-languages.json
category-list.json
recommend-list.json
splitminer/
  config.yaml
portmap/
  config.yaml
zorven/
  config.yaml
Apps/LLM-Proxy/
  docker-compose.yml
  icon.svg
  icon.png
  screenshot-1.png
Apps/SplitMiner/
  docker-compose.yml
  icon.svg
  icon.png
  screenshot-1.png
Apps/Portmap/
  docker-compose.yml
  icon.svg
Apps/Zorven/
  docker-compose.yml
  icon.svg
```

ZimaOS consumes the built `dist/` on GitHub Pages. CasaOS reads the `Apps/` tree from the GitHub ZIP.

LLM Proxy follows IceWhale: pin a **version tag** that matches `x-casaos.version` (currently `:0.9.30`). Do not use `:latest`. Always ship the store bump in the same release as the llm-proxy `VERSION` / GHCR tag.

The CUDA 12 Maxwell `llama-server` tarball is a GitHub Release on this public repo (`llama-cuda12`), not a git file. The private llm-proxy repo cannot serve that download to a NAS.

## Notes

- **LLM Proxy GPU:** NVIDIA via the same ZimaOS `deploy` reservation as Ollama (Nvidia GPU) (`driver: nvidia`, `count: -1`).
- **SplitMiner:** host ports 3333 and 4028–4043 must be free. Point ASICs at `stratum+tcp://YOUR_HOST_IP:3333`. Up to 16 virtual miners, one CG-API port each.
- **Portmap:** OpenVPN client on the host network. Only the ports in `PORTS` (default `3333`) can be reached through the tunnel. CasaOS and ZimaOS need a `.ovpn` file in the app data folder. Home Assistant takes the profile on the Configuration tab. The profile is not in this store. `/dev/net/tun` must exist on the host.
- **Zorven:** Privacy-hardened tunnel client for `zorven.app` on an isolated bridge network (no host networking, no `/dev/net/tun`, never touches host `iptables`). Runs `zorven` inside a stripped `chroot` + `seccomp` jail (no `/proc`, `/sys`, or shell — hiding host CPU, RAM, disk, hostname, and LAN/VPN IPs) with an in-container `iptables`/`ip6tables` firewall restricting access strictly to `PORTS` (default `3333`). Pass your `zrv_live_...` token via `TOKEN`, `/data/token`, or Home Assistant's Configuration tab.
