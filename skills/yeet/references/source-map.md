# Yeet Source Map

## Primary Docs

- install: `~/code/yeet/website/docs/getting-started/installation.mdx`
- quick start: `~/code/yeet/website/docs/getting-started/quick-start.mdx`
- workflows: `~/code/yeet/website/docs/operations/workflows.mdx`
- troubleshooting: `~/code/yeet/website/docs/operations/troubleshooting.mdx`
- CLI overview: `~/code/yeet/website/docs/cli/cli-overview.mdx`
- yeet CLI: `~/code/yeet/website/docs/cli/yeet-cli.mdx`
- catch CLI: `~/code/yeet/website/docs/cli/catch-cli.mdx`
- architecture: `~/code/yeet/website/docs/concepts/architecture.mdx`
- configuration: `~/code/yeet/website/docs/concepts/configuration-and-prefs.mdx`
- networking: `~/code/yeet/website/docs/concepts/networking.mdx`
- service types: `~/code/yeet/website/docs/concepts/service-types.mdx`
- tailscale: `~/code/yeet/website/docs/concepts/tailscale.mdx`

## Code Paths

- client CLI entrypoint: `~/code/yeet/cmd/yeet`
- remote daemon entrypoint: `~/code/yeet/cmd/catch`
- yeet workflow logic: `~/code/yeet/pkg/yeet`
- catch service-management logic: `~/code/yeet/pkg/catch`
- service abstractions: `~/code/yeet/pkg/svc`

## When To Use Which Source

- documented operator workflow question -> website docs first
- exact flag or command behavior -> CLI docs, then local code
- troubleshooting implementation detail -> local code first after checking the
  docs page for the workflow in question
- architecture or terminology confusion -> concepts docs first
