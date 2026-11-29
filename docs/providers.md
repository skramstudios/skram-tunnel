# Providers

The transport, what gives the proxy a public origin, is a provider. Pick one with `--provider`, per target, or once for the machine in `tunnel.provider`.

| Provider | Needs | Hostname | Notes |
| --- | --- | --- | --- |
| `ngrok` (default) | an authtoken (`NGROK_AUTHTOKEN` or `ngrok config add-authtoken`) | random; `domain:` pins a reserved one | the free tier shows visitors an interstitial and has a monthly quota |
| `cloudflared` | nothing | random on every start (Quick Tunnel) | no account, quota or interstitial; the URL is held back until its DNS record is public |
| `cloudflared` + `domain:` | a named tunnel's token (`TUNNEL_TOKEN` or `token_file`) | the domain | in the Cloudflare dashboard, map the hostname to the service `http://traefik:80` |
| `tailscale` | Tailscale running on this machine, Funnel enabled for the tailnet | `<machine>.<tailnet>.ts.net` | public, via Funnel |
| `tailscale:serve` | Tailscale running on this machine | `<machine>.<tailnet>.ts.net` | tailnet only, for reviewers who should not be on a public URL at all |
| `--public-url` | an origin that already routes to this machine's tunnel port | yours | no transport is started: a WireGuard address, a reverse proxy, a tunnel you run by hand |

ngrok and cloudflared run as containers beside Traefik. Tailscale is driven through the host's own `tailscale` CLI, and only the one port it uses is turned off again on `stop`; other Serve and Funnel handlers are left alone.

## Native

`--native` says the stack is already built for the public origin, so nothing is rewritten. It needs a hostname that survives a restart: a `domain:`, the `tailscale` provider, or a `--public-url`. A Quick Tunnel is refused, with the reason.

## Access

The link is gated by an access code that is new on every start, so restarting the tunnel is what revokes a link you shared. A visitor who uses it stays in for 24 hours (`--access-ttl` changes that, `--no-auth` removes the gate). On a free ngrok domain the visitor taps Visit Site once on ngrok's warning page.
