# Yeet Skills

A retrieval-first Agent Skill repository for `yeet`, the personal homelab
service manager built around Tailscale RPC.

This repo ships one broad skill:

| Skill | Purpose |
|-------|---------|
| `yeet` | Product guidance, workflow selection, and troubleshooting for `yeet` and `catch` |

The `references/` directory holds compact companion notes for boundaries, source lookup, workflows, and troubleshooting guidance.

## Install

### `npx skills`

```bash
npx skills add yeetrun/skills --skill yeet
```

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
