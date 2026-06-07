---
name: connect
description: Find and build relationships between a note and the rest of the vault — propose [[links]], typed links (extends/contradicts/relates-to), and MOC updates, then log the reasoning. Use when the user says things like "connect this", "find relationships for X", "wire this into the graph", or right after an /ingest pass.
---

# Connect

Turn a freshly-filed (or existing) note into an actual graph node — the "find the way
to connect the idea" half of the workflow described in [CLAUDE.md](../../../CLAUDE.md).
This is the skill that makes the vault a *graph* rather than a pile of files.

## Steps

1. **Identify the target note(s).** If the user points at one, use that. If not, check
   the most recent `log/` entry for what was just ingested — those are the candidates.
2. **Read the target note's content, `domain`, and `tags`** — these are your search seeds.
3. **Search the vault** (`sources/`, `notes/`, `moc/`) for notes that might relate:
   - same `domain` or overlapping `tags`
   - overlapping concepts in the body text, even across domains — cross-domain links are
     often the most valuable ones (see CLAUDE.md's note on avoiding siloed clusters)
4. **For each candidate, decide if there's a real relationship** — not just topical
   adjacency. Useful relationship types (borrowed from Dataview-style typed links):
   - `relates-to` — generic association
   - `extends` — builds on / goes deeper than
   - `contradicts` — conflicts with or offers a counter-view
   - `exemplifies` — is a concrete instance of a more general idea
   - `derived-from` — this note's idea was distilled from that source
   Don't force a connection that isn't real — a sparse, accurate graph beats a dense, noisy one.
5. **Propose the connections to the user before writing them**, with the reasoning
   ("X and Y both describe trial-then-downgrade behavior, just in different domains").
   Once confirmed, add `[[wikilinks]]` (and typed inline fields where the relationship
   is more specific than a generic link) to the relevant notes.
6. **Consider MOCs**: if this note plus several existing ones form a natural cluster
   that doesn't have a hub yet, propose creating one (see `moc/MOC - Customer
   Segmentation Analysis.md` for the shape/format to follow). If a relevant MOC
   already exists, add the note to it instead of creating a duplicate hub.
7. **Log it** — append a "Connected" entry to today's `log/YYYY-MM-DD.md` describing
   what got linked to what, the relationship type, and *why* — this is what lets a
   future session understand the graph's reasoning instead of just its shape.

## Notes
- Favor precision over coverage — three well-reasoned links beat ten speculative ones.
- This skill is young — as the vault grows, the search step may need to get smarter
  (e.g. grepping for shared concepts, not just shared tags). Refine this file as patterns emerge.
