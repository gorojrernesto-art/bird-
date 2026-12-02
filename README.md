# Flappy D1

Flappy Bird clone with a global leaderboard stored in a Cloudflare D1 (SQL) database.

- `public/index.html` – the game (canvas, no dependencies)
- `functions/api/scores.js` – API (GET top 10, POST a score) talking to D1
- `schema.sql` – the SQL table
- `wrangler.toml` – Cloudflare config + D1 binding named `DB`

## 1. Create the database
```bash
npm install
npx wrangler login
npx wrangler d1 create flappy-db
```
Copy the printed `database_id` into `wrangler.toml`. Then create the table:
```bash
npm run db:init:remote
```

## 2. Run locally
```bash
npm run db:init:local
npm run dev
```
Open http://localhost:8788

## 3. Push to GitHub
```bash
git init && git add . && git commit -m "Flappy D1"
git branch -M main
git remote add origin https://github.com/YOU/flappy-d1.git
git push -u origin main
```

## 4. Deploy on Cloudflare Pages
Dashboard → Workers & Pages → Create → Pages → Connect to Git → pick the repo.
- Build command: *(leave empty)*
- Build output directory: `public`

After the first deploy: Settings → Bindings → Add → **D1 database**
- Variable name: `DB`
- Database: `flappy-db`

Redeploy once so the binding takes effect. (Alternatively `npm run deploy`.)
