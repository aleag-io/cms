<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:project-status (shared assistant memory — keep in sync with .github/copilot-instructions.md) -->

# Project Status & Context

> Shared context for all AI assistants (Codex, Copilot, Grok, Cursor, Claude). Migrated
> from Claude Code session memory on 2026-06-29 so every tool works from the same picture.
> Keep this section and `.github/copilot-instructions.md` in sync. Update as phases land.

## What this is

A multi-tenant **Church Management System (CMS)** for the Mar Thoma Church, Diocese of
North America. Stack: **Next.js 16** (App Router) + React 19, **Prisma 7**, **Supabase**
(Auth + Postgres + Row-Level Security). Delivery is organized by **module & release** — see the
canonical [docs/module-delivery-plan.md](docs/module-delivery-plan.md) and the per-work-item plans
under [docs/releases/](docs/releases/).

## Architecture spine (load-bearing — don't bypass)

- **Tenant isolation is enforced at the database layer via Postgres RLS, not application
  code.** Parish A can never read Parish B's rows; the DB is the source of truth.
- **`lib/db/withTenant.ts`** — wraps every user-facing Prisma call in a `$transaction` that
  runs `SET LOCAL ROLE app_authenticated` and sets the JWT claims GUC
  (`request.jwt.claims`). Prisma connects as a privileged admin but **drops to the
  restricted role** for user requests. Transaction-local, so connection-pool reuse is safe.
- **Claims pipeline** — `app_metadata.{diocese_id, parish_id, roles}` drives RLS policies.
  Derived from `AppUser` via `claimsFromUser()` / `getSessionClaims()` in `lib/auth.ts`;
  injected into JWTs by the Supabase access-token hook in production.
- **Append-only audit** — `lib/audit.ts` (`writeAuditEntry`) with correlation IDs; the
  `AuditEntry` table rejects UPDATE/DELETE via grant + trigger. Audit every
  create/update/deactivate and denied attempt.
- **Migration split** — **Prisma** (`prisma/migrations/`) owns schema (tables, columns,
  enums, indexes, FKs). **Supabase SQL** (`supabase/migrations/`) owns policies, RLS
  enablement, the claims hook, triggers, views, grants, and the `app_authenticated` role.
  Apply order: `prisma migrate deploy` → Supabase SQL.

## Delivery organization — modules & releases (canonical 2026-07-01)

**Canonical plan: [docs/module-delivery-plan.md](docs/module-delivery-plan.md).** Delivery is
organized by **module** (M0 Platform Foundation, M1 People & Membership, M2 Parish Admin, M3
Diocese & Aggregate, M4 Data Sharing, M5 Orgs & Ministries, M6 Events & Facilities, M7
Communications, M8 Sacramental Records, M9 Liturgical Calendar, M10 **Finance & Giving** (one
module), M11 Reporting, M12 Integrations, M13 Public, M14 Hardening) and shipped in module-based
**releases R0–R7**. R0 (Platform Foundation + backend of M1–M7/M4) is **complete** — the secure,
API-and-database-only platform (no real UI beyond `mvp1-console`, `/directory`, `/login`, partial
`/settings/permissions`). R1–R3 build the UI over that API surface (phases 5–12); R4 adds
sacramental records + liturgical calendar; R5 is finance & giving (phase 20); R6 reporting; R7
public + hardening.

The per-work-item plans under [docs/releases/](docs/releases/) are the **implementation detail**
each module reuses (one folder per release; each item headed with its owning release + module). UI
build conventions and the MVP1-API→screen map live in
[docs/releases/r1-people-core/1-design-system-shell.md](docs/releases/r1-people-core/1-design-system-shell.md);
engineering standards (test pyramid + DoD) in module-delivery-plan.md §8. Load-bearing UI rule:
**the UI is not the security boundary** — it renders whatever the RLS-guarded, role-projected API returns and
never filters sensitive data client-side.

## Phase status

- **Phase 0 — complete.** Test harness: Vitest (unit + integration projects), Playwright
  E2E, coverage thresholds, deterministic DB seed (`tests/helpers/db.ts`), CI workflow
  (`.github/workflows/ci.yml`). Auth resolver seam (`_setSessionResolver`) lets integration
  tests inject users without `next/headers`.
- **Phase 1 — complete.** Identity, tenancy & core membership: `app_authenticated` role +
  grants, deny-by-default RLS on all tenant tables, audit immutability, access-token hook,
  `withTenant`, family/member/parish CRUD, soft-deactivate. RLS cross-tenant suite in
  `tests/rls/`.
- **Phase 2 — complete.** Intra-parish access control & sensitive fields. Satellite tables
  (`MemberPrivateNote`, `MemberPastoralData`, `FamilyPastoralData`) turn field-level rules
  into row-level RLS; clergy-only private notes (per-parish via `ParishOfficer` subquery,
  MM-19); pastoral-data + work-notes projection; security-definer `parish_member_directory`
  view (MM-14, members see peers, no DOB); `MemberRelationship` (MM-13); `MemberParish` +
  atomic `set_member_primary_parish()` (MM-17); permission resolver + `ParishPermissionOverride`
  - `/settings/permissions` (PA-12). Full suite green (unit/integration/rls/e2e). Plan:
    [docs/releases/r0-platform-foundation/2-access-control.md](docs/releases/r0-platform-foundation/2-access-control.md).
- **Phase 3 — backend complete (gates met).** Parish operations: programs/ministries,
  organizations, events/facilities, async communications, self-registration. Sub-parish
  leader scoping via SECURITY DEFINER helpers (`current_program_leader_ids()` /
  `current_org_leader_ids()`) — leaders read/write only their own programs/orgs (claims add
  `program_leader_ids`/`org_leader_ids`). PA-16 exclusive membership: BEFORE-INSERT
  denormalize trigger + partial unique index `org_membership_exclusive_active` (parish_write
  WITH CHECK now role-guarded so non-leaders can't write). PA-5 facility double-booking:
  `btree_gist` EXCLUDE constraint. Comms: enqueue (`/api/messages`) + idempotent cron worker
  (`processQueuedCommunications`, FOR UPDATE SKIP LOCKED, `/api/jobs/process-communications`
  GET/POST secret-guarded, registered in `vercel.json`). Self-registration creates PENDING
  members invisible in the directory until approved. Migration
  `20260629181842_phase3_parish_operations` + RLS `20260629182000_phase3_parish_operations_rls.sql`.
  Exit gates proven by tests (rls: org exclusivity + leader scope; integration: comms worker,
  RSVP capacity, self-reg visibility, exclusivity/booking 409s). Plan:
  [docs/releases/r0-platform-foundation/3-parish-operations.md](docs/releases/r0-platform-foundation/3-parish-operations.md).
- **Phase 4 — implemented.** Data-sharing governance and diocese aggregate: new
  `DIOCESE_REPORT_VIEWER` + `PARISH_DATA_SHARING_MANAGER` roles; schema for
  `DataSharingRequest`, `DataSharingGrant`, `EmergencyAccessGrant`, and
  `ContextualShare`; grant-aware Tier-3 RLS via `has_active_grant()` /
  `has_emergency_access()` SECURITY DEFINER helpers; Tier-2 aggregate views
  (`diocese_parish_member_summary`, `diocese_parish_family_summary`); sharing
  request/grant/emergency/share APIs; secure-link token hashing (`lib/sharing/tokens.ts`)
  and anonymization helper (`lib/sharing/anonymize.ts`); cron jobs for request/emergency
  expiry; diocese aggregate endpoint (`/api/diocese/aggregate`). Migration
  `20260630000001_phase4_data_sharing` + RLS
  `20260630000002_phase4_data_sharing_rls.sql`. Plan:
  [docs/releases/r0-platform-foundation/4-data-sharing-aggregate.md](docs/releases/r0-platform-foundation/4-data-sharing-aggregate.md).
- **Release R1 — People Core UI (phases 5–9) — complete.** Built the authenticated
  application shell (`components/app/app-shell.tsx`), role-aware navigation
  (`lib/nav/menu.ts`), shared data/error/loading patterns (`lib/api-client.ts`,
  `components/patterns/*`), polished `/login` + first-run bootstrap wizard, role
  dashboards (`app/(app)/page.tsx`), diocese management surfaces
  (`/diocese/settings`, `/diocese/aggregate`, `/diocese/users`, `/parishes`),
  parish admin surfaces (`/settings/parish`, `/settings/officers`,
  `/settings/users`, `/settings/permissions`), family/member CRUD and composed
  profile (`/families`, `/members`, `/members/[id]`), role-projected member CSV
  export (`/api/members/export` + UI button), directory upgrade (`/directory`),
  member self-service (`/self-service`), and self-registration → approval queue
  (`/register`, `/registrations`). Added public parish list
  (`/api/public/parishes`) and R1 E2E coverage (`tests/e2e/r1-people-core.test.ts`).
  **Peer-review hardening (2026-07-04):** `/api/bootstrap` is now first-run-only
  (409 + DENIED audit once a `DIOCESE_ADMIN` exists — it is public in the proxy, so
  without the guard any caller could mint an admin); member self-service edit
  actually works (new `member_self_update` RLS policy in
  `supabase/migrations/20260704090000_r1_member_self_update_rls.sql` + self-edit
  branch in `PATCH /api/members/[id]` limited to own row + email/phone, denials
  audited); built the missing comms opt-in/out
  (`/api/self-service/communication-preferences` + `/self-service` toggles, honored
  by the Phase 11 composer via `CommunicationPreference`); CSV export neutralizes
  formula injection; `GET /api/parishes` role widening reverted. Exit-gate tests
  added: per-role member-profile field visibility
  (`tests/e2e/r1-profile-visibility.test.ts`), registration → approval → directory
  (`tests/e2e/r1-registration-approval.test.ts`), axe a11y gate
  (`tests/e2e/r1-a11y.test.ts`, drove a `--muted-foreground` contrast token fix),
  plus `tests/integration/api/r1-self-service.test.ts` and
  `tests/rls/r1-self-service.test.ts`. Playwright now runs serially with a 15s
  expect timeout (shared seeded DB + dev-server compile latency).
  **M0 shell close-out (2026-08-06):** tenant context & portal scope (shell plan §7)
  completed — role+portal-aware nav, the diocese→parish work-context switcher, and the
  **MM-17 multi-parish member working-parish switcher** (members focus a parish they
  belong to via the shared `cms_working_parish_id` cookie; `MemberParish`-validated at
  the resolver, never role-mutating, audited `context.parish.enter`/`.exit`). Page-level
  forbidden state on `/diocese/aggregate` (G4) and diocese-dashboard portal leaks
  (per-member `/members/*` links in diocese mode) fixed. Gates:
  `tests/integration/api/m0-session-context.test.ts`, `tests/rls/m0-member-working-parish.test.ts`,
  `tests/e2e/m0-tenant-context.test.ts`. Plan:
  [docs/releases/r1-people-core/6-m0-shell-tenant-context.md](docs/releases/r1-people-core/6-m0-shell-tenant-context.md).
  Full suite green (unit/integration/rls/e2e). Plans:
  [docs/releases/r1-people-core/](docs/releases/r1-people-core/).
- **Release R2 — Parish Operations UI (phases 10–11) — complete.** UI over existing
  Phase 3 APIs for **M5 Programs/Ministries**, **M6 Events & Facilities**, and
  **M7 Communications**. Surfaces: `/programs` (+ enrollments, sessions, attendance
  grid), `/organizations` (+ roster, officers, exclusive-membership conflict dialog),
  `/events` (+ RSVP + attendance), `/facilities` (booking + DB EXCLUDE conflict UI),
  `/messages` (composer + delivery status). Nav **Parish** section is role-aware.
  API extensions: program sessions/attendance, org membership leave + officers,
  event attendance GET/PATCH, facility bookings GET, messages GET, message-templates.
  Exit-gate tests: unit (attendance-grid, org display, nav), integration
  (`tests/integration/api/r2-operations-ui.test.ts`), E2E
  (`tests/e2e/r2-parish-operations.test.ts`, `tests/e2e/r2-a11y.test.ts`). Plans:
  [docs/releases/r2-parish-operations/](docs/releases/r2-parish-operations/).
- **Release R3 — Sovereignty & Sharing UI (phase 12) — complete.** UI over existing
  Phase 4 **M4** APIs: role-aware sharing console (`/sharing` — requests create/
  approve/reject, grants issue/revoke, emergency invoke/revoke, contextual
  user/role/secure-link shares), public secure-link viewer (`/share/[token]`),
  authenticated share view (`/shares/[id]`). Hardening: atomic maxViews consume,
  `tokenHash` never returned from share APIs, lifecycle status badges, hard load
  errors, diocese work-context elevation for share manage. Tests: unit
  (`tests/unit/lib/sharing.test.ts`, `sharing-constants.test.ts`), integration
  lifecycle+audit (`tests/integration/api/phase4-sharing.test.ts` incl. concurrent
  maxViews), E2E (`tests/e2e/r3-sharing.test.ts` — auth, admin console, secure-link
  create, axe, member/staff gates). Multi-actor request→approve→revoke journey is
  proven at integration; E2E covers console/role smoke. **Deferred:** richer M3
  diocese dashboards beyond Tier-2 `/diocese/aggregate` (→ R6 reporting); shell-wide
  page-level Share menu (contextual create lives on `/sharing`). Plan:
  [docs/releases/r3-sovereignty-sharing/1-data-sharing-ui.md](docs/releases/r3-sovereignty-sharing/1-data-sharing-ui.md).
- **Release R4 — Sacramental Records & Liturgical Calendar — complete.** **M8:**
  `SacramentalRecord` schema + RLS (privileged parish RW, member own-read,
  `SACRAMENTAL_RECORDS` grant path); CRUD APIs under
  `/api/members/[id]/sacramental-records` and parish search
  `/api/sacramental-records`; dual-write baptism/chrismation to
  `MemberPastoralData`; member profile Sacramental tab; register search UI;
  print certificate MVP; permission resource `member_sacramental_record`.
  **M9:** `LiturgicalObservance` (diocese-wide + parish-local) + RLS; APIs
  `/api/liturgical`; diocese manage UI `/diocese/liturgical`; events calendar
  liturgical overlay. Tests: `tests/rls/r4-sacramental.test.ts`,
  `tests/rls/r4-liturgical.test.ts`, `tests/integration/api/r4-sacramental.test.ts`,
  `tests/e2e/r4-sacramental.test.ts`. Plans:
  [docs/releases/r4-sacramental-liturgical/](docs/releases/r4-sacramental-liturgical/).
  **Peer-review hardening (2026-07-10):** PA-12 overrides are now enforced at
  the DB layer — SECURITY DEFINER `public.permission_decision()` consults
  `ParishPermissionOverride` (deny > allow > role default) and backs
  override-aware read/write policies on `SacramentalRecord` **and**
  `MemberPastoralData` (whose `WITH CHECK` was previously parish-match only);
  register WRITE implies SELECT at the DB floor so staff-override writers can
  maintain rows (API projection still gates reads; the baptism/confirmation
  dual-write additionally needs `member_pastoral_data` read+write overrides,
  surfaced as a clear 403 otherwise). Parish-local liturgical drafts are no
  longer readable by plain members (general SELECT branch now requires
  `isPublished`; writers see drafts via the write policy). API hardening:
  privileged single-record reads audited (`membership.sacramental_record.read`),
  member own-read limited to active records, `spouseMemberId` validated (UUID +
  same parish), register-search date params validated, liturgical POST/PATCH
  validated via `lib/liturgical/validate.ts` (enum/month/day/date bounds),
  liturgical DELETE role guard now matches PATCH, duplicated POST branches
  collapsed. Migration `supabase/migrations/20260710100000_r4_hardening_rls.sql`;
  new tests in `tests/rls/r4-*.test.ts`,
  `tests/integration/api/r4-liturgical.test.ts`,
  `tests/unit/lib/liturgical-validate.test.ts`.
- **Release R5 — Finance & Giving (M10, Phase 20) — implemented (backend + UI).**
  Double-entry ledger (`Account`/`Fund`/`JournalEntry`/`JournalLine`) with
  DB-enforced balancing (deferred constraint trigger), period lock + super-admin
  audited reopen (PA-21), posted-entry immutability (reversing entries only),
  polymorphic diocese/parish/organization ledgers with RLS isolation
  (`current_org_leader_ids()` org-leader scope, parish-admin read-only oversight,
  PA-13), and a config-driven **maker-checker** engine wired into the posting
  lifecycle (`lib/finance/approval-flow.ts`): strict/threshold/hybrid, no
  self-approval, per-entity independent selection (PA-23/24), backed by a DB
  approval-gate trigger so a MANUAL journal cannot post without an
  APPROVED/AUTO_APPROVED request. **Key fix vs. the original grok/codex draft:**
  `postJournalEntry` created entries as `POSTED` then nested-inserted lines,
  which the `assert_posted_lines_immutable` trigger rejects — it now creates
  DRAFT + lines then flips to the target status, so journal/donation/reversal
  posting works. Modules: donations (family-default, explicit member attribution,
  never auto-allocated, PA-22) + campaigns/pledges + lapsed-pledge reminders via
  the M7 comms queue; vendor bills & payments through approval (accrual then cash
  journals, PA-19); budgets + cash/accrual reporting basis (PA-17/18); CSV bank
  reconciliation (PA-20); idempotent Stripe webhook ingestion
  (`/api/webhooks/stripe`, public in `proxy.ts`, IN-6); annual giving statements
  (`@react-pdf/renderer` + Vercel Blob with inline re-render fallback) + idempotent
  send. Full `/finance/*` UI (accounts, periods, journal create/edit/reverse,
  approvals, donations, campaigns, pledges, vendors, bills & payments, budgets,
  reconciliation, giving statements), `/diocese/finance` Tier-2, and
  `/self-service` My Giving. Money stored as integer cents (BIGINT). Migrations
  `20260711000001_r5_finance_core` + RLS `20260711000002_r5_finance_rls.sql`
  + hardening `20260711000003_r5_finance_hardening_rls.sql`. Tests:
  `tests/unit/finance/*`, `tests/rls/r5-invariants.test.ts`,
  `tests/rls/r5-ledger.test.ts`, `tests/integration/api/r5-finance.test.ts`,
  `tests/integration/api/r5-finance-modules.test.ts`, `tests/e2e/r5-finance-ui.test.ts`.
  Deps added: `stripe`, `@react-pdf/renderer`, `@vercel/blob`. Plan:
  [docs/releases/r5-finance-giving/1-finance-giving.md](docs/releases/r5-finance-giving/1-finance-giving.md).
  **Batch giving entry + categories (2026-07-12):** `GivingCategory` (purpose →
  income account + fund/section, seeded from the real Receipts & Payments report)
  + `Donation.categoryId` + `DonationBatch.depositAccountId`; batch entry API
  (`/api/finance/donation-batches/*`), external-donors + giving-categories APIs,
  and UI (`/finance/batches` grid with member/non-member/anonymous-plate donor
  picker, `/finance/giving-categories` admin). A posted batch writes ONE
  consolidated deposit journal (debit cash total, credit each category's income
  account by subtotal) so it reconciles to a single bank-deposit line; the batch
  locks on post. Migrations `20260712000001_r5_giving_categories` +
  `20260712000002_r5_giving_categories_rls.sql`. Design/plan under
  `docs/superpowers/{specs,plans}/2026-07-12-batch-donation-entry*`. Annual
  Receipts & Payments PDF report is the next release (this model feeds it).
- **Release R6 — Reporting & Integrations (M11, M12) — implemented.**
  **Reporting:** code-defined report registry (`lib/reports/`) — each
  `ReportDefinition` declares scope/roles/params and a `run(tx, ctx, params)`
  returning a flat-row `ReportResult`, served by one generic pair of routes
  (`GET /api/reports` catalog, `GET /api/reports/[id]?format=json|csv|pdf`).
  Flat rows are what let one CSV renderer, one PDF renderer, and the
  cross-cutting leak gate iterate every entry generically — a new report is
  covered with no test edit. `lib/reports/render-pdf.tsx` consumes **only** a
  `ReportResult` (unit-asserted to import no data-layer module), so scanning
  the JSON covers the PDF. Reports: `receipts-payments` (flagship annual
  cash-basis statement — giving categories by `section` for receipts, expense
  accounts by the new `Account.reportSection` for payments, Budget/Actual/
  Variance from the fiscal-year `Budget`, "Other receipts"/"Other payments"
  catch-alls), `membership-status`, `sacramental-register`,
  `program-attendance`, `event-attendance`, `giving-summary`,
  `pledge-fulfillment`, `income-vs-budget`, `fund-balances`, and diocese-scope
  `diocese-{membership,sacramental,giving,pledges}`. UI: `/reports` hub +
  `/reports/[id]` runner, `/finance/reports` + dedicated
  `/finance/reports/receipts-payments`, `/diocese/finance/policies` (RP-9/DA-12
  approval-policy dashboard), and five new sections on `/diocese/aggregate`.
  Seven new self-securing Tier-2 views (`diocese_approval_policy_dashboard`,
  `diocese_approval_request_summary`, `diocese_parish_membership_trend`,
  `diocese_parish_{sacramental,attendance,event,pledge}_summary`).
  **Integrations (M12):** outbound webhooks via a **transactional outbox** —
  routes append a thin `WebhookEvent` inside the same `withTenant` txn as the
  domain write; a privileged cron worker (`lib/webhooks/worker.ts`,
  `/api/jobs/deliver-webhooks` every 5 min) fans out to `WebhookDelivery` and
  delivers HMAC-signed (`sha256=HMAC(secret, ts + '.' + body)`) POSTs with a
  1/5/30/120/360-minute backoff ladder and dead-letter at 6 attempts. Signing
  secrets are parish-admin-only under RLS and returned exactly once.
  **Key gotcha:** `emitWebhookEvent` uses `createMany`, not `create` — Prisma's
  `create` emits `RETURNING`, which Postgres evaluates against the SELECT
  policy that parish staff deliberately lack, so `create` would break emission
  for every staff-authored write. Management API under
  `/api/integrations/webhooks/*` + `/settings/integrations` UI. Member CSV
  import (`lib/members/import.ts`, `POST /api/members/import`,
  `/members/import`) is stateless dry-run → commit with per-row errors and
  partial success; imports intentionally do **not** emit webhooks. Shared
  `lib/csv.ts` (formula-injection neutralization + quote-aware parsing) now
  backs the member export too. New permission resources `report` (read/export)
  and `member_import` (write); **`diocese_report_viewer` had no
  `DEFAULT_PERMISSIONS` entry at all** — a silent-403 trap now fixed.
  **Exit gate:** `tests/integration/api/r6-sensitive-leak.test.ts` poisons the
  fixture parish with sentinel values and sweeps every registry report × role ×
  json/csv, the member export per role, all ten diocese views, and every stored
  webhook payload. Migrations `20260718020514_r6_reporting_integrations` +
  `supabase/migrations/20260717000002_r6_reporting_integrations_rls.sql`.
  **Deferred:** RP-3 ad-hoc query builder → R7; IN-1 public REST API + scoped
  API keys → later (no consumer yet); real `.xlsx` export; Resend/Twilio
  production adapters (the provider seam is stubbed — Stripe IN-6 *is* live).
  Plans: [docs/releases/r6-reporting-integrations/](docs/releases/r6-reporting-integrations/).

## How to run

- Tests: `npm run test:unit` · `test:integration` · `test:rls` · `test:e2e` · `ci` (full
  local pipeline). Coverage: `npm run test:coverage`.
- **Database migrations (both tracks):**
  - **Local:** `npm run db:migrate:all` (or `db:rebuild`) — `prisma migrate deploy` then
    all `supabase/migrations/*.sql` against `DATABASE_URL` (local Supabase on :54322).
  - After authoring a new Prisma migration: `npm run db:migrate` (= `prisma migrate dev`
    + local RLS apply).
  - **Production:** Vercel `npm run build` runs `db:migrate:all` against
    `DATABASE_URL` / `POSTGRES_URL_NON_POOLING` so schema **and** RLS land on deploy.
    Preview deploys skip DB migrate unless `MIGRATE_ON_PREVIEW=1`, but only once a DB URL resolves;
    with none (Preview today, see "Deploy") `scripts/db-migrate-all.js` exits 1 and the build fails.
  - Supabase SQL is tracked in `_app_sql_migrations` (skip already-applied files;
    force with `APPLY_SQL_FORCE=1`). Prefer idempotent SQL (`DROP POLICY IF EXISTS`, etc.).
  - **Native Supabase branches:** `npm run db:branch:generate` builds the checked-in
    `supabase-branch/supabase/` deployment bundle from both migration tracks; CI verifies it
    with `npm run db:branch:check`. Configure the GitHub integration working directory as
    `supabase-branch`; never enable Supabase production deployment.
- Local DB: Supabase local stack (`supabase start`); `DATABASE_URL` points at port 54322.
  Prisma config: `prisma.config.ts`.

## Branching & deployment workflow (canonical 2026-07-15)

- **`preview` is the integration/QA branch (staging); `main` is production.** Flow:
  `feature/x` → PR → `preview` (QA on `preview.cms.aleag.io`, persistent Supabase branch DB)
  → release PR `preview → main` (merge commit, not squash) → prod (`cms.aleag.io`).
  Feature branches come off `preview` and PRs target `preview` (squash-merge). Hotfixes:
  branch off `main` → PR → `main`, then immediately PR `main → preview` to reconverge.
  Nothing lands on `preview`/`main` except via PR; no force-pushes. Full doc:
  [docs/ops/branching-workflow.md](docs/ops/branching-workflow.md) (includes the
  `*_OVERRIDE` env wiring meant to keep preview off the prod DB — check
  `/api/health` for `consistent: true` + expected project ref per env). As of 2026-11-29
  neither that wiring nor the persistent Supabase preview branch exists; see "Deploy".

## Working agreement

- **Definition of Done:** code + tests merged; access-control behavior verified by a test;
  audit row asserted where the action is auditable; docs updated. Write RLS / finance /
  permission tests **first**.
- Tenant-scoped reads/writes go through `withTenant` — never the bare privileged Prisma
client (that is reserved for provisioning, the claims hook, and audit writes).
<!-- END:project-status -->

## Deploy

How this repo reaches production, in brief. The flow and its rules are canonical in
"Branching & deployment workflow (canonical 2026-07-15)" above and
[docs/ops/branching-workflow.md](docs/ops/branching-workflow.md). Live state checked 2026-11-29.

- **Target** - Vercel project `cms` (Next.js, Node 24.x); production is `https://cms.aleag.io`.
  Staging is branch `preview` on `https://preview.cms.aleag.io`, still serving a 2026-08-31 build
  whose Supabase preview branch no longer exists (health 503). Other branches get Vercel URLs.
- **Trigger** - Automatic on merge: Vercel's GitHub integration builds production on every push
  to `main` (normally the release PR `preview -> main`). No GitHub workflow deploys; `ci.yml`
  only tests. `scripts/vercel-ignored-build-step.sh` is not configured, so every push builds.
- **Production branch** - `main`. Feature work branches off `preview` (hotfixes off `main`).
- **Gate before deploy** - `npm run ci`, then green CI on the release PR (`.github/workflows/ci.yml`
  also runs `api-docs:ci` and `npm run build`). Vercel does not wait for CI and `main` requires no
  status check. Preview QA and its migration rehearsal are unavailable (see Target, Migrations).
- **Migrations** - The production build applies them: `npm run build` runs `db:migrate:all`
  (`prisma migrate deploy`, then `supabase/migrations/*.sql`), then `next build`. A failed step
  fails the deploy but earlier steps stay applied. Preview builds all fail here (see "How to run").
- **Config and secrets** - The only Vercel env vars (project or team) are 16 Production-scoped
  Supabase integration vars (`POSTGRES_*`, `SUPABASE_*`, `NEXT_PUBLIC_SUPABASE_*`): no Preview vars,
  no `*_OVERRIDE` wiring and no app secrets (`docs/ops/environments-and-domains.md` 3.1, 7).
- **Verify** - `curl -s https://cms.aleag.io/api/health` must show `ok` and `consistent` true,
  `env` production, `gitBranch` main, `commit` = merged sha. Build status (failures point to logs):
  `gh api repos/aleag-io/cms/commits/main/status --jq '.statuses[]|select(.context=="Vercel")'`
- **Rollback** - Unknown: no documented procedure; owner to confirm. Options: a revert PR to `main`
  (normal build; migrations only roll forward) or Vercel Instant Rollback, after which `main` pushes
  do not go live until a deployment is promoted. Neither undoes a migration (no down migrations).
- **Ask first** - Merging or pushing to `main` (production deploy and migration; its ruleset only
  blocks deletion and force-push). Any Vercel promote, rollback, redeploy or env change. Supabase
  branch or integration changes. `MIGRATE_ON_PREVIEW=1`. Remote `db:migrate:all`/`db:seed:preview`.

<!-- BEGIN:fleet-baseline v1 -->
<!-- Generated by fleet/scripts/sync-agents.sh — do not edit inside these markers. -->

## Fleet conventions

These rules hold in every `aleag-io` repository. Anything written elsewhere in
this file is specific to this repo and takes precedence over this section.

- **Conventional Commits.** `feat:`, `fix:`, `docs:`, `refactor:`, `test:`,
  `chore:`; `BREAKING CHANGE:` in the footer. Never `WIP`, `update stuff`, or
  `fixed bug`. `things` and `waivers` cut releases from these messages with
  semantic-release, so the type you choose moves a version number.
- **Never commit to the production branch directly.** Always branch, then open a
  PR. In most repos the base is `main` and branches are `feat/<desc>` or
  `fix/<desc>` — but check this repo's own workflow section first. `cms`
  integrates through `preview` and treats `main` as production, so its feature
  branches come off `preview`, not `main`.
- **Never commit secrets.** `.env*` files are gitignored and stay that way. Keys
  belong in the deploy target's environment settings, not the repo.
- **`NEXT_PUBLIC_*` is public.** It is inlined into the client bundle. A secret
  in one is a published secret.
- **TypeScript strict** wherever TypeScript is used, with `@/*` aliased to the
  repo (or app) root.
- **Repos are not interchangeable.** Framework and library versions differ
  across the fleet — Next.js spans 14 to 16, Prisma spans 6 to 7, and the
  shadcn style and icon set differ per repo. Before copying a component, config
  or pattern from a sibling repo, check that it applies here.
- **Read this repo's own sections before acting.** They describe the
  load-bearing rules this baseline deliberately does not repeat.

## Plans and specs live in the repo they belong to

Every repo keeps its own planning documents, committed alongside the code they
describe:

```
docs/superpowers/
├── plans/YYYY-MM-DD-<slug>.md          what will be built, in what order
└── specs/YYYY-MM-DD-<slug>-design.md   the design it was agreed against
```

- **Date-prefix every file** (`2026-08-07-boldsign-migration.md`) so the
  directory sorts chronologically and a stale plan is obvious at a glance.
- **Commit them.** These are project history, not scratch files — a plan that
  only exists in one machine's session storage is lost to everyone else.
- **Read the existing plans before starting related work.** A plan in
  `docs/superpowers/plans/` may already cover the task, may have been superseded
  by a later one, or may record a decision that has since been reversed. Check
  the dates.
- **Never write a plan for one repo into another**, and never into the
  `fleet` meta-repo — plans belong with the code they describe. `fleet`
  holds only fleet-wide tooling.
- Claude Code's own plan-mode files under `~/.claude/plans/` are session
  artifacts on a single machine. They are not a substitute for a committed plan.
<!-- END:fleet-baseline -->

<!-- BEGIN:fleet-profile-nextjs-supabase v1 -->
<!-- Generated by fleet/scripts/sync-agents.sh — do not edit inside these markers. -->

## Next.js + Supabase profile

- **App Router only.** Server Components by default; `"use client"` only for
  hooks, interactive primitives, or browser APIs. Keep client components small
  and pass Server Components through as `children`.
- **Client components never import Prisma** or read server-only environment
  variables.
- **shadcn/ui lives in `components/ui/*`** — do not relocate it, `components.json`
  depends on the path. Compose with CVA variants and `cn()` from `lib/utils.ts`.
- **Use design tokens** (`bg-background`, `text-foreground`), never hardcoded
  colors. Tailwind is configured with CSS-variable tokens in `app/globals.css`.
- **Prisma client is a singleton** (`lib/prisma.ts`) so dev hot-reload does not
  exhaust connections. Use `prisma.$transaction` for multi-step atomic work.
- **Supabase Auth is the session source.** Row Level Security is the security
  boundary — the UI is not. Any table reachable through PostgREST needs policies
  before it holds real data.
- **Validate inputs with Zod** inside Server Actions, and revalidate with
  `revalidatePath` / `revalidateTag` after mutations.
<!-- END:fleet-profile-nextjs-supabase -->
