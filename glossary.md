# Glossary

- **Artifact**: a page published on claude.ai, with a URL such as `https://claude.ai/artifact/<id>`.
- **Mapped artifact**: an artifact with an entry in `artifacts.json`.
- **Source of truth**: the `src` file in this repo. All chats edit this file.
- **src file**: the page content, exactly as published to claude.ai.
- **Pages file**: the `docs/` copy that GitHub Pages serves.
- **Sync hook**: `scripts/artifact-sync.py`, called by Claude Code before and after the Artifact tool.
- **Builder**: a person outside engineering (PM, designer, support, marketing) who changes the product code with an AI agent.
- **Green path**: a repo path that a builder can change through a PR. An engineer approves the merge.
- **Amber path**: a repo path that a builder changes only with an engineer next to them. It needs 2 approvals.
- **Red path**: a repo path that only engineers can push to. A GitHub push ruleset blocks other users.
- **Push ruleset**: a GitHub rule that rejects a push that changes listed file paths. Listed teams can bypass it.
- **Code owner**: the engineer team that must approve a merge for a path, as set in CODEOWNERS.
- **builder-ok**: a ticket label. The engineer sets it on tickets that change only green paths.
- **Page spec**: a JSON file that describes a page as a tree of catalog components (`root` plus `elements`). The product renders it with json-render.
- **Catalog**: the fixed list of components, with a Zod schema for each, that the agent can use.
- **FormStub**: a catalog component for a new form. It is always disabled and has a TBD ticket.
- **ui-spec**: the MCP server that gives the agent its only tools. It validates each change against the catalog.
