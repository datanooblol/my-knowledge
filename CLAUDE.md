# CLAUDE.md

## What this is
A personal knowledge base ("second brain") written in Markdown and viewed/edited primarily through Obsidian. It's organized as a graph of interlinked notes spanning multiple knowledge domains (e.g. programming, finance, cooking, etc.) — the goal is dense cross-domain linking, not siloed folders per topic.

## Structure
- `raw/` — inbox / staging area. Drop new material here in whatever shape it arrives (self-written `.md`, or a summary distilled from a Claude Code conversation). Nothing here has frontmatter yet — it's "to be processed."
- `sources/` — original/literature notes, and self-authored reference material: book/article captures, course notes, or complete methodology write-ups. Once something from `raw/` has frontmatter and a home, it lands here (or in `notes/` if it's already atomic).
- `notes/` — atomic notes: one idea per note, written in the user's own words, densely linked to each other. This is where the actual knowledge graph lives.
- `moc/` — Map of Content notes: per-domain hub/index notes that link out to related atomic notes, giving soft structure without rigid folders.
- `log/` — one Markdown file per day (`YYYY-MM-DD.md`) recording what was ingested, what frontmatter/tags were assigned, what connections were made and why, and any open threads for next time. This is the audit trail for *why* a note ended up tagged/linked the way it did — read it before second-guessing an old decision.

## Inbox workflow (`raw/` → `sources/`/`notes/`)
1. The user drops a new file into `raw/` — could be a fully-written note, or "please summarize this conversation and save it."
2. Claude reads it, then:
   - adds YAML frontmatter (the user often won't provide it — infer `domain`, `tags`, `type`, `status` from the content and propose them; the user can correct)
   - decides whether it's source material (`type: source`, `status: unprocessed`) or already an atomic idea (`type: atomic`)
   - moves the processed file into `sources/` or `notes/` accordingly, leaving `raw/` empty/transient
3. If several new notes form a natural series or cluster, consider proposing an MOC to tie them together (see `moc/MOC - Customer Segmentation Analysis.md` for an example: a 6-part methodology series linked in reading order with cross-references between phases).

## Note conventions

### Source notes (`sources/`)
- Filename: `Author - Title.md` or `YYYY-MM-DD - Topic.md`
- Frontmatter: `type: source`, `author`, `domain`, `tags`, `status: unprocessed | processed`
- Content stays close to the original — quotes, highlights, raw summaries.

### Atomic notes (`notes/`)
- Filename is the idea/claim itself, e.g. `Feedback loops reinforce behavior over time.md` — the title should be self-explanatory in the graph view.
- Frontmatter: `type: atomic`, `domain`, `tags`, `created`
- Body: a concise explanation in the user's own words (not copied from the source), plus:
  - `derived-from:: [[Source Note]]` to trace back to where the idea came from
  - inline `[[wikilinks]]` to other atomic notes it relates to

### MOC notes (`moc/`)
- Filename: `MOC - <Domain>.md`
- Acts as a hub note linking out to the key atomic notes within that domain.

## Linking & graph philosophy
- Prefer a flat structure with tags/frontmatter (`domain:`, `tags:`) for classification over rigid per-domain folders — this keeps cross-domain connections natural in the graph view instead of producing disconnected clusters.
- Each new atomic note should be checked against existing notes for relationships (agrees with, contradicts, extends, exemplifies) before moving on — this is the manual step that turns a pile of notes into an actual graph.
- When a plain `[[link]]` isn't precise enough, use Dataview-style typed inline fields, e.g. `contradicts:: [[Other Note]]`, `extends:: [[Other Note]]`.

## Tooling
- Obsidian is the primary viewer/editor (graph view, backlinks, Dataview plugin for typed links and queries).

## Skills (`.claude/skills/`)
The inbox workflow is encoded as three slash-command skills, meant to be refined through use:
- `/ingest` — reads files in `raw/`, proposes frontmatter (domain/tags/type/status), and files them into `sources/` or `notes/`
- `/connect` — finds relationships between a note and the rest of the vault, proposes `[[links]]`/typed links/MOC updates, and logs the reasoning
- `/capture` — distills a live conversation into a draft note in `raw/`, ready for `/ingest`

These are young and expected to change — when a convention here in CLAUDE.md changes (e.g. the frontmatter schema), update the matching skill file too so they don't drift out of sync.
