---
paths:
  - "src/lib/db/**"
---

## Database Conventions

- Every table with user data has a `user_id` column with RLS policy
- Use JSONB columns for flexible data (question content, quiz settings, AI output)
- Soft deletes: `deleted_at` timestamp instead of hard deletes
- Always include `created_at` and `updated_at` timestamps
- Foreign keys and `user_id` columns always have indexes
