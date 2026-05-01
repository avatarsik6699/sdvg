# TECHNICAL SPECIFICATION (SPEC.md): `sdvg`

> **For AI agent**: Read this file in full before starting any phase.
> Confirm understanding of constraints and the phased development model.
> When this file changes, run `/spec-sync [description of change]` immediately.

## Metadata

| Field | Value |
|-------|-------|
| Document Version | `v2.0` |
| Date | `2026-05-02` |
| Architect / Owner | `v.godlevskiy` |
| Contract Version | `v1.1` (see `docs/CONTEXT.md`) |
| Stack | See [docs/STACK.md](./STACK.md) |
| Domain | Medical decision-support tools platform; MVP module is a psychiatry antidepressant hyperbolic tapering calculator |

---

## 1. Project Overview and Goals

### 1.1 Problem

Clinicians need a practical way to build antidepressant tapering schemes that account for hyperbolic receptor occupancy, patient risk factors, and dosage forms available in Russia. Without a dedicated tool, tapering plans are calculated manually, are hard to reproduce, and are difficult to export or revisit later.

The product is also intended to become a broader multi-specialty medical tools platform, so the first tool must not force future neurology, general practice, or other specialty calculators into the same data model.

### 1.2 Goal and Success Metrics

Build an MVP of `MedTools` with the first active bounded context, `Psychiatry`, and the first active tool, `Antidepressant Tapering Calculator`.

Success criteria:

- A user can select any seeded antidepressant by INN or trade name.
- A user can enter current dose, treatment duration, withdrawal history, and optional tapering pace override.
- The backend returns a risk category, recommended pace, selected pace, practical tapering steps, warnings, and limitations.
- The result can be copied and exported as PDF and XLSX through backend-generated files.
- Optional registration provides persistent calculation history.
- The tapering page is server-rendered and indexable.
- The platform architecture supports adding new specialties and tools without modifying existing tool-specific tables.

### 1.3 Project Boundaries

| Included | Excluded |
|----------|----------|
| Psychiatry bounded context and antidepressant tapering calculator | Other specialties and tools in MVP |
| Seeded drug, pace, trade-name, and Russian dosage-form reference data | Admin UI for editing reference data |
| Anonymous calculation and export | Binding anonymous sessions to a newly registered account |
| Optional email/password registration, JWT auth, refresh-token rotation, email verification reminder | Blocking users when email is not verified |
| Authenticated user history | Long-term anonymous history |
| Backend-generated PDF/XLSX export | Heavy export generation in the browser |
| Russian UI strings with i18n-ready structure | Full English localization in MVP |
| VPS deployment through existing Docker Compose/Nginx baseline | Kubernetes or managed cloud platform |
| Basic observability and backups appropriate for VPS | Full Prometheus/Grafana/Loki stack in MVP |

---

## 2. Domain Context

### 2.1 Platform Model

The product is a multi-specialty medical tools platform:

- Each medical specialty is a bounded context, represented by a `specialty`.
- Each clinical tool inside a specialty is an independent domain, represented by a `tool`.
- Platform concerns such as auth, users, sessions, export jobs, i18n, and audit live outside tool domains.
- Tool-specific reference data belongs to the specialty schema that owns the tool.
- Unified calculation history is stored in the platform context with tool-specific JSON snapshots.

### 2.2 Roles and Permissions

| Role | Capabilities | Restrictions |
|------|--------------|--------------|
| Anonymous user | Use calculator, request export for current calculation, copy result | No persistent account history; anonymous server history has short TTL |
| Registered user, email unverified | Use calculator, export, view persistent history | Sees email verification reminder; MVP does not block functionality |
| Registered user, email verified | Use calculator, export, view persistent history | No admin capabilities |
| Admin | Future role for content/reference management | Admin UI is out of MVP scope |
| Architect | Defines SPEC, phases, contracts, and review notes | Does not bypass phase-gate process |
| AI_Agent | Implements approved phase scope and runs gate checks | Must obey phase scope and must not push to `main` or `develop` |

### 2.3 Key Entities

```text
User
  -> RefreshToken
  -> EmailVerification
  -> CalculationSession
  -> ExportJob

Specialty
  -> Tool
  -> CalculationSession

Psychiatry/Tapering:
  TaperingDrug
    -> TaperingDrugTradeName
    -> TaperingDrugPace
    -> TaperingDrugRFForm
  CalculationRequest
    -> RiskResult
    -> TaperingPlan
    -> TaperingStep
```

### 2.4 Clinical Scope

The tapering calculator is a clinical decision-support tool. It must always present a disclaimer that the generated plan is advisory and the final clinical decision remains with the clinician. The interface and exports must not present the output as an automatic prescription.

---

## 3. Data Model

### 3.1 Storage Strategy

Use PostgreSQL schemas as namespaces:

- `platform`: shared platform entities.
- `psychiatry`: psychiatry bounded context and tapering reference data.
- Future schemas such as `neurology` and `general_practice` may be added later.

Rules:

- Do not create one universal `drugs` or `references` table for all tools.
- Tool-specific data belongs to the owning bounded context.
- Cross-schema foreign keys are avoided except where an explicit platform dependency is required.
- `platform.calculation_sessions` stores unified history through `input_snapshot JSONB` and `output_snapshot JSONB`.
- JSON snapshots include a schema/tool version so future algorithm changes remain traceable.

### 3.2 Platform Schema

```text
platform.users(
  id uuid pk,
  email varchar(255) unique not null,
  hashed_password varchar(255) not null,
  is_email_verified boolean default false,
  is_active boolean default true,
  created_at timestamptz,
  updated_at timestamptz
)

platform.email_verifications(
  id uuid pk,
  user_id uuid fk users(id),
  token varchar(128) unique not null,
  expires_at timestamptz not null,
  verified_at timestamptz,
  created_at timestamptz
)

platform.refresh_tokens(
  id uuid pk,
  user_id uuid fk users(id),
  token_hash varchar(128) unique not null,
  expires_at timestamptz not null,
  revoked_at timestamptz,
  created_at timestamptz
)

platform.specialties(
  id serial pk,
  slug varchar(50) unique not null,
  name_ru varchar(100) not null,
  name_en varchar(100) not null,
  is_active boolean default true,
  sort_order integer default 0
)

platform.tools(
  id serial pk,
  specialty_id integer fk specialties(id),
  slug varchar(50) not null,
  name_ru varchar(200) not null,
  name_en varchar(200) not null,
  description_ru text,
  description_en text,
  is_active boolean default true,
  sort_order integer default 0,
  unique(specialty_id, slug)
)

platform.calculation_sessions(
  id uuid pk,
  tool_id integer fk tools(id),
  user_id uuid null fk users(id) on delete set null,
  session_token varchar(64) null,
  input_snapshot jsonb not null,
  output_snapshot jsonb not null,
  schema_version varchar(10) default '1.0',
  created_at timestamptz,
  expires_at timestamptz null
)

platform.export_jobs(
  id uuid pk,
  session_id uuid fk calculation_sessions(id),
  user_id uuid null fk users(id) on delete set null,
  format varchar(10) not null,
  status varchar(20) not null,
  file_path varchar(500) null,
  download_token varchar(128) unique null,
  expires_at timestamptz null,
  created_at timestamptz,
  updated_at timestamptz
)
```

Required indexes:

- `users.email`
- `email_verifications.token`
- `refresh_tokens.token_hash`
- `calculation_sessions.user_id` where not null
- `calculation_sessions.session_token` where not null
- `calculation_sessions.tool_id`
- `calculation_sessions.created_at desc`
- `export_jobs.download_token`
- `export_jobs.status`

### 3.3 Psychiatry Schema

```text
psychiatry.tapering_drugs(
  id serial pk,
  drug_name varchar(100) not null,
  drug_class varchar(50),
  target_type varchar(50),
  emax numeric(7,3) not null,
  ed50 numeric(8,3) not null,
  minimum_therapeutic_dose_mg numeric(8,3) not null,
  drug_risk_score smallint not null check in (0, 1, 2, 4),
  tmax_hours numeric(5,1) null,
  half_life_hours numeric(6,1) null,
  alternate_day_allowed boolean default false,
  notes text null,
  is_active boolean default true,
  created_at timestamptz
)

psychiatry.tapering_drug_trade_names(
  id serial pk,
  drug_id integer fk tapering_drugs(id) on delete cascade,
  trade_name varchar(100) not null,
  unique(drug_id, trade_name)
)

psychiatry.tapering_drug_paces(
  id serial pk,
  drug_id integer fk tapering_drugs(id) on delete cascade,
  pace varchar(20) not null check in ('fast', 'moderate', 'slow', 'very_slow'),
  step_percent numeric(5,2) not null,
  unique(drug_id, pace)
)

psychiatry.tapering_drug_rf_forms(
  id serial pk,
  drug_id integer fk tapering_drugs(id) on delete cascade,
  form_type varchar(30) not null,
  strength_mg numeric(8,3) not null,
  is_divisible boolean default false,
  max_division_fraction numeric(4,3) null,
  min_achievable_dose_mg numeric(8,3) null,
  notes varchar(300) null
)
```

Search indexes:

- Full-text or trigram search for `tapering_drugs.drug_name`.
- Full-text or trigram search for `tapering_drug_trade_names.trade_name`.

### 3.4 Seed Data

Initial drug reference set:

| Drug | Class | Target | Emax | ED50 mg | Min therapeutic mg | Risk score |
|------|-------|--------|------|---------|--------------------|------------|
| Escitalopram | SSRI | SERT | 89.8 | 2.73 | 10 | 2 |
| Fluoxetine | SSRI | SERT | 86.1 | 1.91 | 20 | 0 |
| Fluvoxamine | SSRI | SERT | 96.2 | 17.42 | 50 | 1 |
| Paroxetine | SSRI | SERT | 97.2 | 5.61 | 20 | 4 |
| Sertraline | SSRI | SERT | 92.0 | 7.78 | 50 | 1 |
| Duloxetine | SNRI | SERT/NET | 90.5 | 6.24 | 30 | 2 |
| Venlafaxine | SNRI | SERT/NET | 93.3 | 6.34 | 37.5 | 4 |
| Vortioxetine | SMS | SERT | 100.0 | 4.10 | 10 | 2 |
| Trazodone | SARI | SERT | 99.9 | 16.61 | 50 | 1 |
| Mirtazapine | NaSSA | alpha-2 | 37.6 | 6.61 | 15 | 2 |
| Clomipramine | TCA | NET | 100.0 | 9.91 | 25 | 4 |

Initial tapering paces:

| Drug | Fast | Moderate | Slow | Very slow |
|------|------|----------|------|-----------|
| Escitalopram | 9.0 | 5.0 | 3.0 | 1.5 |
| Fluoxetine | 11.0 | 5.0 | 3.0 | 1.5 |
| Fluvoxamine | 11.0 | 5.0 | 3.0 | 1.5 |
| Paroxetine | 9.0 | 5.1 | 2.8 | 1.5 |
| Sertraline | 10.0 | 5.0 | 2.6 | 1.5 |
| Duloxetine | 10.0 | 6.0 | 2.5 | 1.5 |
| Venlafaxine | 10.0 | 5.0 | 2.5 | 1.5 |
| Vortioxetine | 10.0 | 5.0 | 2.5 | 1.5 |
| Trazodone | 12.5 | 6.0 | 2.5 | 1.5 |
| Mirtazapine | 4.0 | 2.0 | 1.0 | 0.75 |
| Clomipramine | 14.0 | 6.0 | 3.0 | 1.5 |

`Very slow = 1.5%` is accepted for MVP as the midpoint of the 1-2% range and remains a clinical expert review item.

Initial Russian dosage forms:

| Drug | Form | Strength mg | Division | Min achievable mg |
|------|------|-------------|----------|-------------------|
| Escitalopram | tablet | 10 | 1/4 | 2.5 |
| Fluoxetine | capsule | 20 | none | 20 |
| Fluvoxamine | tablet | 50 | 1/4 | 12.5 |
| Fluvoxamine | tablet | 100 | 1/4 | 25 |
| Paroxetine | tablet | 20 | 1/4 | 5 |
| Sertraline | tablet | 50 | 1/4 | 12.5 |
| Sertraline | tablet | 100 | 1/4 | 25 |
| Duloxetine | capsule | 30 | none | 30 |
| Duloxetine | capsule | 60 | none | 60 |
| Venlafaxine | tablet_ir | 37.5 | 1/4 | 9.375 |
| Venlafaxine | tablet_ir | 75 | 1/4 | 18.75 |
| Venlafaxine | xr_capsule | 75 | none | 75 |
| Venlafaxine | xr_capsule | 150 | none | 150 |
| Vortioxetine | tablet | 10 | 1/4 | 2.5 |
| Vortioxetine | tablet | 20 | 1/4 | 5 |
| Trazodone | xr_tablet | 150 | 1/6 | 25 |
| Mirtazapine | tablet | 30 | 1/4 | 7.5 |
| Mirtazapine | tablet | 45 | 1/4 | 11.25 |
| Clomipramine | tablet | 25 | 1/4 | 6.25 |

---

## 4. API / Backend Contract

### 4.1 Architecture Constraints

The existing backend template structure is authoritative. New code must extend the current `app/` layout instead of replacing it with a new directory tree:

```text
app/
  api/v1/
  core/
  db/
  modules/
  shared/
```

Within this structure, implement DDD-like boundaries:

- API modules validate HTTP input and serialize HTTP output.
- Application services/use cases orchestrate work.
- Domain services contain pure business logic and must not depend on FastAPI, SQLAlchemy, Redis, or the filesystem.
- Repositories isolate persistence details.
- Infrastructure code owns SQLAlchemy models, Redis/ARQ integration, email, and export file generation.

### 4.2 Business Logic

Risk score:

```text
total_score = duration_score + drug_risk_score + dose_score + withdrawal_score
```

| Parameter | Values |
|-----------|--------|
| duration | `lt_1m` -> 0, `1_6m` -> 0, `6_12m` -> 1, `1_3y` -> 2, `gt_3y` -> 3 |
| drug risk | lowest -> 0, low -> 1, moderate -> 2, high -> 4 |
| dose | `current_dose <= minimum_therapeutic_dose` -> 0; above minimum therapeutic dose -> 1 |
| withdrawal | `no_attempts`/`no_symptoms` -> 0, `mild_moderate` -> 1, `severe` -> 2, `very_severe` -> 3 |

| Total | Category | Recommended pace |
|-------|----------|------------------|
| 0 | `low` | `fast` |
| 1-4 | `medium` | `moderate` |
| 5-8 | `high` | `slow` |
| >= 9 | `very_high` | `very_slow` |

Tapering model:

```text
RO(d) = (Emax * d) / (ED50 + d)
d = (ED50 * RO) / (Emax - RO)
```

Iteration:

1. Convert current dose to receptor occupancy.
2. Subtract the selected pace's `step_percent`.
3. Convert target occupancy back to theoretical dose.
4. Round up to the nearest practical dose from available dosage forms.
5. Repeat until target occupancy is `<= 0` or theoretical dose is below the minimum achievable dose.
6. Stop after 100 steps and return a warning if the loop guard is reached.

Hold duration:

- Fluoxetine: `4-8 weeks`.
- All other seeded drugs: `2-4 weeks`.

Practical dose engine:

- Generate available units from drug forms and allowed divisions.
- Choose the minimum achievable dose that is greater than or equal to the theoretical dose.
- Build instructions with a greedy combination of up to 3 units.
- Capsules and XR capsules are not divisible.
- If no practical lower dose is available, return a limitation warning instead of inventing a dose.

### 4.3 HTTP API

Base path: `/api/v1`.

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `GET` | `/health` | Public | Health check |
| `POST` | `/auth/register` | Public | Register with email/password |
| `POST` | `/auth/login` | Public | Issue access token and refresh token |
| `POST` | `/auth/refresh` | Refresh cookie | Rotate refresh token and issue new access token |
| `POST` | `/auth/logout` | Authenticated | Revoke refresh token |
| `POST` | `/auth/verify-email` | Public | Verify email by token |
| `POST` | `/auth/resend-verification` | Authenticated | Send a new verification email |
| `GET` | `/users/me` | Authenticated | Current user profile |
| `GET` | `/history` | Authenticated | Current user's calculation history |
| `GET` | `/psychiatry/tapering/drugs` | Public | Active drug list |
| `GET` | `/psychiatry/tapering/drugs/search?q=` | Public | Search by INN and trade names |
| `GET` | `/psychiatry/tapering/drugs/{id}` | Public | Drug details |
| `POST` | `/psychiatry/tapering/calculate` | Public, optional auth | Calculate tapering plan |
| `POST` | `/export/request` | Public, optional auth | Start PDF/XLSX export from session |
| `GET` | `/export/{job_id}` | Public by token or owner auth | Export job status |
| `GET` | `/export/{job_id}/download` | Public by one-time token or owner auth | Download generated file |

### 4.4 Calculation Request

```json
{
  "drug_id": 1,
  "current_dose": 20.0,
  "duration_label": "1_3y",
  "withdrawal_history": "mild_moderate",
  "pace_override": null,
  "session_token": "anon_abc123"
}
```

Validation:

- `drug_id`: existing active drug.
- `current_dose`: decimal, `> 0`, precision up to 3 decimal places.
- `duration_label`: one of `lt_1m`, `1_6m`, `6_12m`, `1_3y`, `gt_3y`.
- `withdrawal_history`: one of `no_attempts`, `no_symptoms`, `mild_moderate`, `severe`, `very_severe`.
- `pace_override`: null or one of `fast`, `moderate`, `slow`, `very_slow`.
- `session_token`: optional anonymous token, max 64 characters.

### 4.5 Calculation Response

```json
{
  "session_id": "uuid",
  "recommended_pace": "slow",
  "used_pace": "slow",
  "pace_was_overridden": false,
  "risk": {
    "duration_score": 2,
    "drug_score": 2,
    "dose_score": 1,
    "withdrawal_score": 1,
    "total_score": 6,
    "risk_category": "high"
  },
  "steps": [
    {
      "step_number": 1,
      "practical_dose_mg": 20.0,
      "assembly_instruction": "2 tablets of 10 mg",
      "hold_duration": "2-4 weeks",
      "is_final": false,
      "has_limitation": false
    }
  ],
  "warnings": [],
  "limitations": []
}
```

### 4.6 Export Contract

Export generation is backend-only and asynchronous through Redis-backed workers.

`POST /api/v1/export/request`:

```json
{
  "session_id": "uuid",
  "format": "pdf"
}
```

Supported formats: `pdf`, `xlsx`.

The API creates an `export_job`, enqueues background generation, and returns `job_id` with initial status. The frontend polls status every 1.5 seconds until `done` or `failed`.

Generated files:

- Are temporary.
- Expire after 1 hour by default.
- Use one-time download tokens.
- Include the clinical disclaimer.

PDF content must include platform name, tool name, drug, starting dose, selected pace, generated date, tapering steps, assembly instructions, and disclaimer.

XLSX columns:

| Column | Meaning |
|--------|---------|
| Step number | Tapering step |
| Dose mg/day | Practical daily dose |
| Hold duration | Duration before next step |
| Assembly instruction | How to compose the dose from available forms |
| Notes | Warnings or limitations |

### 4.7 Auth Contract

- Access token: JWT, 30 minute TTL.
- Refresh token: httpOnly cookie, 30 day TTL, hashed in database.
- Refresh token is rotated on every refresh.
- Registration creates `is_email_verified = false`.
- Email verification token expires after 7 days.
- Unverified email does not block MVP functionality.
- Anonymous `session_token` history has a 24 hour server TTL.
- Binding anonymous sessions to a registered account is post-MVP.

---

## 5. Frontend / Client Contract

### 5.1 Architecture Constraints

The existing React Router v7 frontend template is authoritative. New code must extend the current `frontend/app/` structure and preserve existing app provider, Suspense/error handling, generated API types, API client, query client, runtime config, safe local storage helpers, and shared UI conventions.

The codebase should follow FSD-like layering inside `frontend/app`:

```text
app/routes and app/pages -> widgets -> features -> entities -> shared
```

Allowed dependency direction:

```text
routes/pages -> widgets/features/entities/shared
widgets      -> features/entities/shared
features     -> entities/shared
entities     -> shared
shared       -> no imports from higher layers
```

Add lint enforcement for import boundaries during the relevant frontend phase. The existing ESLint config already uses `eslint-plugin-import`; extend it rather than replacing it.

### 5.2 Pages

| Surface | Route | SSR | Indexing | Purpose |
|---------|-------|-----|----------|---------|
| Home | `/` | Yes | Yes | Entry point and platform overview |
| Psychiatry specialty | `/psychiatry` | Yes | Yes | Lists active and planned psychiatry tools |
| Tapering calculator | `/psychiatry/tapering` | Yes | Yes | Main calculator workflow |
| Login | `/auth/login` or existing `/login` route until routing is normalized | Yes | Noindex | User login |
| Register | `/auth/register` or existing `/register` route until routing is normalized | Yes | Noindex | User registration |
| Dashboard/history | `/dashboard` or `/history` depending on existing navigation | Yes after auth | Noindex | User history and account area |

Route naming must be normalized in phase contracts before implementation if existing template routes conflict with final desired paths.

### 5.3 Tapering Calculator UX

Desktop layout:

- Fixed-height top bar with platform name `MedTools`, product label `Клинические инструменты`, and compact locale switcher (`RU`, `EN`) on the right.
- Persistent left sidebar for specialties and tools. Active specialty/tool is visually selected; planned tools are disabled with a small `скоро` badge.
- Main content area starts with tool title, compact evidence/source badge, and a one-line model subtitle.
- Tool-level tabs appear below the title: `Калькулятор`, `Справочник`, `Об алгоритме`.
- Calculator tab uses a two-column workbench: input panel on the left and result panel on the right.
- Input panel width target: about 38%; result panel width target: about 62%.
- Result panel focuses on the practical scheme, chart, and step table, not internal math.
- Panels are bordered working surfaces with restrained shadows, not marketing cards.

Mobile layout below 768px:

- Single column.
- Form first, result below.
- Provide a clear action to move to the result after calculation.
- Sidebar collapses into navigation entry points suitable for mobile.
- Tool tabs remain visible and horizontally scrollable if needed.

Primary controls:

- Drug selector with search by INN/trade names.
- Current dose input.
- Start date input.
- Treatment duration select.
- Withdrawal history select.
- Pace selector with segmented options; automatic/recommended pace is selected by default.
- Calculate button.
- Export controls in result header: patient PDF, CSV/XLSX depending on phase contract, copy.

After calculation:

- Show recommended pace badge.
- Show whether the pace was manually overridden.
- Show result header with selected drug, protocol/pace, dose range, and date range.
- Show dosage-form notice when the selected drug has practical form constraints.
- Show a dose-reduction chart above the step table.
- Show step table with step number, date range, dose, duration, occupancy, reduction, and dosage form/instruction.
- Highlight the active/final step row with a subtle warm background when appropriate.
- Show compact summary metrics below the table: step count, total duration, months, initial occupancy, and completion date.
- Show warnings and limitations.
- Show registration prompt for anonymous users.
- Keep disclaimer visible near the result and in exports.

### 5.4 i18n

- Use i18next/react-i18next.
- MVP language is Russian.
- All visible UI strings must be translation keys, not hardcoded text.
- Locale files live under the existing shared i18n area in `frontend/app/shared`.
- Architecture must allow adding English later.
- SSR chooses locale from request headers; client override may use localStorage.

### 5.5 SEO

The tapering page must define SSR metadata:

- Title: calculator name plus platform name.
- Description: concise description of antidepressant tapering tool for clinicians.
- Robots: index/follow for public tool pages; noindex for auth/account pages.
- JSON-LD may use `SoftwareApplication` and/or `MedicalWebPage` where appropriate.

### 5.6 Visual Design

Style: refined utilitarian medical interface.

Requirements:

- Restrained professional UI.
- High readability and dense-but-organized clinical information.
- First viewport must feel like a clinical workbench, not a landing page.
- Use a deep blue top bar, pale gray application background, white working panels, and blue accents for active states and charts.
- Sidebar is quiet and low-contrast; inactive/planned tools must be visibly disabled without becoming unreadable.
- Use compact table typography and fixed column behavior so numeric clinical data remains scannable.
- Use subtle tinted information callouts for dosage-form notes.
- Use warm low-saturation row highlighting for final/attention rows.
- No decorative marketing hero for the actual tool screen.
- Use existing shadcn/radix/Tailwind foundations.
- Use IBM Plex fonts only if added intentionally as part of a design phase; otherwise preserve existing font setup until that phase.
- WCAG 2.1 AA contrast and keyboard navigation.
- Disclaimer must be prominent but not alarmist.

Suggested palette may be refined during design implementation:

```css
--color-primary: #1A5276;
--color-primary-hover: #154360;
--color-primary-light: #2E86C1;
--color-surface: #F4F6F8;
--color-surface-card: #FFFFFF;
--color-border: #D5D8DC;
--color-text-primary: #1C2833;
--color-text-secondary: #717D7E;
--color-success: #1E8449;
--color-warning: #D4AC0D;
--color-error: #C0392B;
--color-info-bg: #E9F3FB;
--color-warning-bg: #FFF5E6;
```

### 5.7 Design References

Reference screenshot: platform workbench mockup attached in the architect conversation on `2026-05-02`.

Structural details to preserve:

- Top navigation: deep blue bar, `MedTools` brand at left, product label, small separator dot, compact locale switcher at right.
- Left navigation: specialty sections (`Психиатрия`, `Неврология`, `ВОП`), active `Снижение доз` row, disabled future tools with `скоро` badges.
- Tool header: title `Гиперболическое снижение антидепрессантов`, small evidence/source badge, subtitle with model/source terms.
- Tabs: `Калькулятор` active, with `Справочник` and `Об алгоритме` inactive.
- Input panel: section header `Параметры схемы`, drug selector, drug metadata callout, initial dose, occupancy readout, start date, withdrawal experience segmented control, taper pace segmented control, full-width primary calculate button.
- Result panel: header with drug/protocol summary and export buttons, dosage-form information callout, dose curve chart, step table, and compact summary footer.
- Visual density: compact, operational, table-forward; avoid oversized hero typography or decorative cards.

---

## 6. Infrastructure

### 6.1 Runtime

Use the stack declared in `docs/STACK.md` and the existing repository baseline:

- FastAPI backend.
- React 19 + React Router 7 SSR + Vite 7 frontend.
- PostgreSQL via Docker Compose.
- Redis via Docker Compose.
- Nginx reverse proxy.
- uv for backend dependencies.
- pnpm for frontend dependencies.

Do not replace the existing Docker Compose or Nginx layout from the preliminary specification. Use the preliminary deployment section only as reference for missing production concerns such as SSL, worker service, export storage, and backups.

### 6.2 Environment Variables

The exact variable names belong in phase contracts and `docs/CONTEXT.md`, but the system needs typed settings for:

- Database URL.
- Redis URL.
- CORS origins.
- JWT secret and algorithm.
- Access and refresh token TTLs.
- Email server settings.
- Public frontend URL.
- API base URLs for browser and SSR internal requests.
- Export directory and export TTL.
- Optional monitoring/analytics settings.

No secrets may be hardcoded.

### 6.3 Background Workers

Add a Redis-backed worker service when export is implemented. The worker owns PDF/XLSX generation and temporary file cleanup.

### 6.4 Observability and Analytics

MVP should start with lightweight VPS-appropriate operations:

- Structured backend logs with request IDs.
- Nginx access/error logs.
- Docker service health checks.
- Basic uptime/resource monitoring; Netdata is acceptable for VPS-level monitoring.
- Plausible may be used for privacy-friendly product analytics if analytics becomes in scope.

Prometheus, Grafana, and Loki are not required for MVP unless a later phase explicitly adds them.

### 6.5 Backups

Backups are required before production use:

- PostgreSQL scheduled dumps.
- Backup retention policy defined in deployment phase.
- Restore procedure documented and tested at least once.
- Export files are temporary and do not require long-term backup.

---

## 7. Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Calculation API latency | p95 under 300 ms for seeded data set |
| Drug search latency | first result under 300 ms after debounce |
| PDF generation | background job normally finishes under 5 seconds |
| LCP for public calculator page | under 2.0 seconds on target VPS after warm start |
| Browser support | Chrome 115+, Firefox 115+, Safari 17+, Edge 115+ |
| Responsive breakpoint | mobile layout below 768px |
| Accessibility | WCAG 2.1 AA target |
| Keyboard navigation | all interactive controls |
| HTTPS | required in production |
| CORS | explicit production origins only |
| Security | no hardcoded secrets; httpOnly refresh cookie; password hashing; refresh rotation |
| Medical safety | disclaimer in UI and every export |
| Auditability | calculation snapshots include tool/schema version |
| Testability | domain algorithms covered by unit tests; public API covered by integration tests; key frontend flows covered by component/e2e tests when UI is implemented |

---

## 8. Phased Delivery Plan

This phase plan is intentionally high-level. Concrete task IDs, file contracts, and gate checks belong in `docs/PHASE_XX.md` generated by `/phase-init`.

| Phase | Title | Goal | Key Outputs |
|-------|-------|------|-------------|
| `01` | Platform foundation | Re-baseline the template for MedTools and prepare platform schemas | Project naming, settings, DB schema baseline, platform tables, health checks, preserved existing backend/frontend template conventions |
| `02` | Psychiatry tapering domain | Implement seeded tapering domain and calculation API | Psychiatry schema, seed data, risk engine, tapering calculator, practical dose engine, `/psychiatry/tapering/*` API, unit/integration tests |
| `03` | Calculator frontend | Build the SSR calculator workflow | Tapering route/page, drug search, form, result panel, i18n strings, copy action, frontend tests |
| `04` | Export pipeline | Add backend PDF/XLSX exports | Export jobs table, Redis worker, PDF/XLSX generation, polling/download API, export controls, cleanup policy |
| `05` | Auth and history | Add optional accounts and persistent history | Registration/login/refresh/logout, email verification reminder, authenticated history, anonymous registration prompt |
| `06` | Production readiness | Harden UX, SEO, deployment, backups, and observability | Responsive polish, accessibility pass, SEO metadata/JSON-LD, production env docs, backup/restore runbook, lightweight monitoring |

Dependencies:

- Phase `02` depends on Phase `01`.
- Phase `03` depends on Phase `02`.
- Phase `04` depends on Phase `02` and partially on Phase `03`.
- Phase `05` depends on Phase `01`; history UI depends on Phase `03`.
- Phase `06` depends on all MVP feature phases.

---

## 9. Out of Scope

- New medical specialties beyond psychiatry in MVP.
- New tools beyond antidepressant tapering in MVP.
- Admin UI for tools, specialties, or drug reference data.
- Clinical expert CMS/workflow.
- Fluoxetine alternate-day scheme.
- Binding anonymous session history to an account after registration.
- Blocking unverified users.
- Native mobile app.
- Kubernetes deployment.
- Full observability stack with Prometheus/Grafana/Loki unless explicitly added later.
- Browser-side PDF/XLSX generation.
- Long-term storage of generated export files.

---

## 10. Open Questions

| ID | Question | Status | Decision / Action |
|----|----------|--------|-------------------|
| `OQ-01` | Should `very_slow` use 1%, 1.5%, or 2% for each drug? | Deferred expert review | MVP uses 1.5% where source range is 1-2%; mark as clinically reviewable seed data. |
| `OQ-02` | What is the maximum acceptable number of units in one practical dose instruction? | Deferred expert review | MVP uses greedy round-up with max 3 units; warn when a practical instruction would exceed this. |
| `OQ-03` | Exact warning text for capsule/minimum-dose limitations | Deferred copy review | MVP returns structured limitations and uses conservative Russian UI copy. |
| `OQ-04` | Should Fluoxetine support alternate-day tapering? | Post-MVP | Do not implement in MVP; keep `alternate_day_allowed` as reference metadata only. |
| `OQ-05` | Final production monitoring stack | Deferred deployment decision | MVP starts with structured logs, health checks, backups, and optional Netdata/Plausible; heavier stack is not required now. |
| `OQ-06` | Final public auth route paths | Phase contract decision | Existing template routes may be kept initially; normalize before frontend implementation. |
