# Task List: Phase 8 - Google Home Intercom Bridge (Bidirectional Audio)

This roadmap details the implementation of the telephony-grade bidirectional audio bridge between Google Nest devices and the Yasmin AI (Gemini Live API).

## Phase 1: Foundation & Dependencies
**Goal:** Ensure the environment is ready for low-level WebRTC audio processing.

- [ ] **Dependency Audit:**
    - [ ] Verify `wrtc` is correctly installed in `orchestrator-core/package.json`.
    - [ ] Check if `wrtc` binaries are compatible with the Docker container architecture (may require `build-essential` in Dockerfile).
- [ ] **Networking Setup:**
    - [ ] Confirm `br187` network allows UDP traffic on port `8555` (pinned in `WebRTCSignalingService.ts`).
    - [ ] Verify `google-key.json` contains valid credentials for Google HomeGraph API.
- [ ] **Service Verification:**
    - [ ] Ensure `GeminiLiveService` is stable and can handle high-frequency PCM chunk input.

## Phase 2: Bidirectional WebRTC Bridge Logic
**Goal:** Implement the raw audio plumbing in `webrtc-signaling.service.ts`.

- [ ] **Implement Inbound Sink (Nest -> Gemini):**
    - [ ] Import `RTCAudioSink` from `wrtc`.
    - [ ] In `pc.ontrack`, initialize a new `RTCAudioSink` for the incoming audio track.
    - [ ] Add an `ondata` listener to the sink to receive `{ samples: Int16Array }`.
    - [ ] Convert `Int16Array` to Base64 (or raw binary) and pipe to the active `GeminiLiveService` session.
- [ ] **Implement Outbound Source (Gemini -> Nest):**
    - [ ] Import `RTCAudioSource` from `wrtc`.
    - [ ] Create a new `RTCAudioSource` and get its track via `source.createTrack()`.
    - [ ] Add this track to the `RTCPeerConnection` via `pc.addTrack(track)`.
    - [ ] In the `GeminiLiveService` `onAudioOutput` callback, decode the incoming Base64 PCM.
    - [ ] Push the decoded PCM chunks into the `RTCAudioSource` using `source.onData({ samples: decodedSamples, sampleRate: 24000 })`.
- [ ] **Session Lifecycle Management:**
    - [ ] Ensure `sessionId` is generated and saved to `YasminDbService` upon connection.
    - [ ] Implement robust error handling for PeerConnection failures.
    - [ ] Ensure both the WebRTC PeerConnection and the Gemini WebSocket are terminated on `ws.close` or `pc.oniceconnectionstatechange` (failed/closed).

## Phase 3: System Integration & Orchestration
**Goal:** Wiring the new service into the main application loop.

- [ ] **Service Initialization:**
    - [ ] Open `src/index.ts` in `orchestrator-core`.
    - [ ] Import `WebRTCSignalingService`.
    - [ ] Add `WebRTCSignalingService.initialize(server);` after other gateway initializations.
- [ ] **Fulfillment Logic Activation:**
    - [ ] Locate and uncomment the Google fulfillment endpoint: `app.post('/api/google/fulfillment', GoogleHomeService.handleFulfillment);`.
    - [ ] Ensure `GoogleHomeService.ts` is configured to return the correct signaling URL (`wss://nbui.mmc.onl/api/google/webrtc`) in the `EXECUTE` response.
- [ ] **Cleanup:**
    - [ ] Remove any placeholder comments or "TODO" notes in `webrtc-signaling.service.ts` that have been addressed.

## Phase 4: Networking & Proxy Exposure
**Goal:** Make the signaling endpoint reachable by Google's servers.

- [ ] **Nginx Proxy Manager Configuration:**
    - [ ] Ensure the host `nbui.mmc.onl` (or equivalent) points to the Orchestrator for `/api/google/webrtc`.
    - [ ] Enable "Websockets Support" in the NPM UI for this proxy host.
    - [ ] Verify that headers like `X-Forwarded-For` and `Upgrade` are correctly passed.
- [ ] **Port Forwarding (Host Level):**
    - [ ] If the Nest device is external to the `br187` network, ensure UDP port `8555` is forwarded from the host to the Orchestrator container.

## Phase 5: Verification & Testing
**Goal:** Confirm the "Telephony-Grade" audio loop is functional.

- [ ] **Signaling Handshake Test:**
    - [ ] Use a manual WebSocket client (e.g., `wscat`) to send a mock SDP offer to `/api/google/webrtc`.
    - [ ] Verify a valid SDP answer (including ICE candidates) is returned.
- [ ] **Audio Inbound Test:**
    - [ ] Log a summary of received PCM chunks in `WebRTCSignalingService` to verify data flow from the Nest device.
- [ ] **Audio Outbound Test:**
    - [ ] Inject a test audio file into the `RTCAudioSource` and verify it can be heard (if possible via a secondary WebRTC client).
- [ ] **End-to-End Voice Test:**
    - [ ] Trigger the Intercom intent on a physical Nest Mini/Hub.
    - [ ] Verify Yasmin responds through the Nest speaker with low latency.
- [ ] **Stability Stress Test:**
    - [ ] Maintain a session for >5 minutes to check for memory leaks or audio drift.
