---
name: ingest
description: Process notes sitting in raw/ — read each one, add frontmatter (domain, tags, type, status), and move it into sources/ or notes/ per CLAUDE.md conventions. Use when the user says things like "process raw", "ingest my notes", "format and file what's in raw", or after they mention dropping new files into raw/.
---

# Ingest

Turn whatever is sitting in `raw/` into properly-filed, frontmattered notes — the
"read, format, move" half of the vault workflow described in [CLAUDE.md](../../../CLAUDE.md).

## Steps

1. **List what's in `raw/`.** If it's empty, say so and stop.
2. **For each file**, read it fully before deciding anything.
3. **Decide `type`:**
   - `source` — a complete reference document, captured material, or a multi-idea write-up that hasn't been broken down yet (→ `status: unprocessed`)
   - `atomic` — already a single, focused idea in the user's own words (→ goes to `notes/` instead of `sources/`)
   - When unsure, default to `source` — it's the safer "not yet processed" state.
4. **Propose frontmatter** the user didn't supply. Read the actual content — don't guess from the filename alone:
   - `domain`: the broad knowledge area (e.g. `customer-analytics`, `programming`, `cooking`). Reuse an existing domain from other notes when the topic overlaps — check `sources/` and `notes/` for precedent before inventing a new one.
   - `tags`: 3-6 specific tags drawn from the actual concepts in the note (not generic ones like "notes" or "ideas")
   - `author`: `self` unless the content is clearly someone else's material being captured
   - `created`: today's date
   - Always tell the user what you proposed and why — they may want to adjust. Don't silently bury this in a log entry only.
5. **Move the file** into `sources/` (type: source) or `notes/` (type: atomic), keeping the filename unless there's a real reason to rename (e.g. it collides, or the name is meaningless).
6. **Log it** — append an entry to today's `log/YYYY-MM-DD.md` (create the file if it doesn't exist) recording: source path → destination path, and the frontmatter assigned. Follow the structure used in `log/2026-06-08.md`.
7. **Hand off to `/connect`** — mention that the newly-filed notes are good candidates for a `/connect` pass to wire them into the graph. Don't do the connecting yourself here; that's a separate concern with its own skill.

## Notes
- If several files being ingested together clearly form a series or cluster (like the segmentation-analysis phases were), flag that to the user and suggest an MOC — but creating it is really `/connect`'s job once the notes are filed.
- This skill is young — if the frontmatter schema in CLAUDE.md changes, update the field list above to match.
