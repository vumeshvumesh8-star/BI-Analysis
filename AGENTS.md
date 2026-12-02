# AGENTS.md — Project Rules & Architecture Guidelines

## Project Identity
- **Title:** An Explainable Generative AI-Powered Business Intelligence and Decision Support System for Small Businesses
- **Objective:** Build a complete, responsive, functional web application that helps small businesses understand their financial and operational performance using 25 business metrics, interactive dashboards, predictive analytics, what-if analysis, and a grounded generative AI business assistant.

## Technology Stack
- **Frontend:** React.js with Vite and TypeScript
- **Styling:** Tailwind CSS
- **Backend & Database:** Supabase (PostgreSQL + Supabase Auth + Supabase Edge Functions)
- **Charts:** Recharts
- **CSV Processing:** PapaParse
- **Data Analytics:** TypeScript-based calculation engine (`src/analytics/`)
- **Predictive Analytics:** TypeScript statistical forecasting engine initially; Python/scikit-learn microservice only if genuinely required for multivariate/seasonal ML
- **Generative AI:** Configurable LLM API integrated strictly through a secure server-side function (Supabase Edge Function)
- **Reports:** CSV and PDF export

## Mandatory Development Rules
1. **Clean, modular, reusable code:** Keep components, hooks, analytics calculators, and API services small, single-purpose, and composable. Avoid duplicating calculation or formatting logic.
2. **Clear folder structure:** Strictly follow the approved `src/` and `supabase/` directory layout.
3. **TypeScript types and interfaces:** Use strict TypeScript (`strict: true`). Define explicit interfaces/types for all canonical datasets, 25 metrics, explainability metadata, predictions, what-if scenarios, AI payloads, and database rows. Avoid `any`.
4. **Never hardcode dashboard metrics when real uploaded data exists:** All dashboard KPIs, charts, and tables must be dynamically computed from the authenticated user's active dataset(s) in PostgreSQL. Sample/demo datasets must be explicitly labeled and isolated from user-uploaded data.
5. **Do not use fake AI responses or pretend that a model was called:** Every AI insight or chat response must come from the real configured server-side LLM endpoint. If the LLM API key or Edge Function is unavailable, unconfigured, or fails, display a clear error/configuration state—never fabricate AI output.
6. **Do not display calculated metrics if required input data is missing:** Each of the 25 metrics must declare its `requiredFields`. If any required field or sufficient data points are missing from the user's uploaded data, render an explicit "Unavailable / Missing Data" state listing the exact missing fields—never substitute `0` or fake values.
7. **Validate all uploaded data:** Parse CSVs with PapaParse, validate headers, column mappings, data types (dates, numbers, currencies), non-negative constraints where applicable, and report row-level errors/warnings before saving to Supabase.
8. **Handle loading, empty, success, and error states:** Every async view, upload flow, chart, prediction panel, AI chat, and export action must gracefully handle loading skeletons, empty states with clear CTAs, success feedback, and recoverable error states.
9. **Make all visible buttons and controls functional:** Never leave dead buttons, placeholder tabs, or non-working filters/toggles in the UI.
10. **Responsive layouts:** Ensure full usability across desktop, tablet, and mobile viewports (responsive sidebar/drawer navigation, adaptive grids, scrollable/stacked tables and charts).
11. **Protect API keys and database credentials:** Keep `.env.local` out of version control. Only expose `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` to the browser. Store LLM API keys (`AI_API_KEY`, `AI_PROVIDER`, `AI_MODEL`) exclusively in server-side Supabase Edge Function secrets.
12. **Supabase Row Level Security (RLS):** Enable RLS on all user-data tables (`businesses`, `datasets`, `transactions`, `expenses`, `cash_snapshots`, `what_if_scenarios`, `ai_conversations`, `ai_messages`, `audit_exports`) with policies enforcing `auth.uid() = user_id` (or ownership via `business_id`).
13. **Never overwrite existing user data without confirmation:** When uploading a dataset that collides with an existing dataset/period or replacing mapped records, prompt the user with an explicit confirmation dialog offering Append, Replace (confirmed), or Cancel.
14. **Include useful comments and documentation:** Document metric formulas, explainability rules, validation constraints, RLS rationale, and Edge Function contracts with concise comments and JSDoc/TSDoc docstrings.

## Workflow Discipline
- Follow the approved architecture and phased implementation checklist.
- Verify TypeScript compilation (`tsc --noEmit`), linting, and unit tests for the 25-metric engine and CSV validator after each phase.
- Update the project checklist as milestones are completed.
