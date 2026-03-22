# Roadmap: Yasmin Knowledgebase Integration

## 🎯 Architecture Overview
**Knowledgebase:** A central repository for Yasmin to store and retrieve user-specific facts and context. Backed by a new `KnowledgeEntry` table in the `neural_bridge` schema. Exposed to Yasmin via specific AI function calls (tools). A new Next.js Admin UI will allow manual oversight and searching.
*(Future Consideration: A dedicated asynchronous Fact-Checker Agent to verify and consolidate entries).*

---

## 📋 Task Breakdown

### Phase 1: Database Foundation
- [x] **DB Schema: Knowledgebase**
  - [x] Create `KnowledgeEntry` table (e.g., `id`, `user_id`, `topic`, `content`, `created_at`, `updated_at`, `source`, `status/verified`).
  - [x] Apply database migrations to MariaDB via ProxySQL (`192.168.188.64:6033`).

### Phase 2: Orchestrator Backend
- [x] **Service Layer:** Create `KnowledgeService` in `/var/projects/neural-bridge-orchestrator` to handle database CRUD operations for facts.
- [x] **Yasmin Tools (AI Declarations):** Implement function definitions for the AI agent:
  - [x] `add_fact(topic, content)`: Stores a new memory/fact.
  - [x] `search_facts(query)`: Retrieves relevant facts based on keywords.
  - [x] `update_fact(id, content)`: Modifies an existing fact.
  - [x] `delete_fact(id)`: Removes a fact.
- [x] **Agent Integration:** Bind the new tools to Yasmin's tool execution loop (Telephony/Voice bridge handlers).

### Phase 3: Next.js UI Updates (`/var/projects/neural-bridge-ui`)
- [x] **Knowledgebase Admin View (`/admin/knowledge`)**
  - [x] Create a data table / list view of all stored `KnowledgeEntry` items.
  - [x] Implement a global search bar to filter entries by keyword across all fields.
  - [x] Add manual CRUD buttons (Edit, Delete, Add New) for administrator control.
- [x] **Mobile PWA Optimization:** Ensure the new UI follows "Living Room Dashboard" aesthetics (high-contrast, bold typography, large touch targets, thick borders) and works seamlessly on one-handed mobile layouts.

### Phase 4: Verification & Safety Drills (Complete)
- [x] **End-to-End Voice Test:** Speak to Yasmin via the Asterisk audio bridge, ask her to remember a specific fact, and then recall it later.
- [x] **UI Audit:** Verify the Knowledgebase search functionality in the web dashboard.

---
*Note for Future Implementation: The schema for Knowledgebase should include a `status` or `verified` flag to prepare for the future Fact-Checker Sub-Agent, but the agent itself is out of scope for this roadmap.*
