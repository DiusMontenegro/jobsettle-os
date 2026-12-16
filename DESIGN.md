# DESIGN

**Project** · Jobsettle OS — Working demo  
**Status** · Proposed · 15 December 2026 · Design revision 2  
**PRD version** · [1.0.0 · P04 revision 1](PRD.md)  
**Activation** · `ui` · V4.1 APEX Mahoraga · Design MAX

## 1. Product Purpose and User Journeys

The owner’s first decision is which customer or job needs attention. Show the reason and the next action together. Once the operator finishes, show what changed and where to go next.

| Journey | Starting point | Visible finish | Requirement |
|---|---|---|---|
| Find the next action | D0 Overview | I01 opens with a 120-hour response delay and “Record response” | PRD-04-006 |
| Convert a request | I01 detail | A simulated accepted $1,200 quotation opens one Pending job | PRD-04-014 |
| Invoice the repair | Completed job | One invoice appears with $1,200 due today | PRD-04-015 |
| Collect an overdue balance | V01 at $1,000 | $400 recorded, $600 left, $12,400 overdue across nine invoices | PRD-04-005 |
| Explain impact | Guided journey after reload | $1,200 recorded in cash, three actions resolved and separate stage totals | PRD-04-009 |

The prospect uses a supervised session. Preview never opens a public portal. No checkout, live sending, marketing banner, external customer login, upsell, decorative chart or fabricated revenue trend belongs in this working demo.

## 2. Visual Direction and Brand

**Japanese minimalism with shadcn/ui and Lucide** · A contractor should be able to spot the most urgent request, see why it ranks first and open the right record. On Impact, the owner should be able to identify cash collected without adding up stages.

Use a compact **Jobsettle OS** wordmark. Show **Northline Mechanical**, **Demo · Synthetic data** and the demo clock **15 Dec 2026, 12:00 UTC** across all routes. Use system sans-serif type and the existing Lucide icons. Keep commercial claims, real identities, decorative photos and background textures off operational screens. No supplied contractor logo or licensed font is assumed.

### Overview · What needs attention?

Start with “What needs attention?” and four equal cards. Each card is a single link with a small directional arrow. Its accessible name includes the metric, value and destination. Use the same query for its total and filtered list. These are the D0 examples.

| Card | Main value | Supporting text | Opens |
|---|---:|---|---|
| Unanswered | 14 | Inquiries | New inquiries |
| Pending | $24,500 | 18 quotations | Sent quotations |
| Unbilled | $4,200 | 6 jobs | Completed jobs without invoices |
| Overdue | $12,800 | 9 invoices | Overdue invoices with a balance |

Keep the inquiry count free of currency. Omit a grand total. On phones, combine each label and its context into a compact row, such as “18 pending quotations” beside “$24,500”. Allow long labels to wrap before moving the intact amount to its own line.

### Next actions · Show the reason beside the task

On D0, place “View all 35 actions” alongside the section heading. Derive the count and first five rows from the ranked queue under PRD-04-006. Use columns **Customer · Task · Reason · Amount · Action**. Give the first row the filled action and the others outlined actions. Every row stays directly actionable. Use the source record for names and values.

| D0 source | Task | Reason | Amount | Action |
|---|---|---|---:|---|
| I01 · Cedar Court | Respond to inquiry | 120 hours late | No quote yet | Record response |
| V01 | Collect payment | 108 hours late | $1,000 | Record payment |
| Q01 · Linden Works | Quote follow-up | 36 hours late | $2,500 | Follow up |
| Q02 | Quote follow-up | 36 hours late | $1,800 | Follow up |
| Q03 | Quote follow-up | 36 hours late | $1,800 | Follow up |

The IDs above identify test records. Show the seeded customer name in every row. Use the P05 fixture for names the PRD leaves open. Opening an action shows its record and context before any change is saved.

### Impact · Since demo reset

Lead with “Since demo reset”. Give recorded payments the larger side of a roughly 60/40 summary. Put accepted quotations, issued invoices and actions resolved in three aligned rows beside it. Stack with payments first when space is limited. Follow with this explanation and a dated activity list linking back to the source records.

> One job can appear at several stages. Only recorded payments count as cash.

For the completed Cedar Court run, show **$1,200 recorded · 1 payment**, **$1,200 accepted**, **$1,200 invoiced** and **3 actions resolved**. Label the simulated customer decision. Show 34 open actions after this run. Label empty history as a fresh demo run. Keep failed attempts and duplicate retries out of totals.

**References** · Use `src/app/globals.css` and inspect the local `/design-max-fixture` for component behavior. Keep the fixture outside product navigation and production. The desktop and phone concepts guide composition only. The PRD controls data and behavior. The product must earn its own visual approvals.

## 3. Semantic Foundations

Use semantic tokens from the starter. Keep implementation values in CSS. The starter includes an OS dark-mode rule and an error color. Scope a light-only monochrome treatment to the product shell and its portals, including native controls. Preserve the starter’s shared fixture and allow user-enforced high-contrast settings.

| Family | Intent | How to judge the result |
|---|---|---|
| Color | White canvas, black primary text and action, gray secondary text, fine separators | Selected and focus states remain distinct. Errors pair a visible warning icon with precise text. Never rely on hue. |
| Type | One strong page heading, quiet labels, prominent amounts, readable body | Right-align table amounts and use tabular digits. No line break inside a currency figure. |
| Space | Shared page inset, consistent control gaps, aligned row baselines | Contact and status remain readable without large decorative gaps. |
| Shape | Rounded white cards, softly inset form fields, pill primary controls | Distinguish interactive cards by focus, hover and a directional cue. |
| Elevation | Restrained card shadow and a clear dialog boundary | Avoid stacked floating panels. Only one modal interaction at a time. |
| Motion | Short feedback on state change | Reduced motion removes nonessential movement. Confirmation remains readable without animation. |
| Grid | Mobile stack, tablet two-column overview, desktop four-column overview | No document-level horizontal scroll at 390, 768 or 1440 px. |

### Applying the design principles

| Principle | Decision in this product |
|---|---|
| Ma | Keep each label close to its number. Use a larger gap between cards and the task list than between neighboring cards. Align the heading, cards and list to the same inset. |
| Kanso | Use one emphasized action per step. Keep optional history below the action. Use fine dividers between records and no nested card borders. |
| Wabi-sabi | Use subtle variation between the neutral rail and plain white work surface. Keep numerals, forms and rules crisp. |
| Fukinsei | Keep comparable Overview cards equal. Use the asymmetric split on Impact to emphasize cash. |
| Seijaku | Use gentle transitions for opening a menu or detail. Focus, validation and pending feedback appear immediately. Disable decorative transitions for reduced motion. |

Map the existing theme to shadcn/ui roles. Pair `background` and `card` with their foregrounds, reserve `primary` for the current action and use `muted` for quiet surfaces. Keep `border`, `input` and `ring` visually distinct. Check the selected route, keyboard focus and disabled states independently in both OS preferences. Keep implementation values in the product theme.

## 4. App Shell and Route Matrix

Keep **Overview → Actions → Inquiries → Quotations → Jobs → Invoices → Impact** in this order. Mark the current page visibly and with `aria-current="page"`. Display the open count beside Actions when available. Keep the business header above the work area.

| Review width | Navigation and overview | Records and detail |
|---|---|---|
| 1440 px | Persistent left rail with labeled icons. Four equal cards across. | Use an open table with right-aligned amounts. Show detail beside the list when both remain readable. |
| 768 px | Compact navigation and two cards per row. | Switch to labeled records when columns crowd. Allow detail to take the full width. |
| 390 px | Labeled Menu button. Stack all four compact cards. | Stack customer, task, reason, amount and action. Use full-width detail with the primary action before history. |

At intermediate widths reflow before any label, price or button clips. Preserve the route, draft and focused task through resize. Keep all five Overview actions reachable by scrolling on phones.

Every page has one main heading and an informative browser title. Provide a skip link, visible current route, named landmarks and a Back action from detail. Use one URL-addressable detail state per record. Restore query, page, scroll and focus when returning. Never put contact details or secrets in the URL.

| Route | Purpose | Layout | Navigation | Required states | PRD ID | Acceptance |
|---|---|---|---|---|---|---|
| `/` | Review exposure | Four cards and five actions | Card to filtered list | Loading, current, empty, unavailable | PRD-04-001, PRD-04-010 | D0 figures match their drill-downs. |
| `/actions` | Pick next task | Ranked list with reason | Source detail and Back | Ranked, filtered, empty, stale | PRD-04-006, PRD-04-018 | One action per eligible occurrence, 35 initially. |
| `/inquiries` | Capture and respond | List, form, detail | Qualify to draft | New, late, invalid, contacted, qualified | PRD-04-002, PRD-04-012 | Responding to I01 reduces unanswered to 13. |
| `/quotations` | Review offer | List, editor, private preview | Sent to decision to job | Draft, sent, copied, confirmation, decided, conflict | PRD-04-003, PRD-04-007, PRD-04-008 | Q01 acceptance yields one linked job. |
| `/jobs` | Finish and bill | Stage list and job detail | Schedule, start, complete, issue | Pending through invoiced, invalid, retry | PRD-04-004, PRD-04-015 | Issue removes the completed job from unbilled. |
| `/invoices` | Record a payment | Balances, history, payment form | Invoice to receipt | Unpaid, partial, paid, overdue, excess, uncertain | PRD-04-005, PRD-08-006 | V01 accepts $400 and shows $600 due after reload. |
| `/impact` | Review this run | Stage totals and event list | Event back to source | Zero, populated, unavailable | PRD-04-009, PRD-06-003 | Guided payment is counted once. |

All private routes also require denied, expired-session, loading and failed-read states. All operational lists support search and filters under PRD-05-005. A loading or failed query must never masquerade as a zero balance.

## 5. Components

| Component | Variants | Interaction | Responsive behavior | Accessibility |
|---|---|---|---|---|
| Business header | Local or protected demo | Open menu, navigate | Collapse rail to menu | Announce active page, focus menu on open and return to trigger on close |
| Exposure card | Count, money and count | One link across the card | Stack without cropping | Name contains metric, value and destination |
| Action row | Respond, follow up, invoice, collect | Open source with reason | Stack reason under customer | Use text for urgency and a record-specific action name |
| Record list | Search, filter, page, clear | Submit or clear a search, inspect record | Table on wide screens, labeled rows on small screens | Preserve field labels and announced result count |
| Detail panel | Inquiry, quote, job, invoice | Inspect history and advance one stage | Side panel becomes a full-width view | Focus heading on open and restore the initiating control on close |
| Quote preview | Pending, simulated decision, terminal | Review service and price, then confirm | One column on phones | “Simulated decision” precedes choices. Cancel is always reachable. |
| Money form | Entry, review, saving, receipt | Show balance before and after confirmation | Keep amount and action visible above the keyboard | Explicit USD label, linked field errors and announced result |
| Feedback | Inline warning, success, retry, conflict | Offer a useful next action | Do not cover the main button | Use a polite status region for success and a single alert for blocking errors |

### shadcn/ui component choices

Reuse accessible native controls and existing components first. Add shadcn/ui only when a specific approved ticket justifies it. These are design references for PRD-05-001 through PRD-05-006. Keep the same behavior if an optional component is unavailable.

| Surface | Pattern | Interaction |
|---|---|---|
| Navigation | Sidebar, Sheet and labeled Button | Menu opens the same links. Escape closes it and returns focus to Menu. |
| Overview | Card, Table and Button | Use links for navigation and buttons for changes. Avoid nesting controls inside a card link. Include the customer in each action’s accessible name. |
| Operational lists | Label, Input, Select, Table and pagination | Show the full matching count and applicable total above the page. Keep search, status and page on Back. Return to page one when filters change. |
| Record detail | Sheet or full-width detail, Badge and Separator | Use a text status and labeled Lucide icons. Keep one clear primary action. Hide decorative icons from assistive technology. |
| Decision and payment | Dialog or full-page review, Button and Alert | Show the record, consequence and Cancel together. Avoid stacking a second modal over a detail sheet. |

### Two independent interaction examples

**I01 · Respond to inquiry** — Show Cedar Court, Rooftop unit repair, the 120-hour delay, facilities@cedar.example and the received time of 10 Dec 2026, 08:00 UTC. Put “Record response” before activity. After success, show Contacted, offer qualification and update the unanswered count to 13. A subsequent quote preview must say “Simulated decision” before the choices. No real signature or message is produced.

**V01 · Review payment** — Start from a separate D0 reset. Show invoice ID, customer and the USD amount field. Place “Record only · no charge” above the review. Align figures on the right and emphasize the remaining balance.

| Review line | Amount |
|---|---:|
| Current balance | $1,000.00 |
| Payment (USD) | $400.00 |
| **Balance after** | **$600.00** |

- **Before saving** — Offer “Confirm payment” and “Cancel”. Cancel or Escape leaves the invoice unchanged.
- **Saving** — Prevent another confirmation. If the result is unknown, offer “Check saved result” before another attempt.
- **Saved** — Show one receipt, announce the $600.00 balance once and retain the collection action. The overdue total becomes $12,400 across nine invoices.

## 6. Screen and State Acceptance

Use the D0 seed and clock specified in the PRD. Reset each independent scenario. Test each listed state at **390, 768 and 1440 CSS pixels**. These are proposed checkpoints for the client application. They are not existing screenshots or approvals.

| Screen or state | Fixture | Keyboard and focus | Visual result and acceptance |
|---|---|---|---|
| Overview and Actions | D0 | Tab through cards, press Enter, return by Back | Exact counts, I01 first and V01 second. Return focuses the card. |
| Loading | Delayed initial query | Tab to navigation while content is busy | Reserve the list and card layout. No placeholder is presented as a real figure. |
| Empty | Zero matches, then empty authorized database | Clear filter or open an allowed first action | Distinguish “No matches” from “No records yet”. No automatic reseed. |
| Inquiry validation | Empty service, then corrected form | Submit and land on first invalid field | Inline error, remaining fields preserved, one saved record after correction. |
| Quote follow-up | D0 Q01, clipboard denied | Edit and copy, then separately confirm | Manual copy remains available. No history entry until confirmation. |
| Quote simulation | D0 Q01 | Review price, cancel, reopen and accept | Cancel leaves Sent intact. Acceptance opens the linked job and identifies the simulation. |
| Job progression | Guided $1,200 repair | Use each stage button in order | Ineligible actions are hidden or disabled with an explanation. Show a single invoice link after billing. |
| Payment refusal | V01 with $1,000.01 entered | Submit and return to amount | “Payment exceeds balance” is linked to the input. Balance stays $1,000. |
| Confirmation and success | V01 with $400 entered | Review $600 projected balance. Cancel first, then confirm. | Show “Record only · no charge”, lock while pending and finish with one receipt and $600 due. |
| Unknown outcome | Suppress payment response after commit | Tab to check saved result | Prevent a second unguarded submission. Reconcile one receipt. |
| Data failure | Database unavailable | Reach Retry and recover | Show unavailable state and restore committed amounts. No false zero. |
| Permission or conflict | Expired session or stale version | Reach sign-in or reload | Hide private data on denial. Require a fresh decision on stale input. |
| Impact | Guided journey completed | Navigate stage totals and source events | $1,200 per financial stage, three resolutions and no combined recovery claim. |

### Visual checks for the three layouts

- **Overview** · Compare the D0 card values, drill-downs and five ordered source IDs with section 2. Check that the primary action follows the highest ranked remaining row. On narrow screens confirm every amount still has a customer and reason.
- **Detail and payment** · Resize with a draft open. Verify the same record, amount and focus survive. At 390 px, reach the amount, review, cancel, confirmation and receipt with the software keyboard in use. Check the independent I01 and V01 examples above.
- **Impact** · After the guided run and reload, confirm one payment, separate stages, three resolutions and 34 open actions. Read the summary in mobile order and follow an event back to the correct record. Never combine accepted, invoiced and paid amounts.

### Keyboard walkthrough

Start at the skip link. Navigate by keyboard to the first action. Open I01, record the response and qualify. Complete the quotation form, mark it sent and open its preview. Escape cancels an unsubmitted dialog. Reopen and confirm acceptance. Continue through the linked job and invoice, correct an excessive payment, then confirm a valid payment. Reach Impact and return to Overview without a pointer. If a resolved row disappears, focus the next remaining action or the list heading.

## 7. Accessibility, Localization and Evidence

- **Language and formatting** — English, left to right, USD and UTC for this proposal. Display precise cents in forms, detail and receipts. Whole-dollar summaries may omit zero cents only. Use unambiguous dates. Test a 100-character customer name, a 200-character service and the largest allowed amount.
- **Accessibility target** — WCAG 2.2 AA. Use visible focus, accessible names, semantic headings, meaningful reading order and clear field relationships. Aim for at least 44 by 44 CSS pixels for primary touch controls. Require 4.5:1 normal text contrast, 3:1 large text and 3:1 meaningful control boundaries against adjacent colors.
- **Review policy** — No unresolved critical or serious axe findings. Review every other finding and block any confirmed required accessibility failure regardless of tool severity. Check keyboard, screen-reader announcements, reduced motion, 200% zoom and focus recovery manually.
- **Visual acceptance** — The designated reviewer inspects hierarchy, clipped content, overlap, focus, labels and intentional differences. Use synthetic records only. Keep evidence private. Do not upload screenshots or data externally without authorization.

## 8. Browser Evidence and Performance

| Item | Tool or fixture | Acceptance | Result |
|---|---|---|---|
| 390 px mobile | Chromium, D0 and error states | No clipped amounts, hidden confirmation or page overflow | NOT VERIFIED |
| 768 px tablet | Chromium, orientation and resize | Reflow preserves draft and focus | NOT VERIFIED |
| 1440 px desktop | Chromium, all seven destinations | All cards, table headers and task actions are legible | NOT VERIFIED |
| Critical journey | Playwright plus supervised demonstration | PRD-01-003 and PRD-09-003 meet every checkpoint | NOT VERIFIED |
| Accessibility | axe and manual checks | PRD-05-006 and section 7 pass | NOT VERIFIED |
| Client baselines | Product-specific `tests/e2e/` comparisons | PRD-09-006, approved intentional changes only | NOT VERIFIED |
| Performance | 20 warm loads on D0 | PRD-09-002, p95 at most 2,000 ms | NOT VERIFIED |

P05 maps visual tickets to actual product `toHaveScreenshot` comparisons. Use deterministic data, UTC, a fixed locale and reduced motion. Inspect console errors, failed requests, layout shifts and asset failures. Follow `docs/runbooks/visual-review.md`. Never refresh approved baselines during normal verification. Keep temporary captures outside the candidate commit and record actual evidence and baseline approvals in `STATUS.md`.
