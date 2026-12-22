# Agent Skills

Twelve skills for Claude Code and Codex. Each folder under `skills/` contains `SKILL.md` with the workflow and `agents/openai.yaml` with its Codex display name and default prompt.

## Install

Install all twelve skills for your user account in Claude Code and Codex.

```sh
npx skills add AyushTiwar1/agent-skills --skill '*' -g -a claude-code codex -y
```

To install only the technical writing skill, run this command.

```sh
npx skills add AyushTiwar1/agent-skills --skill ste-output -g -a claude-code codex -y
```

Update installed skills with the CLI.

```sh
npx skills update
```

## Skills

| Skill | What it does |
| --- | --- |
| [browser-smoke-test](skills/browser-smoke-test/SKILL.md) | Verify a critical user journey in a browser and report reproducible failures. |
| [bruno-api-docs](skills/bruno-api-docs/SKILL.md) | Generate and update Bruno OpenCollection YAML requests from backend routes and schemas. |
| [changelog-manager](skills/changelog-manager/SKILL.md) | Maintain a project changelog in the Keep a Changelog format. |
| [codegraph](skills/codegraph/SKILL.md) | Trace calls and dependencies and draw a graph with source references. |
| [curate-project-memory](skills/curate-project-memory/SKILL.md) | Record decisions and share project context in a local Obsidian vault. |
| [dispatch-agents](skills/dispatch-agents/SKILL.md) | Assign tasks to workers in separate Git worktrees, review changes, and merge when authorized. |
| [frontend-seo](skills/frontend-seo/SKILL.md) | Audit and fix technical and on-page SEO for public frontend routes. |
| [mobile-screen-design](skills/mobile-screen-design/SKILL.md) | Design mobile screens and verify touch, keyboard, and large-text behavior. |
| [oci-release-deploy](skills/oci-release-deploy/SKILL.md) | Build and verify Linux amd64 container release bundles with an installer and Ansible. |
| [pms-ticket-sync](skills/pms-ticket-sync/SKILL.md) | Prepare ticket imports from an exported ticket list, Git history, and release notes. |
| [regression-debugging](skills/regression-debugging/SKILL.md) | Isolate a changed behavior and verify the fix against a control case. |
| [ste-output](skills/ste-output/SKILL.md) | Rewrite technical instructions using ASD-STE100 Simplified Technical English conventions. |

## Requirements

Install Node.js with npm to use `npx`, and Git to work with a local checkout. Use Claude Code or Codex to run a skill. Individual workflows use their own tools, such as an Obsidian vault for project memory or a container runtime and Ansible for deployment.

## Tests

From the repository root, check that the CLI discovers all twelve skills. This lists the skills without installing them.

```sh
npx skills add . --list
```

These are instruction-based workflows. The repository does not include Python scripts or automated workflow test suites.

## License

[MIT License](LICENSE).
