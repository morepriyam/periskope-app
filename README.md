# Periskope Chat

A real-time chat app in Next.js and Supabase. I built the first version in 72 hours in March 2025 as a hiring assignment: rebuild Periskope's chat screen from one screenshot. It got me the job offer.

**[Live demo](https://periskope.morepriyam.com)**: click "Try the live demo" on the sign-in page to log in as a seeded account with conversations already in it.

![The demo account's chat screen: the contact list with tags and unread counts on the left, a conversation with read receipts on the right](docs/screenshot.jpg)

Not affiliated with Periskope. The design follows the screenshot from their assignment.

## What it does

- Sign up and sign in with Supabase Auth; Next.js middleware guards the chat routes.
- Send and receive messages in real time over a Supabase Realtime channel.
- Each message moves from `sent` to `received` (a database trigger) to `read`; unread counts show per contact.
- Search contacts as you type (debounced) and add new contacts by searching users.
- See who is online and who is typing (Supabase Presence and Broadcast; nothing is written to the database).

## How it is built

| Part | Choice | Why |
|---|---|---|
| UI | Next.js 15 (App Router), React 19, Tailwind CSS 4 | One codebase for the pages and the API calls; fast to build in 72 hours |
| Data | Supabase Postgres, schema in `supabase-schema.sql` | Tables `profiles`, `messages`, `contacts` |
| Access control | Row-Level Security policies | The browser talks to the database directly, so each user can read only their own conversations |
| Live updates | Supabase Realtime (`postgres_changes` on `messages`), Presence and Broadcast | No separate WebSocket server to run |
| Demo upkeep | `scripts/seed.js` and a daily GitHub Actions job (`demo-keepalive.yml`) | Free Supabase projects pause when idle; the job pings the database and re-seeds the demo account |

## Timeline

- **March 6-8, 2025 (the assignment):** layout, contacts, auth and chat, responsive UI, deploy. PRs #1 to #9.
- **August 28, 2026:** one-click demo login, the seeder and keep-alive job, presence and typing, in-chat search, unread divider, emoji picker, a landing page, migration to `@supabase/ssr`, and dependency security fixes. PRs #10 and #11.

## Run it locally

Needs Node.js 18+ and a Supabase project.

```bash
git clone https://github.com/morepriyam/periskope-app.git
cd periskope-app
npm install
```

1. Create `.env.local` with `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
2. In the Supabase SQL editor, run `supabase-schema.sql`.
3. Optional demo data: copy `.env.example` to `.env`, set `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`, then `npm run seed`.
4. `npm run dev` and open http://localhost:3000.

The keep-alive workflow needs three repo secrets: `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`.

## Limits

- No automated tests.
- Text messages only; no file or image uploads.
- One-to-one chats; no groups.

## License

MIT. See [LICENSE](LICENSE).
