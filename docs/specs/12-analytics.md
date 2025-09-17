---
id: SPEC-012
title: Session Analytics & Clinical Insights
status: not-started
owner: @yourname
created: 2025-09-17
updated: 2025-09-17
priority: medium
effort: 6
tags: [analytics, dashboard, assessment]
---

## Summary
Admins and users will access analytics on emotional trends, session engagement, and standardized mental health assessments (PHQ-9, GAD-7, WHO-5).

## Requirements
- FR-1: Track mood distributions per session.
- FR-2: Track session durations & engagement.
- FR-3: Admin dashboard with aggregated insights.
- FR-4: Integrate standardized assessments:
  - PHQ-9 → Depression screening
  - GAD-7 → Anxiety screening
  - WHO-5 → Well-being index
- FR-5: Store assessment scores per user in Convex DB.
- FR-6: Generate summary reports (weekly/monthly).

## Acceptance Criteria
- [ ] PHQ-9, GAD-7, WHO-5 forms delivered conversationally.
- [ ] Scores calculated automatically & stored.
- [ ] Graphs show score changes over time.
- [ ] Exportable report (PDF/CSV) available.
- [ ] Admin can see population-level anonymized stats.

## Notes
- Assessment questions delivered as part of dialogue flow.
- Reports integrated into `analytics_dashboard.py`.
Implementation TBD.
