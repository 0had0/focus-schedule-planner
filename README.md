# Focus Schedule Planner

A portable, user-agnostic and storage-agnostic agent skill (`SKILL.md`) that turns brain dumps and goals into conflict-free time blocks and actionable checklists.

By separating **reusable planning rules** (`SKILL.md`) from **private user preferences**, this repository stays safe to share publicly while letting you host your runtime context anywhere—Nextcloud, Google Drive, Google Docs, Notion, an Obsidian vault, a private Git repo, or a local file.

## Repository Contents

| File | Purpose | Committed |
| --- | --- | --- |
| `SKILL.md` | Core planning workflow, storage-agnostic context resolution, routing rules, and fallback behavior | Yes |
| `context.example.md` | Anonymized template schema for calendars, peak hours, commute buffers, and routines | Yes |
| `.gitignore` | Prevents `context.*` (except `context.example.md`), `*.local.*`, `*.ics`, and `.env` from being committed | Yes |
| `README.md` | Setup and hosting guide across storage providers and AI agents | Yes |

## Quick Start

1. **Get the skill:**

   ```bash
   git clone <your-repo-url>
   cd focus-schedule-planner
   ```

   *(Or copy `SKILL.md` directly into your agent's skills directory or system prompt.)*

2. **Host your private context anywhere you like:**

   Use `context.example.md` as a schema and place your filled-in copy on any host your agent can read—or paste it directly into a session.

   - **Local file:** `cp context.example.md context.md` (gitignored automatically)
   - **Nextcloud / OwnCloud / Google Drive / Google Docs / Notion / Obsidian:** Store your filled-in template there and point your agent to the document link, title, sync path, or MCP/connector tool.

3. **Pair `SKILL.md` with your context source** and ask your agent to plan your day, run a weekly review, organize a brain dump, or reschedule after a disruption.

## Storage-Agnostic Context Hosting

`SKILL.md` never hardcodes a file path or hosting provider. At runtime, the agent resolves your context from whatever source you provide:

| Storage / Host | How to Connect & Use |
| --- | --- |
| **Nextcloud / OwnCloud** | Save as a Nextcloud Note or Markdown file. Read via a Nextcloud/WebDAV MCP server or CLI, a local Nextcloud desktop sync path, or by pasting/attaching the exported note. |
| **Google Drive / Google Docs** | Keep a private Google Doc or Drive Markdown file following the `context.example.md` sections. Point your agent to the doc title, Drive URL, or file ID using a Google Workspace / Drive integration or upload. |
| **Local File / Obsidian / Private Git** | Copy `context.example.md` to a gitignored `context.md` (or store inside your private Obsidian vault or private repo) and attach or `@`-mention its path. |
| **Notion / OneDrive / Dropbox / URL** | Reference the page or synced file through your agent's connector, MCP server, or web/file fetch tool. |
| **No External Storage / Inline** | Paste your context snippet directly into the chat or system context—no files or cloud integrations required. |

> **Note:** If an agent cannot access your chosen host directly (e.g., no Nextcloud WebDAV or Google Docs connector in that environment), it will ask you to attach or paste your context instead of guessing.

## Using with Any AI Agent

### Gemini (Antigravity, Gemini CLI, or Gems)

- **Agent Skills (`Antigravity` / `Gemini CLI`):** Copy or symlink this folder into `~/.gemini/skills/focus-schedule-planner/` (or a workspace `.gemini/skills/`). Point the prompt to your context wherever it lives—e.g., a Google Doc via Workspace/Drive tools, a Nextcloud synced/WebDAV path, or a local `@context.md`.
- **Gemini Gems / Web:** Add `SKILL.md` to Gem instructions or knowledge. Reference a private Google Doc directly or upload/paste your context from Nextcloud or local storage.

### Claude (Claude Code, Claude Desktop, or Projects)

- **Claude Code:** Place the folder in `~/.claude/skills/focus-schedule-planner/` (or `.claude/skills/`) and point Claude to a local `context.md`, a Nextcloud/WebDAV sync path, or an MCP-connected Google Doc or Notion page.
- **Claude Desktop / Claude.ai Projects:** Add `SKILL.md` to Project instructions/files. Connect a Google Drive, Nextcloud, or filesystem MCP server to pull runtime context dynamically, or upload your context document to a private Project.

### ChatGPT (Projects or Custom GPTs)

- **ChatGPT Projects:** Add `SKILL.md` to Project instructions, then attach your context file or connect Google Drive / OneDrive / Notion so ChatGPT reads your latest preferences at runtime.
- **Custom GPT:** Keep `SKILL.md` as the GPT's core instructions (with zero personal data) and supply your context via file upload, connected cloud doc, or session prompt.

### Local LLMs (Ollama, LM Studio, Open WebUI, llama.cpp)

- Load `SKILL.md` as the **System Prompt** (or a workspace knowledge file).
- Provide your context from a Nextcloud WebDAV mount, local sync directory, file upload, or pasted snippet.
- When no calendar or task tools are connected, the **Tool-Agnostic Fallback** in `SKILL.md` automatically outputs:
  - A clean Markdown schedule table (`Day`, `Time`, `Block`, `Goal`, `Buffer/Notes`)
  - A Markdown checklist (`- [ ] ...`) for tasks under 30 minutes
  - An importable `.ics` file or JSON payload when requested

## Example Prompts

- **Using Google Docs / Drive:** *"Read my `Focus Schedule Context` Google Doc, check all calendars for next week, and populate focus blocks on my planner calendar."*
- **Using Nextcloud:** *"Fetch my context from Nextcloud (`/Notes/schedule-context.md`) and run today's check-in with commute buffers."*
- **Using a Local File:** *"Using `@context.md`, break down this brain dump, route tasks, and schedule deep-work blocks."*
- **Disruption Recovery:** *"My afternoon meeting ran 45 minutes over. Use my context to reschedule remaining planner blocks without breaking my evening cutoff."*
