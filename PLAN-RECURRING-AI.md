# Implementation Plan: Repetitive Tasks & AI Workload Distribution

This plan outlines the integration of recurring task management, automated workload monitoring, and AI-driven task redistribution for the Neural Bridge ecosystem.

## Phase 1: Repetitive Task Engine (Foundation) [x]
**Goal:** Enable the creation and automated instantiation of recurring tasks.

- [x] **Task 1.1: Database Schema Update (`bridge-ui` / `orchestrator`)**
  - Create the `RecurringTask` model:
    ```prisma
    model RecurringTask {
      id           Int      @id @default(autoincrement())
      title        String
      description  String?
      frequency    String   // e.g., "Daily", "Weekly", "Cron: 0 8 * * *"
      assignee_id  Int?     // Links to Helper/User
      energy_cost  String   // "High", "Medium", "Low"
      estimated_duration Int // in minutes
      next_run_at  DateTime
      last_run_at  DateTime?
      is_active    Boolean  @default(true)
    }
    ```
- [x] **Task 1.2: Orchestrator Logic - `RecurringTaskService`**
  - Implement a background worker (cron) that checks `RecurringTask` table every hour.
  - Instantiate `Task` objects into the "Soon" or "Today" columns based on `next_run_at`.
  - Update `next_run_at` based on frequency after instantiation.
- [x] **Task 1.3: UI - Recurring Task Management**
  - Create `/admin/recurring` page.
  - Build a CRUD interface for `RecurringTask` templates.
  - Add "Run Now" manual trigger for testing.

## Phase 2: AI Workload Monitoring & Spillover Logic [/] (Dependencies and starting date added)
**Goal:** Detect missed tasks and use the "Council of Three" to redistribute the load.

- [ ] **Task 2.1: Shift Completion Monitor**
  - Implement logic in Orchestrator to check for `PENDING` tasks at the end of a Helper's defined shift (e.g., 6:00 PM for the "Cleaner").
  - Flag these as "Missed" or "Overdue".
- [ ] **Task 2.2: AI Spillover Strategy (Council of Three)**
  - Update `CouncilService` to handle "Workload Overflow" scenarios.
  - **The Process:**
    1. **Detection:** Identify missed tasks and current 'Today' load.
    2. **Analysis:** If 'Clean Doors' is missed twice, the AI flags a bottleneck.
    3. **Proposal:** Generate a `RedistributionProposal` (e.g., "Move 'Deep Clean Kitchen' to Wednesday to allow time for missed 'Clean Doors' on Tuesday").
- [ ] **Task 2.3: Spillover UI Notifications**
  - Display AI redistribution proposals in the UI for user approval/acknowledgment.

## Phase 3: Helper Progress Tracking (Learning) [/] (Dependencies and starting date added)
**Goal:** Improve future scheduling by learning actual task durations.

- [ ] **Task 3.1: Task Timing Instrumentation**
  - Add `started_at` and `completed_at` timestamps to the `Task` model.
  - Update the UI "Mark Done" action to record completion time.
- [ ] **Task 3.2: Duration Learning Engine**
  - Create a service to calculate `actual_duration` for completed tasks.
  - Periodically update the `estimated_duration` in `RecurringTask` templates using a weighted average of actual performance.
- [ ] **Task 3.3: Efficiency Analytics**
  - Create a dashboard view showing "Estimated vs. Actual" time per Helper/Task type.

## Phase 4: Verification & Audit
**Goal:** Ensure the system is reliable and the AI suggestions are sound.

- [ ] **Task 4.1: Task Instantiation Audit**
  - Verify that recurring tasks appear in the correct columns at the correct times.
- [ ] **Task 4.2: AI Strategy Stress Test**
  - Simulate a "Heavy Load" day and verify the Council's redistribution logic doesn't create infinite loops or impossible schedules.
- [ ] **Task 4.3: Learning Accuracy Check**
  - Verify that `estimated_duration` values are updating correctly based on simulated task completions.

---
## ✅ VERIFIED (Phase 1 & Foundation)
- **Audit Date:** 2026-03-17
- **Auditor:** @quality-auditor
- **Controller:** @progress-verifier
- **Status:** PASS (Foundation and Timezone Alignment verified)
