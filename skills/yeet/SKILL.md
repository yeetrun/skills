---
name: yeet
description: "Use when working with yeet or catch: installation, configuration, command selection, workflow guidance, or troubleshooting for the personal homelab deployment tool. Retrieval-first: prefer ~/code/yeet/website and ~/code/yeet over stale embedded knowledge."
---

# Yeet

`yeet` is personal homelab tooling. Preserve that framing. Do not flatten it
into a generic deployment platform.

## Sources of Truth

Use these sources in this order:

1. `~/code/yeet/website` for product docs, workflows, concepts, and CLI docs
2. `~/code/yeet` for implementation details, behavior verification, and code
   paths
3. repo-local reference notes for this skill, when present, for quick
   orientation only

If the docs and implementation appear to disagree, treat the local codebase as
the final authority for current behavior and say so explicitly.

## When to Use

Use this skill when the user asks about:

- installing `yeet`
- choosing a `yeet` or `catch` workflow
- understanding host targeting, service types, or Tailscale assumptions
- diagnosing failed `yeet` or `catch` behavior
- mapping an operational goal onto the right `yeet` command path

## Default Approach

Start by classifying the request:

1. product guidance
2. workflow selection
3. troubleshooting

Then route to the right source before answering.

## Product Guidance

For product and usage questions:

- start with `~/code/yeet/website/docs/getting-started/installation.mdx`
- use `~/code/yeet/website/docs/getting-started/quick-start.mdx` for the
  shortest happy path
- use `~/code/yeet/website/docs/operations/workflows.mdx` for operator flows
- use `~/code/yeet/website/docs/cli/yeet-cli.mdx` and
  `~/code/yeet/website/docs/cli/catch-cli.mdx` for CLI specifics

Answer in real `yeet` terms. Keep `yeet` and `catch` distinct.

## Workflow Selection

Map the user's goal to the actual artifact and host model before suggesting a
command.

- Compose stack: bias toward `yeet run <svc> ./compose.yml`
- Dockerfile: bias toward `yeet run <svc> ./Dockerfile`
- Binary: bias toward `yeet run <svc> ./bin/<svc> -- ...`
- Existing registry image: bias toward `yeet run <svc> <image>:<tag>`
- Local image push and run: bias toward `yeet docker push <svc> <image>:<tag> --run`

Also verify:

- whether the user means the SSH machine host or the catch host
- whether `--env-file` is part of the workflow
- whether Tailscale setup is required

## Troubleshooting Flow

Use this order:

1. identify the deployment artifact or service type
2. identify the host and host-targeting model in play
3. verify which documented workflow the user expected to run
4. inspect the relevant docs page
5. inspect implementation details only where the docs are incomplete or the
   observed behavior diverges

Focus first on common failure domains:

- host bootstrap assumptions
- Tailscale setup and auth
- compose update expectations
- env-file upload expectations
- local image push versus remote image availability
- `catch` service-management behavior on the remote host

## When To Inspect Code

Inspect `~/code/yeet` when you need:

- behavior verification for CLI flags or command routing
- troubleshooting details not spelled out in the docs
- clarification when docs and observed behavior diverge

Bias toward these areas:

- `cmd/yeet`
- `cmd/catch`
- `pkg/yeet`
- `pkg/catch`

## Boundaries

- Preserve the current project stance that this is personal homelab tooling.
- Warn when advice depends on the author's environment, trust model, or host
  topology.
- Do not promise general-purpose compatibility the project does not claim.

## Local References

Use repo-local reference notes only when they are actually present in this
skill. Treat them as optional orientation material. If a
`skills/yeet/references/` directory is added later, do not let it override
`~/code/yeet/website` or `~/code/yeet`.
