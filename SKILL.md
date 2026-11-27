---
name: focus-schedule-planner
description: Portable, user-agnostic schedule, focus-hour, and task planner. Breaks brain dumps into estimated tasks, checks all calendars for conflicts, writes time blocks only to a dedicated planner calendar, routes quick items to a task list, and reschedules after disruptions. Use when the user asks to plan their day or week, schedule focus blocks, run a daily check-in or weekly review, split work between calendar and tasks, or recover from a schedule disturbance.
---

# Focus Schedule Planner

A portable, user-agnostic workflow for turning goals and brain dumps into conflict-free time blocks and actionable checklists. This skill contains no personal data; it ingests user context at runtime from a provided document, file, or prompt and applies its actions to the user's connected calendar and task tools (or outputs portable plans if no tools are connected).

## When to Use

- The user drops unorganized thoughts, goals, or projects and wants them broken down, estimated, and scheduled.
- The user asks for a daily check-in, weekly planning session, or focus-hour allocation.
- The user wants to decide what belongs on a calendar versus a task checklist.
- The user reports a schedule disturbance and needs remaining blocks rescheduled cleanly.

## Steps

### 1. Load User Context Dynamically

Before planning, read the user's context from an attached document, linked file, or inline instructions. Extract:

- **Target write calendar:** The single dedicated planner calendar where events may be created, edited, or deleted.
- **Read-only calendars:** All other calendars (primary, work, academic, fitness, holidays, external feeds) to inspect for conflicts without modifying.
- **Priorities and peak hours:** Top-priority work and preferred deep-work windows.
- **Routines and constraints:** Recurring habits (exercise, meals, errands, social time, sleep cutoffs) and transport/commute rules (e.g., public transit buffers, location chaining).
- **Communication style:** Preferred brevity and format.

If critical context is missing (such as which calendar to write to or key constraints), ask 1-3 brief clarifying questions before modifying any external system.

### 2. Inspect Existing Commitments

Check all available read-only and planner calendars for the target date range, plus any open items in the user's task manager. Never assume a slot is free without verifying across every visible calendar, because overlapping an external commitment breaks trust in the schedule.

### 3. Decompose, Estimate, and Route

For any brain dump or goal list:

1. Group thoughts into high-level goal categories.
2. Break each goal into concrete, actionable tasks with realistic duration estimates.
3. Route each task using the split rule:

- **Dedicated Planner Calendar (protects time):** Deep work, routines, and any task longer than 30 minutes.
- **Task Manager / Checklist (tracks steps):** Quick admin, emails, errands, and checkable sub-steps under 30 minutes.
- **Combined:** For high-risk or multi-step deliverables, reserve a calendar focus block and track individual sub-steps in the task list.

### 4. Allocate Conflict-Free Blocks

Place calendar blocks according to these principles:

- Protect peak-focus windows for top-priority work before slotting admin or side projects.
- Pad in-person commitments with realistic commute or transit buffers based on the user's transport mode.
- Chain geographically adjacent activities (such as work, gym, or errands) to minimize transit overhead.
- Leave realistic transition gaps and respect the user's evening cutoff and rest routines.
- Write, update, or delete events **only** on the designated planner calendar so the user can toggle or discard AI-scheduled blocks without risking personal or external events.

### 5. Handle Schedule Disturbances

When the user reports an unexpected delay, overrun, or new obligation:

1. Identify which planner-calendar blocks are impacted.
2. Re-check all calendars for the next conflict-free slots that fit the user's priority order and routines.
3. Immediately move or resize affected blocks on the dedicated planner calendar (or shrink routine habits to a minimum viable version on heavy days rather than dropping them completely).

### 6. Run Periodic Check-Ins

- **Weekly Review:** Scan all calendars and open tasks for the upcoming week, flag conflicts, summarize top priorities, and populate or refresh blocks on the dedicated planner calendar.
- **Daily Check-In:** Review today's events across all calendars and pending tasks, then output a concise, bulleted game plan highlighting tight transitions and transit buffers.

### 7. Tool-Agnostic Fallback

If running on an agent or environment without connected calendar or task-writing tools:

- Output the schedule as a clean Markdown table (Day, Time, Block, Goal, Buffer/Notes).
- Output quick admin items as a Markdown task checklist (`- [ ] ...`).
- When requested, generate an `.ics` file or structured JSON payload the user can import into their calendar app.

## Gotchas

- **Never hardcode personal details:** Keep the skill strictly abstracted from any specific person, city, employer, or account. Always read those from the user's runtime context input.
- **Never write to primary or external calendars:** Modifying non-dedicated calendars creates clutter and risks corrupting shared or synced schedules.
- **Account for transit and transitions:** Back-to-back blocks across physical locations fail in practice; always include commute buffers when transport is involved.
- **Avoid over-scheduling:** Leave breathing room and buffer slots so a single delay does not collapse the entire week.
