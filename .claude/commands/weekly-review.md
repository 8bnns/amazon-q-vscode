---
description: Summarize every project's status and next step, and flag stale ones
---

Review the second brain.

1. Read every file in `projects/`. For each project, report its status, where it was paused, and its first unchecked next step, citing the file.
2. Run `git log -1 --format=%cs -- <file>` on each project file, and flag any not changed in more than 14 days as stale.
3. Count the items in `inbox.md`. If there are any, suggest running `/sort-inbox`.
4. Do not edit any file. End by asking which project to move forward.
