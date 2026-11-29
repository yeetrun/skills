---
name: yeet
description: Use when installing or upgrading Yeet OS or working with the Yeet CLI and Catch to deploy, inspect, update, troubleshoot, or recover services and VMs.
---

# Yeet

Run `yeet skill show` and use the guide it prints. It comes from the Yeet CLI
you are running and covers host selection, deployment, troubleshooting, and
recovery. Use the command's `--help` for exact arguments and flags.

## Older versions or unavailable CLI

If `yeet skill show` is unavailable, use `yeet --help` and
`yeet <command> --help` when the CLI is installed. Match instructions to the
installed client and host versions. Use `yeet upgrade check` where available
and `yeet-os status` on a Yeet OS host.

1. Identify whether the task concerns the workstation CLI, a Yeet OS host,
   or a service managed by Catch. Confirm the service and host before changes.
2. For an existing service, use `yeet status`, `yeet info`, and `yeet logs`
   as supported by that version. Inspect the service workspace and its
   `yeet.toml` before redeploying. Verify the result after a change.
3. Use the Yeet OS install and recovery docs for new hosts or replacement
   disks. For an older standalone Catch host, consult its matching release
   documentation before using installation or upgrade commands.

- [Yeet OS installation and recovery](https://github.com/yeetrun/yeet-os/blob/main/docs/install.md)
- [Yeet OS host administration](https://github.com/yeetrun/yeet-os/blob/main/docs/host.md)
- [Yeet CLI documentation](https://yeetrun.com/docs/cli/yeet-cli)
- [Standalone Yeet and Catch releases](https://github.com/yeetrun/yeet/releases)
