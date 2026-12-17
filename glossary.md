# Glossary

- **Artifact**: a page published on claude.ai, with a URL such as `https://claude.ai/artifact/<id>`.
- **Mapped artifact**: an artifact with an entry in `artifacts.json`.
- **Source of truth**: the `src` file in this repo. All chats edit this file.
- **src file**: the page content, exactly as published to claude.ai.
- **Pages file**: the `docs/` copy that GitHub Pages serves.
- **Sync hook**: `scripts/artifact-sync.py`, called by Claude Code before and after the Artifact tool.
- **Builder**: a person outside engineering (PM, designer, support, marketing) who changes software with an AI agent.
- **Lane**: an access level for builder work, set by blast radius: L0 Playground, L1 Internal tool, L2 Safe paths, L3 Core.
- **Blast radius**: the number of users and systems that a bad change can damage.
- **Safe path**: a repo path that builders can change through a PR, for example copy, i18n, design tokens, flags.
- **Graduation**: the move of a prototype from L0 to an owned product, triggered by personal data, writes to production, team dependence or age over 90 days.
- **Fitness test**: an automated test that fails the build when code breaks an architecture rule.
- **Code owner**: the engineer team that approves a merge and owns the runtime of a path.
