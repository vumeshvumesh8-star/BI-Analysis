# Project Implementation Checklist

**Project:** An Explainable Generative AI-Powered Business Intelligence and Decision Support System for Small Businesses

## Phase 0: Architecture & Governance
- [x] Inspect empty workspace directory
- [x] Create `AGENTS.md` with all mandatory development and security rules
- [x] Design complete architecture, folder structure, DB schema + RLS, 25-metric specification, and phased plan
- [ ] Receive user approval of architecture before starting Phase 1

## Phase 1: Project Scaffolding & Database Setup
- [ ] Initialize React + Vite + TypeScript + Tailwind CSS project
- [ ] Configure strict TypeScript (`strict: true`), ESLint, and Vitest
- [ ] Install core dependencies (`@supabase/supabase-js`, `recharts`, `papaparse`, `lucide-react`, `jspdf`, `jspdf-autotable`)
- [ ] Create `.env.example` and `.gitignore` protecting credentials
- [ ] Write Supabase SQL migration `0001_initial_schema.sql` (9 tables, constraints, indexes)
- [ ] Write Supabase SQL migration `0002_rls_policies.sql` (RLS enabled + tenant isolation policies)
- [ ] Define core TypeScript interfaces in `src/types/`

## Phase 2: Authentication, Layout & Business Profile
- [ ] Implement `useAuth` hook and `AuthPage` (Sign In, Sign Up, Sign Out, error/loading states)
- [ ] Build responsive `AppShell` (desktop sidebar, tablet rail, mobile drawer)
- [ ] Implement reusable `LoadingSkeleton`, `EmptyState`, and `ErrorBanner` components
- [ ] Build `SettingsPage` for business profile (name, industry, currency, employee count, target gross margin)

## Phase 3: CSV Ingestion, Validation & Overwrite Protection
- [ ] Build PapaParse CSV parser + automatic header suggestion in `src/services/csvParser.ts`
- [ ] Build `ColumnMapper` UI for Transactions, Expenses, and Cash & Inventory Snapshots
- [ ] Build `ValidationPreview` showing valid/invalid row counts, line-level errors, and unlocked metric preview
- [ ] Build `OverwriteConfirmModal` (Append / Replace / Cancel) so existing user data is never overwritten silently
- [ ] Implement `datasetService.ts` for saving, listing, and deleting user datasets in Supabase
- [ ] Provide downloadable sample CSV templates for demonstration/testing

## Phase 4: 25-Metric Engine & Interactive Dashboard
- [ ] Implement all 25 metric calculators across 5 pillars with strict `requiredFields` gating
- [ ] Write Vitest unit tests verifying formulas, edge cases (division by zero), and missing-data behavior
- [ ] Build `DashboardPage` with date range filter, pillar filter, KPI `MetricCard`s, and Recharts visualizations
- [ ] Build `ExplainMetricDrawer` (formula, exact inputs used, period comparison, plain-English interpretation)
- [ ] Build `MetricsCatalogPage` displaying readiness status across all 25 metrics

## Phase 5: Predictive Analytics & What-If Simulator
- [ ] Implement TypeScript `forecastEngine.ts` (linear trend, exponential smoothing, confidence bands, $R^2$ / MAPE)
- [ ] Write unit tests for forecasting accuracy and minimum-period gating
- [ ] Build `PredictivePage` with horizon controls, Recharts forecast charts, and model explanation cards
- [ ] Implement `whatIfEngine.ts` and `WhatIfPage` with interactive sliders, delta table, and Supabase scenario save/load/delete
- [ ] Evaluate whether Python/scikit-learn microservice is needed (keep optional unless multivariate ML is explicitly required)

## Phase 6: Explainable Generative AI Business Assistant
- [ ] Create Supabase Edge Function `supabase/functions/ai-advisor/index.ts` with configurable LLM provider (`AI_PROVIDER`, `AI_MODEL`, `AI_API_KEY`)
- [ ] Build grounded metric context serializer (computed metrics, missing fields, forecasts, What-If deltas)
- [ ] Build `AiAdvisorPage` and `AiAssistantPanel` with conversation persistence, cited metric badges, and honest error/unconfigured states (no fake AI)

## Phase 7: Reports, QA & Final Polish
- [ ] Implement CSV and PDF executive report export in `reportService.ts` + `ExportModal`
- [ ] Audit every visible button/control for real functionality
- [ ] Test responsive layouts across desktop, tablet, and mobile breakpoints
- [ ] Verify `tsc --noEmit`, unit tests, production build (`npm run build`), and documentation (`README.md`)
