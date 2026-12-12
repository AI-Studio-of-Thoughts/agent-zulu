# Agent Zulu — Repository Audit Report

| | |
| --- | --- |
| **Report date** | 12 December 2026 |
| **Audited branch** | `main` |
| **Last commit audited** | [`0562b7e`](https://github.com/AI-Studio-of-Thoughts/agent-zulu/commit/0562b7e8dab4cedc793a5c0d4555b121da5d3142) — 28 March 2026, 23:41 SAST — "Improve vision: faster frame rate (3s) and more detailed object identification" |
| **Last merge commit** | [`2d430b6`](https://github.com/AI-Studio-of-Thoughts/agent-zulu/commit/2d430b6a2c6c1e0adb697ba6f127a179aee898d2) — 12 March 2026 — "Implement Generative UI system" (gpt-engineer-app[bot]) |
| **Time since last commit** | **259 days (about 8.5 months)** with no activity |
| **Time since last merge** | **275 days (9 months)** |
| **Audit type** | Read-only static source review. No live testing. |
| **Live document** | [Agent Zulu — Repository Audit](https://claude.ai/artifact/G1bLxcWi8BpGF9JqCvKqEY) |
| **Remediation** | See [`RESCUE_PLAN.md`](./RESCUE_PLAN.md) |

> **Why the dates matter:** this audit describes the code as it was left on 28 March 2026. Over the 8.5 idle months the
> AI endpoints stayed publicly reachable, dependencies were never updated, and no CI ran. Every finding below should be
> assumed live in production until it is proven fixed.

---

## 1. Executive summary

**Agent Zulu is not ready for real users.** Every one of its 11 Vercel API endpoints can be called by anyone on the
internet without signing in. That includes five endpoints that spend Anthropic credit, three of them on Claude Opus.
The client can also rewrite their system prompts.

The architecture is worth keeping. The cockpit/engine split behind `AgentBackendAdapter` is sound, telemetry is opt-in
and off by default, and the community data path strips payloads to an allowlist of non-identifying keys.

This audit verifies an earlier report against the code and adds six issues that report missed:

- **Mute does not stop the microphone.** The mute button sets the agent's playback volume to zero. The ElevenLabs SDK
  opens its own microphone stream, which the app never touches.
- **Cross-user prompt injection.** Anyone can write rows to `community_logs`, and text from those rows is placed into
  the system prompt of other users' Opus reflections.
- **Client-controlled system prompts.** `memory_context` and `goals_context` are joined straight onto the server's
  system prompt, so the endpoints work as a general-purpose Claude proxy.
- **A legacy Supabase project may still expose data.** A migration makes `session_logs` readable by anyone, and the
  Supabase public (anon) key is in git history.
- **Analytics has no admin check.** Any signed-in user can open `/analytics` and see every user's session logs.
- **The cloud-to-local vision fallback never triggers.** It is effectively dead code.

| Area | Rating |
| --- | --- |
| Architecture | Sound; worth keeping |
| Security | 2 Critical, 5 High |
| Privacy (POPIA) | Not ready; consent is enforced only in the browser |
| Engineering reliability | Needs fixes (fallback, lifecycle, stale tool state) |
| Testing and CI | None (one placeholder test, zero CI runs) |
| Production readiness | **Not ready.** Close Phase 0 before any public traffic. |

Build, lint, typecheck and tests were **not run**. Installing the repository's dependencies was blocked in the audit
environment, so every finding comes from reading the source.

## 2. Scope, method and repository snapshot

| Attribute | Verified state |
| --- | --- |
| Repository | AI-Studio-of-Thoughts/agent-zulu, public |
| Created / last push | 8 March 2026 / 28 March 2026 |
| Commits | 240: 227 by gpt-engineer-app[bot] (Lovable), 12 by the owner, 1 by Lovable |
| Merge commits | 40; the last one is `2d430b6` (12 March 2026) |
| Commit timing | 200 of 240 commits landed on 8 March 2026 |
| Branches | 1 (`main`); the branch API reports `protected: false` |
| CI | No `.github/` directory; GitHub Actions reports 0 runs |
| Releases / licence | None / none declared |
| Deployment | Vercel (agent-zulu.vercel.app): SPA plus `api/` serverless functions |
| Source size | About 6,700 lines of app code, excluding `components/ui` |

**Not done:** `npm ci`, build, lint, `tsc`, tests, `npm audit`, any live endpoint probing, and any inspection of the
Vercel, Neon, Supabase, Clerk or ElevenLabs consoles.

## 3. Verification of the prior audit

Of the prior report's 20 register entries, 13 are confirmed as stated, 6 are confirmed with a corrected severity or
scope, and 1 rests on a wrong premise.

| Prior ID | Prior claim | Verdict | Correction |
| --- | --- | --- | --- |
| SEC-001 | `/api/session-logs` unauthenticated | Confirmed, wider | The UI route also lacks an admin check (Z-02) |
| SEC-002 | Ingestion unauthenticated, `user_id` spoofable | Confirmed | Feeds a cross-user prompt injection path (Z-05) |
| SEC-003 | AI endpoints unauthenticated | Confirmed, understated | Clients also control the system prompt (Z-01) |
| SEC-004 | Wildcard CORS | Confirmed | The prior report rated it High in the body and Medium in the register; Medium is right |
| SEC-005 | Unvalidated AI tool execution | Overstated today | All 13 handlers touch only UI or local storage and coerce their parameters. The real defect is stale handler state (Z-11) |
| SEC-006 | Weak request validation | Confirmed | — |
| SEC-007 | Privacy governance gaps | Confirmed | Telemetry is off by default (credit); the "no PII" comment is inaccurate (Z-07) |
| I-001 | Two live backends | Wrong premise | The frontend no longer references Supabase. It is legacy, but its deployed state is unknown (Z-06) |
| I-002 | Three lockfiles | Confirmed | — |
| I-003 | TypeScript strictness off | Confirmed | Rated Medium here |
| A-001 | Docs drift | Confirmed, wider | `ARCHITECTURE.md` describes Gemini through a Lovable gateway; the code calls Claude directly |
| ENG-001 | `destroy()` doesn't await `disconnect()` | Confirmed | Low impact |
| ENG-002 | Latency mismeasured | Confirmed, worse | Local fallback can never activate (Z-08) |
| DATA-001…004 | Isolation, payloads, consent, ownership | Confirmed | — |
| QA-001 | No meaningful tests | Confirmed | Only `src/test/example.test.ts` |
| GOV-001, GOV-002 | Branch protection, CI | Confirmed | Verified with the GitHub API |

## 4. Architecture assessment

The design is sound, but the trust boundary sits in the wrong place. Clerk protects React routes in the browser, while
every server function trusts whoever calls it. The frontend never sends a Clerk token, and no handler checks one.

```
Browser (React SPA) ── Clerk ProtectedRoute gates "/" and "/analytics" only
   │  fetch, no token
   ▼
Vercel /api/* (11 functions, no auth, CORS *) ◄── anyone on the internet
   ├── Anthropic Messages API (Haiku 4.5, Sonnet 4.6, Opus 4.6)
   └── Neon Postgres (session_logs, community_logs)
Browser ──audio──► ElevenLabs ConvAI (its own mic stream; calls client tools)
Supabase project (legacy, unused by the app; session_logs SELECT open)
```

**Worth keeping:** the `AgentBackendAdapter` contract (`src/protocol/types.ts:148`), provider keys kept on the server,
forced `tool_choice` with `additionalProperties: false`, local-first memory, the bounded offline outbox and the
motion-adaptive frame rate.

**Structural problems:** no server-side identity; consent lives only in `localStorage`; legacy `supabase/` code;
`GeminiVisionAdapter` actually calls `claude-sonnet-4-6`.

## 5. Technology stack, build and infrastructure

| Layer | In use | Observation |
| --- | --- | --- |
| Voice | `@11labs/client` ^0.2.0 | `@elevenlabs/react` ^0.14.1 is also declared |
| Reasoning | Anthropic Messages API over raw `fetch` | No SDK, no retries, no timeouts beyond Vercel's 30 s |
| Models | `claude-sonnet-4-6`, `claude-opus-4-6`, `claude-haiku-4-5-20251001` | Hard-coded in five files |
| Database | Neon, `@neondatabase/serverless` | Parameterised queries (no SQL injection seen) |
| Hosting | Vercel SPA + `api/` | `vision-shadow` waits for three models |
| Legacy | Supabase project `utsnokelncheyfbhmsrs` | 7 functions, 4 migrations, `verify_jwt = false` on 3 functions |
| Package managers | `package-lock.json`, `bun.lock`, `bun.lockb` | Pick one |
| TypeScript | `strict: false`, `strictNullChecks: false`, `noImplicitAny: false` | Most API code is typed `any` |

## 6. Security findings

Line numbers refer to commit `0562b7e`.

### Z-01 · Critical · The AI endpoints are an open, prompt-controllable Claude proxy
`api/vision-reasoning.ts:56`, `api/sovereign-heritage.ts:77`, `api/specialist-delegation.ts:25-42`,
`api/sovereign-reflection.ts:46-81`, `api/vision-shadow.ts:50`. There is no authentication, rate limit or quota.
`memory_context` and `goals_context` are appended onto the **system prompt**. `context[]` messages pass through with any
role and any content. Opus runs on two endpoints, and `vision-shadow` calls three models per request.
**Impact:** unbounded spend, and the owner's key used for any purpose.

### Z-02 · Critical · Session logs are readable by anyone
`api/session-logs.ts:13-19` returns the latest 500 rows, including `payload` and `user_id`, with no authentication.
`src/pages/Analytics.tsx:42` shows them to any signed-in user; `isAdmin` is never checked.

### Z-03 · High · "Mute" does not stop the microphone
`src/components/AgentInterface.tsx:560-567` disables tracks on the app's own stream, which is never passed to
ElevenLabs. `ElevenLabsAdapter.setMicMuted` (`src/protocol/adapters/elevenlabs.ts:153-157`) calls
`setVolume({volume: 0})`, which silences the agent's playback, not the user's input. This should be confirmed in a
browser.

### Z-04 · High · Unauthenticated, spoofable telemetry ingestion
`api/log-session.ts:12-20` and `api/log-community.ts:12-27` accept any JSON. `user_id` comes from the request body, and
nothing limits size.

### Z-05 · High · Cross-user stored prompt injection
`api/sovereign-reflection.ts:50-66` writes the attacker-writable `event_type`, `region` and `language` fields from
`community_logs` into other users' Opus system prompts.

### Z-06 · High · The legacy Supabase project may still expose data
Migration `20260308185815` adds `FOR SELECT USING (true)` on `session_logs`. A `.env` holding the Supabase URL and anon
key was committed in `0cc33f7` and only removed in `3741250`. `verify_jwt = false` is set on 3 AI functions. Whether the
project is still live was not verified.

### Z-07 · High · Privacy claims don't match the data collected
The telemetry loggers send free-text model descriptions of what the camera sees, together with `user_id`. The device
hash is a stable fingerprint: pseudonymous, not anonymous. *Credit:* both flags default to `false`, and the community
path allowlists its keys.

### Z-09 · Medium · Wildcard CORS (`api/_cors.ts:4`)
### Z-10 · Medium · No request schemas or size limits (`frame_base64`, `context`, arrays)
### Z-13 · Medium · `err.message` returned to clients by every handler
### Z-14 · Medium · The database connects as `neondb_owner` (`.env.example:11`)
### Z-16 · Low · Token, stats and weather endpoints are unauthenticated

## 7. Application engineering and reliability

- **Z-08 · High · The vision fallback is dead code.** `VisionLoop.tsx:210-238` measures how long the synchronous call
  takes (about 0 ms), so it always clears the timeout and `setLocalMode(true)` is unreachable. HTTP errors are
  swallowed in `gemini-vision.ts:137-148`.
- **Z-11 · Medium · Voice tools use stale settings.** `elevenlabs.ts:82-92` captures the handlers once, at connect.
  With memory turned off mid-session, the voice agent still saves memories. `complete_milestone` ignores
  `memoryEnabled`.
- **Z-12 · Low · Lifecycle gaps.** `destroy()` doesn't await `disconnect()`, there are no `AbortController`s, and
  adapters are swapped while one may still be connected.
- **Z-15 · Low · Three stacked throttles drop frames silently.** The comments state intervals (2 s / 10 s) that differ
  from the constants (6 s / 15 s).
- **Z-17 · Low · Shadow comparison** adds 3 more model calls to every frame, with no sampling.

## 8. Data architecture and privacy (POPIA)

| Data | Where it goes | Who can read it | Gap |
| --- | --- | --- | --- |
| Camera frames | Vercel → Anthropic | Anthropic (processor) | No disclosure of the cross-border transfer |
| Microphone audio | Browser → ElevenLabs | ElevenLabs | Mute doesn't stop it (Z-03) |
| Memories, goals, settings | `localStorage` | Any script on the origin | Unencrypted; shared across accounts on one browser |
| Session telemetry | Neon `session_logs` | **Anyone** (Z-02) | `user_id` + free text; no retention |
| Community telemetry | Neon `community_logs` | Aggregates public | Device fingerprint; consent checked only in the client |
| Legacy telemetry | Supabase | **Anyone with the anon key** (Z-06) | Unknown contents |

## 9. Testing, CI and governance

The only test asserts `true === true`. There is no CI and `main` is unprotected. 227 of 240 commits were made by a
bot. There is no licence, `SECURITY.md`, changelog or release.

## 10. Findings register

| ID | Finding | Severity | Phase |
| --- | --- | --- | --- |
| Z-01 | Open Claude proxy; client controls the system prompt | Critical | 0 |
| Z-02 | Session logs readable by anyone; no admin check | Critical | 0 |
| Z-03 | Mute doesn't stop the mic stream to ElevenLabs | High | 0 |
| Z-04 | Unauthenticated, spoofable telemetry ingestion | High | 0 |
| Z-05 | Cross-user prompt injection via `community_logs` | High | 0 |
| Z-06 | Legacy Supabase: open `SELECT`; `.env` in history | High | 0 |
| Z-07 | Telemetry holds personal info; device fingerprint | High | 2 |
| Z-08 | Vision fallback can never activate | High | 3 |
| Z-21 | No tests, no CI, `main` unprotected | High | 0, 4 |
| Z-09 | Wildcard CORS | Medium | 0 |
| Z-10 | No request schemas or size limits | Medium | 1 |
| Z-11 | Voice tools keep stale settings | Medium | 3 |
| Z-13 | Internal error messages returned to clients | Medium | 1 |
| Z-14 | Database uses the owner role | Medium | 1 |
| Z-18 | TypeScript strictness off | Medium | 4 |
| Z-19 | Docs drift; legacy Supabase code in the repo | Medium | 1 |
| Z-20 | Three lockfiles | Medium | 1 |
| Z-12 | Adapter lifecycle | Low | 3 |
| Z-15 | Stacked throttles; comment drift | Low | 3 |
| Z-16 | Token, stats and weather endpoints unauthenticated | Low | 0 |
| Z-17 | Shadow comparison quadruples cost | Low | 3 |
| Z-22 | No licence, releases or SECURITY.md | Low | 4 |

## 11. Limitations

Every finding comes from reading the source; none was confirmed against the live deployment. These remain open:

- Is the Supabase project still live?
- How long does ElevenLabs keep transcripts and audio?
- Is anything in front of `/api/*` in Vercel?
- Does `main` build and pass lint and `tsc`?
- Which `@11labs/client` version resolves from the lockfile?

Nothing in the repository was changed during the audit.
