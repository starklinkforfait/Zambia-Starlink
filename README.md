# STARLINK Zambia — connected website and Telegram verification

This project keeps the existing four-page STARLINK Zambia website design and package list. The website and backend run together as one Render Node web service.

## Files
- `index.html` — existing website design connected to the API and admin-decision polling.
- `server.js` — Express API, PostgreSQL persistence, Telegram notifications and admin buttons.
- `package.json` — dependencies and Render start command.
- `.env.example` — environment-variable names only.
- `.gitignore` — prevents secrets and dependencies from being committed.

## GitHub
Upload all files to the **root** of one GitHub repository. Do not upload a real `.env` file.

## Render
Create one **Web Service** from that repository:
- Runtime: Node
- Build Command: `npm install`
- Start Command: `npm start`

Add these three environment variables in Render:
1. `TELEGRAM_BOT_TOKEN` — token from BotFather.
2. `TELEGRAM_ADMIN_CHAT_ID` — your private Telegram chat ID (numeric).
3. `DATABASE_URL` — the Internal Database URL from your Render PostgreSQL database.

`DATABASE_SSL` is optional and defaults to enabled. Use only one service instance because the bot uses Telegram long polling.

## Database
The server creates and upgrades its PostgreSQL table automatically. No manual SQL commands are required.

## Telegram workflow
### First notification
- APPROVE → customer proceeds to CODE 2.
- REJECT → customer returns to package selection (Page 1).
- WRONG CODE 1 → customer returns to CODE 1 entry with an empty field and a large blinking error.

### Second notification
- APPROVED → customer proceeds to confirmation (Page 4).
- WRONG CODE 1 → customer returns to CODE 1 entry with an empty field and a large blinking error.
- WRONG CODE 2 → customer returns to CODE 2 entry with an empty field and a large blinking error.
- INVALID CODE 2 → customer returns to package/data selection (Page 1).

The second notification includes selected bundle, validity, price, phone number, operator, CODE 1 and CODE 2. Country and the “Issued by” footer are not included.

## Check deployment
Open `https://YOUR-RENDER-SERVICE.onrender.com/health` after deployment. A successful response looks like:
`{"ok":true,"database":"connected","telegram":"configured"}`

## Important
- Put real secrets only in Render Environment Variables.
- Keep the Telegram admin chat private.
- This backend uses the Zambia Airtel phone format already present in the website.
- Run only one Render instance for the bot's polling process.
