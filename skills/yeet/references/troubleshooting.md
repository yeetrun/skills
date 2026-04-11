# Yeet Troubleshooting

## Default Order

1. identify the artifact or service type being deployed
2. identify the host and whether the issue is on the machine-host or catch-host
   side
3. verify the intended workflow in the docs
4. inspect the command or code path that owns the behavior
5. explain environment-specific assumptions before suggesting fixes

## First Failure Domains To Check

- bootstrap state from `yeet init`
- Tailscale auth and setup
- compose behavior, especially refresh expectations
- env-file upload expectations
- local image push versus remote image availability
- `catch` behavior on the remote host

## Useful Docs

- `~/code/yeet/website/docs/operations/troubleshooting.mdx`
- `~/code/yeet/website/docs/operations/workflows.mdx`
- `~/code/yeet/website/docs/cli/yeet-cli.mdx`
- `~/code/yeet/website/docs/cli/catch-cli.mdx`

## Useful Code Areas

- `~/code/yeet/cmd/yeet`
- `~/code/yeet/cmd/catch`
- `~/code/yeet/pkg/yeet`
- `~/code/yeet/pkg/catch`
- `~/code/yeet/pkg/svc`
