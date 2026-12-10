# Portmap for Home Assistant

OpenVPN client for a portmap.io tunnel. The add-on does not include a profile.

## Install

1. In Home Assistant, open **Settings → Apps → Install app → ⋮ → Repositories**.
2. Add `https://github.com/carpathians/store`.
3. Install **Portmap** from the Carpathians section.
4. Open the add-on **Configuration** tab. It is a YAML editor. Set `ports`, paste the profile under `ovpn`, save, and start:

```yaml
ports: "3333"
ovpn: |
```

`ports` is the only port the tunnel may reach on this machine. Use quotes. Several ports look like `"3333,8755"`. Indent the profile under `ovpn`. Home Assistant keeps it on this machine. The add-on does not print it.

The tunnel uses the host network, so a portmap.io mapping can reach a service already listening on this machine. The host needs `/dev/net/tun`.
