# School ERP Agent Guidelines

## Project Overview

School ERP (**CoreEd Dynamics / Mayur Academy**) built with Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, and Prisma ORM with PostgreSQL.

## Key Directories

- `app/` — Next.js App Router portals (`admin/`, `teacher/attendance/`, `student/`, `finance/`, `signup/`) and API routes (`api/`)
- `lib/db.ts` — Shared Prisma client instance
- `prisma/` — `schema.prisma`, `migrations/`, and `seed.ts`

## Common Commands

- `npm run dev` — Start development server
- `npm run build` — Run `prisma generate && next build`
- `npm run lint` — Run ESLint
- `npx prisma migrate dev` — Apply database migrations locally
- `npx ts-node prisma/seed.ts` — Seed the database

## Conventions

- Never commit real secrets or `.env` files; document required variables in `.env.example`.
- Keep Prisma schema changes accompanied by migrations in `prisma/migrations/`.

<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->
