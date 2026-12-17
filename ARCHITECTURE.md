# Jobsettle OS — architecture for the working demo

## 1. Scope and decision boundary

Build a private, supervised demonstration for **Northline Mechanical**: one synthetic service request, one linked payment, seven product routes. This is a P05 proposal against [PRD 1.0.0, P04 revision 1](PRD.md) and [Design revision 2](DESIGN.md), not an implementation or release decision. The [discovery review](docs/client-discovery-review.md) records baseline provenance and open acceptance decisions. Keep the 4–8 hour estimate a timebox, not a promise: reassess at the first persisted journey or sooner if it cannot fit; do not cut scope without an owner decision.

## 2. Runtime and trust boundaries

Use the locked MAHORAGA Next.js standalone/Node runtime, strict TypeScript, existing pg pool and Python health probe. HTTP belongs in `src/app/`; keep clients limited to serializable view data and form state. Pure validation, date, cents and ranking rules belong in `src/domain/`; compose them at the server boundary with parameterized SQL. No business worker, messaging provider, payment API, new dependency or external identity service. Keep anonymous dynamic `/api/health` read-only with the existing 2.5 s / 4 KiB ping and safe 503 on either dependency failure.

Local secrets come only from ignored `.env`; never create or load `.env.local`. `DATABASE_URL` is pooled Neon for application traffic; `DATABASE_URL_UNPOOLED` is direct Neon for authorized administrative operations, never a runtime fallback. Retain verified TLS and bounded process pool. Use disposable PostgreSQL with separate credentials for tests and CI, never either client URL. Do not change environment files during planning.

For local presentation bind to loopback; a fresh browser must still authenticate. Exchange a maintainer-provisioned demo access secret over a same-origin POST for an opaque random session. Store only a token digest server-side with actor, business, operator permission, expiry and revocation; use an HttpOnly, SameSite=Strict cookie (Secure over HTTPS). Reject cross-origin mutations. Rate-limit entry attempts and fail closed without configuration. Check authorization and current run on **each** request, including command reconciliation; do not trust IDs, roles or tenant selection from the browser. Owner and prospect share the supervised operator session. Revoke/expire server-side, discard private views/drafts and require re-entry. No account management or public customer links.

## 3. Persistence, isolation and deterministic fixture

Use PostgreSQL for business, customer, inquiry, quotation, job, invoice, payment and activity. A business points to one active run; scope child keys, unique constraints, foreign keys, commands, searches, joins and totals by business and run. Private responses are not shared-cacheable. Enforce one quote per inquiry, one job per accepted quote and one invoice per completed job. Persist integer cents (positive, at most 99,999,999 per document); use exact aggregate arithmetic. Derive invoice status/balance from its amount less committed payments; no secondary mutable money ledger.

Only an out-of-band maintainer may initialize/reset a named synthetic environment. Match explicit target, environment designation and independently provisioned DB-side marker **before** writing; refuse production or mismatch. Lock the business, build the replacement graph and switch the active run in one transaction. Mutations must serialize with this switch. A request carrying an old run gets 409 even if the display ID repeats. Failed reset leaves the prior run intact. No auto-seed on an empty read.

**D0 fixture definition.** Use the amounts, dates, contacts and stages explicitly given in PRD §6 first. Clock = 2026-12-15 12:00 UTC, USD, response limit = 4 hours. I01 is Cedar Court / Rooftop unit repair; Q01 is Linden Works / Air handler service. For remaining roots use the exact name and service formed by appending a space and the root display ID to these family stems:

| Root family | Customer stem | Service stem |
| --- | --- | --- |
| Inquiry | Birch Court | Vent inspection |
| Quote | Alder Works | Air balance |
| Job | Maple Yard | Pump service |
| Invoice | Willow Hall | Valve repair |
| Historical control | Elm Depot | Unit inspection |

Use the lowercase root ID at `demo.example` for unspecified contact addresses. Reserve HC01, HC02 and HC03 for the rejected quote, expired quote and paid $900 invoice respectively (historical quote-only controls both $500). Each root has its own customer; ancestors inherit that customer's service and price. Give ancestors display IDs of the form root ID + hyphen + entity prefix, e.g. V01-J, V01-Q, V01-I; use a separate NEW-prefixed sequence for new records. This makes repeated resets visually identical without reusing run identity. For unspecified historical timestamps use December 2026 UTC: inquiry received 1st 08:00, response 09:00, qualification 10:00; issue/send quote 2nd 09:00, historical follow-up date 3rd; historical decision 4th 09:00, schedule/start job 5th 09:00, complete 6th 12:00, invoice 7th 09:00, control due 9th, control paid 10th 09:00. Apply only milestones reached and prefer explicit PRD overrides (e.g. J01–J06 completion). Seeded ancestors and control receipts do not enter since-reset Impact. Keep factual real event times separate from demo dates; normalize volatile timestamp display only for deterministic comparisons, not audit storage.

## 4. Command, concurrency and failure contract

Named server commands enforce New → Contacted → Qualified → Quoted → Closed; Draft → Sent → a single terminal decision; Pending → Scheduled → In Progress → Completed → Invoiced. No generic status setter. Confirmation carries target, presented run/version and a stable submission reference. On a single checked-out client: begin, guard active scope, serialize the reference/target, look up prior success, compare normalized operation/actor/input, then check version, state, dates and balance. Identical replay returns the stored receipt before a stale-version rejection; changed intent with the same reference conflicts. On first success persist linked writes, immutable activity, any resolved occurrence and receipt together; commit, then refresh affected views. Roll back on any failure and always release the client.

Serialize invoice payments on the invoice row and recalculate balance inside that lock. Freeze sent prices; job creation, inquiry closure and quote decision are one transaction, as are job billing and invoice issue. Each successful operation records real UTC, demo time, sequence, actor, reference, entity, simulation, result and event-time cents where relevant; never store message bodies, clipboard or contacts in events. Unknown commit outcome is not a failed save: look up the original authorized reference, show the receipt or retry the identical command. Never silently reissue a new intent.

Return safe field errors (422), denial (401/403), unavailable record (404), stale/conflicting command (409) or unavailable data (503). Keep recoverable drafts only within the same authorized run. Test with disposable DB disconnect/restart, failing audit and suppressed post-commit response, not a client database.

## 5. Queries, tasks and financial measures

Use a shared scoped predicate per card and drill-down. Compute total count/value before paging. Search Actions and the four record lists with trimmed case-insensitive literal substring on ID, customer or service AND the selected status/type; page size 20, maximum 100. Sort records by display ID. Overview and Actions use one ranked query: tier descending, overdue seconds descending (floor at zero), current cents descending (zero for inquiries), prefixed ID ascending. Use PRD §4 eligibility and UTC boundaries; exact due is not late, 48 hours is tier 2. Overdue invoices start the day **after** due. D0 top five: I01, V01, Q01, Q02, Q03.

Derive open tasks from sources. Store resolution on the committing source event with unique business/run/type/source/due occurrence. Maintainer can set the 1–72 whole-hour limit outside product UI; recompute unanswered deadlines without emitting response/resolution events. Rescheduling a due quote closes its old occurrence; the new date becomes eligible only when reached. Partial settlement does not resolve collection. Impact sums accepted and issued event-time cents and distinct recorded receipts in the active run; only receipts are cash. Never add exposures, commitments and cash.

## 6. Ticket execution and evidence convention

The [manifest](.github/traceability.json) is the machine-readable dependency and test-path index; [STATUS](STATUS.md) alone tracks execution. Each ticket in §8 owns the A/B/C cases and proof under its listed PRD IDs, using separate D0 resets unless the PRD specifies otherwise. Where IDs recur, the earlier ticket proves the underlying contract and the later one its real caller or cross-route result. Planned paths are not existing proof. Run mapped unit/DB tests with the repository runner against a disposable target; wire product integration/browser checks into normal verification, without replacing any inherited check. Use the full Local Gate at closure and Release for security changes; record exact commands, candidate and observations in STATUS. Follow §7 for every visual ticket and §9 for acceptance and recovery.

## 7. UI architecture and Design MAX activation

Activate UI mode for PRD §§5 and 9. Use the [design matrix](DESIGN.md) for route states, comparison widths and focus behavior. Product route group only: light semantic tokens including portals, system type, native controls and existing Lucide. Preserve the starter fixture outside navigation and production. Put shareable selection in scoped record references, never contacts in URLs. Restore search/page/scroll and focus to the actual initiating card or row, then nearest row or heading if resolved.

| Product route | Operator task | Observable acceptance |
| --- | --- | --- |
| `/` | Reconcile exposure and open a filtered list | 14 New; 18 / $24,500 pending; 6 / $4,200 unbilled; 9 / $12,800 overdue |
| `/actions` | Open source detail with reason | 35 D0 occurrences; Back restores list context |
| `/inquiries` | Respond, then qualify | I01 response removes one unanswered; qualification does not remove another |
| `/quotations` | Prepare, mark sent, follow up, simulate decision | Q01 acceptance creates one $2,500 job; preview cancel does nothing |
| `/jobs` | Schedule and complete work, issue invoice | Billing J01 leaves 5 / $3,000 unbilled |
| `/invoices` | Review, record and reconcile payment | V01 $400 receipt leaves $600; second confirmation cannot replay as a new payment |
| `/impact` | Explain current run and open source history | Guided run: $1,200 at each separate stage; three resolutions, 34 open |

Every route carries Jobsettle OS, Northline Mechanical, clock and synthetic disclosure. Show “Simulated decision” and “Record only · no charge” at their decision points. At 390/768/1440 px compare actual client renders using mapped Playwright `toHaveScreenshot` tests, fixed locale/UTC, reduced motion and private evidence. Mask contacts; suppress sensitive traces, not behavior assertions. Test empty, no-match, loading, failure, denial, stale and uncertain states independently. Check keyboard, screen reader, 200% zoom, forced contrast and dark OS preference. Require axe and human review per DESIGN §§6–8; follow the [visual review runbook](docs/runbooks/visual-review.md) for explicit baseline approval, never auto-update in verification.

## 8. Dependency-ordered implementation tickets

### T01 — Marked database and reproducible D0

Maintainer only: versioned SQL under `db/`, explicit local setup/reset under `scripts/`, existing `src/server/db.ts` adapter. Seed the §3 graph and verify the active pointer and all four totals across two resets. Test a second business, mismatched marker, interrupted reset and unchanged sentinels; preserve health 200 → 503 → 200.

Acceptance: PRD-03-002, PRD-03-003, PRD-06-001, PRD-06-004, PRD-07-001. Planned proof: `tests/demo-reset.integration.test.ts`, `tests/health.test.ts`.

### T02 — Presenter access and scoped reads

`src/server/session.ts`, `src/app/api/session/route.ts`, private route layout and access form. Maintainer provisions/revokes; operator reads only within bound scope. Test anonymous direct requests, expiry, revocation, cross-business lookup and missing configuration. Compare fresh access prompt with denied deep link: neither renders private data. Run Release for this security change.

Acceptance: PRD-02-001, PRD-02-003, PRD-03-001, PRD-09-001. Planned proof: `tests/demo-access.integration.test.ts`, `tests/e2e/access.visual.spec.ts`.

### T03 — Transaction and command contract

`src/domain/` amount/date parsers, `src/server/commands.ts` and scoped operation-result lookup. Authorized operator only. Exercise §4 on disposable rows with independent connections: serialize competing writes; fail between state and audit, then retry; replay success despite obsolete version, reject changed payload. Financial routes below must repeat these tests on their real commands.

Acceptance: PRD-06-002, PRD-06-003, PRD-06-005, PRD-06-006, PRD-08-002, PRD-08-005, PRD-08-006. Planned proof: `tests/command-rules.test.ts`, `tests/command-replay.integration.test.ts`.

### T04 — Shared product frame and list controls

`src/app/(demo)/layout.tsx`, product-scoped styles, `src/components/` menu, list and dialog. Operator only. Verify D0 list controls on a protected surface, AND predicates, 21 matches across pages, resize with focus/draft retained. Compare the shell at all three widths and both OS preferences without changing the inherited fixture. Finish cross-route assertions in T10.

Acceptance: PRD-05-001, PRD-05-004, PRD-05-005, PRD-05-006. Planned proof: `tests/record-list.test.ts`, `tests/e2e/product-shell.visual.spec.ts`.

### T05 — Capture and qualify inquiries

`src/app/(demo)/inquiries/page.tsx`, inquiry command transport and server handlers. Operator captures/records response/qualifies; maintainer alone configures response limit. Prove invalid contact creates no customer; compare one invalid form and I01 detail with contacts masked. At exactly four hours show due, not late. Replay response: 14 → 13 New once, qualification changes no count.

Acceptance: PRD-04-002, PRD-04-011, PRD-04-012, PRD-08-001. Planned proof: `tests/inquiry.integration.test.ts`, `tests/e2e/inquiries.visual.spec.ts`.

### T06 — Quotations, follow-up and simulated decisions

`src/app/(demo)/quotations/page.tsx`, quote editor/preview, quote commands. Operator edits a single draft, marks sent, confirms follow-up, accepts/rejects in private preview or manually expires from Sent detail outside preview. Copy/Cancel/clipboard denial have no business effect. Capture preview and confirmation. Q01 acceptance creates one $2,500 job; competing/replayed decisions cannot create another. On separate D0 confirm follow-up once: next date 18 Dec, 34 open.

Acceptance: PRD-04-003, PRD-04-007, PRD-04-008, PRD-04-013, PRD-04-014, PRD-04-017, PRD-07-002. Planned proof: `tests/quotation.integration.test.ts`, `tests/e2e/quotations.visual.spec.ts`.

### T07 — Job progression and invoice issue

`src/app/(demo)/jobs/page.tsx`, job/billing commands and source detail. Operator schedules, starts, completes, then bills; refuse future start and out-of-order transitions. Compare completed and invoiced surfaces. Fail the audit write while billing J01: no invoice survives; retry yields one invoice and 5 / $3,000 unbilled with overdue unchanged.

Acceptance: PRD-04-004, PRD-04-015, PRD-08-002. Planned proof: `tests/billing.integration.test.ts`, `tests/e2e/jobs.visual.spec.ts`.

### T08 — Invoice settlement and receipt recovery

`src/app/(demo)/invoices/page.tsx`, payment review, command and result lookup. Operator records only; no charge. Test V01 $400 then $600, one receipt on replay, two $700 contenders, excessive amount, due-today boundary and loss of the post-commit response. Compare error, review, uncertainty and receipt. Trace I01 to its first persisted payment; reassess elapsed and remaining budget before continuing.

Acceptance: PRD-04-005, PRD-04-016, PRD-05-003, PRD-08-005, PRD-08-006. Planned proof: `tests/payment.integration.test.ts`, `tests/e2e/invoices.visual.spec.ts`.

### T09 — Overview, Action Center and Impact

`src/app/(demo)/page.tsx`, `actions/page.tsx` and `impact/page.tsx` in that group, scoped read models. Owner uses the same operator permissions. Share predicates between cards and lists. Compare D0 Overview, first five ranked actions, empty/error and post-journey Impact. Reconcile full filtered totals and distinct occurrences against SQL; partial payment changes rank/value, not resolution. Reconnect without reseeding.

Acceptance: PRD-01-002, PRD-02-002, PRD-04-001, PRD-04-006, PRD-04-009, PRD-04-010, PRD-04-018, PRD-08-004. Planned proof: `tests/projections.integration.test.ts`, `tests/e2e/overview-actions-impact.visual.spec.ts`.

### T10 — Seven-route walkthrough and candidate measurement

Exercise the seven product pages, details and links through Chromium and disposable PostgreSQL. Reviewer observes operator/prospect; include all PRD §1 checkpoints and the unaided cash explanation within 300 seconds. Collect §7 comparisons, manual accessibility findings and actual approvals. Time 20 successful warm production reloads after one warm-up at 1440 px; document environment and all samples, 19th fastest ≤2,000 ms to usable queue and cards.

Acceptance: PRD-01-001, PRD-01-003, PRD-01-004, PRD-05-002, PRD-05-003, PRD-05-004, PRD-05-005, PRD-05-006, PRD-09-002, PRD-09-003, PRD-09-006. Planned proof: `tests/e2e/journey.spec.ts`, `tests/e2e/jobsettle.visual.spec.ts`, `tests/e2e/overview-performance.spec.ts`.

### T11 — Local handover and candidate acceptance

Maintainer and second presenter use planned `docs/runbooks/jobsettle-demo.md` to start protected local Docker, identify D0, complete a timed rehearsal, handle failure and reset without SQL edits. Reviewer inspects proofs and unresolved findings; P19/P20 use the final commit, CI, image identity and rollback record under §9. Document conditional Render procedure only; do not deploy to prove local handover.

Acceptance: PRD-08-003, PRD-09-004, PRD-09-005, PRD-09-007, PRD-09-008. Planned proof: `tests/guardrails/recovery.test.mjs`, `tests/e2e/journey.spec.ts`.

## 9. Recovery, handover and release boundary

Keep the full MAHORAGA Git repair journal separate from business history. Preserve locks, dependency versions, current gates, archive references and original image provenance; the discovery Local result is not candidate certification. Use the [recovery contract](docs/traceability.md): bind the reviewer's validated public key with the approved plan, reserve before editing, stop after two unsuccessful attempts or earlier on stop conditions; P10 and signed reopening where required. Never reset history, bypass a check or self-authorize.

Fast is for iteration; Local adds real browser comparisons and fresh Docker smoke/failure/recovery. Release adds source, dependency and exact-image scans. P19 reviews actual PRD evidence, manual acceptance and second-presenter rehearsal. P20 checks final SHA, CI, exact digest, rollback and release-mode traceability after all tickets close. A passing local demo does not authorize hosting. Keep Render deferred until the project is finished **and** the owner explicitly approves deployment. Only then verify private access, isolated database, image and fallback; close access on failure and restore the prior approved digest only when safe. No tag, publication or deployment is part of these tickets.
