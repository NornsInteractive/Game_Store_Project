# CyberPulse Game Store · Catalog prototype

[简体中文](README.md) · English

A game-store UI and content-management prototype using Node.js, Express, EJS and sql.js. It includes homepage, game listings/details, news, account and admin pages, comments and ratings. It is **not** a completed production commerce system with orders, payments, inventory or durable cloud storage. Only display and distribute game metadata, links and imagery you have rights to.

## Try it in an isolated database (Node.js 20+)

```bash
git clone https://github.com/NornsInteractive/Game_Store_Project.git
cd Game_Store_Project
npm install
```

Create a local `.env`:

```dotenv
PORT=3000
SESSION_SECRET=replace-with-a-unique-random-local-secret
DATABASE_PATH=./database/local-demo.db
```

Use a different disposable file than the checked-in `database/store.db`, then run:

```bash
npm run dev
```

Open http://localhost:3000. A newly empty database is seeded automatically. Browse a fictional sample listing/detail and register/comment with a disposable user; no actual payment or order is made. The seed script creates a demo administrator for **isolated local use only**. Disable or reconfigure any default administrator before publication; do not share passwords in docs. `npm run seed` resets data: run it only with a confirmed disposable database, never against existing real records. Do not publish databases containing real personal information, session data or unauthorized assets.

## Main features and stack

- Public listings, game and news details; user registration/login/logout, profiles and submission forms.
- Admin and basic content management, comments, scores and automatic demo seed.
- Express/EJS layouts with sessions, bcryptjs passwords, multer in-memory uploads, sql.js SQLite wrapper, Tailwind CSS CDN.
- Per-page description/canonical/robots, Open Graph, Twitter Card, VideoGame JSON-LD, sitemap and robots rules. Search metadata is not an access-control mechanism.

## Source map

- `app.js` (Express factory), `server.js` (local Node), `api/index.js` (Vercel).
- `routes/`, `models/`, `middleware/`, `views/`, `public/`.
- `database/schema.sql`, `bootstrap.js`, `seed.js`, `connection.js`, `session-store.js`.
- `worker.js`, `wrangler.toml`, `vercel.json` deployment adaptations.
- `stitch_game_portal_publishing_system/`: visual reference only, not runtime.

## Deployment choices (review before publishing)

| Platform | Existing path | Limits |
| --- | --- | --- |
| Local/traditional Node | `npm run start` after npm install; configure reverse proxy and persistent DB path | Better fits currently implemented file/session semantics. |
| Vercel | Other framework; API entry/rewrite; configure SESSION_SECRET and NODE_ENV=production | Local sqlite/session writes can be ephemeral. Preview only until durable storage/authentication are designed. |
| Cloudflare Workers | Existing `npm run deploy:cf` after Wrangler login and required secret configuration | `nodejs_compat`, bundled database snapshot; instance recycling loses writes; auth/admin is disabled. Read-only display use. |

Back up original database and validate target/credentials before any release. Changes to this documentation do not publish a deployment or modify data. Cloud-based production requires actual durable DB, session storage and object-based uploads; the current in-memory upload pipeline writes image Data URLs to DB, unsuitable for large files/production.

## Troubleshooting and licenses

- Blank pages: inspect Node version, dependencies and startup logs.
- Disappearing changes: check deployment/storage architecture; do not reset seed data to recover.
- Admin errors: check correct env and credentials; never reset the DB as a shortcut.
- Future work: durable DB, robust sessions/uploads, validation, checkout/payment/order/inventory logic. Use reference template assets only with proper rights. No standalone root license was found. Source/config-based documentation; no new runtime test, deployment or database mutation.
