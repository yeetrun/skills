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

- `https://yeetrun.com/docs/operations/troubleshooting`
- `https://yeetrun.com/docs/operations/workflows`
- `https://yeetrun.com/docs/cli/yeet-cli`
- `https://yeetrun.com/docs/cli/catch-cli`

## Useful Code Areas

- `https://github.com/yeetrun/yeet/tree/main/cmd/yeet`
- `https://github.com/yeetrun/yeet/tree/main/cmd/catch`
- `https://github.com/yeetrun/yeet/tree/main/pkg/yeet`
- `https://github.com/yeetrun/yeet/tree/main/pkg/catch`
- `https://github.com/yeetrun/yeet/tree/main/pkg/svc`
