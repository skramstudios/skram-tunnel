# A login that spans several hosts

Some logins hop across hosts: the app sends the browser to a login broker, the broker to Keycloak, and back. Say the stack answers on three hosts-file aliases:

```text
# /etc/hosts
127.0.0.1  app.example.test login.example.test auth.example.test
```

- `app.example.test`: the app.
- `login.example.test`: a login broker whose redirects expect it at `/oauth`.
- `auth.example.test`: Keycloak, the identity provider.

The aliases need nothing extra. `start` resolves every upstream host on this machine; a name that resolves to loopback is reached under its own name from inside Traefik's container, so Host, SNI and certificate checks still match. A name that does not resolve refuses the start, naming it.

The app owns `/` and Keycloak its profile's paths. Give the broker the paths its redirects use, and it answers at them unchanged instead of under `/__login`:

```bash
skram-tunnel http://app.example.test \
    --oidc keycloak --idp http://auth.example.test \
    --upstream login=http://login.example.test --path login=/oauth
```

In config, the broker is an upstream object with `paths`:

```yaml
tunnel:
  targets:
    app:
      app: http://app.example.test
      idp: http://auth.example.test
      oidc: keycloak
      upstreams:
        login:
          url: http://login.example.test
          paths: [/oauth]
```

## Finding the missing hop

You do not need to know the topology up front. Start with the app and Keycloak, and `verify` names the missing hop:

```text
$ skram-tunnel http://app.example.test --oidc keycloak --idp http://auth.example.test
$ skram-tunnel verify
  FAIL home: redirected off the public origin to http://login.example.test/oauth/… — http://login.example.test is not routed by this tunnel

  Next:
  - http://login.example.test is redirected to at /oauth but not routed — add it as an extra upstream owning /oauth.
      --upstream login=http://login.example.test --path login=/oauth
```

Add the flags, start again, verify again. Over MCP, the same `next` entry carries `tunnel_start` fields (`upstreams` and `paths`) to merge into the last call. Once `verify` passes, the start report's `config` is the target above, ready to paste. When a hop fails with no `next`, `skram-tunnel logs traefik` shows what the proxy saw.

## Collapse paths

Some apps serve the broker's path too: an API gateway that answers `/oauth` on the app host and the broker host alike, picking its role from Host. Once the broker owns `/oauth`, the app's own `/oauth/…` redirects reach the broker, and the login loops after sign-in. Add the path as a collapse path (`--collapse-path /oauth`, or `collapse_paths: [/oauth]` in the target): the app's copy is served at `/__app/oauth`, which `routing` then lists. `verify` asks the app for each owned path directly and, when the app answers, warns with that `next`.
