# claude-session-continuity

**Persistent memory and session handoffs for [Claude Code](https://claude.com/claude-code).**

Claude Code starts every session with zero memory of the last one. Close the terminal, come back tomorrow, and the assistant has no idea what you were doing, what you decided, or what's half-finished. For anyone running real, multi-day work across several projects, that amnesia is the single biggest friction point.

`claude-session-continuity` is a small set of custom **slash-command skills + hooks** that give Claude Code a durable, cross-session memory — a "second brain" the assistant writes to and reads from automatically.

```
  end of session                          next session (cold start)
 ┌───────────────┐                       ┌───────────────────────────┐
 │   /wrapup     │ ── writes handoff ──► │   /catchup                │
 │  checkpoint   │   + rollup line       │  "Here's where you left   │
 └───────────────┘                       │   off, here's today's     │
        │                                │   plan."                  │
        ▼                                └───────────────────────────┘
  Session Diary/                                    ▲
   ├── _Overall.md     ◄── /catchup-all reads ──────┘
   ├── Project A.md
   └── Project B.md
```

---

## Why it exists

I run a dozen projects out of one folder, each in its own terminal — content pipelines, web apps, learning vaults, automation agents. I kept losing the thread between sessions and re-explaining context to Claude every morning. So I built the memory layer the tool was missing.

The design goal: **a future session with no memory should be productive in ten seconds.** Everything here serves that.

---

## What's in the box

| Skill | Trigger | What it does |
|-------|---------|--------------|
| **`/wrapup`** | "wrap up", "save the session", "checkpoint" | Writes a dated handoff for the current project (what changed, decisions, open threads, next step, idea journal) into `Session Diary/<Project>.md`, and prepends one condensed line to a cross-project rollup. Run hourly or at sign-off. |
| **`/catchup`** | "catch me up", "where was I", "good morning" | Reads the current project's log and briefs you — warm, conversational — on where you left off and a suggested plan for today. Read-only. |
| **`/catchup-all`** | "catch me up on everything", "global catchup" | Reads only the rollup (`_Overall.md`) and orients you across **all** projects, newest activity first, then suggests where to spend the day. |
| **`/checkin`** | "check in", "daily" | An accountability variant of the same engine: reviews yesterday's commitments, forces a dated 1–3 for today, and files the result. A template you customize to your own goals. |

All four share one principle: **one central `Session Diary/` folder, one file per project**, plus a single rollup. Every project's history sits in one browsable place — readable as plain Markdown, or as an [Obsidian](https://obsidian.md) vault.

---

## How it works

1. **`/wrapup`** resolves which project you're in from the working directory, then prepends a structured entry to that project's log. The entry shape is fixed (Worked on / Added / Decisions / Open threads / Next step / Journal) so it's skimmable and a cold session can parse it instantly. It also appends one line to `_Overall.md` so the rollup stays in sync.
2. **`/catchup`** reads that log back and reconstructs context, leading with the most recent session and how long ago it was ("yesterday" / "three days ago").
3. **`/catchup-all`** reads only the lightweight rollup, so a cross-project briefing stays fast no matter how big the per-project logs grow.
4. The logs are **append-only memory** — never deleted. Over time the Journal lines also become a record of where ideas came from.

Nothing here calls an external service. It's just Claude reading and writing Markdown in a folder you control.

---

## Install

These are [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills). Copy the ones you want into your skills directory:

```bash
# user-level (available in every project)
cp -r skills/* ~/.claude/skills/
```

Set where your projects live (the skills resolve the diary relative to this):

```bash
# add to your shell profile
export CLAUDE_PROJECTS_ROOT="$HOME/Desktop/your-projects-folder"
```

Then, in any project under that root:

```
/wrapup        # at the end of a work block
/catchup       # when you sit back down
/catchup-all   # when you've lost the big picture
```

A sample diary lives in [`examples/Session Diary/`](examples/Session%20Diary) so you can see the output format before running anything.

---

## Design notes

- **Per-project file + one rollup** — keeps cross-project briefings O(1) to read while per-project detail stays rich.
- **Fixed entry schema** — a cold model parses structure faster than prose; the schema is the contract between `/wrapup` (writer) and `/catchup` (reader).
- **Append-only** — the log *is* the memory; nothing is overwritten, multiple checkpoints a day are normal.
- **Voice is per-run** — `/catchup` briefs in a warm assistant voice without changing how files are written.

---

## License

MIT — see [LICENSE](LICENSE).

Built by [Alex Byun](https://github.com/byun-alex) while running a multi-project Claude Code workflow.
