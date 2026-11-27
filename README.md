# Sukuna Esports — CODM BR statistics prototype

## Run it
1. Unzip the folder.
2. Open `index.html` in a modern browser.
3. Use the Admin tab to add players, record match results and add tournaments.

## Included
- Public-style overview, player roster, leaderboard, match history, team rankings and tournament pages.
- Admin-entry forms for player, match and tournament records.
- Browser-local persistence using localStorage.
- JSON backup export/import.
- Demo roster and match data to illustrate the experience.

## Important limitations
This is a functional front-end prototype, not yet a deployed multi-user website:
- Data is stored only in the browser/device that edits it.
- There is no secure admin login, shared database, server-side validation or automatic CODM data import.
- The MVP field is entered by management; public MVP voting is not yet enabled.
- "Live" leaderboard updates occur when the browser data changes, not through a shared real-time server.

## Production upgrade
To make this a real public website, connect a Supabase database and authentication, implement admin-only row-level security, deploy the frontend (e.g. Vercel), and add a voting table with one vote per authenticated user per match. Never treat a client-side password or hidden admin URL as security.
