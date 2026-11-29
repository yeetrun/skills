# Yeet Skills

Agent guidance for [Yeet](https://github.com/yeetrun/yeet-os), a tool for
running services and VMs on your own servers.

`yeet` runs from the workstation and `catch` runs on homelab hosts. Together
they handle install, deploy, inspect, and troubleshooting workflows for the
author's lab setup.

The skill calls `yeet skill show` to read the guide shipped with the installed
CLI. Older clients can use their built-in help and the documentation listed in
the skill.

## Install The Skill

### `npx skills`

```bash
npx skills add yeetrun/skills --skill yeet
```

Install the CLI separately using the [Yeet OS installation guide](https://github.com/yeetrun/yeet-os/blob/main/README.md#deploy-your-first-app).

### Local checkout

```bash
npx skills add /path/to/yeet-skills --skill yeet
```

## Repository Layout

```text
skills/
  yeet/
    SKILL.md
```

## License

BSD 3-Clause. See [LICENSE](LICENSE).
