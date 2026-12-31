---
name: record-live-notes
description: Record stream activities in LitoMore Live Notes only when the user explicitly asks to add them to their live notes.
---

# Record live notes

Record only the activities the user asks to include. A request such as “Add the reconnect bug I just fixed to my live notes” identifies the topic and authorizes the edit. Discussing a stream or finishing a task on stream does not authorize an entry.

Resolve any symlinks in the path to this `SKILL.md`. The Live Notes repository root is three levels above the directory containing the resolved file (`../../..`). Resolve all note and index paths from that root.

Before editing, read `AGENTS.md` at the repository root and follow its instructions for choosing the stream date, writing the daily note, and maintaining the README index. Use the conversation to identify what the user is referring to and find the details of the requested activity.

Limit changes to the local files required for the entry. Do not stage, commit, or push.
