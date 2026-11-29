# Configuration

`skram-tunnel` reads `~/.config/skram/config.yaml` (or the file named by `--config`), the same file skram and skram-vault read, and decodes only its top-level `tunnel:` key. Every other key, known or not, is ignored.

```yaml
tunnel:
  provider: cloudflared            # default for every target; ngrok if unset

  cloudflared:
    token_file: ~/.config/skram/cloudflared.token   # named tunnels only
  tailscale:
    https_port: 8443               # 443 by default; Funnel allows 443, 8443, 10000
  ngrok:
    api_port: 4040

  targets:
    myapp:
      app: http://localhost:44324
      idp: http://localhost:48080
      oidc: zitadel
      upstreams:
        data: http://localhost:43134    # a bare URL is mounted at /__data
        login:                          # an object may own paths instead
          url: http://localhost:43135
          paths: [/oauth]
    staging:
      app: "3000"
      provider: tailscale:serve    # overrides tunnel.provider
    pinned:
      app: "3000"
      provider: ngrok
      domain: my-name.ngrok-free.dev
    vpn:
      app: "3000"
      public_url: https://preview.internal.example.com
```

Flags win over the target, and the target over `tunnel.provider`. A transport chosen on the command line replaces the target's whole choice, so `skram-tunnel vpn --provider cloudflared` drops the configured `public_url`.

A target is shared by name: `skram-tunnel myapp`. Its `repos:` list names entries in the top-level `repos:` block, which decides whose agent rules mention it ([Agents](agents.md#agent-rules-for-a-checkout)).

Secrets stay out of this file: tokens come from the environment, from the provider's own config, or from a `token_file`.

`SKRAM_TUNNEL_PROJECT` overrides the compose project name (default `skram-tunnel`) and every container name with it (`<project>-traefik`, `<project>-ngrok`, `<project>-cloudflared`), so a second, isolated tunnel stack can run beside the default one without colliding on containers or networks.
