# Plan: Task Dependencies & Multi-Step Workflows

This document tracks the implementation of task dependency logic, allowing tasks to be blocked by others and automatically unblocked upon completion.

## Phase 1: Dependency Schema & Core Logic [x]
**Goal:** Establish the database relationships and basic "blocked" state.

- [x] **Task 1.1: Database Schema Update**
  - Add `parentId` and `dependsOnId` to the `Task` model.
  - Implement a self-referencing relationship in Prisma.
- [x] **Task 1.2: Orchestrator Logic - `DependencyService`**
  - Create a service to check if a task's dependencies are all `COMPLETED`.
  - Automatically move "Blocked" tasks to "Soon" or "Today" when their parent task is marked `DONE`.
- [x] **Task 1.3: UI - Visualizing Dependencies**
  - Add a "Blocked By" badge to tasks in the Kanban view.
  - Implement a dependency selector in the `EditTaskModal`.

## Phase 2: Sequential Workflow Automation [x]
**Goal:** Enable complex multi-step processes (e.g., "Prep Room" -> "Clean Room" -> "Inspect Room").

- [x] **Task 2.1: Workflow Templates**
  - Create `WorkflowTemplate` model to group `RecurringTask` templates into sequences.
- [x] **Task 2.2: Automated Sequence Injection**
  - When a workflow is triggered, instantiate all tasks in the sequence with their dependencies pre-linked.

## Phase 3: Intelligent Triggering & Scheduling [x]
**Goal:** Connect sequences to the calendar and the recurring engine.

- [x] **Task 3.1: Start Date Support**
  - Implement `start_date` support for recurring tasks and workflow sequences to prevent premature instantiation.
- [x] **Task 3.2: Multi-step Dependency Injection**
  - Ensure that recurring sequences correctly link their dependencies when spawned by the cron job.

---
## ✅ VERIFIED
- **Audit Date:** 2026-03-17
- **Auditor:** @quality-auditor
- **Controller:** @progress-verifier
- **Status:** [x] Fully completed.
