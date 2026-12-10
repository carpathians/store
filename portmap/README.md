# Portmap for Home Assistant

OpenVPN client for a portmap.io tunnel. The add-on does not include a profile.

## Install

1. In Home Assistant, open **Settings → Apps → Install app → ⋮ → Repositories**.
2. Add `https://github.com/carpathians/store`.
3. Install **Portmap** from the Carpathians section.
4. Open the add-on **Configuration** tab. It is a YAML editor. Paste your profile under `ovpn`, save, and start:

```yaml
ovpn: |
```

Put the profile text on the following lines. Home Assistant keeps it on this machine. The add-on does not print it.

The tunnel uses the host network, so a portmap.io mapping can reach a service already listening on this machine. The host needs `/dev/net/tun`.
