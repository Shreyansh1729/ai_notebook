---
id: SPEC-005
title: Specialist AI Agents
status: not-started
owner: @yourname
created: 2025-09-17
updated: 2025-09-17
priority: high
effort: 10
tags: [agents, modular, empathy]
---

## Summary
Kai will use a Router + Specialist Agents architecture.  
Each agent will focus on a specific domain.

## Specialist Agents
1. Empathetic Conversationalist
2. Guarded Medical & Factual Agent
3. Content Analyst
4. Creative & Knowledge Agent

## Requirements
- FR-1: Each agent has its own prompt design and context.
- FR-2: Router assigns queries to agents.
- FR-3: Agents can access long-term memory for personalization.
- FR-4: Agents return structured responses (text, empathy tag, next-step suggestion).

## Acceptance Criteria
- [ ] Empathetic Conversationalist active by default.
- [ ] Guarded Medical Agent uses only curated safe KB.
- [ ] Content Analyst produces accurate summaries.
- [ ] Router selects correct agent in >90% test cases.

## Notes
Implementation TBD.
