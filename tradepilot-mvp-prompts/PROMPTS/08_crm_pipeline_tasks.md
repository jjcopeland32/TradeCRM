# 08 — CRM Pipeline & Tasks

**Goal**: Provide a simple Kanban pipeline and task management for leads/jobs.

## Features
- Pipeline stages: New → Quoted → Won → Lost.
- Drag cards between columns; writes back status.
- Lead detail view: timeline of communications, notes, tasks, quotes, invoices.
- Tasks: title, due date, assignee, done; toast reminders inside app.

## Acceptance Criteria
- Kanban works with optimistic updates.  
- Lead detail shows consolidated activity.  
- Permissions: Estimator cannot modify org settings; Tech can only see assigned tasks/jobs.
