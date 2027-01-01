# VisaTrack Project Guide for AI Agents

This guide captures the working architecture, business rules, implementation conventions, and operational risks of VisaTrack. It is intended to help a future coding agent orient itself before changing this project or a similarly complex business application.

The repository evolves. Treat this guide as a map, not as a substitute for reading the current code. Verify every behavior against the implementation before changing it, and update this document when major architecture or business rules change.

## 1. Product overview

VisaTrack is an internal operations application for a visa and travel-services business. It combines client/service files, staff assignment and progress, invoicing, payment collection, expenses, reporting, leave workflows, and administration.

The four file types are:

| File type | Main pricing fields | Completion status |
| --- | --- | --- |
| Visa | `serviceCharge`, `cost` | `DONE` |
| Air Ticket | `airlineSalePrice`, `airlineCostPrice` | `ISSUED` |
| Package | `packageSalePrice`, `packageCostPrice` | `PACKAGE_READY` |
| Pick & Drop | `salePrice`, `costPrice` | `PICKUP_DROP_COMPLETED` |

Important constants are declared near the top of `src/App.jsx`: `ROLES`, `FILE_TYPES`, `STATUS`, and the service-specific completion helper `isFileCompletedAtStatus`. Avoid assuming that a status or price field has the same meaning across file types.

## 2. Technology and application shape

- React 19 with JSX; Vite 7 handles development and production builds.
- Firebase Authentication and Cloud Firestore are the persistence/realtime layer.
- Tailwind CSS 3 supplies most component styling; Lucide React supplies icons.
- Vercel Analytics and Speed Insights are included.
- `src/main.jsx` mounts `App` inside React Strict Mode and imports global styles.
- `src/App.jsx` contains the main application, Firebase setup, most state and workflow handlers, and most screens/modals. It is large (over 10,000 lines); search for components and handlers by name before reading broad ranges.
- `src/utils/` contains the reusable domain helpers. Prefer extending these utilities over copying logic into JSX.

The app is a client-rendered single-page application. A `?track=<VT-ID>` query parameter selects the public tracking screen; the ordinary app uses internal tabs selected with `activeTab`.

## 3. Repository map

| Path | Responsibility |
| --- | --- |
| `src/App.jsx` | Main application, roles/statuses, Firestore subscriptions and writes, file workflows, invoices, accounting, reports, admin and ticket requests |
| `src/main.jsx` | React entry point and global CSS imports |
| `src/ErrorBoundary.jsx` | React error boundary and fallback UI |
| `src/index.css` | Tailwind directives and shared modal/backdrop rules |
| `src/App.css` | Root layout sizing |
| `src/utils/assignmentRouting.js` | Visa Processing Agent workload, eligibility, and deterministic routing |
| `src/utils/duplicateDetection.js` | File-type-aware duplicate matching and candidate-pair generation |
| `src/utils/sanitization.js` | Input normalization and file-data validation |
| `src/utils/dateValidation.js` | Strict `YYYY-MM-DD` validation/parsing |
| `src/utils/timezoneUtils.js` | Dhaka-oriented date and reporting-period helpers |
| `src/utils/sessionManager.js` | Local session serialization/logout helpers |
| `scripts/test-assignment-routing.js` | Node assertions for routing, ranks, ties, and family behavior |
| `scripts/test-file-duplicates.js` | Node assertions for duplicate matching |
| `scripts/test-search.js` | Small manual search/filter assertions |
| `README.md` | Product, setup, operational behavior and deployment notes |
| `CASH_PAYMENT_EMAIL_SETUP.md` | Firebase Trigger Email extension setup and security cautions |

There is no `firestore.rules`, `firebase.json`, or Firestore index configuration in this repository. The deployed Firebase rules must be verified separately; do not infer them from client-side checks.

## 4. Development commands

```sh
npm install
npm run dev
npm run build
npm run preview
npm run lint
```

The package does not define an `npm test` script. Run focused pure-logic checks directly:

```sh
node scripts/test-assignment-routing.js
node scripts/test-file-duplicates.js
node scripts/test-search.js
```

Use the smallest validation that covers a change, then build for changes that touch application code. `npm run build` has previously produced a large-chunk advisory; distinguish that advisory from a build failure. ESLint may expose existing issues in the large legacy component, so identify whether a lint finding is new and related before broad cleanup.

## 5. Roles and access model

The application-level roles are:

- `Sales Representative`
- `Processing Agent`
- `Manager/Admin`
- `Accounts`

Role-aware navigation and UI conditionals are in `App.jsx`. Admin has the broadest access; Accounts is mainly focused on Accounting; Sales and Processing see different work actions. These checks are useful UX constraints, but are **not trusted authorization**.

### Security boundary that must not be overlooked

The app initializes Firebase Authentication using an injected custom token when available, otherwise it signs in anonymously. The separate staff profile (`appUser`) is loaded from local storage and populated from `agency_users`. The current login UI queries `agency_users` by `username` and `password`; first-run setup writes that profile to Firestore. In the client implementation, the password field is stored and queried directly, not delegated to Firebase Authentication.

Consequences:

1. Treat this as a material security limitation, not as a recommended authentication pattern.
2. UI role checks can be bypassed by a modified client. Firestore rules must independently enforce identity and role authorization using a trusted identity/claims scheme.
3. Anonymous Firebase authentication alone does not establish which staff member is acting.
4. Public tracking runs inside the same app and reads the file collection in the client. A secure deployment must ensure that public tracking exposes only deliberately public information. Do not solve public access by granting broad reads of the full operational collection.
5. The repository includes no deployable Firestore rules. Do not claim that a feature is secure in production without examining the actual deployed rules and identity model.

Never add credentials, production records, personal applicant data, SMTP secrets, or private Firebase configuration to source or documentation. `VITE_` values are browser-visible and are not an appropriate place for server secrets.

## 6. Firestore layout and data ownership

The app's primary namespace is:

```text
artifacts/app-version-3/public/data/
```

Collections observed in application code include:

- `visa_files` — all service file types, their status, assignment, history, invoice/payment fields, and related metadata.
- `visa_family_groups` — Visa family/group membership and assignment-lock information.
- `agency_users` — staff profiles and current client-side login data.
- `agency_settings` — configuration documents such as `destinations`, `visa_work_ranks`, `visa_destination_agents`, `payment_methods`, `cash_payment_notifications`, `portals`, `holidays`, `incentives`, and `visa_assignment_dispatch`.
- `leave_requests`, `approved_leaves` — staff leave workflow.
- `file_requests` — ticket-like requests for file changes/deletion and invoice price changes.
- `file_duplicate_reviews` — Admin decisions for candidate duplicate pairs.
- `misc_costs` — operating-cost entries.
- `attendance` — attendance/report-related data.
- `invoice_payment_refs` — transaction-reference reservations that prevent reuse.

The `mail` collection is top-level, outside the app namespace, and is used to queue Cash payment email notifications for Firebase's Trigger Email extension.

Firestore listeners use `onSnapshot` and populate React state. Keep their unsubscribe functions in effect cleanup. When adding a collection, inspect its read/query pattern, ownership filtering, writes, error handling, Firestore rules, and any composite-index requirements.

Several settings are stored as a single document with arrays/maps (for example payment methods and destination rules). Follow the established document ID and field shape rather than inventing a parallel collection.

## 7. Business invariants and workflow rules

### File lifecycle

- File status names are service-specific. Keep the `STATUS` labels, valid transitions, public tracking messages, dashboard actions, reports, and completion helper consistent.
- The service-specific completion statuses are listed in section 1. Do not use one global terminal status for every file type.
- Status/action history is part of the operational audit trail. Existing code prepends entries to `history`; preserve its shape and include actor, timestamp, status/action and relevant reason/context.
- Many files predate current payment-history structures. Guard for missing or legacy fields and do not equate missing history with proof that no payment occurred.

### Visa Processing Agent routing

`src/utils/assignmentRouting.js` is the source for weighted routing:

- Only Processing Agents are eligible.
- Work rank weights are High = 3, Moderate = 2, Low = 1; unknown destinations/ranks default to Moderate.
- Destination-specific eligibility rules can restrict agents. An empty/unconfigured eligible-agent list means all agents are eligible.
- Routing chooses the lowest workload points, then the lowest active file count, then rotates deterministically through tied agent names after the last assignment.
- `DONE`, `SUBMITTED`, `DOCS_PENDING`, `PAYMENT_PENDING`, `FOLLOW_UP`, non-Visa files, and ordinary unassigned Sales-intake files do not count as active Visa workload.
- A family member reserved for a Processing Agent can count before handoff via `familyGroupAssignedTo`.
- First family handoff checks that all members are still at Sales handoff, assigns/locks the group, and requires the chosen agent to be eligible for every group destination.
- Admin reassignment is a special path; it should validate agent role and family-wide destination eligibility and record history for all affected members.

Keep routing helper behavior covered by `scripts/test-assignment-routing.js`. Do not change workload eligibility casually: it affects both fairness and future handoff decisions.

### Family groups

- A family is represented by separate Visa file documents, each with its own VT ID, invoice, status, history, and reporting contribution, plus a `visa_family_groups` document linking member Firestore IDs.
- Maximum group size is `MAX_VISA_FAMILY_SIZE` (currently 100).
- Group IDs are generated Firestore document IDs, not shared file IDs.
- An open group is selected by its group ID; after assignment/first handoff, the group is locked against adding more files.
- Group operations must maintain both directions (file's `familyGroupId` and group's `memberFileIds`) atomically where possible.
- Admin reassignment applies consistently to the entire group.

### Duplicate review

`src/utils/duplicateDetection.js` normalizes values and uses different comparison keys by file type:

- Visa: passport + destination.
- Package: main passenger passport + same normalized set of countries.
- Air Ticket: applicant + normalized phone + route.
- Pick & Drop: applicant + normalized phone + pickup + drop-off.

These are likely-match warnings, not definitive identity matching. Admin pair review records a decision; it does not merge or delete files. Keep candidate generation deterministic because review documents are keyed from sorted Firestore document IDs.

### Invoices, payments, and price changes

- `getBaseInvoiceAmount` reads the service-specific original price; `getInvoiceAmount` adds logged `priceAdjustments`, clamped to zero.
- `getInvoiceSummary` calculates due and payment status; understand its legacy compatibility before changing monetary logic.
- Payment history is append-oriented. A reprint must not add another payment or overwrite historical transactions.
- New transaction references are normalized and reserved in `invoice_payment_refs` using a Firestore transaction to prevent duplicate collection records.
- Cash payments may queue a top-level `mail` document if notification recipients are configured.
- Invoice price requests use the `file_requests` workflow. Sales can request changes; discounts within the configured 5% cumulative limit of base price are currently auto-applied, while larger discounts and increases need Admin approval.
- Price changes are appended to `priceAdjustments` with ticket, requester, reason, old/new amount, approver, automatic/manual marker, and time. For existing invoices, payment-status totals are recalculated; a change below the amount already paid is rejected.
- Admin approval checks the expected invoice amount to detect stale requests. Preserve this stale-write guard and make any multi-document write transactional where correctness requires it.
- Accounting reports include a hard-coded cutoff date (`ACCOUNTING_CUTOFF_DATE`, currently 2026-08-09, Dhaka offset). Changing it can alter historical report figures and must be deliberate.
- Direct Edit File currently contains editable price fields; if a request-based approval policy is intended to prevent bypass, verify and adjust edit permissions and rules as a separate scoped change.

### Requests / tickets

`RequestsPanel` and handlers in `App.jsx` implement file edit/delete requests, invoice price changes, status lifecycle, search, messages, admin actions, and requester badges.

- Requesters should only see tickets they own; Admin sees the full collection. Query filtering is based on `createdById`.
- Current statuses include Open, In Progress, Needs Info, Completed, and Rejected.
- Admin rejection requires a reason. Messages are appended to the ticket thread; requester responses return a Needs Info ticket to Open.
- Ticket notifications use `requesterSeen`; opening Requests marks administrative updates as seen, while Needs Info remains pending requester action.
- Admin can click a ticket's VT ID to navigate to the file.
- UI/query ownership alone does not protect the collection. Firestore rules must enforce requester ownership and Admin authorization, especially for changing status or approving price requests.

## 8. Date, time, validation, and error conventions

- Dhaka is treated as UTC+6 in `src/utils/timezoneUtils.js`. Functions include Dhaka date keys, day/week/month boundaries, and timestamp conversion.
- Be deliberate when mixing browser-local methods (`getHours`, `setHours`) and UTC methods; avoid applying an offset twice. Reporting boundaries are easy to break with local-midnight assumptions.
- Date-only input is expected as `YYYY-MM-DD`; `dateValidation.js` validates both format and actual calendar validity.
- `sanitizeInput` trims/collapses whitespace and limits length. `validateFileData` contains file-type-specific required fields and numeric validation. Add validation where data enters, but do not mistake client validation for server authorization.
- Existing async write handlers generally log errors and notify users with `alert`. Preserve explicit error visibility; avoid swallowing exceptions or returning success-shaped fallbacks.
- Avoid broad catches that silently default important assignment, invoice, or payment operations.

## 9. UI and implementation conventions

- Main screens are selected by string IDs in `activeTab`; desktop uses top-level and “More” navigation, mobile uses a sidebar. When adding a screen, wire both relevant navigation surfaces and tab rendering.
- The Processing Tracker supports Admin-only bulk file deletion by selected/visible rows. Reuse the per-file Firestore transaction so deleting a family member also updates or removes its family group document; process multiple members sequentially to avoid conflicting group membership writes.
- Most visual styling is Tailwind utility classes with a `darkMode` branch. Reuse existing theme classes and shared primitives.
- Modal wrappers use `.modal-backdrop` in `src/index.css`. The backdrop scrolls on small screens, the dialog caps height and scrolls internally, and desktop centers the dialog. Keep this behavior when adding dialogs.
- Reuse existing components/helpers for cards, status labels, invoice helpers, date conversion, duplicate review, and assignment.
- Prefer localized, surgical changes to the large `App.jsx`; extract reusable domain logic into `src/utils` when it has clear standalone value and tests.
- Search every related surface before changing business behavior: file creation/edit, status actions, dashboard/pipeline/tracker, reports, public tracking, invoices, accounting, and Admin.

## 10. Recommended agent workflow for future changes

1. **Clarify outcome and authority.** Separate the desired UX from the actual business rule and identify who may request, approve, execute, and audit an operation.
2. **Map data and consumers.** Search for the relevant fields, helpers, Firestore writes/listeners, and every UI/report that derives from them.
3. **Identify invariants first.** Record transition rules, monetary constraints, ownership, group semantics, and historical/legacy data behavior before editing.
4. **Check backend trust boundaries.** Determine whether Firestore rules or trusted backend code enforce the operation. If not available, state the limitation and do not describe UI-only checks as secure.
5. **Implement core logic once.** Put reusable business rules in a utility or shared helper; avoid slightly different formulas in the UI, invoice, and reports.
6. **Preserve auditability.** For financial, assignment, deletion, and approval workflows, capture actor/time/reason and use Firestore transactions for read-modify-write invariants.
7. **Test thresholds and exact shapes.** Cover boundaries (zero, exact 5%, just over 5%, paid amount, stale file update), all file types, role access, and legacy missing fields.
8. **Validate the real behavior.** Run focused Node checks, then `npm run build`; use browser/staging checks for UI, Firestore rules, print output, and multi-user notification workflows.
9. **Report exactly what was and was not tested.** Distinguish unit/build success from browser validation or rules verification.
10. **Update relevant documentation.** Keep `README.md` and focused setup docs aligned with user-visible workflows and deployment requirements.

Do not turn a requested feature into an unrelated redesign or data migration. Do not modify production records during verification. Ask before making irreversible changes, changing approval authority, or altering historical accounting interpretation.

## 11. Known limitations and caution areas

- Authentication and staff authorization are currently client-managed as described above; this is not an acceptable high-trust authorization boundary for sensitive financial or applicant records.
- No Firestore security rules are versioned here, so app code cannot demonstrate deployed authorization.
- Public tracking uses the same browser app and must not expose the full private file record to anonymous clients.
- `App.jsx` combines many unrelated workflows and has a substantial maintenance cost; a refactor should be incremental and test behavior before/after.
- Existing scripts are lightweight Node assertions, not a comprehensive integration or UI suite.
- Legacy invoice amounts may exist without dated payment events. Preserve reconciliation semantics and avoid claiming missing records mean no payment.
- The 5% automatic discount and accounting cutoff are business-sensitive constants. Confirm them with the owner before changing.
- Build chunk-size warnings and pre-existing lint findings should be distinguished from failures caused by a patch.

## 12. Further reading

- [README.md](./README.md) — setup, user-facing features, roles, and deployment notes.
- [CASH_PAYMENT_EMAIL_SETUP.md](./CASH_PAYMENT_EMAIL_SETUP.md) — cash notification integration, extension setup, and mail collection security.
