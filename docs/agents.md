# Agents

An agent that has only the binary starts with `skram-tunnel --skill`. It prints markdown: the version, the rules `agent install-rules` writes (without the Targets table) and how to reach more. It needs no config file and writes nothing.

Every command takes `--json`: one object on stdout and nothing else there (`start`'s progress, compose output and banner move to stderr, and the QR code is skipped). `status --json` names who owns the running tunnel; `stop` and `verify` follow the same shape.

When `verify` fails, its `next` entries carry the fix for each unrouted host: the CLI `flags` and the matching `tunnel_start` fields. Apply them, start again, and verify again. `skram-tunnel logs [traefik|provider]` prints the containers' logs; `status` names the state directory and the containers, and `docker logs <project>-traefik` is the fallback.

There is one tunnel at a time. `start` refuses to take over a tunnel someone else owns. The refusal names the owner (actor, workspace, session, target, since when) and exits non-zero. `--replace` is the explicit takeover: it also revokes that owner's shared link, since the access code is new on every start. Restarting or reconfiguring your own tunnel needs no `--replace`. Add `--keep-code` to move it to another port or target without sending a new link.

```bash
skram-tunnel mcp
```

Runs an MCP server on stdio. Its five tools are built on the same reports as `--json`: `tunnel_start` (`replace: true` is `--replace`, `keep_code: true` is `--keep-code`), `tunnel_status`, `tunnel_stop`, `tunnel_verify` and `tunnel_logs`. Its instructions list the configured targets and the verify → `next` → restart loop. `tunnel_start` takes a field for every start flag (`idp`, `oidc`, `upstreams`, `paths`, `collapse_paths`, …), so an agent can try out a topology without writing config.

Its report, like `start --json`'s, carries three things. `share_url` is the link. `routing` says which upstream answers which path. `config` is the `tunnel.targets.<name>` YAML that reproduces the start, to paste into your config. `tunnel_status` also carries `qr` while the tunnel runs: the share URL as a terminal QR code, for the agent to paste into chat as a code block when a human wants to scan it. The tool never writes config itself.

The server reads config on every call, and its start and status results warn when the binary on disk was replaced after it started. Reconnect it (`/mcp`) to run the new build. Register it once, for every project, at Claude Code's user scope:

```bash
claude mcp add --scope user skram-tunnel -- skram-tunnel mcp
```

`skram-tunnel doctor` reports whether that registration exists and matches.

## Agent rules for a checkout

A target's `repos:` list names entries in the top-level `repos:` block (the same block skram and skram-vault read); a checkout of one of those repos gets that target written into its agent rules.

```yaml
repos:
  my-app:
    remote: my-org/my-app            # owner/name or any git URL
    paths: [~/Dev/my-app]            # checkouts on this machine (~ and globs)

tunnel:
  targets:
    myapp:
      app: http://localhost:44324
      repos: [my-app]
```

```bash
skram-tunnel agent install-rules            # every checkout a target names
skram-tunnel agent install-rules --here     # only the checkout you're standing in
skram-tunnel agent install-rules --repos my-app,other-repo
skram-tunnel agent install-rules --check    # report drift, write nothing, exit 1 on any
```

`--here` takes any checkout a plain run visits, a linked worktree of one included, and also one whose `remote:` or `paths:` match a repo a target names.

Having nothing to write or check is not a failure. It prints a `SKIP` line with the reason and exits 0, and under `--json` the reason is in `skipped` (with `--check`: `ok: true`, `checked: 0`). The cases:

- No checkout of a repo a target names is on this machine, or among those `--repos` and `--here` select (a config with no `tunnel:` block included).
- `--repos` names only repos no target names.
- `--here` is a git checkout no target names.

An unknown `--repos` name, `--here` outside a git checkout, a config that cannot be read or parsed, and a file that cannot be written all exit non-zero.

Writes machine-local files only, never anything you would commit. In `AGENTS.local.md` it writes a "## Sharing a local app (skram-tunnel)" section: the start/status/verify/logs/stop loop, what to do when verify fails, the one-owner rule, and a table of that checkout's targets. It adds the `@AGENTS.local.md` line to `CLAUDE.local.md` and lists both in `.git/info/exclude`. `AGENTS.local.md` may already carry a section written by skram or skram-vault. Each tool only ever reads or replaces its own section, so all three can run in either order.
