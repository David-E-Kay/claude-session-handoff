# Clearer `list` Labels Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `chapter-index list` heads each session with its handoff title or app title, and shows the user's own words beside each chapter's model summary.

**Architecture:** `record()` already reads every new transcript line; it also picks out two title records and upserts them into a new `session_labels` table. `cmd_list()` joins that table for headers and adds the prompt to chapter lines. A one-off `backfill-labels` command fills titles for sessions recorded before the change without touching chapters.

**Tech Stack:** Python 3.8+ stdlib, SQLite. All code in `hooks/chapters.py`; tests in `hooks/test_chapters.py`.

**Spec:** `docs/superpowers/specs/2026-11-22-clearer-list-labels-design.md`

## Global Constraints

- Stdlib only. Python 3.8 compatible (the Mac stand-in runs 3.8): no `match`, no `X | Y` types, no new type hints (the file has none).
- Chapter ids never change. Nothing in this plan calls `rebuild` or deletes chapters.
- `list` never fails on an index written before this change (no `session_labels` table).
- Headline precedence: handoff title, else app title, else today's header. Latest of each wins.
- Headline capped at 150 characters (`HEADLINE_CAP = 150`); prompt on chapter lines capped at 80 (`PROMPT_CAP = 80`), both via the existing `one_line(s, cap)`.
- Header format with a headline: `Session <YYYY-MM-DD> · <headline> (<branch>[, <project>])`. Without one: exactly today's `Session <YYYY-MM-DD> (<branch>[, <project>])`.
- Chapter line with an `ai_line`: `"<prompt ≤80>" — <ai_line>`. Without: `plain_line` unchanged.
- `summary` (dashboard JSON) output unchanged.
- **Gate 2:** no commits until David confirms. Each task ends with tests green, not a commit; one commit at the end.

## Existing patterns this follows

- Naming: `cmd_<verb>` for commands (`hooks/chapters.py:349` `cmd_list`), module-level `UPPER` constants and compiled regexes (`chapters.py:21-27`).
- Schema: `CREATE TABLE IF NOT EXISTS` in `SCHEMA`, applied by `connect()` on every write (`chapters.py:160-169`, `187-191`). No `ALTER TABLE` anywhere.
- Copied regex with keep-in-sync comment: `WARN_LINE` (`chapters.py:26-27`).
- Write commands skip the warning line: `import`/`rebuild` branch in `main()` (`chapters.py:669-671`).
- Transcript-gone reporting: `cmd_rebuild` "Left untouched (transcript gone): ..." (`chapters.py:521-522`).
- Tests: flat `assert`s in sections headed `# --- <name> ---`; subprocess calls via `run(...)` with `CHAPTER_INDEX_DB` in `env`; in-process calls swap `chapters.DB_PATH`/`LOG_PATH` in `try/finally` (`test_chapters.py:122-131`, `341-365`). Whole file ends `print("ok")`.

## Review Focus

1. A reply that mentions `<!-- handoff-memory-dir: ... -->` mid-text (e.g. explaining the skill) is not a handoff. Only a text block that *starts* with the marker counts, as in `handoff-save.py`. Test in Task 1.
2. A handoff reply with no `# Session Handoff — ...` heading gives no title (not "untitled"). Test in Task 1.
3. `customTitle` empty, whitespace or not a string is ignored, and does not erase an earlier title. Test in Task 1.
4. A title with newlines or 300 characters prints as one line ≤150. Test in Task 2.
5. A subagent (`isSidechain`) reply that starts with the marker is ignored. Test in Task 1.

---

### Task 1: Record session titles

**Files:**
- Modify: `hooks/chapters.py` (constants near line 27, `SCHEMA` at 160-169, `record()` loop at 284-294)
- Test: `hooks/test_chapters.py` (new section before `print("ok")`)

**Interfaces:**
- Produces: `HANDOFF_MARKER`, `HANDOFF_TITLE` (compiled regexes); table `session_labels(session_id TEXT PRIMARY KEY, app_title TEXT, handoff_title TEXT)`; `label_of(entry) -> ("app_title", str) | ("handoff_title", str) | None`; `save_labels(con, session_id, labels)` where `labels` is a dict with either or both keys.

- [ ] **Step 1: Write the failing tests** (new section `# --- Clearer list labels: recording titles ---`)

```python
L2 = chapters.label_of
HO = "<!-- handoff-memory-dir: C:/m -->\n# Session Handoff — Fixed the alarm link\n\n## Where it started\n..."
assert L2({"type": "custom-title", "customTitle": "Baxus links", "sessionId": "x"}) == ("app_title", "Baxus links")
assert L2({"type": "custom-title", "customTitle": "  "}) is None
assert L2({"type": "custom-title", "customTitle": None}) is None
assert L2(asst(text(HO))) == ("handoff_title", "Fixed the alarm link")
assert L2(asst(text("Here is how it works: <!-- handoff-memory-dir: x -->\n# Session Handoff — no"))) is None, "marker mid-text"
assert L2(asst(text("<!-- handoff-memory-dir: C:/m -->\nno heading here"))) is None
assert L2({**asst(text(HO)), "isSidechain": True}) is None
assert L2(user("fix it")) is None

with tempfile.TemporaryDirectory() as tmp:
    tmp = Path(tmp)
    env = {**os.environ, "CHAPTER_INDEX_DB": str(tmp / "idx.db")}
    tr = tmp / "t1.jsonl"
    pay = {"session_id": "t1", "transcript_path": str(tr), "cwd": CWD}
    write_lines(tr, [{"type": "custom-title", "customTitle": "First name"}, user("ask"), asst(text("Done."))])
    run("record", payload=pay, env=env)
    db = sqlite3.connect(tmp / "idx.db")
    lab = lambda: db.execute("SELECT app_title, handoff_title FROM session_labels WHERE session_id='t1'").fetchone()
    assert lab() == ("First name", None), lab()
    write_lines(tr, [{"type": "custom-title", "customTitle": "Renamed"}, {"type": "custom-title", "customTitle": ""}], "a")
    run("record", payload=pay, env=env)
    assert lab() == ("Renamed", None), "latest wins; a blank title erases nothing"
    write_lines(tr, [user("/session-handoff"), asst(text(HO))], "a")
    run("record", payload=pay, env=env)
    assert lab() == ("Renamed", "Fixed the alarm link"), lab()
    ids = [r[0] for r in db.execute("SELECT id FROM chapters ORDER BY id")]
    assert ids == [1, 2], "titles never add or renumber chapters"
    db.close()
```

- [ ] **Step 2: Run to verify it fails**

Run: `python hooks/test_chapters.py`
Expected: `AttributeError: module 'chapters' has no attribute 'label_of'`

- [ ] **Step 3: Implement**
  - Constants, after `WARN_LINE`, with the comment `# Copied from handoff-save.py; keep the two in sync.`:
    `HANDOFF_MARKER = re.compile(r"\A\s*<!--\s*handoff-memory-dir:\s*(.+?)\s*-->\s*\n")` and
    `HANDOFF_TITLE = re.compile(r"^# Session Handoff\s*[—-]\s*(.+)$", re.M)`.
  - `SCHEMA`: add `CREATE TABLE IF NOT EXISTS session_labels(session_id TEXT PRIMARY KEY, app_title TEXT, handoff_title TEXT);`
  - `label_of(entry)`: `custom-title` with a non-blank string `customTitle` → stripped title. Non-sidechain `assistant` entry: for each text block, if `HANDOFF_MARKER.match(text)` and `HANDOFF_TITLE.search` on the rest finds a heading → stripped title (last such block wins). Else `None`.
  - `save_labels(con, session_id, labels)`: one upsert; a key absent from `labels` keeps its stored value (`COALESCE(excluded.x, x)`).
  - `record()`: inside the existing per-entry `try`, collect `label_of(e)` results into a dict (later overwrite earlier); after the loop and before the `sessions` upsert, call `save_labels` if the dict is non-empty. Same transaction.

- [ ] **Step 4: Run to verify it passes**

Run: `python hooks/test_chapters.py`
Expected: `ok`

---

### Task 2: `list` shows headlines and the user's words

**Files:**
- Modify: `hooks/chapters.py` (`cmd_list` at 349-373; constants)
- Modify: `hooks/test_chapters.py` (existing line 264 assertion still holds: that chapter has no `ai_line`; new section)

**Interfaces:**
- Consumes: `session_labels` table and `save_labels` from Task 1.
- Produces: `HEADLINE_CAP = 150`, `PROMPT_CAP = 80`; `cmd_list(all_projects, limit, before)` signature unchanged.

- [ ] **Step 1: Write the failing tests** (new section `# --- Clearer list labels: list output ---`)

```python
with tempfile.TemporaryDirectory() as tmp:
    tmp = Path(tmp)
    env = {**os.environ, "CHAPTER_INDEX_DB": str(tmp / "idx.db")}
    proj = tmp / "proj"
    proj.mkdir()
    for sid, extra in (("a", [{"type": "custom-title", "customTitle": "App name\nwith newline " + "w" * 300}]),
                       ("b", [{"type": "custom-title", "customTitle": "App name B"},
                              asst(text("<!-- handoff-memory-dir: C:/m -->\n# Session Handoff — Handoff B\n"))]),
                       ("c", [])):
        tr = tmp / f"{sid}.jsonl"
        write_lines(tr, [{**user(f"ask {sid} " + "p" * 100), "cwd": str(proj)}, asst(text("Done.")), *extra])
        run("record", payload={"session_id": sid, "transcript_path": str(tr), "cwd": str(proj)}, env=env)
    db = sqlite3.connect(tmp / "idx.db")
    with db:
        db.execute("UPDATE chapters SET ai_line='Did the thing' WHERE session_id='b'")
    out = run("list", env=env, cwd=str(proj)).stdout
    head_a = next(l for l in out.splitlines() if "App name with newline" in l)
    assert head_a.startswith("Session 2026-09-26 · App name with newline w") and head_a.endswith("… (feat)"), head_a
    assert len(head_a) <= len("Session 2026-09-26 ·  (feat)") + 150, len(head_a)
    assert "Session 2026-09-26 · Handoff B (feat)" in out and "App name B" not in out, "handoff beats app title"
    assert "Session 2026-09-26 (feat)" in out, "no title: today's header"
    assert f'"ask b {"p" * 73}…" — Did the thing' in out, "prompt (80) beside ai_line"
    assert f'"ask c {"p" * 93}…" — Done' in out, "no ai_line: plain_line unchanged"
    with db:
        db.execute("DROP TABLE session_labels")  # an index written before this change
    db.close()
    r = run("list", env=env, cwd=str(proj))
    assert "Lookup failed" not in r.stdout and r.stdout.count("Session 2026-09-26 (feat)") == 3, r.stdout
```

- [ ] **Step 2: Run to verify it fails**

Run: `python hooks/test_chapters.py`
Expected: `StopIteration` at `head_a` (no header carries a title yet).

- [ ] **Step 3: Implement in `cmd_list`**
  - Add `prompt` to the chapter `SELECT`.
  - While the connection is open: if `SELECT 1 FROM sqlite_master WHERE type='table' AND name='session_labels'` finds it, load `session_id → handoff_title or app_title` for the session ids in `rows` (treat empty strings as missing). Else an empty dict.
  - Header: with a headline, `f"Session {date} · {one_line(headline, HEADLINE_CAP)} ({branch}{where})"`; without, today's string.
  - Chapter line: `ai_line` present → `f'"{one_line(prompt, PROMPT_CAP)}" — {ai_line}'`; else `plain_line`.

- [ ] **Step 4: Run to verify it passes**

Run: `python hooks/test_chapters.py`
Expected: `ok`

---

### Task 3: Backfill titles for already-recorded sessions, and docs

**Files:**
- Modify: `hooks/chapters.py` (new `cmd_backfill_labels` after `cmd_rebuild`; `main()` subparser + write-command branch)
- Modify: `README.md` (line ~145 `list` size row; line ~151 summary paragraph; a sentence on `backfill-labels` for existing users)
- Modify: `skills/session-handoff/SKILL.md:81` (ladder row 2)
- Test: `hooks/test_chapters.py`

**Interfaces:**
- Consumes: `label_of`, `save_labels` (Task 1).
- Produces: `cmd_backfill_labels() -> str`; CLI `chapters.py backfill-labels` (no arguments, no warning line).

- [ ] **Step 1: Write the failing tests** (new section `# --- Clearer list labels: backfill ---`)

```python
with tempfile.TemporaryDirectory() as tmp:
    tmp = Path(tmp)
    env = {**os.environ, "CHAPTER_INDEX_DB": str(tmp / "idx.db")}
    assert run("backfill-labels", env=env).stdout.strip() == "No chapters recorded yet."
    for sid in ("k1", "k2", "k3"):
        write_lines(tmp / f"{sid}.jsonl", [user(f"ask {sid}"), asst(text("Done."))])
        run("record", payload={"session_id": sid, "transcript_path": str(tmp / f"{sid}.jsonl"), "cwd": CWD}, env=env)
    db = sqlite3.connect(tmp / "idx.db")
    with db:  # as if recorded before this change: no titles stored
        db.execute("DELETE FROM session_labels")
    before = db.execute("SELECT id, session_id, revision FROM chapters ORDER BY id").fetchall()
    write_lines(tmp / "k1.jsonl", [{"type": "custom-title", "customTitle": "Old one"}], "a")
    (tmp / "k3.jsonl").unlink()
    r = run("backfill-labels", env=env)
    assert r.returncode == 0, r
    assert r.stdout.strip() == "Labelled 1 of 3 sessions.\nSkipped (transcript gone): k3", r.stdout
    assert db.execute("SELECT app_title FROM session_labels WHERE session_id='k1'").fetchone() == ("Old one",)
    assert db.execute("SELECT id, session_id, revision FROM chapters ORDER BY id").fetchall() == before, "chapters untouched"
    db.close()
```

- [ ] **Step 2: Run to verify it fails**

Run: `python hooks/test_chapters.py`
Expected: first assertion fails (argparse rejects `backfill-labels`, stdout empty).

- [ ] **Step 3: Implement**
  - `cmd_backfill_labels()`: `NOTHING` if `open_ro()` is `None`. Read `session_id, transcript_path` from `sessions`. For each existing transcript, stream it line by line; JSON-parse only lines containing `"custom-title"` or `handoff-memory-dir` (speed: transcripts run to tens of MB); feed parsed dicts to `label_of`, latest wins. If any label found, `save_labels` through `connect()`. Output `f"Labelled {n} of {total} sessions."`, plus `"Skipped (transcript gone): " + ", ".join(ids)` when any. A per-file exception is reported as `Failed <sid>: <repr>` and the loop continues (as `cmd_rebuild` does).
  - `main()`: `sub.add_parser("backfill-labels")`; include it in the write-command branch that prints without `warning()`.
  - `SKILL.md:81` row 2: "One line per chapter in this project, grouped by session, newest session first; each session is headed by its handoff or app title when it has one." (rest of the row unchanged).
  - README: say each session in `list` is headed by its handoff or app title, and chapter lines keep your words beside the optional summary; add "After updating, run `python hooks/chapters.py backfill-labels` once to title sessions recorded earlier." Re-measure the `list` size row on the real index after Step 4 and update the numbers.

- [ ] **Step 4: Run the full pre-merge checks** (from `CLAUDE.md`)

Run: `python hooks/test_context_warn.py && python hooks/test_handoff_task.py && python hooks/test_chapters.py && python hooks/test_handoff_save.py`
Expected: four lines of `ok`.
Run: `claude plugin validate .`
Expected: only the known missing-`version` and `CLAUDE.md at the plugin root` warnings. (The mod is untouched: no version bump, no mod tests needed.)

- [ ] **Step 5: Prove the tests can fail.** Copy `hooks/chapters.py` to the scratchpad; in turn (a) make `label_of` ignore the `\A` anchor (use `.search`), (b) drop the `sqlite_master` check, (c) route backfill through `record(..., reset=True)`. Each must turn `test_chapters.py` red; restore from the copy after each.

- [ ] **Step 6: Live check (read-only on the real index).** Run `python hooks/chapters.py backfill-labels` against a *copy* of `~/.claude/chapter-index.db` (`CHAPTER_INDEX_DB` pointing at the copy), then `list` from this repo. Show David the before/after for the same sessions.

- [ ] **Step 7: Gate 2.** Ask David to confirm the commit (spec + plan + code + tests + docs, one commit). After merge to `master`: `claude plugin update session-handoff@session-handoff`, then run `backfill-labels` once on the real index.
