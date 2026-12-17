# jobsettle-os · P03 discovery and P04 review

**Decision: proposed; awaiting owner approval.** Review of [PRD](../PRD.md) 1.0.0 / P04 revision 1 and [DESIGN](../DESIGN.md) revision 2. This is a document audit, not implementation evidence or the execution ledger.

## Initialization and verification evidence

- **Identity and Git:** Client slug `jobsettle-os`, product Jobsettle OS, fictional business Northline Mechanical. The client repository has one initial commit (`6a787aa`), not the starter's commit history. Package and lockfile identity, client task labels, runtime image naming and the [README](../README.md) use the client identity. MAHORAGA, Design MAX, recovery instructions and historical release references retain their original names.
- **Starter source:** No prior Local run tied to the exact supplied archive was established. Verified an independent extraction of `Certified-V4.1-APEX-MAHORAGA.zip` (SHA-256 `14bcefad23bf9e4f857b8d575fde82f55bf4ed29c483a96f2cb35b52f44b6d47`; archive commit comment `ae639dee72046f1f8e020f957fa0dfacb7c90dac`). The separate local Git snapshot `914457498066e0daac19638060a4852210a955d3` is not an upstream certification.
- **Untouched baseline result:** Installed locked dependencies and ran `node scripts/verify.mjs local`. Exit 0: 33 guardrail tests, 70 TypeScript tests, 5 Python tests and 6 browser tests passed. The built image passed health, database failure/recovery, non-root and fixture-exclusion checks. Image identity: `sha256:cd124fdfef320f30384ee110303f1ad1835975f6ae48e5a2e522f9d625283ac8`. The extraction remained Git-clean. This is Local verification, not a new Release or P02 certification.
- **Client environment:** One ignored runtime file, `.env`; the versioned example contains placeholders. The Next environment loader and application parser accepted the pooled Neon URL. Independent read-only `SELECT 1` probes succeeded on both pooled and direct connections with certificate verification. No client database was used for the starter gate. Clean local setup now targets `.env` and still rejects custom database settings or an overriding `.env.local` before executing commands. All 8 focused execution tests passed.
- **Client gate status:** Traceability and Design MAX checks both rejected the unplanned client checkout as expected: architecture, ledger, traceability mapping and activation metadata are not yet present. They belong to P05 after owner approval. No gate was bypassed and no product acceptance is claimed.

## Discovery and scope

The studio proposes a supervised, synthetic contractor demo. Northline Mechanical is the business; Jobsettle OS is the product. The operator works one service request from response to recorded payment. The prospect must then distinguish cash from overdue exposure within five minutes. No real messaging, signatures or charges. No contractor validation or measured revenue improvement has been established. Use English LTR, USD, UTC, system type, Lucide and a light monochrome product shell. No licensed brand assets are assumed. Native controls suffice; shadcn/ui is optional.

| Route | Acceptance anchor |
|---|---|
| / | Four exposure cards; five ranked actions with reasons; card totals match lists. |
| /actions | 35 D0 actions; top five I01, V01, Q01, Q02, Q03; preserve list state on return. |
| /inquiries | I01 response changes New count from 14 to 13; qualification is separate. |
| /quotations | Q01 acceptance produces one $2,500 job. Copy and cancellation have no financial effect. |
| /jobs | Only completed work can be billed. Billing J01 leaves 5 unbilled jobs worth $3,000. |
| /invoices | V01 partial payment leaves $600 outstanding and nine overdue invoices worth $12,400. |
| /impact | Eight-step guided run ends at one $1,200 recorded payment, $1,200 accepted, $1,200 issued, three resolutions, 34 open actions. |

## Requirement review

All 56 unique IDs have a rule, expected/adverse/recovery cases and a proof description (168 cases). These are prospective checks; none constitute product acceptance. PRD sections 1–9 and the eight design-template sections are present.

| Requirement | Reviewed behavior or risk |
|---|---|
| PRD-01-001 · Complete the operator journey | Walkthrough covers the persisted inquiry-to-payment chain; reload is required. |
| PRD-01-002 · Separate exposure, commitments and cash | Three financial stages are distinct. Adding them would triple-count one job. |
| PRD-01-003 · Finish a guided presentation in five minutes | 300 seconds includes the prospect’s explanation, not just UI clicks. |
| PRD-01-004 · Disclose simulated activity | Private preview and payment review have explicit simulation labels. |
| PRD-02-001 · Authorize each business operation | Operations require server checks; specify how presenter sessions are issued and revoked. |
| PRD-02-002 · Present the owner view in the same session | Owner is a view in the same session, not a second permission tier. |
| PRD-02-003 · Keep the writable demo private | Local binding alone is not the specified access prompt; hosted entry remains conditional. |
| PRD-03-001 · Isolate one business | Lists, totals, record links and caches need both business and active-run scope. |
| PRD-03-002 · Separate demo data from other environments | Target plus database-side marker must agree. A connection string alone is not reset authorization. |
| PRD-03-003 · Restore the presentation safely | Atomic replacement must also reject a stale run reference, even when display IDs repeat. |
| PRD-04-001 · Reconcile the four Overview cards | All four cards reconcile with the fixture; counts and amounts must not share a grand total. |
| PRD-04-002 · Capture a service inquiry | Capture requires valid synthetic contact and received time; preserve input on failure. |
| PRD-04-003 · Record a quotation decision | Accept, reject and manual expiry are terminal. Specify how the presenter finds expiry. |
| PRD-04-004 · Progress a job to completed work | Future schedules cannot start early; no billing before completion. |
| PRD-04-005 · Record manual invoice payments | The two V01 payments reconcile to $600 then $0; due-today is not overdue. |
| PRD-04-006 · Rank the Action Center reproducibly | Tier, age, cents and stable ID yield the five design examples; exact due is not yet late. |
| PRD-04-007 · Prepare an editable follow-up | Editing and copying are not sends and must not record follow-up. |
| PRD-04-008 · Simulate a customer decision | Simulation is private; cancellation and conflicting decisions have defined outcomes. |
| PRD-04-009 · Report impact since reset | Seed ancestors excluded; preserve event-time values, not current mutable prices. |
| PRD-04-010 · Open the matching records from each card | Drill-down must clear incompatible search and total all matches, not one page. |
| PRD-04-011 · Flag unanswered inquiries against the response limit | Changing the response limit moves deadlines; specify occurrence identity across a setting change. |
| PRD-04-012 · Record a response and qualify the request | Respond before qualifying; only the first transition changes unanswered count. |
| PRD-04-013 · Prepare and mark a quote sent | One draft per inquiry. Marking Sent freezes price and can add a due occurrence. |
| PRD-04-014 · Create exactly one job on acceptance | Acceptance, inquiry closure, audit and job creation must be atomic. |
| PRD-04-015 · Issue one invoice per completed job | Unique invoice, amount copied from completed job, invoice and job status committed together. |
| PRD-04-016 · Determine overdue balances at the day boundary | Compare UTC dates; payment status and overdue eligibility are different facts. |
| PRD-04-017 · Confirm a follow-up explicitly | Confirmation, not copy, advances follow-up three calendar days; replay must not advance it twice. |
| PRD-04-018 · Resolve actions through source transactions | Partial payments retain the occurrence; no resolution for paying a current invoice. |
| PRD-05-001 · Render the monochrome product consistently | Light-only product shell and portals can coexist with the untouched starter fixture. |
| PRD-05-002 · Navigate all seven routes | Seven paths are specified; protected direct entry, browser Back and focus restoration matter. |
| PRD-05-003 · Give every action a complete interaction | Review, cancel, pending, conflict and uncertain-save states must survive responsive presentation. |
| PRD-05-004 · Support mobile, tablet and desktop | Three viewport checkpoints and resize mid-draft are explicit; also check zoom and keyboard occlusion. |
| PRD-05-005 · Search and filter operational lists | Actions plus four record lists: AND filters, total before pagination, test 21 matches. |
| PRD-05-006 · Complete tasks using keyboard and assistive technology | Axe alone is insufficient; demonstrate modal focus, single announcements and recovery. |
| PRD-06-001 · Maintain the linked business records | Eight linked entity types; historical ancestors need noncolliding display IDs. |
| PRD-06-002 · Preserve exact monetary values | Exact cents, document ceiling and remaining balance are independently constrained. |
| PRD-06-003 · Record the operator’s activity | Order by sequence; never retain contact or clipboard contents in event evidence. |
| PRD-06-004 · Reproduce D0 exactly | D0 exposure groups contain 47 items, not the total row count including ancestors. |
| PRD-06-005 · Recognize repeated submissions | Reference ties to original actor, run, operation and normalized input; stale success can replay once logically. |
| PRD-06-006 · Validate dates and state changes on the server | Server owns valid dates, version checks and allowed transitions. |
| PRD-07-001 · Preserve the Mahoraga foundation | Keep existing health ping, bounded pool and standalone build. No business worker is needed. |
| PRD-07-002 · Prevent live external effects | Only local simulated business effects; clipboard denial must not invoke a provider. |
| PRD-08-001 · Correct invalid customer input | Invalid contact or service must not leave a customer row. |
| PRD-08-002 · Roll back incomplete financial changes | A forced audit failure must roll back invoice creation and job state. |
| PRD-08-003 · Preserve the certified repair workflow | Inherited engineering repair journal is separate from product activity history. |
| PRD-08-004 · Distinguish no work from unavailable data | Authorized empty, no search matches, stale and unavailable are different states. |
| PRD-08-005 · Reconcile concurrent changes | Two concurrent $700 claims against $1,000 yield one receipt and $300 due. |
| PRD-08-006 · Recover an uncertain save | Lost response must reconcile by original reference before another write. |
| PRD-09-001 · Protect application boundaries | Private data and secrets must stay out of errors, assets, logs and evidence. |
| PRD-09-002 · Measure warm Overview load | Threshold is the 19th fastest of 20 successful warm loads, not average or cold start. |
| PRD-09-003 · Verify end-to-end behavior | Real PostgreSQL, failures, reload and the timed journey are all required. |
| PRD-09-004 · Support local and protected hosted delivery | Local is first; hosted delivery requires distinct approval, private access and rollback. |
| PRD-09-005 · Accept only a complete demo | No completion claim without final candidate evidence and reviewer acceptance. |
| PRD-09-006 · Verify the actual client interface | Actual product screenshot comparisons and manual visual review required, not fixture screenshots. |
| PRD-09-007 · Preserve the repository gates | Fast, Local and Release retain their distinct purposes; no gate change proposed. |
| PRD-09-008 · Hand over the demo | Second-presenter rehearsal is separate from developer demonstration. |

## Decisions and feasibility

- **Evidence privacy:** design calls for showing I01’s synthetic contact in detail; PRD §6 prohibits contacts in test evidence. Display it in the authorized UI but mask it in captures and traces; keep the behavior assertion separate.
- **Focus:** design §6 says Back focuses the card in a walkthrough that can also start from an action. Restore the actual trigger (card or row); use next row/list heading if resolved.
- **Recovery vs expiry:** preserve drafts after recoverable errors only in the still-authorized session. After expiry or run reset, do not restore private data without authorization and fresh review.
- **Expiry and changed deadlines:** decide where manual quote expiry lives (not a customer simulation), who sets the 1–72 hour response limit, and whether recomputing a deadline replaces an open occurrence without recording a resolution.
- **Fixture and acceptance:** pin remaining customer/service labels, ancestor references and timestamps for screenshots. Distinguish real event time from fixed demo time; compare deterministic rendering without falsifying audit timestamps. Name the visual/accessibility reviewer and the second presenter. Review at 390/768/1440px, both OS preferences, keyboard, screen reader, zoom, reduced motion and forced contrast. No product visual approval yet.
- **Financial check:** D0: 14 New, 18 Sent/$24,500, 6 unbilled/$4,200, 9 overdue/$12,800. Queue = 14 + 6 + 6 + 9 = 35. Guided path adds two temporary occurrences and resolves three, leaving 34. Its due-today invoice does not change overdue exposure. Independent V01 $400 and $600 receipts take overdue exposure to $12,400 then $11,800. Never add those independent runs together.
- **4–8 hours including verification:** not a credible fixed commitment for all seven protected routes, tenancy, atomic writes, idempotency, marked reset, real database and browser failure tests, human accessibility/visual review and rehearsal starting from a fixture. Approve a larger budget or retain the timebox with a decision after the first persisted journey. A narrower slice needs explicit scope approval; no cut is assumed.
- **Approval boundary:** decide local-only presentation versus separately protected hosting, session and maintainer access, the evidence rules above and budget. Technical choices and fixture details can be delegated to P05 after approval. No provider, deployment or publication is needed for discovery.
