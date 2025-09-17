---
id: SPEC-020
title: RAG + Curated Knowledge Packs
status: not-started
owner: @yourname
created: 2025-09-17
updated: 2025-09-17
priority: medium
effort: 6
tags: [rag, knowledge, retrieval]
---

## Summary
Integrate retrieval-augmented generation with curated mental health/wellness knowledge bases.

## Requirements
- FR-1: Curated knowledge pack ingestion (PDF, KB).
- FR-2: Embedding + retrieval (ChromaDB).
- FR-3: RAG integrated into Router.
- FR-4: Guardrails for medical safety.

## Acceptance Criteria
- [ ] Knowledge retrieval works offline.
- [ ] Answers cite trusted sources.
- [ ] Unsafe advice filtered out.

## Notes
RAG service runs as `rag_service.py`.
Implementation TBD.
