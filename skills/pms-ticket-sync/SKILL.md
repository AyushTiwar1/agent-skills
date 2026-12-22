---
name: pms-ticket-sync
description: Prepare a project management system import from exported tickets, Git changes and release notes.
---

# pms-ticket-sync

1. Read the supplied export and import specification. Identify stable ticket keys, required fields and supported update semantics.
2. Map commits and changelog entries to existing ticket keys. Flag ambiguous matches. Generate new rows only for independently supported work.
3. Write a separate import file in the required encoding and column order. Report create, update and skipped counts and check for duplicate keys.
