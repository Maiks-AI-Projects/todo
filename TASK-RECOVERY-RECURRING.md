# TASK: Recovery & Recurring AI Implementation

This roadmap addresses the missing database components, authentication troubleshooting, and the foundation for AI-driven recurring tasks.

## Phase 1: Database Foundation
**Goal:** Synchronize the Prisma schema with current system requirements and the recurring task engine.

- [x] **Fix Missing `notification_queue` Table**
    - **File:** `neural-bridge-ui/prisma/schema.prisma`
    - **Action:** Add the `NotificationQueue` model to the schema to match the Orchestrator's `NotificationQueueService`.
    - **Sync:** Run `npx prisma db push` from `neural-bridge-ui/` to update the MariaDB instance.
- [x] **Implement `RecurringTask` Model**
    - **File:** `neural-bridge-ui/prisma/schema.prisma`
    - **Action:** Add the `RecurringTask` model as defined in `PLAN-RECURRING-AI.md`.
    - **Sync:** Run `npx prisma db push` from `neural-bridge-ui/`.

## Phase 2: Authentication & Troubleshooting
**Goal:** Restore Gmail connectivity for the Orchestrator.

- [x] **Troubleshoot Gmail OAuth 400 Error**
    - **Context:** `orchestrator-core` is reporting a 400 Bad Request during OAuth flow.
    - **Investigation:**
        - Check `neural-bridge-orchestrator/core/` logs for specific error details.
        - Verify `REDIRECT_URI` in `.env` matches the one configured in Google Cloud Console.
        - Ensure `CLIENT_ID` and `CLIENT_SECRET` are correct.
        - Verify the state of the `google_tokens` table.

## Phase 3: Logic Implementation
**Goal:** Build the core logic for task processing.

- [x] **Create AI Scheduler `TaskStrategy.ts`**
    - **File:** `neural-bridge-orchestrator/core/src/strategies/TaskStrategy.ts`
    - **Action:** Implement the basic strategy for the AI Scheduler to process tasks and manage distribution.

## Phase 4: Testing & Verification
**Goal:** Verify the `TaskMonitorService` and Bedtime Warning logic.

- [x] **Verify `TaskMonitorService` for 'Justin'**
    - **Setup:**
        - Update `Person` table: Set `bedtime` for user 'Justin' (ID 1?) to `'21:00'`.
        - Create a `Task` for Justin: `title: "Late Night Code"`, `estimated_duration: 30`, `column: "Today"`, `deadline: "20:45"`.
    - **Verification:** Confirm that the Orchestrator (TaskMonitorService) detects the conflict with bedtime and issues an alert via the `notification_queue`.

---
## ✅ VERIFIED
- **Audit Date:** 2026-03-16
- **Auditor:** @quality-auditor
- **Controller:** @progress-verifier
- **Status:** PASS
