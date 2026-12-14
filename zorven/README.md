# Zorven for Home Assistant

Tunnel client for [zorven.app](https://zorven.app). Runs in port-tunnel-only safe mode with an `iptables`/`ip6tables` firewall restricting access strictly to the configured localhost ports.

## Install

1. In Home Assistant, open **Settings → Apps → Install app → ⋮ → Repositories**.
2. Add `https://github.com/carpathians/store`.
3. Install **Zorven** from the Carpathians section.
4. Open the add-on **Configuration** tab, set `ports` and your client `token` (`zrv_live_...` from `panel.zorven.app`), save, and start:

```yaml
ports: "3333"
token: "zrv_live_..."
```

`ports` is the only localhost port range the tunnel client may reach on this machine. Use quotes. Several ports look like `"3333,8755"`. All other local ports and private LAN networks are blocked.

After the client comes online in `panel.zorven.app`, add a **Raw TCP (reserved-port)** tunnel pointing to `tcp://localhost:3333`.
