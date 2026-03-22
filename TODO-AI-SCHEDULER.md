# AI Scheduler Implementation Roadmap

## Phase 1: Foundation & Context
- [x] Implement `src/services/context.service.ts` for `UserContext` table management (CRUD). @bridge-architect

## Phase 2: Orchestrator - Gemini 2.5 Integration
- [x] Refactor `src/services/council.service.ts` for Gemini 2.5 Flash Native Audio support. @bridge-architect
- [x] Implement WebSocket connection management for Gemini Live API. @bridge-architect
- [x] Update `triage` methods for audio input streams and affective reasoning (tone/emotion). @bridge-architect

## Phase 3: Orchestrator - Task Strategy Logic
- [ ] Create `src/strategies/TaskStrategy.ts` using the existing strategy pattern. @bridge-architect
- [ ] Implement task fetching logic for 'Soon' and 'Tomorrow' buckets. @bridge-architect
- [ ] Implement free calendar slot retrieval via `DataFetcherService`. @bridge-architect
- [ ] Integrate `UserContext` (Energy, Son Present) into triage prompts. @bridge-architect
- [ ] Implement `ReconciliationProposal` generation for tasks. @bridge-architect

## Phase 4: Verification & Quality Assurance
- [ ] Unit tests for TaskStrategy promotion logic. @quality-auditor
- [ ] Validation of WebSocket connection to Google AI Studio. @quality-auditor

## ✅ VERIFIED (Phases 1-2)
- **Audit Date:** 2026-03-16
- **Auditor:** @quality-auditor
- **Controller:** @progress-verifier
- **Status:** PASS
