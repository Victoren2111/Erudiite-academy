# The Erudites Academy Examination Center

A UTME mock examination portal for The Erudites Academy in Ibadan. Students sign up, save a four-subject combination, take timed mocks, and see their personal results after a tutor releases them. The Tutor’s Desk handles the question bank, schedules, student accounts, rankings, weak topics, attendance, and recorded exam departures.

## Development

The project uses TanStack Start, React, TypeScript, Netlify Identity, Netlify Database with Drizzle, and Netlify Blobs. Use Node 24 and pnpm.

1. Run `pnpm install`.
2. Run `netlify dev --port 8889` to start the site locally. Apply existing migrations to the local database in a separate terminal with `env -u NETLIFY_DB_URL netlify db migrations apply`.
3. Exercise exam previews locally. Use a Netlify deploy for account confirmation, recovery email, Tutor’s Desk access, and deployment-backed database, Blob, and scheduled-function checks.

Deploys apply the migrations in `netlify/database/migrations`. Tutor access requires an academy account and the password configured in the secret `ACADEMY_TUTOR_PASSWORD`. Keep that setting in the Functions scope.

## Question bank

In Tutor’s Desk, open **Question upload** and download the CSV template. The same headings work in the first row of an Excel (.xlsx) sheet. The `answer` column accepts A–D. A worksheet picture anchored on a question row attaches to that question. CSV and Excel can also reference a diagram filename, or a diagram can be attached during review.

For a text-based PDF, number each question and put A., B., C. and D. on their own lines. Use lines such as `Answer: B`, `Topic: Vocabulary`, and `Explanation: …`. Review the extracted questions and add diagrams where needed. Enter scanned questions manually or transcribe them into the CSV template.

## Exam timing

The server assigns the deadline when an attempt begins. Students can answer until either their personal timer or the shared schedule ends. The exam keeps unsynced answers on the current device across connection drops, and has a five-minute reconciliation window after the deadline. A scheduled job closes attempts that have not already submitted. Leaving or hiding the exam page records an event for tutor review.
