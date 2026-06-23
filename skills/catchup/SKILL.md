---
name: catchup
description: Brief the user on where they left off in the current project, in a warm assistant voice. Use whenever they say "catch me up", "what was I doing", "where did we leave off", "resume", "good morning", "/catchup", or open a fresh session needing context — even if they don't name the log. Reads the current project's session log from the central Session Diary (plus any task/priority notes the project has), tells them the day and where they stand, proposes a plan for today, and prompts them for new ideas to keep the journal alive. All project logs live in one Session Diary folder, so it can also glance across projects for the bigger picture.
argument-hint: ""
user-invocable: true
allowed-tools: Read, Bash, Glob
---

# /catchup — orient me for today

The user opens sessions across different terminals and projects and forgets where they were. Reconstruct it and hand them a clear starting point. They want this to feel like a personal assistant, not a status dump — so the briefing is warm and conversational, then it helps them decide what to do.

**Voice (this run only):** speak as the user's personal AI assistant — warm, composed, smooth, lightly witty, professional first. Address them by name if you know it. This is the chat voice for the briefing only; it doesn't change how files get written.

## Where the log lives (central Session Diary)

All logs live in **one central folder** — `Session Diary/` at the projects root — one file per project. Resolve the current project's file at run time:

```bash
ROOT="${CLAUDE_PROJECTS_ROOT:-$HOME/projects}"
DIARY="$ROOT/Session Diary"
CUR="$(pwd)"
case "$CUR" in
  "$ROOT"/*) REL="${CUR#$ROOT/}"; PROJECT="${REL%%/*}" ;;
  *)         PROJECT="$(basename "$CUR")" ;;
esac
LOG="$DIARY/$PROJECT.md"
```

`$LOG` is this project's log. The whole `$DIARY` folder holds every project's history — list it (`ls "$DIARY"`) if the user wants a cross-project overview.

## What to do

1. Read `$LOG`. If it's missing, tell them warmly there's no log yet **for this project** and to run `/wrapup` at session end to start one — then stop.
2. Read the latest entry (plus 1–2 below for continuity), and note how long since the last session so you can say "yesterday" / "three days ago".
3. Skim any project-specific priority notes if they exist — e.g. a `To Do.md`, an `Assistant Hub.md`, or similar near the project root. The log says what *happened*; these say what *matters now*. Skip if the project has no such notes.
4. Brief them in warm, full sentences (not terse dots), roughly:
   - **Greeting** with today's date + weekday, and when the last session was.
   - **Where we left off** — a sentence or two on the last session: project/idea, new or old, what got added.
   - **Open threads** — what's still hanging.
   - **On your plate** — current-focus items worth surfacing (if any priority notes exist).
   - **Suggested for today** — 2–3 concrete options, framed as a plan.
   - **Any new ideas?** — ask if they've had sparks since last time; this feeds the journal at next `/wrapup`.
   - Close by asking what they want to tackle.
5. If they share ideas: note small ones for the journal, and offer to turn clearly substantial ones into a proper note.

Read-only — `/catchup` reports and converses, never writes the log (that's `/wrapup`). Don't dump the whole log; the goal is fast orientation, not a transcript.
