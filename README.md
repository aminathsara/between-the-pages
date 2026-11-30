# Between the Pages — launch starter

This is the first code foundation for a shared web + mobile reading app. It is **not deployed** and is not production-ready yet.

## What's included
- Responsive React + Vite web app shell
- Shared navigation for Home, Library, Discover, Reader, Bookshelf and Reading Society
- Supabase client placeholder and email magic-link sign-in flow
- Initial SQL schema for profiles, books, library items, clubs, memberships and posts
- Capacitor-compatible dependency placeholders for a later Android/iOS build

## Run locally
1. Install Node.js (LTS) on a computer.
2. Extract this folder and run `npm install`.
3. Copy `.env.example` to `.env`.
4. For the visual app shell, run `npm run dev`.
5. To enable sign-in, create a Supabase project and fill in the project URL and anon key in `.env`.
6. Run the SQL in `supabase/schema.sql` in the Supabase SQL editor only after reviewing it.
7. Run `npm run build` to create the website build in `dist/`.

## Important before real users
The SQL is a starter, not a complete security review. It intentionally does not enable public file uploads or public community posting. Before launch, implement and test strict row-level security, private storage buckets, upload size/type limits, malware scanning, copyright/permission review, moderation queues, report/block flows, account deletion, privacy settings, backups and age-appropriate community safeguards. Never expose a Supabase service-role key in frontend code.

## Mobile
The app is structured so Capacitor can wrap the shared web experience. After the web app is running and tested, configure Capacitor, add Android/iOS platforms, then build and test with the relevant native toolchains. App-store release requires developer accounts and store review.

## Book rights
Only add public-domain, properly licensed, or permission-cleared books to the shared catalogue. Reader uploads should remain private by default and must not become shared catalogue content automatically.
