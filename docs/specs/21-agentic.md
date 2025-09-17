---
id: SPEC-021
title: Agentic Workflows & Actions
status: not-started
owner: @yourname
created: 2025-09-17
updated: 2025-09-17
priority: medium
effort: 8
tags: [agents, workflows, proactive]
---

## Summary
Allow the AI to trigger helpful actions (e.g., reminders, journaling prompts, scheduling).

## Requirements
- FR-1: Agents can suggest actions (reminders, alerts).
- FR-2: Actions require explicit user consent.
- FR-3: Convex stores scheduled actions.
- FR-4: Notifications via frontend.

## Acceptance Criteria
- [ ] Reminders fire on time.
- [ ] Consent required before scheduling.
- [ ] User can cancel any scheduled action.

## Notes
Implemented as `actions_service.py`.
Implementation TBD.
