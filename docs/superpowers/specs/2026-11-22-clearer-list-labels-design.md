# Clearer `list` labels — short design

Date: 2026-11-22. Size: small change (one file of code, its tests, two doc lines).

## Intent

`chapter-index list` is the top of a tree the lookup walks: sessions, then chapters, then `show`.
A tree search fails at the top when the labels there are vague (the PageIndex / DecisionRAG point,
see `reviewed-external-sources.md`, 2026-11-01 batch). Today:

- A session's header is only its date and branch: `Session 2026-10-28 (claude/gracious-kare-0df5bc)`.
- A chapter's line is the local model's `ai_line` when it exists (2409 of 2497 chapters), and many are
  vague ("Worked on GitHub branch synchronization"). When `ai_line` exists, the user's own words are
  hidden; `plain_line` (which quotes the prompt) is shown only when there is no `ai_line`.

David chose (2026-11-22) to fix this now, before the recall eval, using labels that are already
written for free, not a paid labelling model.

## Goals

- Each session header carries a headline saying what the session was about.
- Each chapter line carries the user's own words next to the model's summary.
- No extra model calls, no new dependency, no cost per session.

## Non-goals

- Labels for sessions that have neither title below (older, terminal or Codex sessions). They keep
  today's header. A paid model for those gaps is option 3, deferred until gaps are seen to cause misses.
- Grouping sessions by topic, recency ranking, opening 2–3 chapters, `#ID` citations in handoffs
  (ideas b–e of the 2026-11-01 batch).
- The app's chapter markers (`mark_chapter`): only 19 of 577 transcripts have one.
- The `summary` JSON command (the dashboard's read path): unchanged.

## Anti-goals

- Chapter ids must not change. Backfilling labels must not go through `rebuild`, which renumbers.
- `list` must never fail on an index written before this change.

## Where the headlines come from (both already in every transcript that has them)

1. **Handoff title** — the `# Session Handoff — <title>` line of an assistant reply that starts with the
   `<!-- handoff-memory-dir: ... -->` marker. Written by the main model at the end of the session, so it
   describes how the session turned out. 311 handoffs saved to date.
2. **App title** — the desktop app's `{"type": "custom-title", "customTitle": "..."}` transcript line.
   465 of 577 transcripts have one. It is written near the start and can lag a topic change.

Header uses the handoff title if there is one, else the app title, else today's header.
Latest of each wins (a renamed session, a second handoff).

## Approaches considered

1. **Free labels (chosen).** Read the two titles above while recording; put the user's words back on
   chapter lines. Zero cost, labels written by the strongest model in use. About 1 session in 5 has no title.
2. **Paid labelling model.** A cheap API model writes a session headline and chapter labels after each
   session. Uniform coverage, but a cost every session, an API key, a model choice David has parked,
   and a new part that can fail quietly.
3. **1 now, 2 later for the gaps only.** Deferred: revisit only if untitled sessions cause failed lookups.

## Design

- **Storage.** New table `session_labels(session_id TEXT PRIMARY KEY, app_title TEXT, handoff_title TEXT)`,
  added to `SCHEMA` in `hooks/chapters.py`. `CREATE TABLE IF NOT EXISTS` is how the schema is already
  applied, so no migration code is needed. *(My call: a new table rather than new `sessions` columns,
  because the repo has no `ALTER TABLE` pattern and adding one is more code.)*
- **Recording.** In `record()`'s existing per-line loop, a `custom-title` line sets `app_title`, and an
  assistant text block starting with the handoff marker sets `handoff_title`. Written in the same
  transaction as the chapters. The marker and heading patterns copy `handoff-save.py`'s, with a
  keep-in-sync comment (the same pattern `WARN_LINE` already uses).
- **Backfill.** A new lookup-side write command reads each recorded session's transcript from the start,
  looking only for the two titles, and fills `session_labels`. Chapters are not touched, so ids stay.
  Run once after the update. A session whose transcript is gone is skipped and reported.
- **`list` output.**
  - Header: `Session 2026-11-01 · <headline> (<branch>)`, headline capped at 150 characters.
    No headline: header exactly as today.
  - Chapter line with an `ai_line`: `"<prompt, first 80 characters>" — <ai_line>`.
    Without one: `plain_line`, as today.
  - An index with no `session_labels` table yet (read-only lookups before the first recording after the
    update) prints today's headers.
- **Docs.** README's `list` size note and the skill's ladder row 2 mention the headline.

## Cost and risk

- `list` output grows: about 80 more characters on each chapter line that has an `ai_line`. At the
  150-chapter cap that is roughly 12k more characters, about 3k more tokens per `list` call.
  *(My call: 80 characters, shorter than `plain_line`'s 100, to limit this.)*
- The recall eval is unaffected: it runs its own branch's copy of `chapters.py` on a snapshot index.
  But its setup 5 results will describe the old labels, not these.

## Left to the builder

Exact command name for the backfill; test names; where in the README the size note goes.
