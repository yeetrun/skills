# Yeet Skills README Positioning Design

## Goal

Refresh the public `README.md` in `yeetrun/skills` so it does a better job of
introducing `yeet` itself, cross-linking the public website and main source
repo, and explaining the purpose of this skill repo without blurring it with
the CLI install path.

## Approved Shape

- Keep the README compact and public-facing.
- Open with a plain explanation of this repo and a short description of `yeet`
  itself.
- Link readers to the public website, docs, and the main `yeetrun/yeet` repo.
- Explain that this repo ships the `yeet` skill for AI tools that support
  `npx skills`.
- Keep the skill install command prominent.
- Make it explicit that the skill repo is not the `yeet` CLI itself.
- Keep the existing repository-layout context, but keep it short.

## Content Decisions

- Describe `yeet` using the public framing already used elsewhere:
  personal homelab service manager built around Tailscale RPC, with `catch`
  running on hosts and `yeet` running from the workstation.
- Include a short "Learn more" section with links to:
  - `https://yeetrun.com`
  - `https://yeetrun.com/docs`
  - `https://github.com/yeetrun/yeet`
- Keep the install section focused on `npx skills add yeetrun/skills --skill yeet`.
- Add a short note telling readers to use the website installation guide if
  they want the actual `yeet` CLI.

## Non-Goals

- Do not turn this README into a copy of the main `yeet` README.
- Do not add screenshots, badges, or large marketing sections.
- Do not mention local source paths or internal-only references.
