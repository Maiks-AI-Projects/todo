# Plan: Neural Bridge System Enhancements

This plan outlines the implementation of database updates, UI enhancements, orchestrator logic, and the design for a new AI Dynamic Scheduler.

## Phase 1: Database Foundation
**Goal:** Update the schema to support deadlines and user context.

- [x] **Task 1.1: Update Prisma Schema (`bridge-ui`)**
  - Add `deadline DateTime?` to the `Task` model.
  - Create the `UserContext` model:
    ```prisma
    model UserContext {
      id             Int      @id @default(autoincrement())
      name           String
      is_son_present Boolean  @default(false)
      current_energy String?  // e.g., "High", "Medium", "Low"
      last_updated   DateTime @updatedAt
    }
    ```
- [x] **Task 1.2: Database Migration**
  - Run `npx prisma generate` and `npx prisma db push` (or create a migration if using `prisma migrate dev`).
  - Verify the new fields in the database.

## Phase 2: Orchestrator Logic (`orchestrator-core`)
**Goal:** Implement task shifting and context management.

- [x] **Task 2.1: Implement `CleanupService.shiftDailyTasks()`**
  - Logic:
    - At midnight (triggered by a cron job):
      - Move tasks from "Soon" to "Tomorrow".
      - Move tasks from "Tomorrow" to "Today".
    - Deadline-based movement:
      - If a task in "Soon" or "Tomorrow" has a `deadline` matching the current date, move it to "Today".
- [x] **Task 2.2: Implement `ContextService`**
  - Create `ContextService` to get/set `UserContext` state.
  - Expose via a simple internal API for integration with the UI and WhatsApp.
- [x] **Task 2.3: Update `DbService`**
  - Add database interaction methods for `UserContext`.

## Phase 3: UI Enhancements (`bridge-ui`)
**Goal:** Improve task management and navigation.

- [x] **Task 3.1: Navigation Update**
  - Add an "Admin" link in `app/page.tsx` pointing to `/admin/people`.
- [x] **Task 3.2: Kanban Board Upgrades (`KanbanBoard.tsx`)**
  - Display the task's deadline on the card if available.
  - Add a "Mark Done" button to tasks in "Today", "Tomorrow", and "Soon" columns.
  - Implement a click handler on task cards to open an edit modal.
- [x] **Task 3.3: Create `EditTaskModal` component**
  - Fields: Title, Description, Energy Tag, Deadline.
  - Logic: Submit updates to the database via API.

## Phase 4: AI Dynamic Scheduler Design (The "Council of Three")
**Goal:** Propose the logic for context-aware task scheduling.

- [ ] **Logic Definition:**
  - **Input:**
    - `CalendarContext`: Raw events for the day.
    - `TaskContext`: Tasks in "Today" and "Tomorrow".
    - `UserContext`: `is_son_present`, `current_energy`.
  - **The Process:**
    1. **The Analyst (llama3:8b):** Reviews tasks and current energy levels. If `is_son_present` is `true`, it flags non-essential tasks for postponement.
    2. **The Skeptic (mistral:7b):** Cross-checks the filtered task list against the calendar to identify hard conflicts or "energy depletion" scenarios (too many high-energy tasks back-to-back).
    3. **The Orchestrator (Gemini):** Generates a final `ReconciliationProposal` list.
  - **Proposed Actions:**
    - `KEEP`: Task stays as is.
    - `UPDATE`: Change column (e.g., move from "Today" to "Tomorrow").
    - `DELETE/CANCEL`: For non-essential tasks if energy is low or conflict is unresolvable.
- [ ] **Integration:**
  - Create a new service method `CouncilService.generateDynamicSchedule()`.
  - Trigger via UI button "Optimize Schedule" or WhatsApp command.

## Phase 5: Verification & Testing
- [ ] Verify database schema reflects changes.
- [ ] Test `shiftDailyTasks` logic with mock data.
- [ ] Manual testing of UI modal and navigation link.
- [ ] Review AI prompt templates for the Dynamic Scheduler.

---
## ✅ VERIFIED (Phases 1-3)
- **Audit Date:** 2026-03-16
- **Auditor:** @quality-auditor
- **Controller:** @progress-verifier
- **Status:** PASS
