# Yeet Skills

Agent Skills for [`yeet`](https://github.com/yeetrun/yeet), the personal
homelab service manager built around Tailscale RPC.

`yeet` runs from the workstation and `catch` runs on homelab hosts. Together
they handle install, deploy, inspect, and troubleshooting workflows for the
author's lab setup.

This repository is not the `yeet` CLI itself. It ships the `yeet` skill for AI
coding tools that support `npx skills`.

## Learn More About yeet

- Website: [yeetrun.com](https://yeetrun.com)
- Docs: [yeetrun.com/docs](https://yeetrun.com/docs)
- Source: [github.com/yeetrun/yeet](https://github.com/yeetrun/yeet)

## What This Repo Provides

This repo currently ships one broad skill:

| Skill | Purpose |
|-------|---------|
| `yeet` | Installation guidance, workflow selection, boundaries, and troubleshooting for `yeet` and `catch` |

The `references/` directory holds compact companion notes for source lookup,
workflow guidance, troubleshooting, and product boundaries.

## Install The Skill

### `npx skills`

```bash
npx skills add yeetrun/skills --skill yeet
```

This installs guidance for supported AI tools. It does **not** install the
`yeet` CLI itself.

If you want the actual `yeet` binary, use the install guide on
[yeetrun.com/docs/getting-started/installation](https://yeetrun.com/docs/getting-started/installation).

### Local checkout

```bash
npx skills add /path/to/yeet-skills --skill yeet
```

## Repository Layout

```text
skills/
  yeet/
    SKILL.md
    references/
```

## License

BSD 3-Clause. See [LICENSE](LICENSE).
