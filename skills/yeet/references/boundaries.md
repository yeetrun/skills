# Yeet Boundaries

## Product Stance

- `yeet` is personal homelab tooling.
- The project is optimized for the author's own hosts, network, and trust
  model.
- Advice should stay grounded in that context instead of promising generic
  deployment-tool behavior.

## Terminology

- `yeet`: the client CLI run from the workstation
- `catch`: the remote service manager / daemon on hosts
- machine host: the SSH target used by `yeet init`
- catch host: the host name used by `yeet run <svc>@<host>` and `CATCH_HOST`

## Operating Assumptions

- Tailscale is central to the normal workflow.
- Services managed by `catch` may run as root.
- Some flows assume internal registry and homelab networking conventions.

## Response Rules

- Warn when a recommendation depends on environment-specific assumptions.
- Keep `yeet` and `catch` responsibilities distinct.
- Prefer documented `yeet` workflows over invented abstractions.
