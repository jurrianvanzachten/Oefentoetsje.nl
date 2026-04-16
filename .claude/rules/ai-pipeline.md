---
paths:
  - "src/lib/ai/**"
  - "src/app/api/ai/**"
---

## AI Integration Rules

- All AI calls go through pipeline functions in `src/lib/ai/pipelines/`
- Never call Claude directly from components or route handlers
- Use structured output (JSON mode / tool_use) and validate with Zod
- Model selection: Haiku for classification, Sonnet for generation, Opus for complex analysis
- Log token usage per user for cost tracking
- Cache AI-generated content in database — don't regenerate unnecessarily
- Stream responses for chat (Vercel AI SDK `useChat`), standard request/response for batch generation
