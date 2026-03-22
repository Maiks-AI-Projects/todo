# Yasmin Audio Integration - TODO List

This document outlines the detailed, actionable tasks required to implement the Yasmin Audio Integration based on the blueprint.

## Phase 1: DB & Prisma Setup
**Goal:** Prepare the database schema to persist conversational state, generated ideas, and session analytics.

- [x] Update `schema.prisma` to include the `Voice_Session` model:
  - [x] Add `id` (String, UUID, Primary Key)
  - [x] Add `start_time` (DateTime, Default: now())
  - [x] Add `end_time` (DateTime, Nullable)
  - [x] Add `full_transcript` (Text)
  - [x] Add `inferred_mood` (String)
  - [x] Add `energy_level` (Int)
  - [x] Add `raw_audio_path` (String, Nullable)
- [x] Update `schema.prisma` to include the `Idea` model:
  - [x] Add `id` (String, UUID, Primary Key)
  - [x] Add `name` (String)
  - [x] Add `base_idea` (Text)
  - [x] Add `markdown` (Text)
  - [x] Add `status` (String, e.g., "Draft", "Actionable", "Archived")
  - [x] Add `created_at` (DateTime, Default: now())
  - [x] Add `updated_at` (DateTime, @updatedAt)
- [x] Update `schema.prisma` to include the `Idea_Session_Pivot` model:
  - [x] Add `idea_id` (String, Foreign Key to `Idea.id`)
  - [x] Add `session_id` (String, Foreign Key to `Voice_Session.id`)
  - [x] Set Composite Primary Key: `idea_id`, `session_id`
- [x] Generate Prisma client (`npx prisma generate`).
- [x] Create and apply database migrations to the MariaDB instance (`npx prisma migrate dev --name init_yasmin`).
- [x] Create basic CRUD utility functions in `orchestrator-core` for `Voice_Session`.
- [x] Create basic CRUD utility functions in `orchestrator-core` for `Idea`.
- [x] Create basic CRUD utility functions in `orchestrator-core` for linking ideas to sessions via `Idea_Session_Pivot`.

## Phase 2: Orchestrator WebSocket Gateway
**Goal:** Establish the bi-directional audio streaming architecture over WebSockets in the Node.js backend.

- [x] Set up a WebSocket server on `orchestrator-core` (IP `.12` on `br187` network).
- [x] Integrate the Google Gen AI SDK for the Gemini Live API (`gemini-2.5-flash` model, "Leda" voice persona).
- [x] Implement the proxy logic to receive binary PCM audio from the Next.js UI via WebSocket.
- [x] Implement audio framing/formatting logic to prepare UI audio for the Gemini Live API (Base64 JSON or native binary).
- [x] Establish and maintain a persistent WebSocket connection to Google's servers (`wss://generativelanguage.googleapis.com/...`).
- [x] Pipe the formatted audio to the Gemini Live API.
- [x] Implement logic to receive incoming audio responses from the Gemini Live API.
- [x] Pipe Gemini's audio responses back to the connected Next.js UI client over the established WebSocket.

## Phase 3: Tool Execution Engine
**Goal:** Implement function calling capabilities for Yasmin to interact with the Neural Bridge ecosystem.

- [x] Define the schema for the `log_session_metrics` tool during Gemini API initialization.
- [x] Implement the `log_session_metrics` logic in `orchestrator-core` to extract and log user's energy level and inferred mood to the database.
- [x] Define the schema for the `draft_idea` tool during Gemini API initialization.
- [x] Implement the `draft_idea` logic in `orchestrator-core` to save brainstormed ideas to the `Idea` database table.
- [x] Define the schema for the `query_whatsapp` tool during Gemini API initialization.
- [x] Implement the `query_whatsapp` logic in `orchestrator-core` to interface with the Evolution API (read/list recent chats).
- [x] Define the schema for the `cross_reference_schedule` tool during Gemini API initialization.
- [x] Implement the `cross_reference_schedule` logic in `orchestrator-core` to check Google Calendar via OAuth.
- [x] Create the tool execution loop in the Orchestrator to intercept `functionCall` events from Gemini.
- [x] Ensure the tool execution loop executes internal logic/API calls and sends `functionResponse` back to the Gemini WebSocket.
- [x] Test integration with the Evolution API.
- [x] Test integration with Google Calendar OAuth.

## Phase 4: Next.js Frontend (Web Audio)
**Goal:** Build the Yasmin UI component to capture microphone input and play back audio responses.

- [x] Create a new Yasmin UI component in `bridge-ui` (IP `.13` on `br187` network).
- [x] Implement the `MediaRecorder` API or Web Audio API to capture microphone input at the required sample rate (16kHz or 24kHz).
- [x] Implement a Voice Activity Detection (VAD) mechanism or a push-to-talk UI for audio capture.
- [x] Handle the frontend WebSocket connection to the Orchestrator.
- [x] Stream captured audio chunks in real-time to the Orchestrator over the WebSocket.
- [x] Implement an audio playback mechanism (e.g., using AudioContext buffer source) to receive and smoothly play incoming Leda voice chunks.
- [x] Implement a queueing system for incoming audio chunks to ensure continuous, gapless playback.
- [x] Add visual indicators to the UI representing "Listening", "Processing", and "Speaking" states.

## Phase 5: Next.js Frontend (History/Ideas UIs)
**Goal:** Build dedicated interfaces for conversation history and idea management.

- [x] Create a dedicated "Talk to Yasmin" page (e.g., `/yasmin`).
  - [x] Integrate the Yasmin UI component (microphone interface).
  - [x] Implement an audio visualizer.
  - [x] Implement real-time state indicators.
- [x] Create a "Conversation History" UI page (e.g., `/admin/conversations`).
  - [x] Implement a rich transcript viewer.
  - [x] Build a metadata dashboard to display Energy Gauge and Mood Chip.
  - [x] Implement an "Artifacts" sidebar that links to ideas generated during the session.
  - [x] Implement a global search feature for past conversations.
- [x] Create an "Ideas Browser" UI page (e.g., `/admin/ideas`).
  - [x] Implement a Kanban-style or list-based view for ideas.
  - [x] Implement a Markdown renderer for displaying the `markdown` field of an idea.
  - [x] Implement status columns/filters (e.g., Inbox, Reviewed, Actioned).
  - [x] Add a "View Origin Context" button that uses the pivot table to link back to the specific conversation session.
  - [x] Implement manual editing capabilities for ideas.

## Phase 6: Extended Ecosystem Tools
**Goal:** Deeply integrate Yasmin with existing services like Kanban, Home Assistant, and the "Council of Three" for a more comprehensive assistant experience.

- [x] Implement Task/Todo management tools:
  - [x] Define `create_task` tool schema and logic (link to Kanban DB).
  - [x] Define `get_tasks` tool schema and logic.
  - [x] Define `update_task_column` tool schema and logic.
- [x] Implement Energy-Aware Triage:
  - [x] Create a tool to fetch `UserContext` energy levels.
  - [x] Implement backend logic to suggest low-energy alternatives when high energy isn't detected.
- [x] Implement the Morning Brief tool:
  - [x] Build an aggregator that pulls from `NotificationQueue`, `RawCalendarEvents`, and the `Idea` table.
  - [x] Create a synthesizer logic to present a coherent daily overview.
- [x] Implement Home Assistant control:
  - [x] Map `get_ha_state` to the `HAService` to query device status.
  - [x] Map `set_ha_state` to the `HAService` to execute device commands.
- [x] Implement Council of Three tool:
  - [x] Create `invoke_council` to trigger a thinking session between Ollama Analyst and Skeptic.
  - [x] Logic to return the summarized debate to the Yasmin session.
- [x] Implement Correction Logging:
  - [x] Create `log_voice_correction` tool to write user-initiated corrections to the `correction_logs` table.

## Phase 7: Home Assistant Voice Bridge (Complete)
**Goal:** Pivot from deprecated Google Actions to a Home Assistant "Assist" pipeline integration.

- [x] Voice Intent Endpoint:
  - [x] Implement `POST /api/voice/intent` in `orchestrator-core`.
  - [x] Logic to process text input through the same tool-calling logic used by Yasmin (using Gemini 2.5 Flash).
- [x] Home Assistant Integration:
  - [x] Configure an "Assist" pipeline in Home Assistant.
  - [x] Implement a custom component or automation to forward transcribed text to the Orchestrator.
- [x] Audio Feedback (TTS Broadcast):
  - [x] Implement `HAService.sendTTS` integration in the response loop.
  - [x] Ensure Yasmin's text responses are routed to the correct Google Speaker (media_player) via HA.
- [x] Satellite Hardware Setup:
  - [x] Provision ESPHome-based voice satellites (e.g., M5Stack Atom Echo) to act as microphones.
  - [x] Test the full loop: Satellite -> HA Assist -> Orchestrator -> Tool Execution -> TTS Response on Google Speaker.

## Phase 8: Mobile App Transformation (PWA) (Complete)
**Goal:** Transform the web interface into a high-performance, mobile-first Progressive Web App.

- [x] PWA Implementation:
  - [x] Create `public/manifest.json` with appropriate icons and theme colors.
  - [x] Implement a basic Service Worker for asset caching and offline fallback.
- [x] Secure Mobile Access:
  - [x] Build an OTP (One-Time Password) generation and verification flow.
  - [x] Link OTP to the `Person` table for user identification.
  - [x] Implement token-based URL access (`/app/[token]`) with auto-login.
- [x] Mobile-First UI Refactor:
  - [x] Update Kanban board for touch-drag-and-drop and narrow screens.
  - [x] Optimize "Talk to Yasmin" UI for one-handed thumb operation.
  - [x] Ensure all buttons and interactive elements meet touch-target size standards.
- [x] User Experience:
  - [x] Create a "User Selector" splash screen for multi-user environments.
  - [x] Implement "Pull-to-Refresh" and smooth transitions between views.
