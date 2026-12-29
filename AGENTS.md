# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project overview

A single [Agent Skill](https://agentskills.io/specification) that teaches an agent to run [Google Lighthouse](https://github.com/GoogleChrome/lighthouse) — CLI, performance budgets, CI, and the programmatic API — to measure and verify web quality.

## Structure

```
lighthouse-skill/
├── README.md
├── LICENSE
├── assets/banner.png          # README banner (1280×640)
├── .claude-plugin/            # Claude Code plugin + marketplace manifests
├── .antigravity-plugin/       # Antigravity plugin manifest (agy plugin install)
├── .cursor-plugin/            # Cursor plugin manifest
├── codex/, .agents/plugins/   # Codex plugin + marketplace (codex/skills → ../skills)
├── gemini-extension.json      # Gemini CLI extension manifest
└── skills/
    └── lighthouse/
        ├── SKILL.md           # main instructions (keep under 500 lines)
        ├── scripts/
        │   └── run-lighthouse.sh
        └── references/
            ├── CLI-FLAGS.md
            ├── CI.md
            └── PROGRAMMATIC-API.md
```

## Conventions

- **SKILL.md** stays under 500 lines; push deep/look-up material into `references/`.
- **Descriptions** include trigger phrases so the skill activates on the right prompts.
- **Code examples** use ❌ bad / ✅ good where it clarifies, and prefer copy-pasteable commands.
- **Scripts** follow: `#!/bin/bash` + `set -euo pipefail`; human logs to **stderr**, machine-readable JSON to **stdout**; cleanup trap for temp files; document dependencies (`jq`, Node/`npx`).
- **Version bumps** go through a pull request, never a direct push to `main`. Change `version` in all five plugin manifests. Tag and publish the GitHub release only after the PR is merged.

## Accuracy notes

- Lighthouse evolves. Audit IDs and metric weights shift between major versions (see the v13 Insight Audits note in SKILL.md). When editing, prefer linking to upstream docs over hardcoding numbers that drift.
- Keep the lab-vs-field distinction prominent — Lighthouse is a lab tool; INP and real-user data come from the field (CrUX / `web-vitals`).
- Commands pin `lighthouse`, `chrome-launcher` and `@lhci/cli` to exact versions, so a new release never runs unreviewed. To move a pin, read the release notes, then search the repo for the old number and change every place.

## Testing changes

1. Validate the YAML frontmatter in `SKILL.md`.
2. `shellcheck skills/lighthouse/scripts/run-lighthouse.sh`.
3. Smoke-test the script against a real URL: `skills/lighthouse/scripts/run-lighthouse.sh https://example.com 1`.
4. Confirm all referenced files exist and links resolve.
