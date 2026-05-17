# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Marketing Portfolio (artifacts/marketing-portfolio)

Personal landing page for Umair A. — Digital Marketing Specialist.

- Home page: `src/pages/Home.tsx`. Sections: Hero, About, Skills, E-commerce Portfolio, Lead Gen Portfolio, Schedule (Calendly), Testimonials, Contact.
- Calendly inline widget URL is set via `CALENDLY_URL` constant inside `Home.tsx`. Replace placeholder with real Calendly link.

### Contact form -> backend -> database

- Frontend uses `useSubmitContact` hook from `@workspace/api-client-react` (generated from OpenAPI spec).
- Server endpoint: `POST /api/contact` in `artifacts/api-server/src/routes/contact.ts`.
- Persists to `contact_submissions` table defined in `lib/db/src/schema/contact-submissions.ts`.
- View captured leads:
  ```sql
  SELECT id, name, email, message, created_at FROM contact_submissions ORDER BY created_at DESC;
  ```
- To upgrade to email forwarding (e.g. Resend/SendGrid), use the `integrations` skill — requires a paid Replit plan.
