# Yeet Source Map

Supplemental lookup map for `skills/yeet/SKILL.md`. The goal here is fast
orientation, not a second copy of the main policy.

## Primary Docs

- install: `https://yeetrun.com/docs/getting-started/installation`
- quick start: `https://yeetrun.com/docs/getting-started/quick-start`
- workflows: `https://yeetrun.com/docs/operations/workflows`
- troubleshooting: `https://yeetrun.com/docs/operations/troubleshooting`
- CLI overview: `https://yeetrun.com/docs/cli/cli-overview`
- yeet CLI: `https://yeetrun.com/docs/cli/yeet-cli`
- catch CLI: `https://yeetrun.com/docs/cli/catch-cli`
- architecture: `https://yeetrun.com/docs/concepts/architecture`
- configuration: `https://yeetrun.com/docs/concepts/configuration-and-prefs`
- networking: `https://yeetrun.com/docs/concepts/networking`
- service types: `https://yeetrun.com/docs/concepts/service-types`
- tailscale: `https://yeetrun.com/docs/concepts/tailscale`

## Code Paths

- client CLI entrypoint: `https://github.com/yeetrun/yeet/tree/main/cmd/yeet`
- remote daemon entrypoint: `https://github.com/yeetrun/yeet/tree/main/cmd/catch`
- yeet workflow logic: `https://github.com/yeetrun/yeet/tree/main/pkg/yeet`
- catch service-management logic: `https://github.com/yeetrun/yeet/tree/main/pkg/catch`
- service abstractions: `https://github.com/yeetrun/yeet/tree/main/pkg/svc`

## When To Use Which Source

- documented operator workflow question -> website docs first
- exact flag or command behavior -> CLI docs, then repo code
- troubleshooting implementation detail -> repo code first after checking the
  docs page for the workflow in question
- architecture or terminology confusion -> concepts docs first
