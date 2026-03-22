# Bedtime Warning Implementation Plan

## 🎯 Goal
Provide proactive voice warnings via Google Home (Home Assistant) if Justin has unfinished tasks as his bedtime approaches.

## 🏗️ Technical Logic (Orchestrator)
1. **Periodic Check:** Every 15 minutes (integrated into `CleanupService` or a new `TaskMonitorService`).
2. **Eligibility:**
   - Find users with the `Son` role and a defined `bedtime`.
   - Calculate time remaining until `bedtime`.
3. **Trigger Criteria:**
   - Remaining time is exactly 60, 30, or 15 minutes.
   - User has one or more tasks in 'Today' or 'Tomorrow' that are NOT 'Done'.
4. **Action:**
   - Fetch the sum of `estimated_duration` for remaining tasks.
   - Send a TTS message via `HAService.sendTTS()`:
     - *"Justin, you have [X] minutes of tasks left before bedtime. Please start [Task Name] now."*

## 🛠️ Components to Update
- **Orchestrator:** Create `src/services/task-monitor.service.ts`.
- **Orchestrator:** Update `src/index.ts` to run the monitor.
- **HA:** Ensure `script.neural_bridge_tts` is configured to broadcast to the correct speakers.

## 📋 Status
- [x] Schema: `Person.bedtime` added.
- [x] Schema: `Task.estimated_duration` added.
- [x] UI: Bedtime and Duration inputs added to Admin/Edit forms.
- [x] Logic: Bedtime monitor implementation.

## ✅ VERIFIED
- **Audit Date:** 2026-03-16
- **Auditor:** @quality-auditor
- **Controller:** @progress-verifier
- **Status:** PASS
