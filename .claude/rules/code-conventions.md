## Language

- **Code**: English — variable names, function names, comments, file names
- **UI text**: Dutch — all user-facing strings centralized in `src/config/locale.ts`
- **AI prompts**: Instruct Claude to respond in Dutch
- **Database content**: Dutch (user-generated content)
- **Git commits**: English

## Development Approach

- Build features in vertical slices: database schema → server logic → UI
- Small, frequent commits after each working feature
- Mobile-first responsive design (Tailwind responsive utilities)

## Components

- Use shadcn/ui components as base (in `components/ui/`)
- Feature-specific components in their own directories (`components/quiz/`, etc.)
- Support dark/light theme via `next-themes`

## API & Data Flow

- **Server Actions** for mutations (create, update, delete)
- **Route Handlers** (`/api/...`) for: file uploads, AI streaming, webhooks, external integrations
- Validate all inputs with Zod schemas
- Never expose API keys to the client
