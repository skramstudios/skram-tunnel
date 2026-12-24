# Skram Tunnel

Shares a local app and the identity provider in front of it on one public URL, so a reviewer on a phone can get past the login page.

Any tunnel puts `localhost:3000` on the internet; login is what breaks, because the issuer, redirect URIs, cookies and bundled URLs still say `localhost`. If every reviewer device can already reach your stack's real hostnames, you do not need this.

![skram-tunnel shares an app and its login, verifies the link, and stops](docs/demo.gif)

## 30-second setup

1. Install. On macOS, Homebrew also installs bash, zsh and fish completions (Homebrew 7 loads a cask only from a tap you trust):

   ```bash
   brew trust skramstudios/tap
   brew install skramstudios/tap/skram-tunnel
   ```

   Anywhere else, the install script downloads the latest release for macOS or Linux, checks it against `checksums.txt` and installs to `~/.local/bin` (`VERSION=v0.5.1` pins a release, `BIN_DIR` changes the directory):

   ```bash
   curl -fsSL https://raw.githubusercontent.com/skramstudios/skram-tunnel/main/install.sh | sh
   ```

2. Check the machine. Docker is the one hard prerequisite, because the proxy runs as a container. `doctor` reports what is missing and the command that fixes it:

   ```bash
   skram-tunnel doctor
   ```

3. Share the port your app listens on, then check the link before you hand it over:

   ```bash
   skram-tunnel 3000 --provider cloudflared
   skram-tunnel verify
   ```

`cloudflared` needs no account. `skram-tunnel stop` ends the link.

## Tour by problem

### The login breaks on the public URL

`skram-tunnel` puts a rewriting Traefik proxy between the tunnel and your stack, so the app, its identity provider and its APIs answer on one public origin. Name the identity provider and its profile:

```bash
skram-tunnel http://localhost:44324 --oidc zitadel --idp http://localhost:48080
```

The recording above shares a different login, a Keycloak behind a login broker, with the broker added as an extra upstream that owns `/oauth` (`--upstream login=… --path login=/oauth`). `skram-tunnel` prints the link, a QR code for a phone, and an access code; the reviewer opens the link and enters the code once. [Providers](docs/providers.md) covers the transports.

### You cannot tell whether the link works until someone tries it

`verify` walks the sign-in through the public address and stops at the login form. A pass means every hop answered, not that a person has signed in; hand the link over when it passes with no `Next` list. A failed hop comes with the flags that fix it: add them, start again, verify again. The film in [Share a local build for review](https://skramstudios.com/walkthroughs/share-local-build) runs `verify` on a real link, and [A login that spans several hosts](docs/multi-host-login.md) walks the fix loop through.

### Not everyone should reach it

Every start makes a new access code, so restarting the tunnel revokes a link you shared, unless you move your own with `--keep-code`. For reviewers who should not be on a public URL at all, `--provider tailscale:serve` keeps the link inside your tailnet. [Providers](docs/providers.md) lists every transport and what it needs.

### Another session already has the tunnel

One tunnel runs at a time. `skram-tunnel status` names its owner, and starting a tunnel refuses to take over one someone else owns. `--replace` takes it over anyway, and also revokes the owner's shared link.

### A coding agent needs to share a build

`skram-tunnel mcp` serves start, status, stop, verify and logs to an agent, and every command takes `--json`. `agent install-rules` writes the loop into each checkout of the repos a configured target names ([Configuration](docs/config.md)), as machine-local files nothing commits. `--here` limits it to the checkout you are in:

```text
$ skram-tunnel agent install-rules --here
  /private/tmp/sbx-sam/myapp  (repo myapp)
    OK   AGENTS.local.md
    OK   CLAUDE.local.md
    OK   .git/info/exclude

Installed 3 artifact(s) (engine v0.4.0).
```

[Agents](docs/agents.md) has the MCP registration and the rules in full.

## Reference

- **[Providers](docs/providers.md)**: ngrok, cloudflared, Tailscale, or an origin you already run, and `--native`.
- **[Configuration](docs/config.md)**: the `tunnel:` block in `~/.config/skram/config.yaml`.
- **[A login that spans several hosts](docs/multi-host-login.md)**: extra upstreams, owned paths and collapse paths.
- **[Agents](docs/agents.md)**: `--json`, the MCP tools and the agent rules.

## Works with

- **[skram](https://github.com/skramstudios/skram)**: brings the app up through its job queue before you share it. [Share a local build for review](https://skramstudios.com/walkthroughs/share-local-build).
- **[skram-vault](https://github.com/skramstudios/skram-vault)**: keeps the spec and tickets of the branch you share. [The whole loop](https://skramstudios.com/).
- **[skram-chat](https://github.com/skramstudios/skram-chat)**: sends the person the preview link and waits for the answer. [The whole loop](https://skramstudios.com/).

## Docs

[skramstudios.com/tunnel](https://skramstudios.com/tunnel) and the [docs/](docs/README.md) folder.

## Licence

Apache 2.0, see [LICENSE](LICENSE).
