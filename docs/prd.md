# Product Requirements Document (PRD): ShiftRelay

| Field | Detail |
| :--- | :--- |
| **Product Name** | **ShiftRelay** |
| **Version** | `v1.0.0-mvp` |
| **Category** | Clinical Workflow / Offline-First Ward Handoff & Escalation SLA Engine |
| **Target Environment** | Busy inpatient wards, emergency observation units, and urgent-care clinics (designed for low-connectivity reliability) |
| **Core Guarantee** | Explicit two-party handoff acknowledgments, deterministic escalation SLA timers, and an immutable shift-over-shift delta audit log |

---

## 1. Executive Summary & Problem Statement
Clinical shift changes remain one of the highest-risk transitions in acute care. Verbal briefings at 7:00 AM and scattered chat messages routinely drop pending lab results, overdue vital re-checks, and subtle patient deterioration trends. Passive "read receipts" give incoming teams false confidence while leaving ownership ambiguous.

**ShiftRelay** is an offline-capable, role-scoped ward handoff and escalation-continuity workspace. It replaces blank free-text notes with structured **SBAR continuity cards**, enforces explicit **two-party acknowledgment handshakes** before ownership transfers, runs deterministic **escalation SLA countdown timers** on high-priority re-assessments, and generates an immutable **shift-over-shift delta diff** at every sign-out.

---

## 2. Goals & Non-Goals

### Goals (V1)
* **Structured SBAR Continuity:** Replace unstructured sign-out notes with scannable cards capturing Situation, Background, Assessment, Recommendations, and explicit *if/then* escalation triggers.
* **Explicit Ownership Handshake:** Require an incoming clinician to explicitly accept or question each handed-off card (especially red-flag items) rather than silently transferring responsibility.
* **Deterministic SLA Watchdog:** Track countdown timers for high-priority checks (e.g., *"re-check BP in 30 min"*) and escalate overdue items visibly across the ward board even during brief network drops.
* **Shift-over-Shift Delta Diff:** Automatically highlight what changed since the previous sign-out (new red flags, resolved holds, overdue re-checks, unacknowledged transfers).

### Non-Goals (V1)
* Replacing a full hospital Electronic Health Record (EHR) or computerized physician order entry (CPOE) system.
* Storing raw patient-identifying media or unredacted national ID numbers (V1 supports ward bed codes and de-identified initials/internal MRN hashes).
* Automated diagnosis or treatment dosing recommendations.

---

## 3. Target Users & Core Jobs-to-be-Done
1. **Outgoing Clinicians / House Officers:** Need to finalize an accurate, complete sign-out in under 5 minutes per bay without repeating unresolved tasks in multiple places.
2. **Incoming Clinicians / Shift Leads:** Need an immediate view of *who is unstable right now*, *what checks are due in the next 60 minutes*, and *what changed since the last shift*.
3. **Charge Nurses / Unit Supervisors:** Need real-time visibility into unacknowledged handoffs and breached re-assessment SLAs before bottlenecks become adverse events.

---

## 4. Functional Requirements

### Module A: Structured SBAR Handoff Schema
* **FR-A1 (Mandatory Continuity Fields):** Every active patient card records:
  * **Header:** `bed_code`, `patient_ref` (internal/de-identified token), `acuity_tier` (`RED_FLAG` | `WATCH` | `STABLE`), `current_owner_id`.
  * **S (Situation):** Primary active clinical problem (concise, max 200 chars).
  * **B (Background):** Concise relevant context/allergies/working diagnosis.
  * **A (Assessment):** Latest trend note and stability direction (`WORSENING` | `UNCHANGED` | `IMPROVING`).
  * **R (Recommendation & Triggers):** Ordered list of `pending_actions` and explicit `if_then_triggers` (e.g., *condition*, *threshold*, *escalation_target*).
* **FR-A2 (Immutable Revisions):** Editing a card creates a new versioned snapshot (`card_version`) rather than overwriting prior shift history, enabling exact shift-over-shift diffs.

### Module B: Escalation SLA & Ownership State Machine
* **FR-B1 (Handoff Ownership States):** Each handoff transfer transitions strictly through:
  * `DRAFT` → `PENDING_ACK` → `ACCEPTED` (ownership transfers to incoming clinician)
  * `PENDING_ACK` → `DISPUTED` (incoming clinician flags missing info / unclear trigger; stays visible to outgoing owner and charge nurse)
  * `ACCEPTED` → `CLOSED` (requires explicit closure reason and actor ID).
* **FR-B2 (Escalation Timer States):** Each `pending_action` attached to a card carries a `due_at` timestamp and transitions deterministically:
  * `SCHEDULED` → `DUE_SOON` (≤ 10 min remaining) → `OVERDUE_ESCALATED` (past `due_at` with no completion event) → `COMPLETED` or `DEFERRED` (with mandatory rationale).
* **FR-B3 (Red-Flag Closure Guard):** A `RED_FLAG` card or trigger cannot move to `CLOSED` without an explicit acknowledgment record, timestamped actor ID, and non-empty resolution rationale.

### Module C: Offline-First Sync & Shift Delta Diff
* **FR-C1 (Offline Outbox):** Ward actions (new card, action completion, acknowledgment, deferral) write immediately to IndexedDB with client-generated `idempotency_key` UUIDs and replay safely upon reconnect.
* **FR-C2 (Real-Time Ward Board):** When online, Server-Sent Events (SSE) or WebSockets broadcast SLA transitions and newly accepted handoffs to all active screens in the same `ward_id`.
* **FR-C3 (Shift Delta Diff View):** Comparing `Shift N-1` vs. `Shift N` cleanly separates: `NEW_RED_FLAGS`, `UNACKNOWLEDGED_CARRYOVERS`, `OVERDUE_ACTIONS`, `COMPLETED_ACTIONS`, and `ACUITY_CHANGES`.

---

## 5. Non-Functional Requirements & Reliability
* **Low-Latency Ward UX:** Cached PWA loads in under 500 ms; local card creation/acknowledgment feels instant (optimistic UI backed by IndexedDB).
* **Append-Only Auditability:** `handoff_events`, `acknowledgments`, and `sla_events` forbid `UPDATE` and `DELETE` via database role permissions.
* **Conflict Transparency:** If two clinicians update the same card offline simultaneously, the server preserves both snapshots and flags a `SYNC_CONFLICT_REVIEW` notice rather than silently dropping the older edit.
* **Privacy Hygiene:** Supports strictly de-identified bed codes and internal reference tokens; no sensitive personal identifiers are required for V1 operation.

---

## 6. Technical Architecture & Core Invariants

### Recommended Stack
* **Frontend (Offline-First PWA):** Next.js App Router, TypeScript, Tailwind CSS, Dexie.js (IndexedDB outbox + local SLA countdown engine).
* **Backend & Sync API:** Node.js/TypeScript Route Handlers with SSE live updates and a lightweight scheduled SLA-sweep worker.
* **Database:** PostgreSQL enforcing foreign keys, strict status `CHECK` constraints, row-level locking (`SELECT ... FOR UPDATE`), and append-only audit tables.

### Core Schema (High-Level)
* `wards` (`id`, `code`, `name`, `created_at`)
* `shifts` (`id`, `ward_id`, `label`, `started_at`, `ended_at`, `outgoing_lead_id`, `incoming_lead_id`)
* `handoff_cards` (`id`, `ward_id`, `bed_code`, `patient_ref`, `acuity_tier`, `current_owner_id`, `status`, `card_version`, `sbar_json`, `updated_at`)
* `handoff_transfers` (`id`, `card_id`, `shift_id`, `from_user_id`, `to_user_id`, `state` [`PENDING_ACK` | `ACCEPTED` | `DISPUTED`], `idempotency_key` UNIQUE, `created_at`)
* `acknowledgments` (`id`, `transfer_id`, `card_id`, `actor_id`, `action` [`ACCEPT` | `DISPUTE` | `CLOSE_RED_FLAG`], `rationale`, `created_at`)
* `sla_actions` (`id`, `card_id`, `title`, `if_then_trigger`, `due_at`, `state` [`SCHEDULED` | `DUE_SOON` | `OVERDUE_ESCALATED` | `COMPLETED` | `DEFERRED`], `completed_at`, `rationale`)
* `handoff_events` (`id`, `card_id`, `event_type`, `payload_json`, `actor_id`, `idempotency_key` UNIQUE, `created_at`)

### Non-Negotiable Testable Invariants (TDD Targets)
1. **Invariant 1 (Red-Flag Closure Gate):** *No `handoff_card` with `acuity_tier = 'RED_FLAG'` may transition to `CLOSED` unless an immutable `acknowledgments` row with `action = 'CLOSE_RED_FLAG'`, valid `actor_id`, and non-empty `rationale` is committed in the same transaction.*
2. **Invariant 2 (Explicit Ownership Transfer):** *`current_owner_id` on a `handoff_card` never changes on `PENDING_ACK` or `DISPUTED`; it updates atomically only when a `handoff_transfers` row transitions to `ACCEPTED`.*
3. **Invariant 3 (Offline Replay Idempotency):** *Replaying an identical offline outbox batch of `handoff_events` or `sla_actions` updates N times produces exactly one audit event and zero duplicate SLA escalations.*

---

## 7. Success Metrics (Pilot Phase)
* **Acknowledgment Completeness:** 100% of `RED_FLAG` handoffs explicitly accepted or disputed within 15 minutes of shift cutover.
* **SLA Visibility:** Zero silently dropped overdue re-assessments across simulated network disconnects.
* **Sign-Out Speed:** Median SBAR card creation or shift update under 45 seconds per patient.

---

## 8. Two-Week MVP Roadmap
* **Days 1–3 (Schema, State Machines & Core Invariants):** PostgreSQL schema, append-only `handoff_events`/`acknowledgments`, ownership & SLA state-machine guards, and automated TDD tests enforcing Invariants 1, 2, and 3.
* **Days 4–7 (Offline-First SBAR Board):** Next.js PWA + Dexie.js outbox sync, structured SBAR card composer, `if/then` trigger editor, and optimistic conflict flagging.
* **Days 8–10 (Escalation Watchdog & Live Feed):** Local + server SLA countdown sweep (`SCHEDULED` → `DUE_SOON` → `OVERDUE_ESCALATED`), SSE ward-board updates, and explicit acknowledge/dispute modal.
* **Days 11–14 (Shift Delta Diff & Demo Harness):** Shift-over-shift comparison view, printable shift sign-out summary, and a scripted offline-disconnect demo proving zero lost red flags across reconnection.
