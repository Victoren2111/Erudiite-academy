# Erudites Academy project guide

- `src/routes/index.tsx` renders the academy homepage and client portal. Exam, student and tutor views live under `src/components/academy`. The main route uses links and hash navigation for the homepage sections and desks.
- `src/routes/api/academy/$action.ts` wires the Academy API to TanStack Start server handlers. Auth, validation, authorization, and storage live under `src/server`. All student reads are scoped by the Netlify Identity user ID. Tutor actions require a server-verified tutor session bound to that user ID.
- `db/schema.ts` is the persistent schema. Generate a migration with `pnpm exec drizzle-kit generate --name <descriptive_name>` after changing it. Netlify applies migrations when deploying. Use Netlify Blobs for diagram bytes and Postgres for structured records.
- Questions are appended to the bank. A scheduled mock freezes its eligible question IDs. Each student attempt snapshots its selected questions and option order. Remove answer keys and explanations from every student payload until release.
- Save attempts using optimistic revisions, with answer timestamps and stable integrity event IDs for reconnection. The browser outbox supplements server persistence. `netlify/functions/submit-expired.ts` closes expired attempts after the grace window. Changes to deadlines, autosave, and scheduling must agree with the expiry job.
- Import parsers run on the client and require tutor review. Validate all imported questions and diagram bytes again on the server. Prefer direct React state and shared TypeScript definitions in `src/lib/academy.ts`.
- Keep the navy and gold palette in `academy.css`. Serve homepage images from `public/img` through Netlify Image CDN. Keep credentials in Netlify project secrets.
