{
  "_meta": {
    "version": "v1.1",
    "format": "SDD CONTEXT.md — Single Source of Truth for AI agent",
    "update_rule": "Bump version on schema/API/type changes. Use /context-update skill after each phase.",
    "version_scheme": "patch (v1.0→v1.1) = additive only; minor (v1.1→v1.2) = breaking change"
  },

  "captured_at": "2026-05-02",
  "phase_completed": null,
  "phase_in_progress": null,

  "stack": {
    "summary": "See docs/STACK.md for the full set of technologies and version pins."
  },

  "core_models": [
    "User",
    "EmailVerification",
    "RefreshToken",
    "Specialty",
    "Tool",
    "CalculationSession",
    "ExportJob",
    "TaperingDrug",
    "TaperingDrugTradeName",
    "TaperingDrugPace",
    "TaperingDrugRFForm",
    "RiskResult",
    "TaperingPlan",
    "TaperingStep"
  ],

  "endpoints_active": [
    "GET /api/v1/health",
    "POST /api/v1/auth/register",
    "POST /api/v1/auth/login",
    "POST /api/v1/auth/refresh",
    "POST /api/v1/auth/logout",
    "POST /api/v1/auth/verify-email",
    "POST /api/v1/auth/resend-verification",
    "GET /api/v1/users/me",
    "GET /api/v1/history",
    "GET /api/v1/psychiatry/tapering/drugs",
    "GET /api/v1/psychiatry/tapering/drugs/search?q=",
    "GET /api/v1/psychiatry/tapering/drugs/{id}",
    "POST /api/v1/psychiatry/tapering/calculate",
    "POST /api/v1/export/request",
    "GET /api/v1/export/{job_id}",
    "GET /api/v1/export/{job_id}/download"
  ],

  "db_schema": {
    "tables": [
      "platform.users",
      "platform.email_verifications",
      "platform.refresh_tokens",
      "platform.specialties",
      "platform.tools",
      "platform.calculation_sessions",
      "platform.export_jobs",
      "psychiatry.tapering_drugs",
      "psychiatry.tapering_drug_trade_names",
      "psychiatry.tapering_drug_paces",
      "psychiatry.tapering_drug_rf_forms"
    ],
    "source": "docs/SPEC.md v2.0",
    "current_head": null
  },

  "ui_pages_active": [
    "/",
    "/psychiatry",
    "/psychiatry/tapering",
    "/auth/login or existing /login pending route normalization",
    "/auth/register or existing /register pending route normalization",
    "/dashboard or /history pending route normalization"
  ],

  "env_config": {
    "keys": [
      "DATABASE_URL",
      "REDIS_URL",
      "CORS_ORIGINS",
      "JWT_SECRET_KEY",
      "JWT_ALGORITHM",
      "ACCESS_TOKEN_TTL_MINUTES",
      "REFRESH_TOKEN_TTL_DAYS",
      "MAIL_SERVER",
      "MAIL_PORT",
      "MAIL_USERNAME",
      "MAIL_PASSWORD",
      "MAIL_FROM",
      "PUBLIC_FRONTEND_URL",
      "VITE_API_BASE_URL",
      "API_BASE_INTERNAL_URL",
      "EXPORT_DIR",
      "EXPORT_TTL_SECONDS"
    ]
  },

  "db_seeds": {
    "psychiatry.tapering_drugs": [
      "Escitalopram",
      "Fluoxetine",
      "Fluvoxamine",
      "Paroxetine",
      "Sertraline",
      "Duloxetine",
      "Venlafaxine",
      "Vortioxetine",
      "Trazodone",
      "Mirtazapine",
      "Clomipramine"
    ],
    "psychiatry.tapering_drug_paces": "fast/moderate/slow/very_slow step percentages per seeded drug",
    "psychiatry.tapering_drug_rf_forms": "Russian dosage forms and practical dose limits per seeded drug"
  },

  "notes": "SPEC v2.0 establishes the MedTools platform contract, psychiatry tapering MVP, platform/psychiatry schemas, public API surface, frontend pages, export pipeline, auth/history scope, and VPS operations baseline."
}
