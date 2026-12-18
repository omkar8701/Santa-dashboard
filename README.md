# 🎄 Secret Santa – ADMIN app (organiser)
Repo 2 of 2. Contains the organiser dashboard only (opens at the site's home page).
Same Supabase project as the game app.

## Deploy
1. Do NOT re-run schema.sql if the game app is already set up (the file is here only for reference).
2. Push this folder to its own GitHub repo, import it in Vercel as project "secret-santa-admin".
3. Environment variables: `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` (same as the game app),
   `ADMIN_PASSWORD` (your choice), `SESSION_SECRET` (use a different value from the game app).
4. Open the link, sign in, copy each person's access code and send it privately, then press Start game.
Keep this link private – don't share it with players.
