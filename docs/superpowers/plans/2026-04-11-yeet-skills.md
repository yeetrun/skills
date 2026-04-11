# Yeet Skills Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a small `npx skills` compatible repository that ships one broad, retrieval-first `yeet` skill plus compact reference notes for product guidance, workflow selection, and troubleshooting.

**Architecture:** Keep the repo flat and portable: a top-level `README.md`, one `skills/yeet/SKILL.md`, and four focused reference documents under `skills/yeet/references/`. The skill acts as a router to the real sources of truth in `~/code/yeet/website` and `~/code/yeet`, while the local references provide fast orientation and explicit boundaries.

**Tech Stack:** Markdown, YAML frontmatter, git, `npx skills`

---

## File Map

- Create: `README.md`
  - Install instructions, scope, and source-of-truth note for the repo.
- Create: `skills/yeet/SKILL.md`
  - The single broad `yeet` skill with retrieval-first behavior.
- Create: `skills/yeet/references/boundaries.md`
  - Product stance, terminology, and environment-specific assumptions.
- Create: `skills/yeet/references/source-map.md`
  - Topic-to-source lookup guide into `~/code/yeet/website` and `~/code/yeet`.
- Create: `skills/yeet/references/workflows.md`
  - Common operator workflows worth knowing cold.
- Create: `skills/yeet/references/troubleshooting.md`
  - Default troubleshooting flow and likely failure domains.
- Use for validation only: local repo root, temporary install directory under `/tmp`

### Task 1: Bootstrap The Portable Skill Repo

**Files:**
- Create: `README.md`
- Create: `skills/yeet/SKILL.md`

- [ ] **Step 1: Run the failing discovery check**

Run:

```bash
cd /path/to/yeet-skills
npx skills add . --list
```

Expected: the command reports that no skills were found in the repository yet.

- [ ] **Step 2: Create the initial install-focused README**

Write `README.md`:

```markdown
# Yeet Skills

A retrieval-first Agent Skill repository for `yeet`, the personal homelab
service manager built around Tailscale RPC.

This repo intentionally ships one broad skill:

- `yeet` — product guidance, workflow selection, and troubleshooting for
  `yeet` and `catch`

## Install

### `npx skills`

```bash
npx skills add yeetrun/skills --skill yeet
```

### Local checkout

```bash
npx skills add /path/to/yeet-skills --skill yeet
```

## Design

This repo is retrieval-first. The primary sources of truth are:

- `~/code/yeet/website` for product docs and workflows
- `~/code/yeet` for implementation and behavior verification

The local references in `skills/yeet/references/` are compact orientation notes,
not a mirrored documentation site.
```

- [ ] **Step 3: Create the minimal discoverable skill shell**

Run:

```bash
cd /path/to/yeet-skills
mkdir -p skills/yeet/references
```

Write `skills/yeet/SKILL.md`:

```markdown
---
name: yeet
description: Retrieval-first skill for yeet and catch. Use for product guidance, workflow selection, and troubleshooting in the yeet homelab environment.
---

# Yeet

This skill is retrieval-first. Prefer the real docs and codebase over stale
embedded knowledge.
```

- [ ] **Step 4: Re-run discovery to verify the repo now exposes `yeet`**

Run:

```bash
cd /path/to/yeet-skills
npx skills add . --list
```

Expected: the listed skills include `yeet`.

- [ ] **Step 5: Commit the bootstrap**

Run:

```bash
cd /path/to/yeet-skills
git add README.md skills/yeet/SKILL.md
git commit -m "feat: bootstrap yeet skill repo"
```

Expected: git creates a commit containing the new README and initial skill shell.

### Task 2: Expand `SKILL.md` Into The Real Retrieval-First Skill

**Files:**
- Modify: `skills/yeet/SKILL.md`

- [ ] **Step 1: Run a failing content check against the minimal shell**

Run:

```bash
cd /path/to/yeet-skills
rg -n "Sources of Truth|When to Use|Workflow Selection|Troubleshooting Flow|personal homelab" skills/yeet/SKILL.md
```

Expected: the command is missing most or all of these sections because the file
is still just a shell.

- [ ] **Step 2: Replace the shell with the full skill content**

Write `skills/yeet/SKILL.md`:

```markdown
---
name: yeet
description: Use when working with yeet or catch: installation, configuration, command selection, workflow guidance, or troubleshooting for the personal homelab deployment tool. Retrieval-first: prefer ~/code/yeet/website and ~/code/yeet over stale embedded knowledge.
---

# Yeet

`yeet` is personal homelab tooling. Preserve that framing. Do not flatten it
into a generic deployment platform.

## Sources of Truth

Use these sources in this order:

1. `~/code/yeet/website` for product docs, workflows, concepts, and CLI docs
2. `~/code/yeet` for implementation details, behavior verification, and code
   paths
3. `skills/yeet/references/` in this repo for quick orientation only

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

Use these files for quick orientation:

- `references/boundaries.md`
- `references/source-map.md`
- `references/workflows.md`
- `references/troubleshooting.md`
```

- [ ] **Step 3: Run the content check again**

Run:

```bash
cd /path/to/yeet-skills
rg -n "Sources of Truth|When to Use|Workflow Selection|Troubleshooting Flow|personal homelab" skills/yeet/SKILL.md
```

Expected: the command returns matching lines for all required sections.

- [ ] **Step 4: Re-run skill discovery after the expansion**

Run:

```bash
cd /path/to/yeet-skills
npx skills add . --list
```

Expected: the listed skills still include `yeet`.

- [ ] **Step 5: Commit the full skill behavior**

Run:

```bash
cd /path/to/yeet-skills
git add skills/yeet/SKILL.md
git commit -m "feat: add retrieval-first yeet skill"
```

Expected: git creates a commit containing the finished `yeet` skill definition.

### Task 3: Add Boundaries And Source Mapping References

**Files:**
- Create: `skills/yeet/references/boundaries.md`
- Create: `skills/yeet/references/source-map.md`

- [ ] **Step 1: Confirm the reference files do not exist yet**

Run:

```bash
cd /path/to/yeet-skills
test ! -f skills/yeet/references/boundaries.md
test ! -f skills/yeet/references/source-map.md
```

Expected: both checks succeed silently because the files are still absent.

- [ ] **Step 2: Write `boundaries.md`**

Write `skills/yeet/references/boundaries.md`:

```markdown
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
```

- [ ] **Step 3: Write `source-map.md`**

Write `skills/yeet/references/source-map.md`:

```markdown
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
```

- [ ] **Step 4: Verify the new references contain the expected anchors**

Run:

```bash
cd /path/to/yeet-skills
rg -n "personal homelab|machine host|catch host|getting-started/installation|cmd/yeet|pkg/catch" skills/yeet/references
```

Expected: the command returns matches from both new reference files.

- [ ] **Step 5: Commit the boundaries and source map**

Run:

```bash
cd /path/to/yeet-skills
git add skills/yeet/references/boundaries.md skills/yeet/references/source-map.md
git commit -m "feat: add yeet skill boundaries and source map"
```

Expected: git creates a commit containing the first pair of reference docs.

### Task 4: Add Workflow And Troubleshooting References, Then Smoke-Test Installation

**Files:**
- Modify: `README.md`
- Create: `skills/yeet/references/workflows.md`
- Create: `skills/yeet/references/troubleshooting.md`

- [ ] **Step 1: Confirm the workflow references are still missing**

Run:

```bash
cd /path/to/yeet-skills
test ! -f skills/yeet/references/workflows.md
test ! -f skills/yeet/references/troubleshooting.md
```

Expected: both checks succeed silently because the files do not exist yet.

- [ ] **Step 2: Write `workflows.md`**

Write `skills/yeet/references/workflows.md`:

```markdown
# Yeet Workflows

## Host Bootstrap

Use `yeet init root@<host>` to bootstrap a machine host. Keep the distinction
clear between the SSH machine host used here and the catch host used later for
service operations.

## Common Deployment Paths

### Compose

Preferred path:

```bash
yeet run <svc> ./compose.yml
```

Use `--env-file` when the compose stack depends on uploaded environment files.
Use `--pull` when the operator expects fresh remote images.

### Dockerfile

Preferred path:

```bash
yeet run <svc> ./Dockerfile
```

### Binary

Preferred path:

```bash
yeet run <svc> ./bin/<svc> -- --app-flag value
```

### Existing Registry Image

Preferred path:

```bash
yeet run <svc> nginx:latest
```

### Push And Run Local Image

Preferred path:

```bash
yeet docker push <svc> <local-image>:<tag> --run
```

## Supporting Flows

- shell access: `yeet ssh`
- image refresh for compose: `yeet docker update <svc>`
- tailscale setup: `yeet tailscale --setup`

## Workflow Rules

- identify artifact type before suggesting a command
- confirm host targeting assumptions
- keep compose expectations explicit, especially around image refresh and
  env-file handling
```

- [ ] **Step 3: Write `troubleshooting.md`**

Write `skills/yeet/references/troubleshooting.md`:

```markdown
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
```

- [ ] **Step 4: Expand the README to its finished form**

Write `README.md`:

```markdown
# Yeet Skills

A retrieval-first Agent Skill repository for `yeet`, the personal homelab
service manager built around Tailscale RPC.

This repo ships one broad skill:

| Skill | Purpose |
|-------|---------|
| `yeet` | Product guidance, workflow selection, and troubleshooting for `yeet` and `catch` |

## Install

### `npx skills`

```bash
npx skills add yeetrun/skills --skill yeet
```

### Local checkout

```bash
npx skills add /path/to/yeet-skills --skill yeet
```

## Sources Of Truth

The skill is retrieval-first and should prefer:

1. `~/code/yeet/website` for product docs, workflows, and CLI docs
2. `~/code/yeet` for implementation details and behavior verification

The committed files in `skills/yeet/references/` are compact orientation notes,
not a mirrored handbook.

## Repository Layout

```text
skills/
  yeet/
    SKILL.md
    references/
```
```

- [ ] **Step 5: Run repository validation and a project-scope install smoke test**

Run:

```bash
cd /path/to/yeet-skills
rg -n "npx skills add|Sources Of Truth|Repository Layout" README.md
rg -n "Host Bootstrap|Compose|Dockerfile|Push And Run Local Image" skills/yeet/references/workflows.md
rg -n "Default Order|Tailscale auth|pkg/catch" skills/yeet/references/troubleshooting.md
npx skills add . --list
tmpdir="$(mktemp -d)"
(
  cd "$tmpdir" &&
  npx skills add /path/to/yeet-skills --agent codex --skill yeet --yes --copy &&
  test -f .agents/skills/yeet/SKILL.md
)
rm -rf "$tmpdir"
```

Expected:

- `rg` returns matches for the required README and reference sections
- `npx skills add . --list` lists `yeet`
- the temporary project install creates `.agents/skills/yeet/SKILL.md`

- [ ] **Step 6: Commit the remaining references and final README**

Run:

```bash
cd /path/to/yeet-skills
git add README.md skills/yeet/references/workflows.md skills/yeet/references/troubleshooting.md
git commit -m "feat: add yeet workflow and troubleshooting references"
```

Expected: git creates a commit containing the final README and the remaining
reference files.
