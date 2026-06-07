---
name: capture
description: Distill the current conversation/discussion into a draft note and drop it into raw/ for later processing. Use when the user says things like "summarize this and save it", "capture this discussion as a note", or "write this idea down before we lose it".
---

# Capture

Turn a live discussion into a note seed in `raw/` — this is the second note-creation
path described in [CLAUDE.md](../../../CLAUDE.md) (alongside writing `.md` files directly).
The output should land in `raw/` and flow through `/ingest` normally — don't shortcut
straight to `sources/`/`notes/` here.

## Steps

1. **Identify the core idea(s)** in the recent conversation worth keeping — not a
   transcript, a distillation. Ask yourself: what would the user want to find again
   in six months?
2. **Decide the shape:**
   - One focused idea → draft it as an atomic-style note (short, in the user's own
     words, ready to mostly just need frontmatter)
   - A broader topic with multiple facets → draft it as a source-style write-up
     (closer to what `01_segment_profile.md` etc. look like — topic/goal/detail structure)
   - When unsure, ask the user which scope they meant.
3. **Write it in the user's voice where possible** — capture *their* framing and
   conclusions, not a generic AI summary. If the conversation involved back-and-forth
   that shaped the idea, that reasoning is often worth keeping too.
4. **Save it into `raw/`** with a clear, descriptive filename (no frontmatter needed —
   that's `/ingest`'s job). Don't overwrite existing files.
5. **Tell the user where it landed** and offer to run `/ingest` on it now, or let them
   review/edit the draft first — their call, since this is their thinking being recorded.

## Notes
- This skill is young — refine the "what's worth capturing" judgment as real examples
  show up. A bad capture (too verbose, too generic, missing the actual insight) is
  worse than no capture, since it pollutes the inbox.
