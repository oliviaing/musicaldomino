# Domino Mayhem — Chain Reaction Starter

A beginner‑friendly template for a **Phaser 3 + Matter.js** sandbox with **React + Vite**, **Supabase** for auth/storage/DB, and a scaffolded **AI helper**.

## Quickstart

1. **Create Supabase project** → copy Project URL + anon key.
2. **Copy env file**
   ```bash
   cp .env.example .env
   # fill in VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY
   # (OpenAI key optional for local dev)
   ```
3. **Install & run**
   ```bash
   npm i
   npm run dev
   ```
4. Open http://localhost:5173

## Deploy
- **Vercel**: import this repo, set the same env vars, framework = Vite. Build command: `npm run build`. Output dir: `dist/`.

## Supabase schema
Run the SQL in `supabase.sql` (Table editor → New query).

## Folders
- `src/game` — Phaser scenes & helpers
- `src/ui` — React UI
- `src/ai` — AI helper scaffolding (function-call adapters + glossary)
- `src/lib` — supabase client
- `supabase.sql` — DB for profiles/levels/versions/likes

## Notes
- **Remix** flow: loads a level JSON, sets `remix_of_level_id`, saves as new level.
- Thumbnails: uses `canvas.toDataURL()`; upload to Supabase Storage (bucket `thumbnails`).

## License
MIT — use freely.
