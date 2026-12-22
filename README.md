# Independent Agent Skills

Eight instruction-based workflows for Codex and Claude Code. Some workflows require local tools, input files or a configured worker runtime.

Install from this checkout with Node.js:

    npx skills add . -g -a codex claude-code

Install one workflow from GitHub after publication:

    npx skills add AyushTiwar1/independent-agent-skills --skill frontend-seo -g

## Skills

- [bruno-api-docs](skills/bruno-api-docs/SKILL.md) — Maintain Bruno OpenCollection YAML requests when backend routes or request schemas change.
- [changelog-manager](skills/changelog-manager/SKILL.md) — Maintain a project changelog in Keep a Changelog format.
- [curate-project-memory](skills/curate-project-memory/SKILL.md) — Record and retrieve shared project decisions in a local Obsidian vault.
- [dispatch-agents](skills/dispatch-agents/SKILL.md) — Coordinate authorized coding workers in separate Git worktrees and integrate reviewed changes.
- [frontend-seo](skills/frontend-seo/SKILL.md) — Audit and improve technical and on-page SEO for public frontend routes.
- [oci-release-deploy](skills/oci-release-deploy/SKILL.md) — Build and verify Linux amd64 container release bundles with an installer and Ansible deployment.
- [pms-ticket-sync](skills/pms-ticket-sync/SKILL.md) — Prepare a project management system import from exported tickets, Git changes and release notes.
- [ste-output](skills/ste-output/SKILL.md) — Rewrite technical prose using ASD-STE100 Simplified Technical English conventions.
