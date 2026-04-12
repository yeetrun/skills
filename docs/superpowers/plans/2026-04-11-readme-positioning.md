# Yeet Skills README Positioning Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Improve the public `yeet-skills` README so it explains `yeet`, links to the public website and source repo, and clearly distinguishes the skill install path from the CLI install path.

**Architecture:** Keep this as a single-file README rewrite backed by public upstream phrasing already used in `yeet` and `yeetrun.com`. Preserve a compact structure: overview, links, skill purpose, install, and repo layout.

**Tech Stack:** Markdown, Git, GitHub

---

### Task 1: Rewrite the public README

**Files:**
- Modify: `README.md`

- [ ] **Step 1: Replace the opening copy with public product context**

Add a short opening that says this repo ships Agent Skills for `yeet`, then
describe `yeet` as personal homelab service manager tooling built around
Tailscale RPC, with `catch` on hosts and `yeet` from the workstation.

- [ ] **Step 2: Add public cross-links**

Add a short "Learn more about yeet" section that links to the website, docs,
and main source repo.

- [ ] **Step 3: Clarify what this repo provides**

Keep the single-skill table, but make the purpose explicit: installation help,
workflow selection, boundaries, and troubleshooting for `yeet` and `catch`.

- [ ] **Step 4: Clarify installation boundaries**

Keep `npx skills add yeetrun/skills --skill yeet` as the primary install path
for this repo and add one sentence stating that it installs guidance for
supported AI tools, not the `yeet` CLI itself. Keep local checkout as a
secondary option.

- [ ] **Step 5: Preserve short repo layout and license context**

Retain a compact repository layout section and a short license note.

### Task 2: Verify and publish

**Files:**
- Modify: `README.md`

- [ ] **Step 1: Review the final README text in the terminal**

Run: `sed -n '1,240p' README.md`

Expected: public-facing overview, public links, clear skill-vs-CLI distinction,
and no local path leakage.

- [ ] **Step 2: Run a whitespace and patch sanity check**

Run: `git diff --check`

Expected: no output.

- [ ] **Step 3: Commit and push**

Run:

```bash
git add README.md docs/superpowers/specs/2026-04-11-readme-positioning-design.md docs/superpowers/plans/2026-04-11-readme-positioning.md
git commit -m "docs: improve yeet skills README"
git push origin main
```

Expected: commit created and `origin/main` updated.
