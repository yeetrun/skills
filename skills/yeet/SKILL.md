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
command. Use `skills/yeet/references/workflows.md` as the canonical companion
for the host bootstrap note and deployment-path examples.

Also verify whether the user means the SSH machine host or the catch host,
whether `--env-file` is part of the workflow, and whether Tailscale setup is
required.

## Troubleshooting Flow

Use `skills/yeet/references/troubleshooting.md` as the canonical companion for
the default debug order and first failure domains. Inspect implementation
details only where the docs are incomplete or the observed behavior diverges.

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
skill. Treat them as compact companion notes for the skill, not a replacement
for the primary docs or codebase.
