# Agent Zulu — Rescue Execution Register

This file is **the authoritative record** of the rescue: what was done, the evidence that proves it, and who approved
each gate. The [live findings register](https://claude.ai/artifact/G1bLxcWi8BpGF9JqCvKqEY) is only a supporting view.

| | |
| --- | --- |
| Plan | [`RESCUE_PLAN.md`](./RESCUE_PLAN.md) v1.1 (12 December 2026) |
| Audit | [`AUDIT_REPORT.md`](./AUDIT_REPORT.md): commit `0562b7e`, 28 March 2026 |
| Rescue baseline | `main` at `a29c9f3` (12 December 2026) |
| Owner | Sifiso Cyprian Shezi |

## How to use this register

- **Status values:** Proposed → In progress → Fixed (merged) → Verified (evidence attached). Blocked and Accepted risk
  are used when needed.
- **Evidence** must be something another person can check: a test name and CI run link, a `curl` transcript, a
  screenshot path under `docs/evidence/`, or an export file reference. "Done" or "works" is not evidence.
  **Never paste secret values** (keys, passwords, connection strings), not even partly.
- A row moves to **Verified** only with evidence. A gate is closed only by a signed entry in the [Approvals](#approvals)
  table.
- Update this file in the same PR as the change it records.

## Approvals

| ID | Decision | Evidence reviewed | Approved by | Date |
| --- | --- | --- | --- | --- |
| A-00 | Adopt `RESCUE_PLAN.md` v1.1 as the baseline; authorise **Day 0 and Phase 0 only** | v1.1 review record (§13) | Sifiso Cyprian Shezi | 2026-12-12 |
| A-G0 | Close Gate 0 (API security baseline); authorise Phase 1 and relax Vercel protection | Gate 0 checklist below | | |
| A-G1 | Close Gate 1 (backend baseline); authorise Phase 2 | | | |
| A-G2 | Close Gate 2 (data governance); authorise Phase 3 | | | |
| A-G3 | Close Gate 3 (operational reliability); authorise Phase 4 | | | |
| A-G4 | Close Gate 4: production release decision | | | |

## Owner decisions pending

| ID | Decision needed | Needed by | Decision | Date |
| --- | --- | --- | --- | --- |
| OD-1 | Node LTS line for CI and Vercel (22 or 24) | 0.1 | | |
| OD-2 | Global and per-user daily spend budgets (USD) | 0.4 | | |
| OD-3 | Anthropic console monthly limit (USD) | D-02 | | |
| OD-4 | Retention periods per table, and what happens to the Supabase data and exports | 2.4 | | |
| OD-5 | Licence (proprietary, Apache-2.0, AGPL-3.0 …) | 4.5 | | |

## Day 0 — immediate containment

| ID | Task | Finding | Owner | Status | Evidence | PR |
| --- | --- | --- | --- | --- | --- | --- |
| D-01 | Inventory production surfaces and credential *locations* | all | Sifiso | Proposed | | — |
| D-02 | Export Anthropic usage since March 2026; review it; set the monthly limit and 50% alert | Z-01 | Sifiso | Proposed | | — |
| D-03 | Vercel Deployment Protection, verified externally (production domain, preview, deployment URL) | Z-01, Z-02 | Sifiso | Proposed | | — |
| D-04 | Supabase: record state, export, drop open policies, pause (no deletion) | Z-06 | Sifiso | Proposed | | — |
| D-05 | ElevenLabs: record retention; set duration and concurrency limits; export usage | Z-03, Z-16 | Sifiso | Proposed | | — |
| D-06 | Neon baseline: row counts, sizes, date range; snapshot branch | Z-04 | Sifiso | Proposed | | — |
| D-07 | Rotate the Anthropic and ElevenLabs keys after D-03; confirm the old keys are rejected | hygiene | Sifiso | Proposed | | — |
| D-08 | Protect `main`: PR required, no force-push or deletion | Z-21 | Sifiso | Proposed | | — |

## Phase 0 — containment

| ID | Task | Finding | Owner | Status | Evidence | PR |
| --- | --- | --- | --- | --- | --- | --- |
| 0.1 | CI workflow on a pinned LTS Node; required check | Z-21 | | Proposed | | |
| 0.2 | Clerk token verification on all 11 handlers; `OPTIONS` first; `apiFetch` on the client | Z-01, Z-02, Z-04, Z-16 | | Proposed | | |
| 0.3 | Admin-only `session-logs` (server) and Analytics (UI) | Z-02 | | Proposed | | |
| 0.4 | Rate limits plus reserve/settle spend control; reconciliation ledger | Z-01 | | Proposed | | |
| 0.5 | Prompt boundary; tool-argument schemas (server and client) | Z-01 | | Proposed | | |
| 0.6 | Trusted ingestion: token `user_id`, `event_type` enum, size caps | Z-04 | | Proposed | | |
| 0.7 | Remove community text from the reflection system prompt | Z-05 | | Proposed | | |
| 0.8 | SDK verified; input mute fails closed; WebSocket and unit evidence | Z-03 | | Proposed | | |
| 0.9 | Remove CORS headers (same-origin only) | Z-09 | | Proposed | | |
| 0.10 | Delete `supabase/` from the repository | Z-06, Z-19 | | Proposed | | |

### Gate 0 checklist

- [ ] D-01 to D-08 are Verified.
- [ ] `scripts/gate0.sh` output is attached: every `/api/*` route returns `401` without a token, and `OPTIONS` returns
      `204` with no CORS headers.
- [ ] A non-admin token returns `403` on `/api/session-logs`.
- [ ] Tests 3, 4, 9 and 10 pass in CI (run link attached).
- [ ] The manual mute WebSocket check is recorded.
- [ ] Supabase is contained (screenshots attached).
- [ ] Sign-off is recorded as A-G0.

## Phases 1–4

Rows are added when Gate 0 closes, using the steps in `RESCUE_PLAN.md` §5–§8 and the same columns. 

| 2026-12-12 | A-00 signed: plan v1.1 adopted; Day 0 and Phase 0 authorised | Sifiso Cyprian Shezi |

## Change log of this register

| Date | Change | By |
| --- | --- | --- |
| 2026-12-12 | Register created from rescue plan v1.1 | Claude Code (for Sifiso) |
