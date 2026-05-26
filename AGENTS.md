## Cursor Cloud specific instructions

This is a simple Node.js/Express app ("Haikus for Codespaces") with no database, no build step, and no external service dependencies.

### Running the app

- **Dev mode (hot-reload):** `npm run dev` — uses nodemon, listens on port 3000
- **Production mode:** `npm start` — runs `node index.js`, listens on port 3000

### Key details

- No linter or test framework is configured in this repo. There are no automated tests to run.
- The app serves static haiku data from `haikus.json` with Octocat images from `public/images/`.
- No environment variables are required; `PORT` defaults to 3000.
- Package manager is **npm** (lockfile: `package-lock.json`).
