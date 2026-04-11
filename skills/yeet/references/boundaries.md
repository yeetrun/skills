# Yeet Boundaries

Supplemental notes for `skills/yeet/SKILL.md`. Use these as a quick reminder
about the host model and the places where advice needs an explicit assumption
check.

`yeet` is personal homelab tooling, so these notes assume the author's own
hosts, network, and trust model unless stated otherwise.

## Host Model

- `machine host`: the SSH target that `yeet init` prepares.
- `catch host`: the daemon-side host label used by `yeet run <svc>@<host>` and
  `CATCH_HOST`.
- `yeet` runs on the workstation; `catch` runs on the remote host.

## Assumption Checks

- Call out when a workflow depends on Tailscale being present and healthy.
- Call out when a recommendation assumes `catch` can run services as root.
- Call out when a workflow depends on the lab's registry, DNS, or networking
  conventions.
- Call out when advice depends on environment-specific assumptions from that
  personal homelab setup.

## Answering Guidance

- Keep `yeet` and `catch` responsibilities distinct in explanations.
- Prefer the documented `yeet` workflow before inventing a new abstraction.
- If portability or multi-tenant behavior is asked about, treat it as an open
  question unless the docs or code explicitly cover it.
