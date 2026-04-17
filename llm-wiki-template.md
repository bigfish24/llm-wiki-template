# LLM Wiki Template

A reusable template for bootstrapping an LLM-maintained wiki in an Obsidian vault. Copy this file into a new vault's `raw/` folder and tell your LLM agent to set it up, or read it yourself and follow the steps.

Replace the placeholders before use:
- `{VAULT_NAME}` — the name of your vault (e.g., `ditto-ceo`, `research-ai`, `book-notes`)
- `{DOMAIN}` — what this wiki is about (e.g., "Ditto, a company founded in 2019", "machine learning research", "The Lord of the Rings")
- `{DESCRIPTION}` — a sentence describing the wiki's purpose
- `{VAULT_PATH}` — absolute path to the vault (e.g., `/Users/you/Documents/vaults/my-wiki`)

---

## Directory Structure

Create these directories in the vault root:

```
raw/                          # Incoming source documents
raw/ingested/                 # Processed sources (moved here after ingest)
wiki/                         # All wiki knowledge pages
wiki/people/                  # One page per person
wiki/companies/               # One page per organization
wiki/topics/                  # Topic hub pages
wiki/timeline/                # Annual and quarterly summaries
wiki/documents/               # Source-derived document pages (add subfolders as needed)
wiki/meetings/                # Meeting pages (add subfolders as needed)
generated/                    # LLM-generated output documents
generated/summaries/          # Ad-hoc generated summaries
.qmd/                         # qmd search index (SQLite, syncs with vault)
.claude/skills/ingest/        # Ingest skill
.claude/skills/query/         # Query skill
.claude/skills/lint/          # Lint skill
.claude/skills/create/        # Create/generate skill
```

Customize the subfolders under `wiki/documents/` and `wiki/meetings/` to match your domain. For example, a research wiki might have `wiki/documents/papers/`, `wiki/documents/articles/`, etc.

---

## CLAUDE.md Template

Create this as `CLAUDE.md` in the vault root:

```markdown
# {VAULT_NAME} Wiki — Schema & Operating Instructions

This is an LLM-maintained wiki about {DOMAIN}. You are the wiki's author.
The user curates sources and asks questions. You write, update, and maintain all wiki content.

{DESCRIPTION}

## Vault Layout

| Path | Purpose |
|------|---------|
| `raw/` | Incoming source documents. Drop files here for processing. |
| `raw/ingested/` | Sources that have been processed. Moved here after ingest. |
| `wiki/` | All wiki knowledge pages. |
| `wiki/people/` | One page per person. |
| `wiki/companies/` | One page per organization. |
| `wiki/topics/` | Topic hub pages. |
| `wiki/timeline/` | Annual and quarterly summaries. |
| `wiki/documents/` | Pages derived from specific source documents. |
| `wiki/meetings/` | Pages derived from meetings. |
| `generated/` | LLM-generated output documents. |
| `index.md` | Master index of all wiki pages. Keep current. |
| `log.md` | Append-only session activity log. |
| `.qmd/` | qmd search index. |

## Search: qmd

Use qmd for all wiki search operations. qmd provides hybrid BM25 + vector + LLM-reranked search over the wiki.

**Important**: All qmd commands require the `INDEX_PATH` environment variable:
\`\`\`bash
INDEX_PATH={VAULT_PATH}/.qmd/index.sqlite qmd <command>
\`\`\`

**CLI usage:**
- `qmd search "keywords" -n 10 --files` — Fast keyword search (BM25). **Most reliable.**
- `qmd vsearch "natural language question" -n 10 --files` — Vector semantic search
- `qmd query "search terms" -n 10 --files` — Hybrid search with LLM reranking (requires reranker model)
- `qmd get "wiki/path/to/file.md"` — Retrieve a specific document
- `qmd update` — Re-index after wiki changes
- `qmd embed` — Regenerate vector embeddings after wiki changes

**Output flags:**
- `--files` — Return only file paths (recommended for skill use; read files separately)
- `--json` — Return structured JSON with scores and snippets

**After any wiki changes** (ingest, edit, lint fix), always run:
\`\`\`bash
INDEX_PATH={VAULT_PATH}/.qmd/index.sqlite qmd update && INDEX_PATH={VAULT_PATH}/.qmd/index.sqlite qmd embed
\`\`\`

**Reranker model**: A 4B reranker is configured via `QMD_RERANK_MODEL` env var in `~/.zshrc` (Qwen3-Reranker-4B-Q4_K_M, ~2.5GB at `~/.cache/qmd/models/`). This requires a local patch to qmd v2.1.0 — see the "qmd Setup > Local Patch" section at the end of this template.

## Page Conventions

### File Naming
- Lowercase kebab-case, `.md` extension
- People: `firstname-lastname.md`
- Companies: `company-name.md`
- Documents: `YYYY-MM-DD-descriptive-slug.md`
- Meetings: `YYYY-MM-DD-type-topic.md`
- Timeline: `YYYY.md` or `YYYY-QN.md`
- Topics: singular noun

### Frontmatter (YAML)

Every wiki page MUST have YAML frontmatter with at minimum: `type`, `last-updated`, `tags`.

**People:**
\`\`\`yaml
---
type: person
name: "Full Name"
role: (domain-specific roles)
status: active | departed | inactive
first-seen: YYYY-MM-DD
last-updated: YYYY-MM-DD
tags: [person]
aliases: []
---
\`\`\`

**Companies:**
\`\`\`yaml
---
type: company
name: "Company Name"
relationship: (domain-specific relationships)
status: active | inactive
first-seen: YYYY-MM-DD
last-updated: YYYY-MM-DD
tags: [company]
aliases: []
---
\`\`\`

**Documents:**
\`\`\`yaml
---
type: document
doc-type: (domain-specific document types)
title: "Document Title"
date: YYYY-MM-DD
source-file: "original-filename.ext"
last-updated: YYYY-MM-DD
tags: [document]
---
\`\`\`

**Topics:**
\`\`\`yaml
---
type: topic
name: "Topic Name"
last-updated: YYYY-MM-DD
tags: [topic]
---
\`\`\`

**Timeline:**
\`\`\`yaml
---
type: timeline
period: "YYYY" | "YYYY-QN"
last-updated: YYYY-MM-DD
tags: [timeline]
---
\`\`\`

### Linking Rules
1. Always use Obsidian wikilinks: `[[page-name]]` or `[[page-name|Display Text]]`.
2. Link liberally: every mention of a known entity should be a link.
3. Bidirectional: when page A references page B, update page B too if material.
4. Add aliases in frontmatter for common names/abbreviations.

### Writing Style
- Factual and precise. State what sources say, do not speculate.
- Attribute claims to sources with links.
- Use dates. Anchor facts to time periods.
- Preserve numbers exactly.
- Flag uncertainty: `[Note: Source unclear on...]`
- Flag contradictions: note both versions with dates and sources.
- Dense, not verbose. This is a reference.

## Ingest Workflow

1. Read the source completely.
2. Classify: document type, date, author.
3. Extract: people, companies, key facts, themes.
4. Create/update entity pages in `wiki/people/` and `wiki/companies/`.
5. Create a document/meeting page in the appropriate subfolder.
6. Update topic hub pages in `wiki/topics/`.
7. Update timeline pages in `wiki/timeline/`.
8. Update `index.md`.
9. Append to `log.md`.
10. Move source to `raw/ingested/`.
11. Re-index: `INDEX_PATH=... qmd update && qmd embed`.

## Log Format

\`\`\`markdown
## YYYY-MM-DD HH:MM — [Action Type]

**Source**: filename.ext
**Pages created**: [[page-1]], [[page-2]]
**Pages updated**: [[page-3]], [[page-4]]
**Summary**: One-paragraph description.
\`\`\`
```

---

## Skill Definitions

### `/ingest` — `.claude/skills/ingest/SKILL.md`

```yaml
---
name: ingest
description: Process new source documents from raw/ into the wiki. Use when the user drops files in raw/ and wants them processed.
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, Agent
---
```

```markdown
# Ingest Raw Sources

Process all unprocessed files in `raw/` into the wiki following the schema in `CLAUDE.md`.

## Pre-flight
1. Read `CLAUDE.md` for schema and conventions.
2. Read `index.md` for current wiki state.
3. Read the last 10 entries of `log.md`.
4. List files in `raw/` (excluding `ingested/` and `.DS_Store`).
5. If `$ARGUMENTS` provided, filter to matching files.
6. If no files found, report and stop.
7. Sort by date (oldest first).

## For each source file:

### Reading the source
**Non-PDF files:** Read completely.

**PDFs:** Check page count first:
\`\`\`bash
/opt/homebrew/bin/qpdf --show-npages "raw/filename.pdf"
\`\`\`
- **Small (1-20 pages):** Read in one call with `pages: "1-20"`.
- **Medium (21-100 pages):** Read in 20-page chunks sequentially.
- **Large (100+ pages):** Use semantic chunking pipeline if available (see `.claude/scripts/chunk_pdf.py`). Process chunks via parallel sub-agents.

### Processing
1. Classify type and date.
2. Extract people, companies, metrics, decisions, themes.
3. Create/update entity pages in `wiki/people/` and `wiki/companies/`.
4. Create document/meeting page in appropriate subfolder.
5. Update topic hub pages in `wiki/topics/`.
6. Update timeline pages in `wiki/timeline/`.
7. Update `index.md` with new pages.
8. Append to `log.md`.
9. Move source: `mv "raw/filename" "raw/ingested/filename"`.

## After all files:
Re-index qmd:
\`\`\`bash
INDEX_PATH={VAULT_PATH}/.qmd/index.sqlite qmd update && INDEX_PATH={VAULT_PATH}/.qmd/index.sqlite qmd embed
\`\`\`

Report summary of what was ingested.
```

### `/query` — `.claude/skills/query/SKILL.md`

```yaml
---
name: query
description: Search the wiki and synthesize an answer. Use when the user asks a question about wiki content.
allowed-tools: Read, Glob, Grep, Bash
---
```

```markdown
# Query the Wiki

Answer the user's question by searching and synthesizing from wiki content.

## Process

1. Read `CLAUDE.md` for schema context (if not already loaded this session).
2. Parse the user's question from `$ARGUMENTS`.

### Step 1: Search with qmd

**Primary — BM25 keyword search** (most reliable):
\`\`\`bash
INDEX_PATH={VAULT_PATH}/.qmd/index.sqlite qmd search "keywords from question" -n 10 --files
\`\`\`

**Secondary — run a second BM25 search with alternate keywords** to broaden recall:
\`\`\`bash
INDEX_PATH={VAULT_PATH}/.qmd/index.sqlite qmd search "synonyms or related terms" -n 10 --files
\`\`\`

**Tertiary — hybrid search with LLM reranking** (if reranker model configured):
\`\`\`bash
INDEX_PATH={VAULT_PATH}/.qmd/index.sqlite qmd query "$ARGUMENTS" -n 10 --files
\`\`\`

Combine results, deduplicate by file path, read top pages. BM25 results weighted highest when there's disagreement.

### Step 2: Read Relevant Pages
- Read the top-ranked pages (up to 10).
- Also read relevant topic hub and timeline pages.
- Follow wikilinks for additional detail.

### Step 3: Synthesize Answer

## Answer Format
- **Direct answer first**, then supporting detail.
- **Cite sources**: "Per [[source-page]], ..."
- **Note gaps** and suggest what sources might fill them.
- Offer to file valuable answers as wiki pages.
```

### `/lint` — `.claude/skills/lint/SKILL.md`

```yaml
---
name: lint
description: Health-check the wiki for broken links, missing frontmatter, orphan pages, and structural issues.
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---
```

```markdown
# Wiki Lint

## Checks
1. **Frontmatter**: verify all wiki pages have required YAML fields.
2. **Broken links**: verify all `[[...]]` targets exist.
3. **Orphan pages**: find pages with no incoming links.
4. **Index completeness**: verify all pages are in `index.md`.
5. **Stale content**: pages with `last-updated` > 6 months old.
6. **Stub pages**: pages with < 100 chars of content.

## Output
Structured report with checklists per category.

## Auto-fix
If `$ARGUMENTS` contains "fix": add missing index entries, add placeholder frontmatter, log fixes, re-index qmd.
```

### `/create` — `.claude/skills/create/SKILL.md`

```yaml
---
name: create
description: Generate a document by synthesizing from wiki content. Use when the user wants to create a new document from existing knowledge.
allowed-tools: Read, Write, Glob, Grep, Bash
disable-model-invocation: true
---
```

```markdown
# Create Document from Wiki

`/create <document-type> [period]`

1. Parse arguments for document type and period.
2. Search wiki with qmd for relevant content.
3. Read relevant timeline, topic, document, and meeting pages.
4. Synthesize into the requested format.
5. Write to `generated/<document-type>/YYYY-MM-DD-draft.md`.
6. Log to `log.md`.

Cite wiki sources. Flag gaps with `[DATA NEEDED: ...]`. Use exact numbers.
```

---

## qmd Setup

qmd provides hybrid BM25 + vector + LLM-reranked search, all on-device.

### Install
```bash
curl -fsSL https://bun.sh/install | bash    # bun runtime (required by qmd)
npm install -g @tobilu/qmd                    # qmd itself
```

### Configure
```bash
cd {VAULT_PATH}
mkdir -p .qmd
INDEX_PATH={VAULT_PATH}/.qmd/index.sqlite qmd collection add wiki/ --name wiki
INDEX_PATH={VAULT_PATH}/.qmd/index.sqlite qmd update
INDEX_PATH={VAULT_PATH}/.qmd/index.sqlite qmd embed
```

### Reranker Model (optional, improves hybrid search)

For better `qmd query` results, configure a 4B reranker model:
```bash
# Download model (~2.5GB)
curl -L -o ~/.cache/qmd/models/hf_voodisss_qwen3-reranker-4b-q4_k_m.gguf \
  https://huggingface.co/Voodisss/Qwen3-Reranker-4B-GGUF-llama_cpp/resolve/main/Qwen3-Reranker-4B-Q4_K_M.gguf

# Set env var (add to ~/.zshrc)
export QMD_RERANK_MODEL=~/.cache/qmd/models/hf_voodisss_qwen3-reranker-4b-q4_k_m.gguf
```

Note: BM25 search (`qmd search`) is the most reliable mode. Hybrid reranking quality depends on the model and qmd version.

### Local Patch (required for qmd v2.1.0)

qmd v2.1.0 has a bug where `embed`, `pull`, and `status` commands ignore `QMD_RERANK_MODEL` / `QMD_EMBED_MODEL` env vars and always use hardcoded defaults (see [tobi/qmd#571](https://github.com/tobi/qmd/pull/571)). A local patch is required on each device until the fix is merged upstream.

**Files to patch** (relative to qmd install, e.g. `~/.nvm/versions/node/v22.17.0/lib/node_modules/@tobilu/qmd/`):

1. **`src/llm.ts`** — Add getters after the `resolveModel` method in the `LlamaCpp` class:
   ```typescript
   get embedModelName(): string {
     return this.embedModelUri;
   }
   get generateModelName(): string {
     return this.generateModelUri;
   }
   get rerankModelName(): string {
     return this.rerankModelUri;
   }
   ```

2. **`src/qmd.ts`** — Update the import from `"./llm.js"` to add `getDefaultLlamaCpp` and remove `DEFAULT_GENERATE_MODEL_URI`, `DEFAULT_RERANK_MODEL_URI`. Then change:
   - `embed` command: replace `DEFAULT_EMBED_MODEL` with `getDefaultLlamaCpp().embedModelName`
   - `pull` command: replace the three `DEFAULT_*_MODEL_URI` constants with `getDefaultLlamaCpp().embedModelName` / `.generateModelName` / `.rerankModelName`

This patch is no longer needed once [tobi/qmd#571](https://github.com/tobi/qmd/pull/571) is merged and published to a new version.

### MCP Server

Add to `.claude/settings.local.json`:
```json
{
  "mcpServers": {
    "qmd": {
      "command": "qmd",
      "args": ["mcp"],
      "cwd": "{VAULT_PATH}",
      "env": {
        "INDEX_PATH": "{VAULT_PATH}/.qmd/index.sqlite"
      }
    }
  }
}
```

---

## Cross-Device Setup

The vault syncs via any cloud file sync service (iCloud, Dropbox, Google Drive, Box, OneDrive, etc.). The qmd SQLite database lives inside the vault at `.qmd/index.sqlite` so it syncs with the rest of the vault.

**Per-device one-time setup** (after vault syncs to the new device):
1. Install bun: `curl -fsSL https://bun.sh/install | bash`
2. Install qmd: `npm install -g @tobilu/qmd`
3. Apply the local patch (see "Local Patch" section above) — required for qmd v2.1.0
4. Download the 4B reranker model and add `QMD_RERANK_MODEL` to `~/.zshrc` (see "Reranker Model" section above)
5. Register collection: `INDEX_PATH={VAULT_PATH}/.qmd/index.sqlite qmd collection add wiki/ --name wiki`

The database and embeddings are already synced — step 5 just registers the collection config locally (`~/.config/qmd/`). The model and patch are device-local (not synced).

**Session continuity**: `CLAUDE.md` + `index.md` + `log.md` give any new Claude session full context. No device-specific state needed.

**SQLite + cloud sync caveat**: most cloud sync services are not designed for concurrent SQLite writes. Only run qmd from one device at a time. If the database becomes corrupted after a sync conflict, rebuild: `INDEX_PATH=... qmd update && qmd embed`.

---

## Getting Started

1. Create the vault directory and open it in Obsidian.
2. Copy this template's directory structure, CLAUDE.md, and skill definitions into the vault.
3. Customize placeholders, topic hubs, and document subfolders for your domain.
4. Install and configure qmd.
5. Drop your first source document into `raw/` and run `/ingest`.
