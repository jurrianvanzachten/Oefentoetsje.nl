# Oefentoetsje.nl

AI-powered study platform for Dutch students. Students upload study materials, and AI generates quizzes, flashcards, and summaries to help them prepare for exams.

## Tech Stack

- **Framework**: Next.js 15 (App Router) with TypeScript (strict mode)
- **Styling**: Tailwind CSS v4 + shadcn/ui component library
- **Database**: PostgreSQL via Supabase (EU region for GDPR)
- **ORM**: Drizzle ORM
- **Auth**: Supabase Auth (email/password + Google OAuth)
- **File Storage**: Supabase Storage (S3-compatible)
- **AI**: Claude API via Vercel AI SDK (`@ai-sdk/anthropic`)
- **Deployment**: Vercel
- **Monitoring**: Sentry (errors) + PostHog (analytics, EU-compliant)

## Project Structure

```
src/
├── app/
│   ├── (marketing)/          # Public pages (landing, pricing, about)
│   ├── (auth)/               # Auth pages (login, register)
│   ├── (app)/                # Authenticated app pages
│   │   ├── dashboard/
│   │   ├── vakken/[vakId]/   # Course pages
│   │   ├── coach/            # AI Study Coach
│   │   ├── planning/         # Study planning
│   │   └── profile/
│   ├── admin/                # Admin panel (role-protected)
│   └── api/
│       ├── ai/               # AI streaming/generation endpoints
│       └── upload/           # File upload endpoints
├── components/
│   ├── ui/                   # shadcn/ui base components
│   ├── quiz/                 # Quiz-specific components
│   ├── dashboard/
│   ├── course/
│   ├── flashcard/
│   └── layout/               # Sidebar, topbar, navigation
├── lib/
│   ├── db/                   # Drizzle schema, queries, migrations
│   ├── ai/                   # Claude client, prompts, parsers, pipelines
│   ├── auth/                 # Auth utilities
│   └── storage/              # File upload/processing utilities
├── hooks/                    # Custom React hooks
├── types/                    # Shared TypeScript types
└── config/
    ├── locale.ts             # Dutch UI strings (centralized)
    └── constants.ts          # App-wide constants
```

## Conventions

@.claude/rules/code-conventions.md
@.claude/rules/database.md
@.claude/rules/ai-pipeline.md
@.claude/rules/security.md

## Getting Started (new team member)

```bash
git clone https://github.com/jurrianvanzachten/Oefentoetsje.nl.git
cd Oefentoetsje.nl
git config core.hooksPath .githooks    # Enable auto-push after commits
npm install
cp .env.example .env.local             # Fill in your keys
```

## Development Commands

```bash
npm run dev          # Start development server
npm run build        # Production build
npm run lint         # ESLint
npm run db:generate  # Generate Drizzle migrations
npm run db:push      # Push schema to database
npm run db:studio    # Open Drizzle Studio (database browser)
```

## Environment Variables

Required in `.env.local`:
```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
DATABASE_URL=
ANTHROPIC_API_KEY=
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## Current Phase

**Pre-Fase 0**: Setting up documentation and project configuration.
Next: Initialize Next.js project, configure Supabase, build auth + layout.
