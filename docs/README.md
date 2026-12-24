# Skram Tunnel documentation

Shares a local app and the identity provider in front of it on one public URL, so a reviewer on a phone can get past the login page.

![skram-tunnel shares an app and its login, verifies the link, and stops](demo.gif)

## 30-second setup

```bash
brew trust skramstudios/tap
brew install skramstudios/tap/skram-tunnel
skram-tunnel doctor
skram-tunnel 3000 --provider cloudflared
skram-tunnel verify
```

An agent starts with `skram-tunnel --skill`: the rules it needs, printed from the binary.

Homebrew 7 loads a cask only from a tap you trust. Without Homebrew, the install script is `curl -fsSL https://raw.githubusercontent.com/skramstudios/skram-tunnel/main/install.sh | sh`. Docker is the one hard prerequisite.

## Tour by problem

- **The login breaks on the public URL**: name the identity provider with `--oidc` and `--idp`, and the app and its login answer on one origin. [Providers](providers.md) lists the transports.
- **You cannot tell whether the link works until someone tries it**: `verify` walks the sign-in to the login form and prints the flags that fix a failed hop. [A login that spans several hosts](multi-host-login.md) shows the loop.
- **Not everyone should reach it**: the access code is new on every start unless you pass `--keep-code`. `tailscale:serve` keeps the link inside your tailnet. [Providers](providers.md#access).
- **Another session already has the tunnel**: `status` names the owner, and `--replace` takes over. [Agents](agents.md).
- **A coding agent needs to share a build**: `skram-tunnel mcp`, `--json` and `agent install-rules`. [Agents](agents.md).

## Reference

- **[Providers](providers.md)**: ngrok, cloudflared, Tailscale, or an origin you already run, and `--native`.
- **[Configuration](config.md)**: the `tunnel:` block in `~/.config/skram/config.yaml`.
- **[A login that spans several hosts](multi-host-login.md)**: extra upstreams, owned paths and collapse paths.
- **[Agents](agents.md)**: `--json`, the MCP tools and the agent rules.

## Works with

- **[skram](https://github.com/skramstudios/skram)**: brings the app up through its job queue before you share it. [Share a local build for review](https://skramstudios.com/walkthroughs/share-local-build).
- **[skram-vault](https://github.com/skramstudios/skram-vault)**: keeps the spec and tickets of the branch you share. [The whole loop](https://skramstudios.com/).
- **[skram-chat](https://github.com/skramstudios/skram-chat)**: sends the person the preview link and waits for the answer. [The whole loop](https://skramstudios.com/).
