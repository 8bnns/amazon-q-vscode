---
description: Sort inbox.md items into notes/, people/, and projects/
---

Sort the inbox following the "Sorting the inbox" rules in `CLAUDE.md`.

1. Read `inbox.md`. If it has no items, say so and stop.
2. For each item, pick its destination: a fact or topic goes to `notes/`, a person or company to `people/`, a project's status to `projects/`, a durable core fact to `MEMORY.md`, a lesson to `LEARNINGS.md`, a decision to `decisions.md`.
3. If a matching file already exists, add the item to it. Otherwise create the file from the matching template in `templates/`, named under the naming rules in `CLAUDE.md`.
4. Remove each sorted item from `inbox.md`. Leave any item whose destination is unclear, and ask about it.
5. End with a short list: each item and the file it went to, then the items left in the inbox.
