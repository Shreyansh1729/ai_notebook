---
id: SPEC-003
title: Persistent Long-Term Memory
status: not-started
owner: @yourname
created: 2025-09-17
updated: 2025-09-17
priority: high
effort: 8
tags: [memory, personalization]
---

## Summary
Kai will remember key facts and insights from past conversations using SQLite and ChromaDB.

## Requirements
- FR-1: Store structured user/session data in SQLite.
- FR-2: Store embeddings & summaries in ChromaDB.
- FR-3: Retrieve relevant memories during each interaction.
- FR-4: Update long-term memory with new insights after every session.

## Acceptance Criteria
- [ ] User-specific memories retrieved at start of conversation.
- [ ] AI recalls entities (pets, health issues, relationships).
- [ ] Summaries of audio/video transcriptions saved and retrievable.

## Notes
Implementation TBD.
