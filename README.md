# Daymark a habit and daily routine tracker
React 18 + Vite. All graphics are CSS or inline SVG. No remote APIs, fonts, images or accounts.

## Windows 11
Install Node.js 20 or 22 if needed. Extract this ZIP, open PowerShell in the daymark-react folder, run `npm install` (internet required once), then `npm run dev`. Open the localhost URL printed by Vite. For production run `npm run build` then `npm run preview`. Keep the same URL/port and browser profile for persistent data. Production registers a service worker for offline reloads after the first successful load. No internet needed for normal use or for running the local server after installation.

Data is browser localStorage, not encrypted. Export JSON backups regularly. Development and preview use different ports and therefore separate storage. No migration from the old HTML file. Reminders are in-app only, require an open tab, and audio depends on browser permissions. Completed log edits can be restricted in Settings; habit definitions remain editable. Changing schedules or targets can change historical analytics; archived habits are excluded from analytics. Keyboard N creates a habit; Escape closes the editor. No photo attachments in this version.
