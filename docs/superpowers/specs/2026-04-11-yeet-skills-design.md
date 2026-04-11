# Yeet Skills Repo Design

## Goal

Create a dedicated `yeet-skills` repository that ships one broad, portable
Agent Skill for `yeet` and works cleanly with `npx skills add ...` style
installation.

The repository should follow the standard Vercel-style skill discovery model:
real `SKILL.md` content under `skills/`, minimal packaging ceremony, and no
dependency on agent-specific plugin metadata for basic installation.

The skill should cover:

1. product guidance for using `yeet`
2. workflow selection for common homelab operations
3. troubleshooting for failed `yeet` and `catch` usage

It should not try to become a full mirrored documentation site.

## Context

The target product lives in:

- implementation repo: [`~/code/yeet`](/path/to/yeet)
- docs source: [`~/code/yeet/website`](/path/to/yeet/website)

The new skill repo starts effectively empty at
[`~/code/yeet-skills`](/path/to/yeet-skills).

The reference shape is
[`~/code/cloudflare-skills`](/path/to/cloudflare-skills), but this
project intentionally needs less surface area for v1. The Cloudflare repo
includes commands, rules, plugin metadata, and many focused skills. For `yeet`,
the approved direction is a smaller v1 that optimizes for portable skill
installation and one broad product skill.

The Vercel `skills` README confirms that standard repository discovery is driven
first by `SKILL.md` files in conventional locations such as `skills/`, with
plugin manifests as optional supplementary metadata rather than a core
requirement.

## Requirements

### Functional

1. The repo must be directly installable through the `npx skills` ecosystem.
2. The repo must expose one broad skill named `yeet`.
3. The skill must provide guidance for:
   - installation and configuration questions
   - command and workflow selection
   - troubleshooting of failed runs and misconfigurations
4. The skill must treat `~/code/yeet/website` and `~/code/yeet` as the primary
   sources of truth.
5. The skill must preserve the existing project stance that `yeet` is personal
   homelab tooling with environment-specific assumptions.
6. The skill must bias advice toward actual `yeet` workflows and terminology,
   not generalized deployment-tool abstractions.
7. The repo must be maintainable without copying the entire `yeet` docs site
   into this repository.

### Non-Goals

1. No plugin-manifest-first packaging for v1.
2. No agent-specific `.claude-plugin`, `.cursor-plugin`, or similar metadata in
   v1.
3. No slash-command wrappers or separate `commands/` directory in v1.
4. No large mirrored handbook copied from the website docs.
5. No multi-skill decomposition such as separate `catch`, `networking`, or
   `deployment-workflows` skills in v1.

## Recommended Approach

Build a hybrid retrieval-first repo:

1. keep the repo small and standards-compatible
2. ship one broad `skills/yeet/SKILL.md`
3. add a compact `references/` set that orients the agent quickly
4. point the skill toward the real primary sources for current behavior and
   edge cases

This is the right balance for v1 because it keeps packaging simple, avoids doc
drift, and still gives the agent enough local structure to respond reliably
before deeper retrieval.

## Repository Shape

The repository should contain only the minimum structure needed for a proper
portable skill repo:

```text
yeet-skills/
  README.md
  skills/
    yeet/
      SKILL.md
      references/
        boundaries.md
        source-map.md
        workflows.md
        troubleshooting.md
```

### Top-Level README

[`README.md`](/path/to/yeet-skills/README.md) should focus on:

- what the repo provides
- how to install it with `npx skills add`
- the fact that it ships one broad `yeet` skill
- the fact that the skill is retrieval-first and uses the `yeet` docs/codebase
  as its source of truth

The README should stay operational and brief. It should not try to repeat the
skill instructions or act as secondary product documentation.

### No Extra Packaging in v1

The repo should intentionally omit:

- `commands/`
- `rules/`
- plugin manifests
- agent-specific compatibility scaffolding beyond standard skill layout

Those can be added later if the project develops clear needs for explicit slash
commands or agent-marketplace metadata, but they are unnecessary for the
approved v1 scope.

## Skill Structure

The main skill lives at
[`skills/yeet/SKILL.md`](/path/to/yeet-skills/skills/yeet/SKILL.md).

It should be written as one broad product skill rather than a grab bag of
narrow subskills. The skill should help with three classes of requests:

1. **Product guidance**
   Help the agent answer how `yeet` works, how to install it, how to configure
   it, and which documented workflows exist.

2. **Workflow selection**
   Help the agent map user intent onto real `yeet` usage such as `yeet init`,
   `yeet run`, `yeet docker update`, compose workflows, Dockerfile workflows,
   binary deployment, env-file handling, host targeting, and Tailscale setup.

3. **Troubleshooting**
   Help the agent diagnose why a `yeet` or `catch` workflow failed, including
   identifying the service type, host model, command path, documented
   assumptions, and where to inspect implementation details when docs alone are
   insufficient.

## Reference Files

The committed references should stay small and high-signal.

### `boundaries.md`

This file should define the project stance and operating assumptions:

- `yeet` is personal homelab tooling
- many workflows assume the author's network, host model, and trust model
- `catch` runs on remote hosts and services may run as root
- the skill should warn when advice may not generalize cleanly

This file is about framing, terminology, and non-goals, not step-by-step docs.

### `source-map.md`

This file should map topics to their primary sources. Examples:

- install and quick start -> website docs / top-level README
- architecture and concepts -> website docs
- CLI behavior and flags -> local code + CLI docs
- troubleshooting implementation details -> local code paths in `cmd/` and
  `pkg/`

The point is to let the skill resolve "where should I look next?" quickly and
consistently.

### `workflows.md`

This file should summarize the common operator paths that the skill ought to
know cold:

- host bootstrap with `yeet init`
- compose deployment path
- Dockerfile deployment path
- binary deployment path
- image push / run flow
- env file handling
- host targeting model
- Tailscale setup path

It should be concise and workflow-oriented rather than exhaustive.

### `troubleshooting.md`

This file should define the default troubleshooting posture:

1. identify what artifact or service type is being deployed
2. identify which host and host-targeting model is in play
3. verify the documented workflow assumptions
4. inspect the relevant command/docs/code path
5. only then infer beyond the documented behavior

It should also note the likely failure domains worth checking first, such as:

- host bootstrap assumptions
- Tailscale configuration
- compose update expectations
- env file upload expectations
- local image push vs remote availability
- `catch` host behavior and service management expectations

## Skill Behavior

The `yeet` skill should act as a retrieval-first router with clear boundaries.

### Retrieval Policy

The primary sources of truth are:

1. [`~/code/yeet/website`](/path/to/yeet/website)
2. [`~/code/yeet`](/path/to/yeet)

The local reference files in this repo are orientation aids and maintenance
buffers. They should help the agent get to the right source quickly, but they
should not compete with the product docs or implementation for canonical truth.

### Answering Style

The skill should:

- use real `yeet` terminology
- preserve the distinction between `yeet` and `catch`
- avoid presenting `yeet` as a generic deployment platform
- explicitly flag environment-specific assumptions when they matter

### Product Guidance

For "how do I use `yeet`?" requests, the skill should start from the website
docs and the local orientation references, then answer in terms of the actual
documented workflow.

### Workflow Mapping

For "what command or path should I use?" requests, the skill should map the
user's intent onto real `yeet` behavior and recommend the documented path that
matches the service type and deployment artifact.

### Troubleshooting Flow

For troubleshooting, the skill should prefer a disciplined order:

1. identify service type and deployment artifact
2. identify host model and targeting assumptions
3. verify what workflow the user expected to run
4. consult the relevant docs path
5. inspect implementation only where docs and observed behavior diverge or stay
   ambiguous

When code inspection is needed, it should be used mainly for:

- behavior verification
- troubleshooting implementation details
- resolving ambiguity between docs and implementation

## Maintenance Model

This repo should be a thin routing layer plus compact operator notes.

The maintenance rule is:

- update the main product docs in `~/code/yeet/website`
- update the product implementation in `~/code/yeet`
- refresh this repo only when the skill's routing logic or compact references
  need to change

That keeps this repo from becoming a second documentation system.

## Verification

V1 verification should stay concrete and lightweight.

1. Confirm the repo layout is discoverable by `npx skills`, especially that
   `skills/yeet/SKILL.md` exists with valid YAML frontmatter.
2. Confirm the repo can be installed from a local path or Git remote using the
   normal `skills` workflow.
3. Smoke-test that an installed agent can see the `yeet` skill.
4. Sanity-check that the reference files point to the intended primary sources
   and do not try to replace them.

## Acceptance Criteria

This design is satisfied when:

1. `yeet-skills` is a valid portable skill repo with standard `skills/`
   discovery layout.
2. The repo ships exactly one broad `yeet` skill in v1.
3. The skill is retrieval-first and points to `~/code/yeet/website` and
   `~/code/yeet` as canonical sources.
4. The committed references are compact orientation aids, not a mirrored docs
   handbook.
5. The skill covers product guidance, workflow selection, and troubleshooting.
6. The skill explicitly preserves the project's personal-homelab stance and
   environment-specific assumptions.
7. The repo remains small enough to maintain without duplicating the product
   docs site.
