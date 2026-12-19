# ADR 0003: Workspaces (tenants), isolation and migration plan

Status: accepted (owner decisions 2026-11-28) · Date: 2026-11-28 · Ticket: TM-61 (feeds TM-84, TM-85, TM-86, TM-87, TM-88)

## Context

ADR 0001 gave us domains, `ctx` and a layer-boundary test; `ctx.workspaceId` is still `null`. ADR 0002 deferred React/TypeScript. TM-61 asks for the remaining decision: how tenancy is introduced, in small steps, without a rewrite. Budget stays $0 (Cloudflare Workers + D1).

What the code looks like today (checked in `WEB/src/db/schema.ts` and `domains/access`):

- Access is **project-scoped**: `project_members(project_id, user_id, role)` plus per-member permissions. There is no owner above a project.
- `SUPER_ADMIN` has implicit access to **every** project (`getProjectAccess`, `requireProjectRole`, `listAccessibleProjects`). This conflicts with the planned "support access must be explicit and audited" (TM-85).
- Global uniques that assume one tenant: `projects.prefix`, `tasks.ticket_id` (`TM-12`), `sprints.sprint_id` (`TM-S1`). Two customers cannot both own prefix `TM`.
- `app_settings` is one global key-value table (mail transport, Resend key, auth secret). Some of it is platform-level, some will become per-workspace (AI key, TM-89).
- `access_audit`, `notifications`, `job_runs`, `security_findings`, `github_events` have no tenant link, or only an indirect one through `project_id`.
- D1 is SQLite: no row-level security. Isolation must be enforced in our query layer.

## Decision

### 1. Tenancy model: shared database, `workspace_id` on the root row only

- New tables: `workspaces(id, name, slug, owner_id, plan, created_at)` and `workspace_members(workspace_id, user_id, role)`.
- `projects.workspace_id` is the **single tenant column** (NOT NULL after backfill). Everything under a project (tasks, sprints, comments, activity, invitations, GitHub links) is reached through `project_id` and inherits the workspace. We do **not** copy `workspace_id` onto every row.
- Trade-off: one column is easy to migrate and cannot drift, but every query on a child table must join through `projects`. To keep that safe, child lookups go through a small `projectsVisibleTo(ctx)` query that returns allowed project ids, and no action queries `tasks`/`sprints` by bare id any more.
- Tables that are naturally workspace-level (labels if they become shared, `workspace_settings`, API tokens when TM-87 lands, quotas) carry `workspace_id` directly.
- Rejected: one D1 database per tenant. It gives hard isolation but needs a routing layer, per-tenant migrations and does not fit the free D1 limits. Revisit only if a customer needs data residency.

### 2. Roles

- **Workspace role** (`OWNER`, `ADMIN`, `MEMBER`) controls workspace settings, members and project creation.
- **Project role** (existing `ADMIN`/`MEMBER` + permissions) is unchanged and stays inside the workspace. A project member must also be a workspace member (enforced in `projects/invite.ts`).
- A user can belong to **several workspaces** from v1 (decided). The data model supports it from the start; the UI may ship single-workspace first.
- `user.role = SUPER_ADMIN` keeps its implicit access **for now** (personal project, one operator). Restricting it is a precondition for public sign-up (see 4).

### 3. Identifiers

- `projects.prefix` unique per workspace: `UNIQUE(workspace_id, prefix)`.
- Ticket and sprint ids stay human-readable (`TM-12`, `TM-S1`), so `ticket_id` and `sprint_id` become unique per workspace too, and every URL that carries a ticket id is resolved **inside** `ctx.workspaceId`.
- Because SQLite cannot drop a column-level `UNIQUE`, this needs a table rebuild migration (create new, copy, swap) for `projects`, `tasks`, `sprints`. These run last (step 6) and are the riskiest; they get a backup and a dry run on a copy of production.
- Public share links (`tasks.share_token`) stay globally unique random tokens; they resolve the workspace from the task, never from the request.

### 4. Platform admin and support access (deferred until public sign-up)

The app is already used by the owner's friends and acquaintances, so it stores other people's personal data (name, e-mail, ticket content) and KVKK/GDPR duties apply in principle, with low risk for a small invited circle. Until registration is open: `SUPER_ADMIN` keeps implicit access, but users are told so in a short privacy notice (who can see what, how to ask for deletion), and deletion/export requests are handled by hand. The full design below (audited support access, policy, self-service export/delete) is the target and must be done **before** TM-86 opens registration to strangers.

- `/admin` Workspaces tab (TM-85) lists metadata only: member and project counts, size, last activity. No ticket titles or bodies.
- Reading content requires a "support access" action: reason text, time-boxed grant (default 1 hour), one `access_audit` row on grant and one per content read. `access_audit` gets `workspace_id`.
- Privacy policy and terms must say this (TM-86).

### 5. Settings split

- `app_settings` stays for **platform** values (auth secret, mail transport, platform Resend key, Turnstile keys).
- `workspace_settings(workspace_id, key, value, updated_at)` is new, for per-workspace values (default language, AI provider and key for TM-89). Secrets are encrypted with a platform key from the Worker secret store before they reach D1.

### 6. Enforcement (the part that makes this safe)

1. `requestCtx` resolves `workspaceId` from the session (active workspace, stored per user; defaults to their only workspace). A user in several workspaces switches explicitly.
2. Actions never receive a raw workspace id from the client. Only `ctx.workspaceId` is trusted.
3. A new boundary test fails the build if a query file reads `projects`, `tasks`, `sprints` or `project_members` without going through the `visibleTo(ctx)` helper.
4. A cross-tenant test suite (TM-84): for each route, user A in workspace A requests workspace B's ids and must get 404 (not 403, so existence does not leak).
5. Rate limits and quotas key on `workspace_id` (TM-86), so one customer cannot exhaust the free Cloudflare limits.

### 7. API tokens and MCP (TM-87, TM-88)

A token belongs to a user **and** a workspace, carries that user's role in it, is stored hashed and shown once. The MCP server is a thin Worker over the same REST API, so it inherits all of the above. It needs the MCP SDK dependency: confirm first.

### 8. Frontend

No change to ADR 0002: stay vanilla + JSDoc `@ts-check`. The only UI work tenancy forces is a workspace switcher in the header and the Workspaces admin tab. Re-evaluate React after those two exist.

## Migration plan (each step is one small PR, tests green before and after)

| # | Step | Behaviour change |
|---|------|------------------|
| 1 | `workspaces`, `workspace_members` tables; create one default workspace; backfill members from existing project members | none |
| 2 | Add nullable `projects.workspace_id`, backfill, then NOT NULL | none |
| 3 | `ctx.workspaceId` populated; `visibleTo(ctx)` helper; move reads/writes of `projects`, `tasks`, `sprints` behind it, one domain per PR; add the boundary test | none for a single workspace |
| 4 | Workspace roles and membership checks | none for a single operator |
| 5 | `workspace_settings`; move AI/language settings there | none |
| 6 | Rebuild migrations: per-workspace uniqueness for `prefix`, `ticket_id`, `sprint_id` | none until a second workspace exists |
| 7 | Cross-tenant test suite, workspace switcher, Workspaces admin tab (TM-84/TM-85) | new UI |
| 8 | **Before sign-up:** drop `SUPER_ADMIN` implicit content access; support-access grant + audit; privacy policy, terms, data export/delete | SUPER_ADMIN must request access |
| 9 | Public sign-up with e-mail verification, Turnstile, quotas (TM-86) | opens registration |

Steps 1 to 3 are invisible to users and can ship as soon as they are reviewed. Step 6 is the only migration that cannot be undone by reverting the commit; take a D1 export first.

## Consequences

- Good: one tenant column, one enforcement point, existing data keeps working throughout, and public sign-up (TM-86) arrives last, after isolation is tested.
- Cost: joins through `projects` on child tables, a table-rebuild migration, and (later, step 8) a stricter SUPER_ADMIN that makes support work slower on purpose.
- Quotas: code constants for now; a paid plan is undecided. `workspaces.plan` stays a nullable column so it can be added without a migration of meaning.
- Open: open-source licence (TM-86).
