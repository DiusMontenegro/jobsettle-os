# Jobsettle OS — Working demo

**PRD 1.0.0 · P04 revision 1 · Proposed · 15 December 2026**  
V4.1 APEX Mahoraga · UI project · Companion document [DESIGN.md](DESIGN.md)

A contractor opens the day’s queue, sees what needs attention, and follows one service request all the way to a recorded payment. The owner can explain where money stands at every step.

### Decision record

| Decision | Scope of this proposal |
|---|---|
| Owner and acceptance | The requesting studio acts as product owner. Its designated reviewer observes a guided prospect walkthrough. No external contractor endorsement is assumed. |
| Release | One protected, synthetic working demo for HVAC, mechanical, electrical and similar service contractors. All seven screens are in scope. |
| Sources | **B** refers to the v1.0.0 brief received 15 December 2026. B4.3 means section 4, original item 003. **M** refers to the supplied V4.1 repository, its `AGENTS.md`, P04/P05 prompts, traceability contract, Design MAX recipe and the revised Base PRD. |
| Proposed details | **P** denotes choices made to make the brief testable. The fixture, clock, message copy, validation limits, ranking, access method, interface and measurement protocol are proposals for this demo. The supplied brief is the discovery source. Client-specific validation is still pending. |
| Approval needed | Product owner to review the scope, proposed details and matching design before P05. The reviewer and decision date remain unrecorded until acceptance. Deployment, publication and paid services need separate permission. |
| Timing | Target 4–8 development hours including verification. Reassess after the first persisted journey and before spending the remaining budget. If it will not fit, stop and present remaining work, evidence and options. No automatic cuts. |

### Decisions to review together

- **Presentation** — Use one fictional business, a fixed UTC clock and a supervised operator session. Production identity, employee permissions and independent customer access remain outside this release.
- **Follow-up** — Default to a four-hour response window. Reschedule a confirmed quotation follow-up three calendar days later. Rank by urgency, age, value and stable ID.
- **Accounting** — Record a payment manually, count it once and show all Impact measures since the last reset. A due-today invoice stays current until the next UTC day.
- **Delivery** — Verify the local demo first. Keep Render promotion conditional on explicit approval. P05 selects the implementation details under the repository controls.

**How to read the cases.** Each case starts from a separate reset of fixture D0 unless a different starting state is specified. A is the expected result, B tests a boundary or refusal, and C covers recovery or replay. Proof describes future checks. Record actual results only in `STATUS.md`. The original 35 IDs are retained. Additional records separate behaviors that can fail independently.

## 1. Business Overview & Success Metrics

The working hypothesis is that separate inquiry lists, quote follow-ups, job records and invoices hide the next action. A completed $1,200 repair can still be unbilled. An accepted $1,200 quotation for that same job creates no cash by itself. The demo shows how an operator can tell the difference.

| Outcome | Baseline | Acceptance or measurement |
|---|---|---|
| Find the next action | Synthetic D0 has 35 open actions | Reviewer can open the first item, see its reason and take the correct action. |
| Complete the journey | No observed time yet | One guided run in at most 300 seconds with all checkpoints below. The reviewer records elapsed time and any intervention. |
| Explain financial impact | D0 has zero activity since reset | Prospect identifies exactly $1,200 recorded cash at the end and explains why the other two $1,200 figures are different stages. |
| Actual business improvement | Unknown | A later paid pilot would need a dated baseline, comparable population and owner. No revenue uplift, testimonial or ROI claim is part of acceptance. |

### Five-minute acceptance walkthrough

Use a warm, protected session for fictional **Northline Mechanical**. The operator starts at Overview. A prospect may guide the operator or use the same supervised session. Start timing at the first interaction. Stop after the final reload, return to Overview and the prospect’s explanation of recorded cash and overdue balances. See section 6 for the reproducible seed. The business date stays fixed during this run.

| Step | Operator action | Required result before continuing |
|---|---|---|
| 1 | Open the first action, inquiry I01 for Cedar Court’s rooftop unit repair. | The service, response delay and contact are visible. The queue starts at 35. |
| 2 | Record response, then qualify I01. | Unanswered falls from 14 to 13. One action is resolved. |
| 3 | Create a $1,200.00 draft for the repair. Set issue and follow-up to 15 Dec 2026. Mark sent in the demo. | Pending rises from 18 / $24,500 to 19 / $25,700. The quote needs follow-up. No message leaves the app. |
| 4 | Preview the customer view and simulate acceptance. | Pending returns to 18 / $24,500. One Pending job exists. Two actions have resolved. |
| 5 | Schedule for today, start, then complete the job. | Unbilled rises from 6 / $4,200 to 7 / $5,400. |
| 6 | Issue its $1,200 invoice due today. | Unbilled returns to 6 / $4,200. Overdue stays at 9 / $12,800. The third action resolves. |
| 7 | Try $1,200.01, then confirm $1,200.00 once. | The first amount is refused without a write. The second leaves one payment, Paid and $0.00 due. |
| 8 | Reload Impact and return to Overview. | Accepted $1,200, invoiced $1,200, recorded cash $1,200, three actions resolved. Open actions 34. The other financial exposures are back at their starting values. |

Reject the run for a missing transition, incorrect count, unauthorized effect, wrong cash figure, undisclosed simulation or time overrun. Restore D0 before the next presentation. Run failure injection and concurrency checks separately from the timer.

### PRD-01-001 — Complete the operator journey

- **Source and purpose** — B1.1, B9.3 · Give an owner a single path from neglected inquiry to settlement.
- **Rule** — With D0 loaded, the operator can complete all eight steps through the application using persisted records.
- **A · Accepted** — After reload the same I01 chain contains one accepted quote, one invoiced job, one paid invoice and one payment.
- **B · Adverse** — A skipped stage cannot advance a record or satisfy the walkthrough.
- **C · Recovery** — Reopen the last committed record after interruption and continue from its saved state.
- **Proof** — Replay steps 1–8 in a browser. Inspect linked PostgreSQL rows and compare each checkpoint.

### PRD-01-002 — Separate exposure, commitments and cash

- **Source and purpose** — B1.2 · Avoid presenting the same work as several recoveries.
- **Rule** — Show counts and dollar amounts by stage. Keep opportunities, accepted work, invoice balances and recorded payments distinct.
- **A · Accepted** — At step 8 the operator can point to $1,200 cash, $1,200 accepted and $1,200 invoiced with separate labels.
- **B · Adverse** — Neither $3,600 recovered nor a guaranteed $41,500 opportunity total appears anywhere.
- **C · Recovery** — A refresh reconstructs each figure from the same business and run.
- **Proof** — Reconcile Overview and Impact against the walkthrough ledger and inspect all financial labels.

### PRD-01-003 — Finish a guided presentation in five minutes

- **Source and purpose** — B1.3 · Test comprehension with a prospective user.
- **Rule** — The reviewer keeps the timer running through the final question about recorded cash and the remaining overdue amount.
- **A · Accepted** — At or before 300 seconds the participant explains $1,200 recorded and $12,800 still overdue.
- **B · Adverse** — At 301 seconds, a wrong answer or a direct database intervention, the run fails.
- **C · Recovery** — Reset and retime a full run after correction. Record both outcomes separately.
- **Proof** — Reviewer records elapsed time and answers. Human observation is necessary to assess understanding.

### PRD-01-004 — Disclose simulated activity

- **Source and purpose** — B1.3, B4.8 · Preserve trust throughout the presentation.
- **Rule** — Every product route identifies synthetic data. Customer decisions, sending and payment confirmation explicitly describe the simulation.
- **A · Accepted** — Preview says “Simulated decision”. Payment confirmation says “Record only · no charge”.
- **B · Adverse** — A shared deep link cannot display an unlabeled decision or fabricated customer result.
- **C · Recovery** — Direct navigation and reload retain the disclosures.
- **Proof** — Inspect seven route captures and all three confirmation surfaces.

## 2. User Roles & Permissions

| Actor | Allowed | Denied |
|---|---|---|
| Authorized demo operator | Read one business, enter synthetic records, progress stages, record follow-ups and manual payments, inspect history | Change business, erase history, send messages, initiate charges or manage accounts |
| Owner or prospect | Same supervised operator session. No separate credentials or permission tier | Independent public access and real customer authorization |
| Demo maintainer | Restricted setup and reset outside the product interface | Production reset and access to client data |
| Anonymous or expired session | Inherited read-only health endpoint and an access prompt | Business pages, record data, writes and resets |

### PRD-02-001 — Authorize each business operation

- **Source and purpose** — B2.1, M · Limit actions to the authorized presenter.
- **Rule** — Check the server session and allowed operation before reading or changing a private record.
- **A · Accepted** — A valid operator can read I01, record a response and inspect its activity.
- **B · Adverse** — A direct unauthenticated request returns 401. A prohibited operation by a signed-in user returns 403. Neither changes data.
- **C · Recovery** — After expiry, return to the access prompt. Require a fresh review before any resubmission.
- **Proof** — Exercise the role matrix through direct requests and compare row and activity counts before and after.

### PRD-02-002 — Present the owner view in the same session

- **Source and purpose** — B2.2 · Avoid separate account setup for the walkthrough.
- **Rule** — Overview and Impact use the operator’s current business, run and permissions.
- **A · Accepted** — Opening Impact after step 7 shows the saved $1,200 without another login.
- **B · Adverse** — A display preference or owner label grants no extra rights.
- **C · Recovery** — After re-entry restore the authorized business only.
- **Proof** — Compare both views and attempt a maintainer action with operator access.

### PRD-02-003 — Keep the writable demo private

- **Source and purpose** — B2.3, P · Avoid a publicly writable application.
- **Rule** — Use a local-only presentation or a protected hosted entry. Establish an operator session on the server before product access. Fail closed if access configuration is missing.
- **A · Accepted** — An authorized presenter opens Overview. A fresh private browser sees only the access prompt.
- **B · Adverse** — Direct product reads and writes cannot bypass the prompt. No database details reach the visitor.
- **C · Recovery** — Revoking access blocks the next request and clears private views on denial.
- **Proof** — Use separate browser contexts plus direct route checks. Verify hosted protection before any public-facing presentation.

## 3. Tenancy & Data Isolation

### PRD-03-001 — Isolate one business

- **Source and purpose** — B3.1, M · Keep the fictional contractor’s records private.
- **Rule** — Derive the business from the server session. Scope every record, relationship, search, total and cache to that business and active run.
- **A · Accepted** — Northline sees its 14 new inquiries and the matching drill-down.
- **B · Adverse** — In an isolation test, a foreign ID yields 404 on read or change with no disclosure. A supplied business override cannot change scope.
- **C · Recovery** — Changing sessions clears cached results before rendering another view.
- **Proof** — Use a second test-only owner and distinct markers. Assert zero foreign rows, amounts or events.

### PRD-03-002 — Separate demo data from other environments

- **Source and purpose** — B3.2 · Keep development, disposable tests and protected hosting independent.
- **Rule** — Use distinct PostgreSQL targets and credentials. Refuse to seed or reset unless the configured target and a database-side demo marker both identify the intended demo environment.
- **A · Accepted** — A marked disposable database accepts D0. Another environment’s row counts do not change.
- **B · Adverse** — A missing marker, mismatched target or production designation stops before any write.
- **C · Recovery** — Correct the configuration and check both identifiers again before retrying.
- **Proof** — Exercise allowed and denied setup paths on disposable databases only. Compare independent sentinel rows.

### PRD-03-003 — Restore the presentation safely

- **Source and purpose** — B3.2, P · Give each prospect a repeatable starting point.
- **Rule** — Only the maintainer may explicitly reset the named demo outside the web UI. Replace the demo run atomically, invalidate old commands and rebuild D0.
- **A · Accepted** — After a completed sale, reset restores the four original cards, 35 actions and zero run impact.
- **B · Adverse** — A stale browser cannot resubmit a payment from a prior run. Reject with 409 and request reload.
- **C · Recovery** — A failed reset preserves the complete old run. A successful retry creates one fresh run.
- **Proof** — Interrupt reseeding, compare old and new totals, replay a stale request and run reset twice.

## 4. Core Functional Flows

### Shared rules for this demo

The proposed business clock is **15 Dec 2026, 12:00 UTC**. Display this as a demo clock. Use it for eligibility and deterministic dates. Use real elapsed time for the presentation and performance tests. Only an isolated test fixture may advance the business clock for boundary cases. Store actual event timestamps separately. Date-only fields begin at 00:00 UTC. An invoice is overdue at the start of the day after its due date.

| Record | Permitted path | Trigger that changes the dashboard |
|---|---|---|
| Inquiry | New → Contacted → Qualified → Quoted → Closed | The first recorded response removes it from unanswered. Marking its linked quote Sent moves Qualified to Quoted. A final quote decision closes the inquiry. |
| Quotation | Draft → Sent → Accepted, Rejected or Expired | Only Sent is pending. Accepted creates a job once. Rejection and manual expiry create none. |
| Job | Pending → Scheduled → In Progress → Completed → Invoiced | Completion adds unbilled work. Issuing its invoice removes it. |
| Invoice | Unpaid → Partially Paid → Paid, or Unpaid → Paid | Each manual payment reduces the balance. A zero balance removes overdue eligibility. |

States change through named actions only. Terminal decisions are final for the demo. Corrections to a draft are allowed before sending. Refunds, reversals, reopening, split invoicing, tax, discounts and currency conversion are outside this proposal. Use a fresh reset for a different story.

### PRD-04-001 — Reconcile the four Overview cards

- **Source and purpose** — B4.1 · Locate exposure using stored business data.
- **Rule** — Calculate across the entire current business. Count New inquiries, count and sum Sent quotations, count and sum completed jobs without invoices, and count and sum overdue positive balances.
- **A · Accepted** — D0 gives 14, 18 / $24,500, 6 / $4,200 and 9 / $12,800 respectively.
- **B · Adverse** — A draft never raises pending value. An invoiced job never raises unbilled value. Current or paid invoices contribute zero to overdue.
- **C · Recovery** — On refresh failure label the view stale or unavailable. Retry from persisted state.
- **Proof** — Compare all four cards with independent grouped queries in D0 and after each walkthrough step.

### PRD-04-002 — Capture a service inquiry

- **Source and purpose** — B4.2, P · Give every new opportunity an identifiable customer and contact.
- **Rule** — Create a New inquiry only after the operator confirms a customer name, synthetic contact, service and a received timestamp no later than the demo clock.
- **A · Accepted** — Enter Cedar Annex, help@annex.example, “Fan repair”, 15 Dec 10:00 UTC. The New count becomes 15.
- **B · Adverse** — Reject blank service, invalid contact or future receipt at the relevant field without saving.
- **C · Recovery** — Keep valid input on error. One corrected submission creates one inquiry.
- **Proof** — Check form and direct request validation, then reload the new record and count.

### PRD-04-003 — Record a quotation decision

- **Source and purpose** — B4.3 · Remove decided work from pending quotations.
- **Rule** — Accept, reject or expire a Sent quote. Persist the selected decision and close the linked Quoted inquiry. Only acceptance creates a job.
- **A · Accepted** — Accept Q01 for $2,500. Pending becomes 17 / $22,000. One linked Pending job appears.
- **B · Adverse** — Reject or expire Q01 on separate resets. Each gives the same pending decrease and zero jobs. A conflicting second decision returns 409.
- **C · Recovery** — Replaying the original acceptance returns the existing job without another event.
- **Proof** — Inspect all three decisions, the inquiry and job count after reload and concurrent submission.

### PRD-04-004 — Progress a job to completed work

- **Source and purpose** — B4.4 · Identify finished work that is still unbilled.
- **Rule** — Moving a Pending job to Scheduled requires a date on or after the demo date. Start a scheduled job on or after that date and complete it only from In Progress. Carry its accepted price forward.
- **A · Accepted** — Schedule the walkthrough repair today, start and complete it. Unbilled becomes 7 / $5,400.
- **B · Adverse** — Completing a Pending job or starting a future job leaves it unchanged.
- **C · Recovery** — Retrying completion after a lost response leaves one completion time and one open billing action.
- **Proof** — Check each permitted transition and rejected skip through the service and UI. Reload the job.

### PRD-04-005 — Record manual invoice payments

- **Source and purpose** — B4.5 · Show the true remaining balance.
- **Rule** — Confirm a positive USD amount up to the current balance. Append one payment and derive its status without initiating a charge.
- **A · Accepted** — V01 starts at $1,000. Record $400, leaving $600 Partially Paid and 9 / $12,400 overdue. Record $600, leaving Paid and 8 / $11,800 overdue.
- **B · Adverse** — At $600 due, $600.01 yields “Payment exceeds balance”. No payment or cash delta occurs.
- **C · Recovery** — Retry the same payment reference after an interrupted response. Show the existing receipt and unchanged balance.
- **Proof** — Compare invoice, payment rows, Impact and overdue totals after each operation and reload.

### PRD-04-006 — Rank the Action Center reproducibly

- **Source and purpose** — B4.6, P · Give the owner a defensible next step.
- **Rule** — Derive one action per eligible source using the table below. Sort by urgency tier descending, elapsed overdue seconds descending, current cents descending, then prefixed record ID ascending. Show reason, age, amount when applicable and a source link. No AI scoring.
- **A · Accepted** — At D0 the first two are I01 at 120 hours late and V01 at 108 hours late. Equal age and amount put Q02 before Q03.
- **B · Adverse** — Two records with an identical due instant rank the higher amount first. A missing required date is a data error, never a guessed priority.
- **C · Recovery** — On refresh recompute from committed data. Reordering input rows cannot change output.
- **Proof** — Shuffle the same fixture repeatedly and compare the complete ordered keys, links and explanations.

### Proposed action rules

| Action | Included while | Due instant | Resolves when |
|---|---|---|---|
| Respond | Inquiry is New | Received time plus response limit | First response recorded |
| Follow up | Quote is Sent and follow-up date has arrived | Start of follow-up date | Follow-up confirmed or a final decision recorded |
| Invoice | Job is Completed without an invoice | Completion timestamp | Invoice issued |
| Collect | Invoice is overdue with a positive balance | Start of day after due date | Balance reaches zero |

Tier 2 means at least 48 hours late. Tier 1 means due now to under 48 hours late. Tier 0 means upcoming and applies only to New inquiries. Use zero for negative age and for inquiries’ sort value. Display “No quote yet” for the latter. Action identity is business, run, type, source and due occurrence. A confirmed reschedule closes the old occurrence. A later due date creates a new occurrence only when reached. A future quote already accepted never adds a resolved action.

### PRD-04-007 — Prepare an editable follow-up

- **Source and purpose** — B4.7, P · Help an operator respond without sending anything.
- **Rule** — Open a Sent quotation and interpolate the proposed text “Hello {customer}, would you like to proceed with {service} on {quote} for {amount}?” with escaped record values. Allow editing and copying only.
- **A · Accepted** — Q01 yields “Hello Linden Works, would you like to proceed with Air handler service on Q01 for $2,500.00?” Copy returns the edited text exactly.
- **B · Adverse** — Copy, cancel and clipboard denial create zero follow-up events or provider calls.
- **C · Recovery** — If clipboard access fails, keep selectable text and offer manual copy.
- **Proof** — Compare clipboard text with the editor and inspect the activity and network logs.

### PRD-04-008 — Simulate a customer decision

- **Source and purpose** — B4.8 · Demonstrate customer approval within the private session.
- **Rule** — Show a read-only preview of a Sent quotation’s customer, service, reference and price. Require a labeled operator confirmation to simulate acceptance or rejection.
- **A · Accepted** — Preview Q01, choose simulated acceptance and confirm. The normal decision rule runs once and the activity is marked simulated.
- **B · Adverse** — Closing the preview or cancelling confirmation leaves Q01 Sent. No public customer link or binding signature exists.
- **C · Recovery** — If a decision was recorded elsewhere, refresh the preview to its actual status and remove competing options.
- **Proof** — Check keyboard and pointer sequences, decision flags and denied anonymous access.

### PRD-04-009 — Report impact since reset

- **Source and purpose** — B4.9, P · Separate progress from collected cash.
- **Rule** — Use only successful events after the current reset. Sum quote values at acceptance, invoices at issue and distinct recorded payments separately. Count distinct resolved action occurrences. Refresh affected views after commit.
- **A · Accepted** — The walkthrough ends at $1,200 in each monetary column and three resolved actions. Show one accepted quote, one invoice and one payment.
- **B · Adverse** — Historical imports from the seed, failed submissions and retries never add impact. There is no sum of the three columns.
- **C · Recovery** — Reload or reopen the session and reconcile the same run. A new reset begins at zero.
- **Proof** — Replay the walkthrough, partial payment and replay cases separately. Compare event counts with unique business rows.

### PRD-04-010 — Open the matching records from each card

- **Source and purpose** — B4.1 · Let the owner inspect the calculation.
- **Rule** — Opening a card selects its precise eligibility filter on the appropriate list. Preserve filters through detail and Back.
- **A · Accepted** — Pending opens all 18 Sent quotes. The filtered total is $24,500.
- **B · Adverse** — An unrelated prior search cannot hide matching rows on initial drill-down.
- **C · Recovery** — Retry a failed list read using the same filter. An empty result shows zero and a clear-filter action.
- **Proof** — Reconcile the four links with the corresponding full sets of record IDs.

### PRD-04-011 — Flag unanswered inquiries against the response limit

- **Source and purpose** — B4.2, P · Make response delays measurable.
- **Rule** — Use a configurable whole-hour demo setting from 1 to 72, default 4. New inquiries remain in the queue before the deadline. Flag them late only after it.
- **A · Accepted** — A request received at 08:00 is due at 12:00. At 12:00:01 it is late.
- **B · Adverse** — At 11:59:59 it is upcoming. At 12:00 it is due without a late flag. Reject limits of 0 and 73.
- **C · Recovery** — Reapply the last valid setting and recompute open deadlines without creating response events.
- **Proof** — Use a controlled clock at all three instants. Change to six hours and check a 14:00 deadline.

### PRD-04-012 — Record a response and qualify the request

- **Source and purpose** — B4.2 · Stop follow-up once a reply is recorded.
- **Rule** — Recording a response changes New to Contacted. Qualify is then an explicit operator action. No outbound transmission occurs.
- **A · Accepted** — I01 leaves the unanswered list at Contacted, reducing 14 to 13. Qualification enables a draft without changing the count again.
- **B · Adverse** — Qualifying a New inquiry directly returns a state conflict. It remains unanswered.
- **C · Recovery** — Replaying the original response does not resolve a second action.
- **Proof** — Check both transitions, count deltas and the single response event.

### PRD-04-013 — Prepare and mark a quote sent

- **Source and purpose** — B4.3, P · Track a known offer and its follow-up date.
- **Rule** — From a Qualified inquiry create one linked draft. Require customer, service description, positive amount, issue date no later than today and follow-up on or after issue. Marking Sent freezes price and moves the inquiry to Quoted.
- **A · Accepted** — The $1,200 draft leaves 18 pending. Marking Sent yields 19 / $25,700 with an action when due.
- **B · Adverse** — A second quote for that inquiry, a follow-up before issue or editing a Sent price is refused.
- **C · Recovery** — A retry returns the saved draft or sent result. No communication is emitted.
- **Proof** — Inspect draft edits, the two linked states, locked price, pending totals and zero provider requests.

### PRD-04-014 — Create exactly one job on acceptance

- **Source and purpose** — B4.3 · Preserve the agreed scope and value.
- **Rule** — Accepting a Sent quotation commits its decision, linked inquiry closure and one Pending job together. Copy the customer, service and amount.
- **A · Accepted** — Accept Q01 and inspect a single job for $2,500 with the same customer.
- **B · Adverse** — A second operator accepting the same quote cannot produce another job. A rejected quote cannot convert.
- **C · Recovery** — If job creation fails, leave the quote Sent, its inquiry Quoted and the dashboard unchanged.
- **Proof** — Race two confirmations and inject a failure before commit. Count rows by quotation.

### PRD-04-015 — Issue one invoice per completed job

- **Source and purpose** — B4.4 · Remove billed work from the outstanding job list.
- **Rule** — Issue the completed job’s exact amount with today’s issue date and a due date on or after issue. Create an Unpaid invoice and mark the job Invoiced together.
- **A · Accepted** — Issue J01 for $1,200 due today. Unbilled falls to 5 / $3,000. Overdue stays at 9 / $12,800.
- **B · Adverse** — A prior due date or unfinished job is rejected. A second invoice for J01 cannot be created.
- **C · Recovery** — A repeated confirmation returns the same invoice. A failed write leaves J01 Completed.
- **Proof** — Compare simultaneous requests and verify one invoice, one issue event and one change to Impact.

### PRD-04-016 — Determine overdue balances at the day boundary

- **Source and purpose** — B4.5, P · Avoid pursuing customers early.
- **Rule** — Overdue requires a positive remaining balance and a business date later than due. Display outstanding, overdue and paid as separate facts.
- **A · Accepted** — For $600 due 15 Dec, eligibility starts 16 Dec at 00:00:00 UTC.
- **B · Adverse** — At 15 Dec 23:59:59 it is still current. A paid invoice never qualifies even after that cutoff.
- **C · Recovery** — Recompute on next read after a clock change. No payment event is required to age a balance.
- **Proof** — Check both sides of midnight and the exact cutoff for unpaid, partial and paid cases.

### PRD-04-017 — Confirm a follow-up explicitly

- **Source and purpose** — B4.7, P · Preserve a trustworthy record of contact.
- **Rule** — Only “Record simulated follow-up” plus confirmation records a follow-up for a due Sent quote. Move its follow-up date to three calendar days after the demo date. Store the event and next date, not the clipboard contents.
- **A · Accepted** — Confirm Q01 on 15 Dec. It remains Sent with follow-up on 18 Dec. Open actions become 34, resolved becomes one and pending stays $24,500.
- **B · Adverse** — An abandoned edit, future follow-up or stale quote creates no event.
- **C · Recovery** — Replay the confirmation without moving the date again. On 18 Dec the next occurrence becomes eligible.
- **Proof** — Compare the prior and new occurrence keys and the stored follow-up count.

### PRD-04-018 — Resolve actions through source transactions

- **Source and purpose** — B4.6, B4.9 · Keep the work queue consistent with its source records.
- **Rule** — When a qualifying business event commits, retire the matching open occurrence once. Do not offer generic dismissal or store a second financial balance.
- **A · Accepted** — Paying V01 in full removes one collection action. Partial payment changes only its amount and possible rank.
- **B · Adverse** — Payment on a current invoice does not resolve an overdue action. A rolled-back change cannot clear a task.
- **C · Recovery** — After a missed refresh reconstruct the open set and resolution count using committed events.
- **Proof** — Compare D0, a partial settlement, full settlement and the guided run. Verify zero duplicate resolutions.

## 5. UI Screens & Design Requirements

The seven destinations share a protected, light-only shell. All amounts are USD. See the matching design for state layouts, screenshot fixtures, keyboard paths and visual acceptance.

| Route | Primary task | Expected finish |
|---|---|---|
| `/` | Inspect four exposure cards and next actions | Matching filtered records open |
| `/actions` | Understand priority and resolve work | Source opens and queue reconciles |
| `/inquiries` | Enter, respond and qualify | Qualified inquiry ready for quotation |
| `/quotations` | Draft, follow up or simulate a decision | Linked job or final rejection/expiry |
| `/jobs` | Schedule, progress and bill | Linked invoice opens |
| `/invoices` | Review balances and record payment | New balance and history visible |
| `/impact` | Explain this run’s activity | Separate totals and resolved count |

### PRD-05-001 — Render the monochrome product consistently

- **Source and purpose** — B5.1, M · Keep the presenter focused on the numbers.
- **Rule** — Use Design MAX semantic tokens, a light background, clear typography, fine borders, rounded cards, restrained shadows and labeled Lucide icons.
- **A · Accepted** — The same customer, status, amount and primary action use consistent styles across all screens.
- **B · Adverse** — An operating-system request for dark mode cannot switch product surfaces or leave dark native inputs. No color-only status.
- **C · Recovery** — Use existing accessible components if an optional kit is unavailable. Any shadcn/ui integration needs project approval.
- **Proof** — Compare route captures in both OS preferences and review against the design. Preserve the starter fixture.

### PRD-05-002 — Navigate all seven routes

- **Source and purpose** — B5.2 · Make the complete workflow reachable.
- **Rule** — Each destination supports direct entry and in-app navigation. Detail panels link to related records and retain list context on return.
- **A · Accepted** — From Overview open Q01, inspect its decision preview, return to the same list and reach Impact.
- **B · Adverse** — A missing or inaccessible ID reveals no prior record and offers a safe return.
- **C · Recovery** — Reloading an authorized valid route restores its selected record from the database.
- **Proof** — Run the route matrix on desktop and mobile. Check titles, current navigation, reload and Back.

### PRD-05-003 — Give every action a complete interaction

- **Source and purpose** — B5.3 · Make all primary interactions usable.
- **Rule** — Expose loading, populated, empty, validation, permission, failure, confirmation and success states where relevant. Confirm consequential decisions and payments with record and amount visible.
- **A · Accepted** — After saving a payment show its receipt and updated balance. Disable repeat confirmation while pending.
- **B · Adverse** — Cancel and Escape before submission make no change. A validation error puts focus on the first invalid field.
- **C · Recovery** — Keep the draft after a recoverable failure in the active session. A retry respects the original operation reference.
- **Proof** — Exercise every visible primary control with success and refusal. Reject inert buttons, false success and dead navigation.

### PRD-05-004 — Support mobile, tablet and desktop

- **Source and purpose** — B5.4 · Keep all steps usable on supported widths.
- **Rule** — At 390, 768 and 1440 CSS pixels keep action labels, amounts, reasons and controls readable and reachable.
- **A · Accepted** — At 390 px a user can view V01, enter a payment and close the receipt without horizontal page scrolling.
- **B · Adverse** — A long service name or zoom cannot obscure controls or crop a numeric balance.
- **C · Recovery** — Changing width mid-entry preserves the current form, route and focused task.
- **Proof** — Capture each key state at all three widths and assert no unintended page overflow.

### PRD-05-005 — Search and filter operational lists

- **Source and purpose** — B5.3, P · Find a record even when it is outside the visible page.
- **Rule** — On Actions and the four record lists, combine trimmed, case-insensitive ID, customer or service substring search with status or action-type filters using AND. Default to 20 rows per page, maximum 100. Sort by ID ascending except for ranked actions.
- **A · Accepted** — Search “ q01 ” under Sent to show Q01 only. Clear returns all 18 pending quotes. The full filtered value remains independent of pagination.
- **B · Adverse** — Searching Q01 under Rejected shows a zero-result state. Search never broadens access or changes stored records.
- **C · Recovery** — Reset to page one when filters change. Preserve search, status and page through detail and Back.
- **Proof** — Use D0 plus a separate 21-match test. Compare both pages, full-set sum and zero-result recovery.

### PRD-05-006 — Complete tasks using keyboard and assistive technology

- **Source and purpose** — B5.4, M · Make focus and updates predictable.
- **Rule** — Provide accessible names and visible focus, contain focus in modal dialogs, announce saved and invalid states and honor reduced motion.
- **A · Accepted** — A keyboard user selects V01, opens payment, corrects an error, confirms and hears the new balance once.
- **B · Adverse** — Hidden controls are unreachable. Dismissing a panel returns focus to its trigger or the nearest remaining row.
- **C · Recovery** — After a rejected save, restore focus to the invalid input or actionable error without losing typed data.
- **Proof** — Record a keyboard-only walkthrough, reduced-motion run, automated findings and manual assistive technology observations.

## 6. Data Entities & Audit Requirements

### Proposed D0 seed contract

D0 uses one fictional organization and one active run. Use USD amounts shown below in ID order. Each family represents a different opportunity. For every job seed a linked accepted quote. For every invoice seed an invoiced job and its accepted quote. Give each quote a corresponding inquiry in the appropriate stage. Historical ancestors establish the starting state and never count as new run activity.

| Set | Synthetic data | Expected eligibility at 15 Dec 2026, 12:00 UTC |
|---|---|---|
| I01–I14 | New. I01 received 10 Dec 08:00. I02–I10 received 15 Dec 06:00. I11–I14 received 15 Dec 10:00. | 14 responses needed. Ten late and four upcoming at the 4-hour setting. |
| Q01–Q18 | Sent. USD 2500, 1800, 1800, 1650, 1500, 1200, 2100, 1750, 1600, 1400, 1300, 1200, 1100, 950, 850, 750, 650, 400. | All 18 pending. Q01–Q06 follow-up 14 Dec, all others 17 Dec. Six follow-ups due. |
| J01–J06 | Completed 14 Dec 12:00. USD 1200, 950, 750, 600, 400, 300. | Six actions for $4,200 of unbilled work. |
| V01–V09 | Unpaid. USD 1000, 2400, 1950, 1800, 1600, 1400, 1200, 850, 600. | V01 due 10 Dec. All others due 14 Dec. Nine collections, $12,800 outstanding. |
| Historical controls | One rejected quote, one expired quote and one fully paid $900 invoice with its ancestors and payment. | Zero open actions and zero new activity from these fixtures. |

I01 is Cedar Court, service “Rooftop unit repair”, contact facilities@cedar.example. Q01 is Linden Works, “Air handler service”. Use distinct fictional customer names, services and reserved example contacts for the remaining rows. Seed issue dates on or before their due or follow-up dates. The four exposure groups contain 47 items. Exactly 35 appear in the action queue. The remaining 12 quotes have future follow-ups. Freeze generated customer names, timestamps and IDs in the P05 fixture definition so each reset yields the same screenshot inputs.

### Record ownership and lifecycle

All private records are demo-owned. The IDs shown in D0 are stable display references. Use distinct, noncolliding references for synthetic ancestors and new records. Use stable record IDs, business and run scope, timestamps and an unambiguous update version. Only synthetic contact details may appear on protected record views. Omit contacts from list previews, logs and test evidence. No export, hard delete or cross-business transfer through the product. Reset replaces the demo run and its history.

| Entity | Required business fields and constraints |
|---|---|
| Business | Unique identity, display name, demo designation, run identity, clock, UTC, USD and response limit |
| Customer | Name 1–100 trimmed characters and one synthetic contact. Use an email with a nonempty local part and reserved .example domain or a demo phone in the range +1 202 555 0100–0199. |
| Inquiry | Customer, service 1–200 trimmed characters, received time, stage, first response time when applicable |
| Quotation | Unique inquiry, customer, description 1–200 characters, amount, issue and follow-up dates, status, decision and simulated flag when decided |
| Job | Unique accepted quote, customer, service, agreed amount, stage, scheduled date and actual stage times when applicable |
| Invoice | Unique completed job, customer, amount, issue and due dates. Derive outstanding and status from payments. |
| Payment | Invoice, positive amount, operation reference, operator and recorded time. Append only. |
| Activity event | Event ID, real UTC timestamp, sequence, demo business time, actor, type, entity ID, result, simulated flag, operation reference and resolved occurrence if applicable |

### PRD-06-001 — Maintain the linked business records

- **Source and purpose** — B6.1 · Keep one source of truth for each stage.
- **Rule** — Persist the eight entity types and their same-business links in PostgreSQL. Derive recommendations from those records.
- **A · Accepted** — Trace the recorded payment back through its invoice, job, quote, inquiry, customer and business after restart.
- **B · Adverse** — Reject missing parents, cross-run links and inconsistent copied amounts without orphan rows.
- **C · Recovery** — A failed linked save rolls back the whole change. Retrying creates one valid chain.
- **Proof** — Traverse D0 and the guided chain in both directions and inspect constraints and rejected inserts.

### PRD-06-002 — Preserve exact monetary values

- **Source and purpose** — B6.2, P · Prevent rounding and overpayment errors.
- **Rule** — Use exact USD cents. Accept positive amounts with at most two decimal places, up to $999,999.99 per document. Sum without intermediate rounding. Enforce current balance on every payment.
- **A · Accepted** — $0.10 plus $0.20 equals $0.30. A payment matching the last cent closes the invoice.
- **B · Adverse** — Reject zero, negatives, $0.001, malformed input, $1,000,000.00 and overpayment before writing.
- **C · Recovery** — After correction, persist the valid amount once. Prior rejections leave totals untouched.
- **Proof** — Run boundary and exact-sum tests, then compare database values with formatted output.

### PRD-06-003 — Record the operator’s activity

- **Source and purpose** — B6.3 · Explain how each current state was reached.
- **Rule** — Commit one event per successful business action with its change. Record inquiry milestones, quote edits and decisions, job stages, invoice issue, confirmed follow-ups and payments. Order by event sequence.
- **A · Accepted** — The invoice history shows who recorded each V01 payment, its amount, time and result. A decision identifies its simulation.
- **B · Adverse** — Retries, ordinary views and copies add no business events. Never record secrets, contact text or message bodies.
- **C · Recovery** — An unavailable event write cancels the linked mutation. Reload shows the prior state.
- **Proof** — Compare activity and domain rows by operation reference. Check chronological display and excluded fields.

### PRD-06-004 — Reproduce D0 exactly

- **Source and purpose** — B6.4, P · Make every sales rehearsal comparable.
- **Rule** — Seed the defined active groups, valid linked ancestors and resolved controls. Exclude seed history from run impact.
- **A · Accepted** — D0 reconciles to 14, $24,500, $4,200 and $12,800. The queue has 14 + 6 + 6 + 9 = 35 actions.
- **B · Adverse** — A duplicated opportunity or a seeded payment included in run cash fails the fixture check.
- **C · Recovery** — Two successive resets reproduce identical business keys and metrics with separate run identities.
- **Proof** — Assert group counts, cents, disjoint root inquiry IDs, ordered queue and zero initial Impact.

### PRD-06-005 — Recognize repeated submissions

- **Source and purpose** — B6.2, P · Distinguish retries from legitimate equal payments.
- **Rule** — Bind each mutation reference to business, run, actor, operation, target and original normalized input. Reuse the reference on retry. Check prior success before treating a replay as a new operation.
- **A · Accepted** — Submit $400 to V01 twice with reference R7. One receipt exists and $600 remains. A distinct $400 with R8 leaves $200.
- **B · Adverse** — Reusing R7 for $401 returns 409 without a second payment. A fresh reference cannot bypass a one-job or one-invoice constraint.
- **C · Recovery** — After timeout reconcile the original reference. Submit a new reference only for a new intentional action.
- **Proof** — Compare sequential and concurrent duplicates with two deliberate equal payments and inspect unique events.

### PRD-06-006 — Validate dates and state changes on the server

- **Source and purpose** — B6.2, P · Enforce lifecycle rules through every entry point.
- **Rule** — Require real calendar dates, valid UTC instants and permitted transitions from the current stored version.
- **A · Accepted** — 15 Dec 2026 is valid. The New to Contacted change succeeds with the current version.
- **B · Adverse** — 31 Feb, a quote issued after its follow-up and a direct jump from Pending to Invoiced fail without writes.
- **C · Recovery** — Return a field error for invalid input or a conflict for a stale state. Refresh before reconsidering.
- **Proof** — Check boundary dates and the transition table through direct requests with real persistence.

## 7. Workers & External Integrations

| Boundary | Allowed behavior | Excluded from this release |
|---|---|---|
| Existing server and PostgreSQL | Protected business operations and synchronous calculations | New scoring service, queue, background reminder delivery or additional business worker |
| Browser | Local text generation, preview, user-initiated clipboard copy | Automatic WhatsApp, SMS or email |
| Demo operator | Simulated status, customer decision and manual payment entry | Live customer accounts, real charges or signature collection |
| Paid MVP candidates | Separate discovery and approval | Accounting links, CRM sync, CSV or spreadsheet import, provider messaging, payment gateways and external authentication |

### PRD-07-001 — Preserve the Mahoraga foundation

- **Source and purpose** — B7.1, M · Reuse the existing verification and runtime contracts.
- **Rule** — Keep Next.js, strict TypeScript, PostgreSQL, server adapters, Docker and the existing Python health ping. Business logic requires no Python processing.
- **A · Accepted** — With both dependencies healthy the inherited health endpoint responds 200. All demo operations use the approved application boundary.
- **B · Adverse** — A missing dependency returns 503 with safe information. No additional paid service is necessary.
- **C · Recovery** — Restoring the dependency restores 200 without reinitializing business records.
- **Proof** — Review dependency and architecture diffs and run the disposable database failure and recovery checks.

### PRD-07-002 — Prevent live external effects

- **Source and purpose** — B7.2, B4.7, P · Make rehearsals safe to repeat.
- **Rule** — All send, approval and settlement actions are local simulations. No provider credentials, paid API calls, live delivery, AI scoring or automatic external retries are allowed.
- **A · Accepted** — Complete the journey and copy a follow-up with zero outbound business requests and zero provider cost.
- **B · Adverse** — A failed clipboard action cannot fall back to an external delivery service.
- **C · Recovery** — Allow manual copy or cancellation. There is no remote result to reconcile.
- **Proof** — Observe browser and server egress with provider calls blocked. Reconcile zero attempts with local activity.

## 8. Edge Cases, Errors & Recovery

| Condition | Safe feedback and next action | Preserved state |
|---|---|---|
| Invalid field or amount | 422, inline explanation and focus on first error | Valid fields stay available. Zero writes. |
| Expired or denied access | 401 or 403, return to the access prompt or safe screen | Clear private views. No automatic replay. |
| Foreign or missing record | 404, “Record unavailable” | No disclosure or write. |
| Stale change or conflicting reference | 409, “This record changed. Reload to review.” | Review the latest balance before any new confirmation. |
| Unavailable database | 503 for a known failure, “Data unavailable. Retry.” | Preserve committed data. Never show missing figures as zeros. |
| Response lost after submission | “Checking whether this was saved” | Reconcile the original reference before retrying. |
| Valid empty dataset | “No records yet” and an allowed first action | Zero counts and amounts. No automatic seed. |

Sections 4 and 6 cover duplicate acceptance, invoice generation, payment replay, invalid transitions and excessive amounts. The cases below cover additional failures across actions.

### PRD-08-001 — Correct invalid customer input

- **Source and purpose** — B8.1 · Prevent incomplete records.
- **Rule** — Validate the section 6 customer contract before creating either a customer or inquiry.
- **A · Accepted** — Valid reserved contact and service save together once.
- **B · Adverse** — Reject an empty name, ordinary real-world email domain, malformed phone or blank service. No orphan customer is created.
- **C · Recovery** — Retain valid entries, highlight errors and save once after correction.
- **Proof** — Try each invalid combination at the form and server. Count both tables.

### PRD-08-002 — Roll back incomplete financial changes

- **Source and purpose** — B8.2 · Keep history and balances consistent.
- **Rule** — Commit each linked change, audit and action resolution together or preserve the entire prior state.
- **A · Accepted** — Issuing J01 writes its invoice, job change and event together.
- **B · Adverse** — Interrupt after insertion but before the event. No invoice survives, J01 remains Completed and unbilled stays $4,200.
- **C · Recovery** — Reconcile the reference and retry once. Exactly one invoice exists and $3,000 remains unbilled.
- **Proof** — Inject faults at each write boundary for acceptance, invoicing and payment. Compare before and after snapshots.

### PRD-08-003 — Preserve the certified repair workflow

- **Source and purpose** — B8.3, M · Bound engineering repair independently of operator retries.
- **Rule** — Follow P09 and the persistent journal. Reserve each permitted attempt before editing. Stop after two unsuccessful repairs or earlier on the repository’s stop conditions.
- **A · Accepted** — An eligible new diagnosis consumes one reservation that survives process restart.
- **B · Adverse** — A third attempt or the same failure without a new diagnosis cannot authorize more edits. Never weaken guardrails.
- **C · Recovery** — Escalate via P10. A stopped case requires human-signed reopening verified with the enrolled public key. Recheck the reproducer and full required gate.
- **Proof** — Review repository guardrail tests and journal transitions using disposable cases. Never request a private key.

### PRD-08-004 — Distinguish no work from unavailable data

- **Source and purpose** — B8.1 · Prevent false zero balances during outages.
- **Rule** — Render distinct empty and failure states on every data surface.
- **A · Accepted** — An empty authorized business shows zero totals and a valid empty queue.
- **B · Adverse** — Disconnect the disposable database. Show unavailable feedback and prevent false save confirmations.
- **C · Recovery** — Restore connectivity and retry. Display committed records without reseeding or repeating writes.
- **Proof** — Capture empty, failed and recovered screens and compare row counts.

### PRD-08-005 — Reconcile concurrent changes

- **Source and purpose** — B8.1, B8.2 · Prevent two operators from spending the same balance.
- **Rule** — Commit at most one competing financial mutation against a given prior record version. Recheck amount and state server-side.
- **A · Accepted** — Two separate $700 submissions against V01 at $1,000 yield one payment and $300 due.
- **B · Adverse** — The stale attempt returns 409 without a second event or cash increase.
- **C · Recovery** — Reload the remaining $300 and explicitly confirm a new $300 payment to settle.
- **Proof** — Synchronize two sessions on the same version. Inspect both responses, ledger rows and final state.

### PRD-08-006 — Recover an uncertain save

- **Source and purpose** — B8.1 · Prevent duplicates after interruption.
- **Rule** — Reconcile the original reference against the authorized run before issuing another write.
- **A · Accepted** — Drop the response after recording $400 on V01. Reopening shows its receipt and $600 due.
- **B · Adverse** — While unresolved, show neither a definitive failure nor a fresh unguarded submission.
- **C · Recovery** — If absent, retry the same reference and payload. If committed, return the saved result. Recheck permissions in both paths.
- **Proof** — Interrupt before and after commit. Each case ends with one $400 event and $600 outstanding.

## 9. Non-Functional, Security & Deployment Requirements

| Concern | Acceptance boundary | Responsible role |
|---|---|---|
| Security | Synthetic data only, authorized requests, no secrets in evidence | Implementer and reviewer |
| Performance | Warm Overview p95 at most 2,000 ms on D0 | Implementer |
| Reliability | No partial change or lost acknowledged write during interruption and database-restart tests | Implementer |
| UI quality | Actual client screenshots, critical states, manual review and approved baselines | Design reviewer |
| Operations | Local Docker first. Protected Render only with separate permission. No production SLA. | Maintainer |
| Handover | Second presenter can start, show, reconcile and reset with appropriate access | Product owner |

### PRD-09-001 — Protect application boundaries

- **Source and purpose** — B9.1, M · Prevent unauthorized changes and disclosure.
- **Rule** — Authorize and validate every business request server-side. Keep credentials, keys, connection strings and real client details out of source, logs, browser assets and evidence.
- **A · Accepted** — A valid session sees only synthetic data. Bad inputs receive safe errors.
- **B · Adverse** — No test secret marker or stack trace appears in error responses or public assets.
- **C · Recovery** — Block release on any exposure or unresolved mandatory scan. Fix the cause and repeat the required checks.
- **Proof** — Inspect redacted responses, build output and repository architecture, dependency and secret checks.

### PRD-09-002 — Measure warm Overview load

- **Source and purpose** — B9.2, P · Make the two-second goal reproducible.
- **Rule** — Use an authenticated production-mode build, D0 and Chromium at 1440 px. After one warm-up, time 20 normal reloads from navigation start to populated cards and usable queue preview.
- **A · Accepted** — All loads succeed. The 19th fastest is at most 2,000 ms. Record hardware, browser, network, hosting and cache conditions.
- **B · Adverse** — A failed load or 19th result of 2,001 ms fails. A skeleton cannot end the timer.
- **C · Recovery** — Repeat the full set after correction. Separate cold starts and hosted runs.
- **Proof** — Retain raw timings, percentile and traces. Also report save-to-feedback times and measured hosting limitations.

### PRD-09-003 — Verify end-to-end behavior

- **Source and purpose** — B9.3, M · Prove the application works across layers.
- **Rule** — P05 maps the requirements and acceptance cases to proof. Run positive and negative unit, PostgreSQL integration and browser checks including the timed journey.
- **A · Accepted** — The reviewer can trace a payment from the UI to the database and Impact after reload.
- **B · Adverse** — Mocked persistence alone, success-only cases or a starter screenshot leave coverage incomplete.
- **C · Recovery** — Follow the repair workflow, rerun the failure and applicable full gate.
- **Proof** — Inspect real assertions, fixtures, traces, denials and persisted values in the implementation review.

### PRD-09-004 — Support local and protected hosted delivery

- **Source and purpose** — B9.4, M · Make operation reversible.
- **Rule** — Support local Docker with isolated PostgreSQL. For Render require an approved target, private access, isolated hosted database, verified image and rollback plan.
- **A · Accepted** — Local smoke reaches protected D0. For an authorized deployment the image digest, health and private-route checks match the release record.
- **B · Adverse** — Missing approval, failed CI, public writes or an image mismatch block promotion.
- **C · Recovery** — After a failed approved rollout, close access, restore the previous approved digest when safe and recheck health and records. Without a fallback stay closed.
- **Proof** — Inspect the local smoke and deployment plan. Capture hosted evidence only after separate authorization.

### PRD-09-005 — Accept only a complete demo

- **Source and purpose** — B9.5 · Preserve the definition of done.
- **Rule** — Require real persistence, verified calculations, complete primary actions, responsive and accessibility acceptance, traceability and mandatory checks on the candidate.
- **A · Accepted** — The ledger records the final commit reference, evidence and reviewer acceptance. A clean reset reproduces the walkthrough.
- **B · Adverse** — A missing proof, unfinished interaction or elapsed budget cannot be recorded as success.
- **C · Recovery** — Stop for a scope decision when needed. Apply approved changes via P11 and verify the affected scope again.
- **Proof** — Review the final SHA, actual diff, remaining issues, acceptance and evidence links. Document preparation alone is insufficient.

### PRD-09-006 — Verify the actual client interface

- **Source and purpose** — B5.4, M · Make UI acceptance repeatable.
- **Rule** — Run client Playwright screenshot comparisons at 390, 768 and 1440 px, axe checks and human review under the design matrix.
- **A · Accepted** — All critical tasks work without unintended differences, clipping or unresolved required accessibility findings.
- **B · Adverse** — Missing client comparisons, lost focus and automatic baseline replacement block acceptance.
- **C · Recovery** — Correct the UI, repeat the fixture and obtain explicit approval for intentional changes.
- **Proof** — Review client `toHaveScreenshot` assertions, axe reports and visual reviewer decisions. Automation alone cannot establish conformance.

### PRD-09-007 — Preserve the repository gates

- **Source and purpose** — B9.3–9.5, M · Keep release authority separate from product acceptance.
- **Rule** — Use Fast for iteration, full Local before closing implementation tickets and Release for security changes and shipment. P19 reviews evidence. P20 checks the candidate, CI, exact image and rollback.
- **A · Accepted** — Record actual commands, results and candidate identity in `STATUS.md`. Final client completion passes `node scripts/traceability.mjs --release`.
- **B · Adverse** — An incomplete ticket, missing check or different image blocks release. Passing checks alone never permits deployment.
- **C · Recovery** — Rerun required checks on the corrected candidate, including Release for a Release failure.
- **Proof** — Review gate artifacts and approvals for the same candidate. Preserve runtime and recovery controls.

### PRD-09-008 — Hand over the demo

- **Source and purpose** — B1.3, B3.2, P · Let another presenter run a rehearsal.
- **Rule** — Document protected startup, seed recognition, simulation disclosures, failure handling, timed steps and maintainer reset.
- **A · Accepted** — A second presenter performs the journey and verifies a fresh reset with maintainer assistance if needed.
- **B · Adverse** — Instructions exposing credentials, relying on ad hoc data edits or claiming actual collections fail acceptance.
- **C · Recovery** — If the environment or seed is wrong, stop and have the maintainer restore the named demo.
- **Proof** — Observe a rehearsal using the instructions and compare the restored baseline. A reviewer must assess teachability.

### P04 decision

Submit this proposal and its companion design together. After explicit approval, use P05 to prepare architecture, activation, the single execution ledger and traceability in the client project. Validate that plan and obtain approval before P06. Leave the frozen starter unchanged. No implementation, visual baseline approval or deployment is implied.
