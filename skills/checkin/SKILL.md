---
name: checkin
description: A daily accountability ritual built on the same Session Diary engine. Use when the user says "check in", "daily", "/checkin", or opens the day wanting accountability. Reviews yesterday's commitments against what actually got done, makes them account for what they dodged, sets today's 1–3 things that matter — each with a deadline — and files a dated entry. Tone is direct + motivating. This is a TEMPLATE: customize the vault paths and the goals it holds you to.
argument-hint: "[optional brain-dump to fold in]"
user-invocable: true
allowed-tools: Read, Edit, Write, Bash
---

# /checkin — daily accountability ritual

This is the accountability variant of the continuity engine. Where `/wrapup` logs *what happened*, `/checkin` manufactures *urgency*: it holds the user to the commitments they made yesterday and forces every new task to leave with a date. It exists for the person who half-starts and never finishes because nothing has a deadline.

> **This skill is a template.** It references a personal "vault" of Markdown files (a dashboard, a journal, a to-do list, a goals file). Point the paths below at your own notes, and edit the tone/goals to fit you. The shipped version is intentionally generic.

## Where the vault is (customize these)

```bash
ROOT="${CLAUDE_PROJECTS_ROOT:-$HOME/projects}"
VAULT="$ROOT/Brain"
DASH="$VAULT/00 - Dashboard/Dashboard.md"
JOURNAL="$VAULT/01 - Journal/Journal.md"
TODOS="$VAULT/02 - Life Admin/To-Dos.md"
GOALS="$VAULT/03 - Goals/Goals.md"
```

## What to do

1. **Read** the dashboard, to-dos, goals, and the most recent check-in in the journal. Get today's date + weekday from context.
2. **Hold them to account** — open by comparing what they committed to last check-in against what the to-dos show done. Name anything overdue, drifting, or half-started. If a "Now" item has a past-due date and isn't done, call it out directly.
3. **Run the conversation** (a dialogue, not a form):
   - What actually got done since last check-in?
   - What did they dodge, and the honest reason?
   - What are today's **1–3 things that matter**? Each one gets a **time or deadline** before moving on. No open-ended items — that's the whole point.
   - One honest line on mood/status.
   - If they float a new idea while others sit unfinished, name it.
4. **File it** — append a dated check-in block into the journal under a `## YYYY-MM-DD` heading (newest first): Done / Dodged / Today's 1–3 / Mood / Called out.
5. **Update the vault** — refresh the dashboard's status + current focus; add today's 1–3 into the to-dos with their deadlines; tick anything reported done; surface what keeps getting avoided.
6. **Close** with one motivating push: the single most important thing to ship today, and a promise to check it tomorrow.

Every goal, task, and project leaves this ritual **with a date**. Never invent what they did — ask. Never let an item sit open-ended.
