# LLM Wiki Template

A reusable template for bootstrapping an LLM-maintained wiki in an [Obsidian](https://obsidian.md) vault, powered by [Claude Code](https://claude.ai/code) and [qmd](https://github.com/tobi/qmd) for hybrid search.

## What is this?

This template gives you a complete schema and operating instructions for an LLM agent (Claude Code) to maintain a structured knowledge base. You drop source documents into `raw/`, run `/ingest`, and the agent extracts people, companies, metrics, decisions, and themes into interlinked wiki pages.

It includes:

- **CLAUDE.md template** — Full schema, page conventions, frontmatter definitions, linking rules, and writing style guidelines
- **Skill definitions** — `/ingest`, `/query`, `/lint`, and `/create` skills for Claude Code
- **qmd setup** — Hybrid BM25 + vector + LLM-reranked search over your wiki, all on-device
- **Cross-device sync** — Works with any cloud file sync (iCloud, Dropbox, Google Drive, Box, OneDrive)

## Quick Start

1. Create a new Obsidian vault
2. Copy `llm-wiki-template.md` into the vault's `raw/` folder
3. Open the template and replace the placeholders:
   - `{VAULT_NAME}` — name of your vault
   - `{DOMAIN}` — what the wiki covers
   - `{DESCRIPTION}` — one-sentence purpose
   - `{VAULT_PATH}` — absolute path to the vault
4. Follow the template to create the directory structure, `CLAUDE.md`, and skill files
5. [Install qmd](https://github.com/tobi/qmd) and configure it per the setup section
6. Drop your first source document into `raw/` and run `/ingest`

## Requirements

- [Claude Code](https://claude.ai/code) (CLI or IDE extension)
- [Obsidian](https://obsidian.md) (for viewing/navigating the wiki)
- [qmd](https://github.com/tobi/qmd) v2.1.0+ (for search)
- [Bun](https://bun.sh) (runtime for qmd)

## Use Cases

This template is domain-agnostic. Some examples:

- **Company knowledge base** — investor updates, board decks, meeting notes, strategy memos
- **Research wiki** — papers, articles, experiment logs, literature reviews
- **Personal knowledge management** — book notes, project logs, reference materials
- **Due diligence** — organizing and cross-referencing source documents

## How It Works

The template defines a structured wiki schema with page types (people, companies, documents, topics, timeline) and a set of Claude Code skills:

| Skill | Purpose |
|-------|---------|
| `/ingest` | Process source documents from `raw/` into wiki pages |
| `/query` | Search the wiki and synthesize answers |
| `/lint` | Health-check for broken links, missing frontmatter, orphans |
| `/create` | Generate new documents by synthesizing from wiki content |

All content is stored as Markdown with YAML frontmatter, linked with Obsidian wikilinks, and indexed by qmd for fast hybrid search.

## License

MIT
