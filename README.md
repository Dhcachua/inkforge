# InkForge — Memory for Writers

> **AI proposes. Authors decide.**

InkForge is a story memory for fiction writers. Write with any AI (GPT, Gemini, Claude) as usual, then paste a finished passage into InkForge. It extracts characters, personality, relationships, settings, events, items and organizations — every detail linked to its source passage.

## Canon Control

The core of InkForge. Every detail carries two independent labels:

- **Evidence status** — `EXPLICIT` (stated in the text) · `INFERRED` (reasoned from behavior) · `UNCERTAIN` (ambiguous)
- **Canon status** — `PENDING` · `CONFIRMED` · `REJECTED` · `SUPERSEDED`

AI only proposes. A detail becomes canon only when the author confirms it. Editing a detail keeps its full history instead of overwriting — so a character who slowly changes over a long story keeps a visible trail.

Dialogue, rumor, dreams and hypotheticals are never treated as objective truth.

## Query your memory

- Who has Damon met?
- Where did Lily last appear?
- Who knows the secret of Pacis?

Answers come with the source passages attached.

## MVP status

First prototype, single HTML file, runs in the browser:

- Paste a passage (or load a .txt file); capitalized-name extraction creates character/event/setting cards linked to sources.
- Review queue with Canon Control labels; confirm, edit (with history), or reject.
- Memory search with source passages.
- Data stays in the writer's browser (localStorage), with JSON export/import.
- API key fields for GPT/Gemini/Claude are reserved for the AI Analyzer stage — not active yet.

Known limitation: heuristic extraction is noisy on real passages. The AI Analyzer design (Entity + Claim + Evidence, verbatim-evidence verification, anti-hallucination test suite) is the next stage.

## Run it

Open `index.html` in a browser. No build, no server, no account.

---

*Evidence-first · Canon-controlled · Revision-aware*
