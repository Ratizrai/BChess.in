# Bchess.com — Phase 3

Phase 3 adds account registration, login/logout, secure password hashing, signed HTTP-only sessions, a protected player profile, and PostgreSQL persistence through Prisma. The Phase 2 local chess game remains available on the home page.

## Before you start

You need Node.js LTS, VS Code, and a PostgreSQL database. For a beginner-friendly hosted database, create a free project with Neon (https://neon.tech/). Copy its PostgreSQL connection string. Keep it private; never paste it into frontend code or publish it.

## Setup on Windows

1. Open this folder in VS Code.
2. In VS Code, choose **Terminal → New Terminal**.
3. Install packages:

   ```bash
   npm install
   ```

4. Copy `.env.example` and name the copy `.env` (in VS Code Explorer: right-click `.env.example` → Copy, then Paste → rename to `.env`).
5. Open `.env` and replace `DATABASE_URL` with the connection string from Neon. Keep the quotation marks.
6. Generate a session secret in PowerShell:

   ```powershell
   node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
   ```

   Copy the output into `SESSION_SECRET` in `.env`. Do not share this value.
7. Generate the Prisma database client:

   ```bash
   npx prisma generate
   ```

8. Create the database tables:

   ```bash
   npx prisma db push
   ```

9. Start Bchess:

   ```bash
   npm run dev
   ```

10. Open http://localhost:3000. Choose **Sign up**, create an account, and confirm you reach your profile. Then log out and test logging back in.

## Useful commands

- `npm run dev` — start the local website.
- `npm run build` — generate Prisma Client and create a production build.
- `npx prisma studio` — open a visual view of your database tables.
- `npx prisma db push` — apply the current Prisma schema to your database during development.

## Security and current limitations

- Passwords are hashed with bcrypt; plain-text passwords are never stored.
- Sessions are signed and stored in HTTP-only cookies.
- Database credentials and session secrets belong only in `.env`, which is ignored by Git.
- Add production-grade rate limiting, email verification, password reset, monitoring, and a formal migration workflow before a public launch.
- The current chess game is still local practice. Online multiplayer, persistent game records, and rating updates are future phases.
- A database connection is not included in this ZIP; you must create your own PostgreSQL database and configure `.env`.

## Phase 3 milestone: player profiles and saved practice games

After configuring `.env` and applying the Prisma schema with `npx prisma db push`, signed-in players can finish a local practice game and have its move list, result, and final position saved to PostgreSQL. The player profile shows recent saved games and account ratings. These are local practice records, not rated online games. The practice board remains local to one browser; online multiplayer and rating updates are not implemented yet.

To apply the current schema and regenerate Prisma after updating this project:

```bash
npx prisma generate
npx prisma db push
npm run dev
```

## Phase 3 milestone: editable profiles and password changes

The player profile now supports changing the username, display name, short bio, and HTTPS profile-picture URL. It also supports changing a password after verifying the current password. Profile fields are validated on the server. Profile pictures are currently supplied as HTTPS image URLs; direct uploads and managed image storage are not included yet.

After updating this project, copy your existing `.env` file into this folder, then run:

```bash
npm install
npx prisma generate
npx prisma db push
npm run dev
```

The Prisma schema adds optional `displayName` and `bio` fields. Applying `prisma db push` adds these fields without requiring existing users to re-register.


## Phase 4.1 — Stockfish computer opponents

This increment adds a browser-based Stockfish 19 lite single-threaded engine at `/computer`, eight named difficulty profiles, game notation, profile saving, and a simple premove queue while the engine is thinking. The bot Elo labels are approximate difficulty estimates; they are not calibrated ratings.

Install with `npm install`. The postinstall script runs Prisma Client generation and copies the Stockfish JavaScript/WASM assets from `node_modules/stockfish/bin` into `public/stockfish`. If you already installed dependencies before extracting this version, run `npm install` and then `npm run copy:stockfish`.

The Stockfish package is GPL-3.0. Review the license and preserve required notices if you distribute Bchess.

Online matchmaking, friend challenges, and network premoves are Phase 4.2; they are not included in this increment yet.
