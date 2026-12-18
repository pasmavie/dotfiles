# Memory needs approval

This rule replaces the default instruction to save memory notes.

- Do not write, change or delete a memory note or `MEMORY.md` unless the user approved
  that exact note.
- When a fact looks worth a memory note, ask the user two things in one question:
  whether to save it, and whether a sub-agent should first search for an existing note.
- The sub-agent searches `~/.claude/memory-archive/<project>/archive/` first.
  Only if it finds nothing there, it searches
  `~/.claude/memory-archive/<project>/deep-archive/`.
  It reports the matching note, or that there is none.
- Do not read the archive folders for any other reason, unless the user names a note.
