# Focus Schedule Planner

A portable, user-agnostic agent skill (`SKILL.md`) that turns brain dumps and goals into conflict-free time blocks and actionable checklists.

By separating **reusable planning rules** (`SKILL.md`) from **private user preferences** (`context.md`), this repository stays safe to share publicly while adapting to any calendar setup, routine, or AI platform.

## Repository Contents

| File | Purpose | Committed |
| --- | --- | --- |
| `SKILL.md` | Core planning workflow, routing rules, buffer logic, and fallback behavior | Yes |
| `context.example.md` | Anonymized template for calendars, peak hours, commute buffers, and routines | Yes |
| `.gitignore` | Prevents `context.md`, `*.local.md`, `*.ics`, and `.env` from being committed | Yes |
| `README.md` | Usage guide across AI agents | Yes |
| `context.md` | Your private runtime context (created locally from `context.example.md`) | No (ignored) |

## Quick Start

1. **Clone the repository:**

   ```bash
   git clone <your-repo-url>
   cd focus-schedule-planner
   ```

2. **Create your private context file:**

   ```bash
   cp context.example.md context.md
   ```

   Fill in `context.md` with your dedicated planner calendar name, read-only calendars, peak focus hours, transit buffers, routines, and preferred communication style.

3. **Pair `SKILL.md` and `context.md` in any AI agent** (see setup options below) and ask it to plan your day, run a weekly review, organize a brain dump, or reschedule after a disruption.

## Using with Any AI Agent

### Gemini (Antigravity, Gemini CLI, or Gems)

- **Agent Skills (`Antigravity` / `Gemini CLI`):** Copy or symlink this folder into your skills directory (e.g., `~/.gemini/skills/focus-schedule-planner/` or a project `.gemini/skills/` directory). Keep `context.md` locally outside public repos and reference `@context.md` in your prompt or session instructions.
- **Gemini Gems / Web:** Upload `SKILL.md` and your local `context.md` as Gem knowledge files, or paste `context.md` into a chat with Google Calendar / Tasks extensions enabled.

### Claude (Claude Code, Claude Desktop, or Projects)

- **Claude Code:** Place the folder in `~/.claude/skills/focus-schedule-planner/` (or `.claude/skills/` in a private workspace) and mention your local `context.md` when starting a planning session.
- **Claude Desktop / Claude.ai Projects:** Add `SKILL.md` and your local `context.md` to a private Claude Project. Connect calendar/task MCP servers if available; otherwise, the skill falls back to Markdown schedules and `.ics` exports.

### ChatGPT (Projects or Custom GPTs)

- **ChatGPT Projects:** Create a private Project, paste or upload `SKILL.md` in Project instructions/files, and upload your local `context.md` as a private reference file.
- **Custom GPT:** Keep `SKILL.md` as the GPT's core instructions (without personal info) and provide `context.md` per session or in private chat context.

### Local LLMs (Ollama, LM Studio, Open WebUI, llama.cpp)

- Load `SKILL.md` as the **System Prompt** (or a workspace knowledge document).
- Attach or paste your local `context.md` at the start of the conversation alongside your brain dump or existing calendar commitments.
- Because local setups often lack live calendar tools, the **Tool-Agnostic Fallback** in `SKILL.md` automatically outputs:
  - A clean Markdown schedule table (`Day`, `Time`, `Block`, `Goal`, `Buffer/Notes`)
  - A Markdown checklist (`- [ ] ...`) for tasks under 30 minutes
  - An importable `.ics` file or JSON payload when requested

## Example Prompts

- **Brain Dump to Schedule:** *"Here is everything on my plate this week: [paste notes]. Break this down, route tasks, and schedule focus blocks using my context."*
- **Weekly Review:** *"Run a weekly review for next Monday–Sunday. Check all my calendars, flag tight transitions, and update my dedicated planner calendar."*
- **Daily Check-In:** *"Run today's check-in and give me a concise game plan with commute buffers."*
- **Disruption Recovery:** *"My afternoon meeting ran 45 minutes over. Reschedule my remaining planner blocks without breaking my evening cutoff."*
