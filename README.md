# School ERP

A full-stack School ERP platform (**CoreEd Dynamics / Mayur Academy**) with role-based portals for administrators, teachers, students, and finance operations.

**Live Demo:** [https://school-erp-nu-six.vercel.app](https://school-erp-nu-six.vercel.app)

## Tech Stack

- **Framework:** Next.js 16 (App Router) & React 19
- **Language:** TypeScript
- **Database & ORM:** PostgreSQL with Prisma (`@prisma/client`)
- **Styling & Icons:** Tailwind CSS v4 & Lucide React

## Project Structure

```text
.
├── app/
│   ├── admin/                # Admin portal & operation centers
│   ├── api/                  # API route handlers
│   ├── finance/              # Finance portal
│   ├── signup/               # User registration
│   ├── student/              # Student portal
│   ├── teacher/attendance/   # Teacher attendance management
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── lib/
│   └── db.ts                 # Prisma client instance
├── prisma/
│   ├── migrations/           # Database migrations
│   ├── schema.prisma         # Database schema (ADMIN, TEACHER, STUDENT, PARENT)
│   └── seed.ts               # Database seed script
├── prisma.config.ts          # Prisma configuration
└── package.json
```

## Local Setup

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Copy `.env.example` to `.env` and update `DATABASE_URL` with your PostgreSQL connection string:

```bash
cp .env.example .env
```

### 3. Run database migrations & seed

```bash
npx prisma generate
npx prisma migrate dev
npx ts-node prisma/seed.ts
```

### 4. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

- `npm run dev` — Start the Next.js development server
- `npm run build` — Generate Prisma client and build for production
- `npm run start` — Start the production server
- `npm run lint` — Run ESLint
