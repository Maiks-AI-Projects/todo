# Roadmap: Yasmin Google Contacts Integration

## 🎯 Architecture Overview
**Contacts Integration:** Granting Yasmin controlled access to user contacts using the existing Google Contacts API integration via the `googleapis` library. We already have OAuth permissions and keys in the orchestrator. To ensure safety and prevent AI hallucinations from destroying data, an automated backup service will pull from Google Contacts and save a snapshot locally (to DB or disk) before modifications, so we can restore via the Google API if Yasmin corrupts the data. Yasmin will be equipped with read/write/search tools for dynamic address book management.

---

## 📋 Task Breakdown

### Phase 1: Database/Local Storage Foundation
- [x] **Contacts Backup Storage**
  - [x] Define a robust JSON file-snapshot system in `/var/projects/neural-bridge-orchestrator/backups` OR create a `ContactBackup` table in the DB (`neural_bridge` schema).
  - [x] Ensure the storage supports easy point-in-time restoration back to Google Contacts.
  - [x] If using the DB, apply any necessary database migrations via ProxySQL (`192.168.188.64:6033`).

### Phase 2: Orchestrator Backend (Contacts & Backup)
- [x] **Google Contacts API Setup:** Ensure the `googleapis` library is configured correctly in the Orchestrator with the existing OAuth permissions to access the Google Contacts API.
- [x] **Backup Automation:** Implement a scheduled cron job (e.g., in a `BackupService` or existing `CleanupService`) to regularly pull contacts via the Google API and save snapshots locally.
- [x] **Service Layer:** Enhance/Create `ContactService` to provide secure read, search, and update capabilities directly interacting with the Google Contacts API.
- [x] **Yasmin Tools (AI Declarations):** Implement function definitions for the AI agent:
  - [x] `search_contact(name_or_keyword)`: Returns basic details and IDs of matching contacts via Google Contacts API.
  - [x] `read_contact(id)`: Returns full details of a specific contact via Google Contacts API.
  - [x] `edit_contact(id, updated_fields)`: Updates specific fields (phone, email, notes) of a contact via Google Contacts API.
- [x] **Agent Integration:** Bind the contact tools to Yasmin's tool execution loop (Telephony/Voice bridge handlers).

### Phase 3: Next.js UI Updates (`/var/projects/neural-bridge-ui`) (Complete)
- [x] **Contacts Admin View**
  - [x] Create a dedicated view to monitor contact backup status and trigger manual backups/restores.
- [x] **Mobile PWA Optimization:** Ensure any new UI follows "Living Room Dashboard" aesthetics.

### Phase 4: Verification & Safety Drills (Complete)
- [x] **Backup/Restore Drill:** Deliberately corrupt a contact entry and verify the automated backup restoration process works by pushing the local snapshot back via the Google API.
- [x] **E2E Tool Test:** Ask Yasmin to search for a specific contact and update a minor detail (like adding a note).
